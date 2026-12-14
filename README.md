# PSA NAC Wave 4 — LIVI CarPlay/Android Auto

Pre-built [LIVI](https://github.com/f-io/LIVI) for the **PSA NAC Wave 4** head unit (NXP i.MX6, armv7l, glibc 2.18).

Includes GStreamer 1.24.12, OpenSSL 3, and a glibc compatibility shim so it runs on the NAC's stock glibc 2.18 without any system modifications.

## One-line install (run on the NAC via SSH)

```sh
wget -qO- https://github.com/Shawket4/psa-nac-livi/releases/latest/download/livi-nac-armhf.tar.gz \
  | tar xz -C /Data/mnt-wt/
/Data/mnt-wt/livi/start.sh
```

## Requirements

- Root SSH access to NAC (`root@172.20.10.x`)
- Wayland display running (`wayland-viv-compositor` already up — it always is)
- ~65 MB free on `/Data/mnt-wt` (the rw ext4 partition)

## What's included

| Component | Version |
|---|---|
| LIVI | git HEAD (Dec 2026) |
| GStreamer | 1.24.12 |
| OpenSSL | 3.x (Bookworm armhf) |
| glibc_compat shim | custom — bridges GLIBC_2.19–2.35 → 2.18 |

## Wire the Connected Apps button

After install, hook the NAC's "Connected Apps" tile to auto-launch LIVI. See [wire_connected_apps.sh](wire_connected_apps.sh).

## Reverting

```sh
ssh root@<NAC> 'rm -rf /Data/mnt-wt/livi'
```

No system files are touched. Revert is instant.
