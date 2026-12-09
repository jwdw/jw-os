# jw-os &nbsp; [![bluebuild build badge](https://github.com/jwdw/jw-os/actions/workflows/build.yml/badge.svg)](https://github.com/jwdw/jw-os/actions/workflows/build.yml)

Personal Fedora Atomic images built with [BlueBuild](https://blue-build.org).

| Image | Base | Description |
|-------|------|-------------|
| `jw-os` | `ublue-os/silverblue-main` | Default personal image |
| `laptop` | `ublue-os/kinoite-main` | KDE laptop image with codecs, Firefox, KeePassXC, git, neovim, fastfetch, Syncthing + SyncThingy tray, and Broadcom BCM4360 Wi-Fi drivers |

## Installation

> [!WARNING]  
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

### Rebase from an existing Fedora Atomic installation

Replace `<image>` with either `jw-os` or `laptop`.

1. Switch to the unsigned image (first time only, to get signing keys installed):
   ```
   bootc switch ghcr.io/jwdw/<image>:latest
   ```
2. Reboot:
   ```
   systemctl reboot
   ```
3. Enforce container signature policy:
   ```
   bootc switch --enforce-container-sigpolicy ghcr.io/jwdw/<image>:latest
   ```
4. Reboot again to finish:
   ```
   systemctl reboot
   ```

> **Note:** The `latest` tag always points to the most recent build. You will not be accidentally upgraded to the next major Fedora version unless the base image advances.

## Generate an ISO

You can build an offline installer ISO locally.

### 1. Install the BlueBuild CLI

```bash
podman run --rm ghcr.io/blue-build/cli:latest-installer | bash
```

### 2. Build the ISO from a recipe

```bash
sudo bluebuild generate-iso \
  -B podman -R podman -I podman \
  --iso-name laptop.iso \
  recipe ./recipes/laptop.yml
```

> On systems with only Podman (like Bazzite), explicitly passing `-B podman -R podman -I podman` avoids a known bug where the local image export fails and the ISO generator cannot find the tarball.
>
> Alternatively, generate the ISO from your published image (must already be built by GitHub Actions):
> ```bash
> sudo bluebuild generate-iso --iso-name laptop.iso image ghcr.io/jwdw/laptop:latest
> ```

The ISO will appear in your working directory. Flash it to a USB drive (e.g. with [Fedora Media Writer](https://www.fedoraproject.org/en/workstation/download)) and boot from it.

## Day-to-Day Workflow

These systems are **immutable** — you do not install packages directly on the running OS.
Everything is declared in the recipe and built in CI.

1. **Edit** the recipe (`recipes/laptop.yml`, etc.)
2. **Commit and push**:
   ```bash
   git add recipes/laptop.yml
   git commit -m "add package xyz"
   git push
   ```
3. **GitHub Actions** automatically builds and publishes the new image to `ghcr.io/jwdw/<image>:latest`.
4. **Your system** detects and stages the new image in the background via `bootc` / `rpm-ostree`.
5. **Reboot** to activate the new version:
   ```bash
   sudo systemctl reboot
   ```
6. **Rollback** if something goes wrong:
   ```bash
   sudo bootc rollback
   sudo systemctl reboot
   ```

### Manual update check

```bash
sudo bootc update
```

## Private Repositories

You can make this repository **private**. GitHub Actions will still build and push the image to `ghcr.io`.

**However**, GitHub keeps the container package private by default when the repository is private. Your running device must authenticate to pull updates. The easiest route is to create a **GitHub Personal Access Token (classic)** with the `read:packages` scope, then store it on the device:

```bash
sudo mkdir -p /etc/ostree
read -s -p "GitHub PAT: " PAT
sudo tee /etc/ostree/auth.json > /dev/null <<EOF
{"auths":{"ghcr.io":{"auth":"$(echo -n "jwdw:${PAT}" | base64 -w 0)"}}}
EOF
sudo chmod 600 /etc/ostree/auth.json
```

Alternatively, you can keep the repository private but set the package visibility for `ghcr.io/jwdw/jw-os` and `ghcr.io/jwdw/laptop` to **public** under the package settings on GitHub so the device can pull without authentication.

## Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running:

```bash
cosign verify --key cosign.pub ghcr.io/jwdw/jw-os
cosign verify --key cosign.pub ghcr.io/jwdw/laptop
```
