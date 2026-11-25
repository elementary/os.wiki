# Updates and package management

## Sysupdate ref guide

### Listing available updates and current version
`sudo sysupdate list`

### Updating to latest
`sudo updatectl update` or `sudo sysupdate update`

### Upgrade/Downgrade to specific version
1. Get available release tag
`sudo sysupdate list`, copy the full image version string
2. Update
`sudo sysupdate update {IMAGE_VERSION}`

## Installing software

### Flatpaks

The recommended way to install software is via AppCenter and Flatpak. </br>
Simply open AppCenter, and install your apps! </br>
AppCenter and Flathub are enabled by default

### CLI and dev tools

There are no preinstalled CLI package manager on elementary, you can pick your favorite one!

> These are all optional tools developed by external organisations and may not be endorsed by elementary.

#### ✅ LinuxBrew
> [Install brew](https://brew.sh/)

Linuxbrew is the recommended option, it will install its package in /home/linuxbrew.

Packages are unsandboxed, and might affect the host system in unforeseen ways.

#### ✅📥 Distrobox
> [Read the doc](https://distrobox.it/)

Distrobox is preinstalled on elementaryOS9 and newer

Distrobox installs packages in persistent containers, your home, graphical access and more will be shared.

#### ✅ Coldbrew
> [Install coldbrew](https://gitlab.nura.eco/nura/coldbrew)

Similar to distrobox, but using bwrap instead of podman containers. It only supports alpine (musl) packages.

#### ✅ Mise
> [Install mise](https://mise.jdx.dev/installing-mise.html)

Let's you install per-projects dependencies and cli tools.

#### ⚠️ Nix
> [Install Nix](https://nixos.org/download/)
> [Install Lix](https://lix.systems/install/)
> [Install Guix](https://guix.gnu.org/manual/stable/en/html_node/Binary-Installation.html)

Vanilla NixPkgs, Lix or Guix should install, but are not tested, supported or recommended. </br>

#### ⚠️ AppImages
AppImages are not supported.

"Modern" AppImages using fuse3 (or bundled fuse) will work like on any other distro. </br>

Legacy fuse2 AppImage will **not** work at all. </br>

Check if your AppImage is still using fuse2 with `grep -a "libfuse.so.2" ./appname.AppImage` </br>
If you get `error loading symbol from libfuse.so.2`, this application is not compatible with elementary OS.

#### ⛔ Snaps
Snaps are explicitly removed, not supported and cannot be installed.


## Virtualization (host)
To run VMs, you have three options:

### Virt-Manager (Flatpak)
The virt-manager flatpak is really easy to install, but is limited:

- No host network (session networking)
- USB and devices passthrough can be problematic without custom udev/polkit rules

The big advantage to the flatpak is that it doesn't require any additional setup, and can access your home ootb.

Install (flathub):
```
flatpak install org.virt_manager.virt_manager org.virt_manager.virt_manager.Extension.Qemu
```

If no qemu sessions show up in virt-manager, run 
```
flatpak run org.virt_manager.virt-manager -c "qemu:///session" --show-host-summary
```
and check `Autoconnect`

### Boxes (Flatpak)

Gnome Boxes is available on flathub: https://flathub.org/en/apps/org.gnome.Boxes

Boxes is made to be easy to use, but is really limited on options made available from the GUI.

### Virtualization System Extension

The extension only comes with the services and cli utilies. </br>

Install virt-manager (GUI only) from flathub, and connect it to the system session. `qemu:///system` </br>

See "Enabling optional features" below to enable the option virtualization feature. </br>

Reboot once the feature has installed to reload users, groups and /etc files </br>

You must add yourself to the `libvirt` group for this to work. </br>

This has all expected qemu fonctionalities, without flatpak restrictions.


## Enabling optional features

To see available features, run : `sudo sysupdate features`

- Features starting with `ext-` are extra optional packages
- Features starting with `driver-` are out-of-tree kernel modules

To enable one, run `sudo updatectl enable --now {feature-name}` </br>
Then reboot.

Once enable, the feature will auto-update with the base system

Currently available features:
- ext-virt : Qemu and virt-related packages 
- ext-devel : Packages required to develop elementaryOS itself, also include common build tools (like ninja and make)
- driver-nvidia : Nvidia-open driver from Ubuntu Restricted
- driver-broadcom: WL driver from Ubuntu Restricted