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

CLI package managers on elementaryOS are WIP, but you can use the following:

- [LinuxBrew](https://docs.brew.sh/Homebrew-on-Linux) (Recommended)
- [Distrobox](https://distrobox.it/) (Preinstalled)

### Other formats

### Snaps
Snaps are explicitly removed, not supported and cannot be installed.

### NixPkgs
Vanilla NixPkgs or Lix do works, but are not tested, supported or recommended. </br>
This is only here so no one asks.

### AppImages
AppImages are not supported.

"Modern" AppImages using fuse3 (or bundled fuse) will work like on any other distro. </br>

Legacy fuse2 AppImage will **not** work at all. </br>

Check if your AppImage is still using fuse2 with `grep -a "libfuse.so.2" ./appname.AppImage` </br>
If you get `error loading symbol from libfuse.so.2`, this application is not compatible with elementary OS.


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