# Bootstrap

Komodo runs everything else on this box. Nothing runs Komodo, so these three
containers are stood up by hand — once now, and again only if the box is
rebuilt. This directory is in git for the second case.

Decided by [ticket 02](../.scratch/unraid-gitops/issues/02-choose-reconcile-mechanism.md),
installed by [ticket 11](../.scratch/unraid-gitops/issues/11-stand-up-komodo.md).

## The thing that makes this awkward

There is no `docker compose` on the Unraid host — no plugin, and the OS rebuilds
from `/boot` on every reboot
([ticket 01](../.scratch/unraid-gitops/issues/01-inventory-running-containers.md)).
That is the whole reason Komodo was chosen: its Periphery image carries compose
and git so the host does not have to.

Which leaves the bootstrap needing a compose it does not have yet. The way out
is that **the Periphery image is itself a compose implementation**, so it can
deploy the stack it belongs to:

```sh
alias dc='docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /mnt/user/appdata/komodo:/mnt/user/appdata/komodo \
  -w /mnt/user/appdata/komodo/bootstrap \
  --entrypoint docker ghcr.io/moghtech/komodo-periphery:2.3.1 compose -p komodo'
```

There is no fallback. Portainer used to be one, and
[25](../.scratch/unraid-gitops/issues/25-retire-portainer.md) removed it — the
alias above is the whole story, and it wants only SSH.

## Order

**`just bootstrap` does all of this**, and is the same command on a fresh box
and on a running one — each step below reports what is already true and does
only what is missing. The steps are kept here because they are the reasoning,
not a checklist to retype: a checklist nobody runs goes stale, and both copies
of this one had ([ticket 29](../.scratch/unraid-gitops/issues/29-alerting-on-failed-reconcile.md)).

The one thing the recipe cannot do is **step 1** if the clone has no `age.key` —
that comes out of KeePassXC and nowhere else. It stops and says so.

