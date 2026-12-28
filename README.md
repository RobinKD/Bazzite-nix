# Bazzite-nix &nbsp; [![bluebuild build badge](https://github.com/robinkd/bazzite-nix/actions/workflows/build.yml/badge.svg)](https://github.com/robinkd/bazzite-nix/actions/workflows/build.yml)

See the [BlueBuild docs](https://blue-build.org/how-to/setup/) for quick setup instructions for setting up your own repository based on this template.

This custom image has the purpose of integrating nix into a nvidia-gnole-bazzite stable image, making a /nix directory and making it possible to use declarative configs through home-manager.
There is also another custom image that integrates Hyprland + Noctalia into the bazzite + nix image.

It also installs some of the packages and flatpaks I want to have on my machine, which you can see in [dnf](https://github.com/RobinKD/Bazzite-nix/blob/main/recipes/modules/dnf.yaml) and [default flatpaks](https://github.com/RobinKD/Bazzite-nix/blob/main/recipes/modules/default-flatpaks.yaml).

## Installation

> [!WARNING]  
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

To rebase an existing atomic Fedora installation to the latest build:

- First rebase to the unsigned image, to get the proper signing keys and policies installed:
  ```
  # Base image with GNOME
  rpm-ostree rebase ostree-unverified-registry:ghcr.io/robinkd/bazzite-nix:latest

  # Image with added Hyprland + Noctalia
  rpm-ostree rebase ostree-unverified-registry:ghcr.io/robinkd/bazzite-nix-hyprland:latest
  ```
- Reboot to complete the rebase:
  ```
  systemctl reboot
  ```
- Then rebase to the signed image, like so:
  ```
  rpm-ostree rebase ostree-image-signed:docker://ghcr.io/robinkd/bazzite-nix:latest
  ```
- Reboot again to complete the installation
  ```
  systemctl reboot
  ```

The `latest` tag will automatically point to the latest build. That build will still always use the Bazzite stable version specified in `recipe.yml`, so you won't get accidentally updated to the next major version.

## ISO

If build on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/how-to/generate-iso/#_top). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.

The easiest way is to install the bluebuild CLI and do one of the following:
```
# Generate ISO from a built and published remote image
sudo bluebuild generate-iso --iso-name filename-os.iso image ghcr.io/robinkd/bazzite-nix:latest

# Build image and generate ISO from a local recipe
sudo bluebuild generate-iso --iso-name filename-os.iso recipe recipes/recipe.yml
```

## Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/robinkd/bazzite-nix
```
