# kinoite-plus

Fedora Kinoite + codecs, gaming, 1Password and sensible defaults. Signed,
rebuilt daily.

Stock **Fedora Kinoite 45** with **RPM Fusion** for full media codecs and
gaming, plus a few defaults that make a fresh install ready to use. Same KDE
Plasma as Kinoite, no Steam Gaming Mode.

## What's included

| Area | Content |
|---|---|
| Codecs | full `ffmpeg`, GStreamer libav/bad-freeworld/ugly |
| HW video | `mesa-va-drivers-freeworld` (H.264/HEVC on AMD); skipped for a day if RPM Fusion's build doesn't match Fedora's Mesa yet |
| Gaming | `steam`, `steam-devices`, `gamescope`, `mangohud` (+ i686) |
| Apps | 1Password desktop app + `op` CLI (works with the preinstalled Firefox RPM), Zed (installed on first login) |
| Shell & CLI | `zsh`, `vim`, `btop`, `duf`, `fastfetch`, `glow`, `gum`, `jq`, `lsb_release`, `gh` (GitHub CLI), `cosign`; archives: `lzip`, 7-Zip, `unrar`; `fuse-libs` for AppImages |
| Tools | `distrobox`, `libva-utils`, `vulkan-tools`, `ddcutil` (monitor control via DDC/CI, e.g. Plasma's brightness slider), `nvtop` (GPU monitor), `compsize` (Btrfs on-disk size), Btrfs Assistant |
| Flatpaks | Flathub only; on first boot: Vorta, Chromium, Vermouth, Koko |
| Defaults | automatic OS updates (never auto-reboots), `ntsync` loaded, monthly Btrfs scrub, Fractal Adjust udev rule (WebHID), Koko as image viewer, signature policy for this image |
| Replaced | `ffmpeg-free` → full `ffmpeg`; `mesa-va-drivers` → `mesa-va-drivers-freeworld` (when RPM Fusion's build matches Fedora's Mesa); Gwenview → Koko (Flathub); Fedora's Flatpak remotes and apps → Flathub (on first boot) |

RPM Fusion and 1Password's repo are only used while the image is built; neither
is left on the system. Their packages are updated with each new image.

## Installation

From an existing Fedora Kinoite or Fedora Atomic desktop:

```bash
# Drop layered packages and RPM Fusion release RPMs — the image ships them now
rpm-ostree reset

# 1st rebase: unverified (the signature policy isn't on the system yet)
rpm-ostree rebase ostree-unverified-registry:ghcr.io/tobiaseichert/kinoite-plus:latest
systemctl reboot

# 2nd rebase: switch to the signed transport (the policy now ships in the image)
rpm-ostree rebase ostree-image-signed:docker://ghcr.io/tobiaseichert/kinoite-plus:latest
systemctl reboot
```

### First boot

Two setup steps need the network and run on their own: the
[switch to Flathub](#flathub-only-flatpaks) (once per system) and the
[Zed install](#zed) (once per user). Without network, both retry every minute
until they succeed.

### Tags and rollback

| Tag | Follows |
|---|---|
| `latest` | every new build |
| `45` | every new build for Fedora 45 |
| `45-YYYYMMDD` | one specific build |

The image is checked daily but only published when something actually changed
(Kinoite base, RPM Fusion, 1Password or this repo), so not every day has a
dated tag. To go back to the previous version: `rpm-ostree rollback`.

### Verifying the signature

Every published image is signed with the key in [`cosign.pub`](cosign.pub).
`cosign` is part of the image, so on kinoite-plus itself:

```bash
cosign verify --key cosign.pub ghcr.io/tobiaseichert/kinoite-plus:latest
```

With the `ostree-image-signed` transport from the second rebase, `rpm-ostree`
checks this signature on every update by itself.

## Updates

OS updates are downloaded and staged in the background (1 hour after boot,
then daily) and installed on the next restart. The system never restarts on
its own. Flatpaks are kept up to date by Discover as usual.

To see what an update changes: `rpm-ostree db diff` (running → staged, or
previous → running after the restart).

## Details

### Flathub-only Flatpaks

A fresh Kinoite install puts some KDE apps (Okular, Gwenview, KCalc, Elisa, …)
on the system as Flatpaks from Fedora's remote.
`flathub-migrate.service` runs once after the first boot with network:

1. adds and enables Flathub,
2. removes Gwenview (Koko replaces it) and moves every other
   Fedora-remote app to Flathub (app data is kept),
3. removes the Fedora runtime and the `fedora` / `fedora-testing` remotes,
4. installs Vorta (Borg backups), Chromium, Vermouth (Windows games via
   Proton) and Koko from Flathub,
5. writes `/var/lib/kinoite-plus/flathub-migrate.done` and never runs again.

If single apps fail to install, the others still go ahead; the run is retried
up to 5 times, then the failed apps are listed in the log and the migration
ends. Each app's runtime is downloaded before the Fedora build is removed, and
an app whose Flathub install fails afterwards is retried on the next run. If an
app is not on Flathub (or can't be installed from there), the Fedora build and
remote are kept. Check progress with `journalctl -u flathub-migrate`.

Koko is also the default app for images: Plasma's defaults
(`/usr/share/applications/kde-mimeapps.list`) point to it instead of Gwenview.

### 1Password

Installed from 1Password's official repo, so every image carries the current
release. Browser integration needs a native browser, so Firefox stays the
Fedora RPM. Because `/opt` lives in `/var` on atomic systems, the app is moved
to `/usr/lib/1Password` and linked back to `/opt/1Password` at boot. The
`onepassword` (1500), `onepassword-cli` (1600) and `onepassword-mcp` (1700)
groups have fixed GIDs via `sysusers.d`.

### Zed

Zed lives in each user's home directory, so it can't be part of the image.
On a user's first login, `zed-install.service` installs it with Zed's official
script into `~/.local`; from then on Zed updates itself. Removing it with
`zed --uninstall` is respected; it isn't reinstalled. Log:
`journalctl --user -u zed-install`.