Everything lives under `/mnt/user/appdata/komodo`, which is also
`PERIPHERY_ROOT_DIRECTORY` — **identical inside and outside the container**, or
compose path resolution breaks
([komodo#180](https://github.com/moghtech/komodo/discussions/180)).

1. **Place the age key** at `/mnt/user/appdata/komodo/age.key`, mode 600, from
   KeePassXC. Not on `/boot` — Unraid Connect ships the flash drive off-site
   ([ticket 03](../.scratch/unraid-gitops/issues/03-secrets-handling.md)).
2. **Place the sops binary** at `/mnt/user/appdata/komodo/bin/sops`, mode 755 —
   one static Go binary, matching the version pinned in
   [.mise.toml](../.mise.toml):

   ```sh
   curl -fsSL -o /mnt/user/appdata/komodo/bin/sops \
     https://github.com/getsops/sops/releases/download/v3.13.3/sops-v3.13.3.linux.amd64
   echo "e5bec3346a873ae91d871550f3e698c1aad962aff462a080e40f25fde17fef6b  /mnt/user/appdata/komodo/bin/sops" \
     | sha256sum -c -
   chmod 755 /mnt/user/appdata/komodo/bin/sops
   ```
3. **Put this directory** at `/mnt/user/appdata/komodo/bootstrap`.
4. **Decrypt the secrets** — the one `sops` invocation that is not a
   `pre_deploy`, because there is no Komodo yet to run one:

   ```sh
   SOPS_AGE_KEY_FILE=/mnt/user/appdata/komodo/age.key \
     /mnt/user/appdata/komodo/bin/sops --decrypt secrets.sops.env > secrets.env
   chmod 600 secrets.env
   ```

5. **Pre-create FerretDB's state directory, owned by 1000:1000.** Docker creates
   a missing bind-mount target as `root:root`, and FerretDB runs as uid 1000 —
   so without this it crashloops on `open /state/state.json: permission denied`.
   A named volume would be chowned automatically; a bind mount is not, and the
   bind mount is deliberate (see the volume comment in `compose.yaml`).

   ```sh
   mkdir -p /mnt/cache/appdata/komodo/ferretdb/state
   chown -R 1000:1000 /mnt/cache/appdata/komodo/ferretdb
   ```

   Postgres needs no equivalent — its entrypoint chowns its own data directory.
   Note 1000:1000 is **not** the repo's usual 99:100
   ([ticket 09](../.scratch/unraid-gitops/issues/09-unify-uid-gid.md)); that rule
   governs Stacks, and the bootstrap is not one. FerretDB's uid is baked into
   the image.

6. **Up**, with both env files:

   ```sh
   dc --env-file compose.env --env-file secrets.env up -d
   ```

7. **Log in** at `http://192.168.1.195:9120` with the admin credentials from
   `secrets.env` — user `admin`, password generated per-install, never a default.
   That address works only from rb's LAN; from anywhere else use the tailnet
   address, and once Caddy and CoreDNS are up, `https://komodo.rbrb.in`.

   `KOMODO_INIT_ADMIN_*` is **create-if-absent**, verified by restarting Core
   with the admin already present: it seeds nothing and logs nothing. So
   **prefer not to change the password in the UI.** A UI change survives every
   restart and the committed value never catches up, which forks the truth two
   ways: `secrets.sops.env` stops being what logs you in, and a rebuild reseeds
   the *old* password while your password manager holds the new one — quietly
   breaking the clone-plus-one-key story below. If you do change it, change
   `secrets.sops.env` to match in the same sitting (`just secret bootstrap`).

   Komodo enforces no strength of its own: Core's startup config reads
   `min_password_length: 1`. It rate-limits at 5 attempts per 15s, and issues
   session JWTs with a 1-day TTL.

8. **Declare this repo to Komodo** — the last phase of the same recipe:

   ```sh
   just bootstrap            # reports what is already true -- changes nothing
   just bootstrap --apply    # do whatever is missing, then run the sync
   ```

   Everything else Komodo runs comes from git, but the ResourceSync that reads
   git cannot itself come from git — so this one resource is created here, from
   [komodo/sync.toml](../komodo/sync.toml), and then declares itself. Without
   this step a rebuilt box is a running Komodo that has never heard of this
   repo. The recipe is idempotent, and `just reconcile` afterwards deploys
   without waiting for the daily 3:37am cron.

   **`bootstrap` is dry-run by default** — it changes the box out of band, so it
   is gated like `host-ports`
   ([ticket 27](../.scratch/unraid-gitops/issues/27-recipe-safety-convention.md),
   convention in [docs/conventions.md](../docs/conventions.md#recipes)). On a
   fresh box you want `--apply`; the dry run earns its place later, when it
   tells you the sync is already there and this step can be skipped.

## What is a secret here, and why it cannot follow the usual route

Every other Stack decrypts its secrets in a Komodo `pre_deploy`. This one
cannot, so `secrets.env` is written by hand and stays on disk beside the compose
file. The values in it are **not** in the low-value class the map's secret note
describes: `KOMODO_JWT_SECRET` signs Komodo's own sessions, and Core answers on
the LAN, so leaking it means full control of every container on the box.

Regenerating them all is a `just secret bootstrap` edit plus a redeploy; only
`KOMODO_DATABASE_*` needs care, since Postgres already has the role — and the
same pair is embedded in `FERRETDB_POSTGRESQL_URL`, so both move together.

## Rebuilding the box

Clone the repo, restore `age.key` from KeePassXC, then `just bootstrap --apply`
— it fetches the sops binary, places everything, and runs the sync. Appdata under `/mnt/user/appdata/komodo` carries the Core/Periphery
keypair, and `/mnt/cache/appdata/komodo/postgres` carries the database — the
same files, reached without shfs. A restore of appdata plus this file is the
whole of it.

Since v2.4, Core encrypts values in its database with `keys/encryption.key`,
so the database backups under `backups/` are unreadable without that file.
Keep a copy in KeePassXC beside `age.key`. Downgrading below 2.4 needs the
pre-upgrade database backup *and* new keypairs, because a 2.4 Periphery
rewrites `periphery.key` in a format older releases cannot read. Everything Komodo manages comes back from the repo through
ResourceSync — which step 8 is what puts back.

## The host settings Komodo cannot reach

A fresh flash config puts Unraid's own nginx back on ports **80 and 443**, which
Caddy then cannot bind — so a rebuild has one step no ResourceSync performs
([ticket 15](../.scratch/unraid-gitops/issues/15-move-unraid-gui-ports.md)):

```sh
just host-check            # diff ident.cfg against the snapshot, and assert 42's keys
just host-ports            # show what would change -- changes nothing
just host-ports --apply    # Management Access -> HTTP 8008, HTTPS 8443
```

**Run `host-check` first and read all of it**, because it covers two different
things. The `ident.cfg` diff is the snapshot going stale; the `**` lines below it
are **assertions** — single flash keys git does not own but will not let a
rebuild lose quietly
([ticket 42](../.scratch/unraid-gitops/issues/42-array-auto-start.md)). There is
one today: `disk.cfg`'s `startArray="yes"`. A fresh flash defaults it to `no`,
and nothing about that is visible during a rebuild — you are at the GUI starting
the array by hand anyway. It surfaces at the first power cut afterwards, when the
box comes back with SSH and `:8008` answering and every container dead.

Assertions **apply nothing**. Each prints the GUI path that fixes it — for this
one, Settings → Disk Settings → Enable auto start → Yes → Apply, which takes
effect with the array running and restarts nothing. Driving these through
`emcmd` the way `host-ports` does would make this repo an owner of array
settings, which
[ticket 26](../.scratch/unraid-gitops/issues/26-host-state-scope.md) put out of
bounds.

**`host-ports` is dry-run by default.** Without `--apply` it prints the fields
that differ and the exact `emcmd` it would run, and stops. It moves the port the
GUI answers on, so it is not a recipe to run absent-mindedly
([ticket 27](../.scratch/unraid-gitops/issues/27-recipe-safety-convention.md) is
making that the rule for every mutating recipe, not just this one).

[host/ident.cfg](host/ident.cfg) is a **snapshot of `/boot/config/ident.cfg`, not
a source of truth.** Only the Management Access fields are ever applied from it;
the rest — share security, NTP, workgroup, timezone — is recorded so a rebuild
has something to copy from by hand, and `host-check` is what stops that record
going quietly stale. Change any of it in the GUI and re-snapshot with the
command `host-check` prints.

`host-ports` drives emhttpd through the same unix socket the GUI's Apply button
posts to, so `ident.cfg` and emhttpd's `var.ini` move together and nginx reloads
itself. Copying the file into place would update neither, and leave the two
disagreeing. It sends all seven fields on that page because the handler is a
binary whose treatment of omitted fields cannot be read — a dropped
`USE_SSH="yes"` would close the box's only lifeline, so the script refuses if
the snapshot does not carry it.

## The database

**FerretDB in front of Postgres**, not MongoDB. Komodo supports only these two,
and Postgres is the one the human already knows how to back up — `pg_dump`
against `komodo-postgres` rather than `mongodump`. Neither the database nor the
adapter publishes a port; Core reaches FerretDB at `ferretdb:27017` on the
compose network.

Pin both images together: the `postgres-documentdb` tag names the FerretDB
release it was built against (`17-0.107.0-ferretdb-2.7.0` ↔ `ferretdb:2.7.0`),
so they must be bumped as a pair. Upstream warns that updates can be breaking.

## Updating these four images

**There is no `komodo.toml` here, and there never will be.** Komodo Core can
redeploy itself (Periphery does the work; the update log looks failed because
Core restarts mid-deploy, but it succeeds). Periphery cannot — redeploying it
kills the process running the deploy — and upstream requires Periphery match
Core's version before builds and clones work again. So the automatable half is
chained to the manual half, and self-management would only buy a window where
Core is ahead of Periphery.

This is therefore the one thing on the box that is **not** GitOps'd:

1. Renovate opens a bump PR — `komodo` (Core + Periphery) or `ferretdb`
   (FerretDB + postgres-documentdb), always grouped as pairs, never automerged.
2. Merge it.
3. `just bootstrap` to see what differs, then `just bootstrap --apply`.
4. Confirm Core and Periphery are both healthy and the Server shows connected.

**These steps were wrong until [ticket 29](../.scratch/unraid-gitops/issues/29-alerting-on-failed-reconcile.md)**,
here and in the PR body both: they said `git pull` in a directory that is a
hand-made copy rather than a clone, and `docker compose` on a host that has
none. That is what the recipe is for — a paste-back checklist nobody runs goes
stale silently, and this one had.

Between 2 and 3, `main` claims a version the box is not running. The PR body
carries these steps as a reminder — see the `prBodyNotes` in
[.renovaterc.json5](../.renovaterc.json5). Back up Postgres before a FerretDB
pair bump.
