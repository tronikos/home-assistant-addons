# NetPulse

A real-time network monitor, live topology map, Wi-Fi/roaming analyzer, and
health dashboard for OpenWrt routers, running the official
[ghcr.io/gnacho/netpulse](https://github.com/gnacho/netpulse) image directly.

## Prerequisites (First-Time Setup)

The upstream `ghcr.io/gnacho/netpulse` image runs as non-root user `1000:1000`
(`netpulse`) and sets permissions (`chmod 0770`) on its data directory at
startup. Because Home Assistant creates add-on configuration folders owned by
`root:root`, you must grant ownership to UID/GID `1000` **once** before first
start (for example in the Terminal & SSH add-on):

```sh
sudo chown 1000:1000 /addon_configs/<id>_netpulse
```

*(Replace `<id>` with the repository prefix shown under `/addon_configs/`)*

## Configuration

1. Open the add-on's **Configuration** tab and set **Admin password**
   (`AUTH_PASS`) to a password of **at least 10 characters** (NetPulse refuses
   to boot if `AUTH_PASS` is empty, shorter than 10 characters, or contains
   placeholder words like `changeme` or `example`).
2. Optionally set `ADGUARD_URL`, `ADGUARD_USER`, `ADGUARD_PASS`, and
   `ROUTERS_JSON` under optional settings.
3. Start the add-on and click **Open Web UI** (default port `3100` to avoid
   colliding with add-ons on port `3000`).
4. Copy the server's generated SSH public key from **Settings → Devices** (or
   `/addon_configs/<id>_netpulse/.ssh/id_ed25519.pub`) and add it to
   `/etc/dropbear/authorized_keys` on each OpenWrt router.
5. *(Recommended)* On the **Devices** page, click **Install agent** on each
   OpenWrt router to deploy the stateless `netpulse-agent`.

## Storage & Flash Wear (`DB_DIR`)

By default, `DB_DIR` is set to `/config` (persistent disk inside
`/addon_configs/<id>_netpulse/netpulse.db`), keeping full 7-day raw and 90-day
5-minute history across restarts.

Because NetPulse writes high-frequency per-client bandwidth, port counters, and
router metrics every 15–30 seconds, continuous SQLite WAL writes can reach
~10 GB/day. To keep SQLite writes completely off your SSD/SD card, set
**Database directory** (`DB_DIR`) to a subdirectory of the container's RAM
disk (`tmpfs` is mounted at `/tmp`):

```yaml
DB_DIR: /tmp/netpulse
```

*(Use a subdirectory such as `/tmp/netpulse` rather than `/tmp` directly,
because NetPulse runs `chmod 0770` on `DB_DIR` at startup.)*

**Trade-offs of `DB_DIR: /tmp/netpulse` with the unmodified upstream image:**
- Steady-state disk writes drop to **zero** (SSH keys and TLS certs still
  persist in `/config`).
- Upstream NetPulse stores **both** configuration/identified devices
  (`known_macs`, custom device labels, agent tokens, UI settings) and
  time-series metrics in the same `netpulse.db` file. When `DB_DIR` is in
  `/tmp`, restarting the add-on or rebooting Home Assistant resets the SQLite
  database (`AUTH_USER`/`AUTH_PASS`, `ADGUARD_*`, and `ROUTERS_JSON` re-seed
  from the add-on options, while UI-only changes such as device labels and
  trusted MACs are not retained).

## Architecture Note

Only `amd64` is currently enabled because upstream
`ghcr.io/gnacho/netpulse:2.54.0` ships an `amd64` binary inside its `arm64`
container manifest. `aarch64` can be added back once upstream publishes a fixed
`arm64` image.
