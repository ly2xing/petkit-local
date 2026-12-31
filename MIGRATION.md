# Migrating petkit-local: upstream → ly2xing/petkit-local

Move an existing **petkit-local** Home Assistant add-on from the upstream repository
(`alex-so-3/petkit-local`) to the fork (`ly2xing/petkit-local`) **without losing your
devices, certificates, database, faces, or settings**.

Proven on a live Home Assistant OS install: every device reconnected on its own
afterwards — no re-provisioning, no re-pairing.

---

## ⚠️ Read this first: the invisible-files pitfall

The add-on's data lives under the supervisor's filesystem —
`/mnt/data/supervisor/apps/data/<slug>_petkitlocal/` — and **your normal shell cannot see
it**. If your shell runs inside another add-on container (Terminal & SSH, and friends), it
gets a namespaced view of the filesystem, so `ls /mnt/data/...` comes back "No such file or
directory" even though the files are sitting right there on the host. This will make you
think the data is gone. It isn't — you're just looking through the wrong window.

**The workaround:** route every filesystem operation through the **docker engine**, which
runs on the host and can mount `/mnt/data`:

```bash
docker run --rm -v /mnt/data:/hostdata alpine sh -c '<your commands>'
```

Inside that throwaway container the host's `/mnt/data` appears at `/hostdata`. Every step
below that touches the data uses this pattern. (You need the ability to run containers on
the HA host — the same `docker` access you'd use to manage the add-on itself.)

---

## Prerequisites

- The fork is set up and publishing: `ghcr.io/ly2xing/petkit-local` has at least one built
  version tag, and GitHub Actions is enabled on the fork.
  *(If you haven't created the fork yet: fork `alex-so-3/petkit-local`, then replace
  `alex-so-3` with `ly2xing` in `repository.yaml`, `addon/config.yaml`, `README.md`,
  `CONTRIBUTING.md`, `SECURITY.md`, `addon/pyproject.toml`, `docker-compose.yml`, and
  `.github/ISSUE_TEMPLATE/config.yml`. Leave the AlexxIT/go2rtc download URLs alone — that's
  a third-party binary, not an upstream reference. Bump the version, tag, push, and let CI
  publish.)*
- You can run `docker` on the HA host (for the workaround above).

---

## Migration

### Step 1 — Find the instance directory, then back it up

The data directory carries a random instance prefix. Find it:

```bash
docker run --rm -v /mnt/data:/hostdata alpine sh -c \
  'ls -lat /hostdata/supervisor/apps/data/ | grep petkitlocal'
```

Note the name (e.g. `a1b2c3d4_petkitlocal`). **Stop the add-on** (Settings → Apps →
petkit-local → Stop) so you get a clean copy, then back it up:

```bash
docker run --rm -v /mnt/data:/hostdata alpine sh -c '
  cd /hostdata/supervisor/apps/data
  OLD=a1b2c3d4_petkitlocal                 # <-- your instance dir from above
  tar czf /hostdata/petkitlocal-backup.tar.gz "$OLD"
'
```

Verify the tarball — it should be a few MB, because it includes `petkit.db` and `faces/`:

```bash
docker run --rm -v /mnt/data:/hostdata alpine sh -c 'ls -la /hostdata/petkitlocal-backup.tar.gz'
```

**What should be inside** (sanity-check before going further): `devices.json`,
`ble_devices.json`, `certs/`, `petkit.db` (plus `.db-wal` / `.db-shm`), `faces/`, `thumbs/`,
`go2rtc.yaml`, `options.json`, `settings_overrides.json`, `proxy_upstream.json`,
`bucket_aes_key.txt`, `sidebar_offered.flag`, `devicelogs/`.

### Step 2 — Uninstall the old add-on

Settings → Apps → petkit-local → ⋮ → **Uninstall**.

If it offers to remove the data, let it — your backup is safe, and the old data directory is
orphaned anyway (step 4 creates a fresh one).

### Step 3 — Swap the repository

Settings → Apps → Add-on store → ⋮ → **Repositories**:

- **Remove** the upstream repo (`https://github.com/alex-so-3/petkit-local`) — optional, but
  it spares you "which petkit-local is this?" confusion later.
- **Add** the fork: `https://github.com/ly2xing/petkit-local`.

### Step 4 — Reinstall from the fork, then find the *new* directory

Install **petkit-local** from the new repository.

> **Important:** this creates a **brand-new data directory with a new random prefix** (e.g.
> `b2c3d4e5_petkitlocal`) — *not* the one you backed up. That's expected Home Assistant
> behavior. Do **not** restore into the old directory; it's dead weight now.

Find the new directory (it's the newest `*_petkitlocal`):

```bash
docker run --rm -v /mnt/data:/hostdata alpine sh -c \
  'ls -lat /hostdata/supervisor/apps/data/ | grep petkitlocal'
```

### Step 5 — Restore the data

With the add-on **still stopped**, extract the backup into the new directory:

```bash
docker run --rm -v /mnt/data:/hostdata alpine sh -c '
  cd /hostdata/supervisor/apps/data
  NEW=b2c3d4e5_petkitlocal                 # <-- the new instance dir from step 4
  tar xzf /hostdata/petkitlocal-backup.tar.gz -C "$NEW" --strip-components=1
'
```

`--strip-components=1` drops the tarball's top-level `<old-slug>_petkitlocal/` folder so the
contents land directly inside `$NEW`.

### Step 6 — Start and verify

Start the add-on, then confirm:

- **Devices reconnect on their own** — they find the add-on by address/port, no
  re-provisioning. Within a couple of minutes everything should show online.
- **HA entities return** via retained Mosquitto discovery configs.
- **Camera streams:** a W7H camera can take a beat — the add-on stamps its IP on the
  first HTTP contact (the 2.1.3 fix; older builds never stamped it, so go2rtc skipped the
  camera entirely). Give it ~1–2 minutes.
- **W7H watchdog:** if you use the camera patcher, the fork bakes the watchdog keep-alive
  into the generated wrapper, so `tserver` isn't culled every ~60s.

---

## Gotchas

- **The instance prefix changes on reinstall.** Old directory ≠ new directory. Always
  restore into the **new** one; the old is orphaned and ignored.
- **`bucket_aes_key.txt` and `certs/` are load-bearing** — lose them and the bucket/TLS
  setup breaks. They're in the backup.
- **`go2rtc.yaml` is regenerated on boot**, but restoring it is harmless and can bring
  streams up faster.
- **Don't skip the backup, and don't uninstall before the backup is verified.** The tarball
  is your only way back.