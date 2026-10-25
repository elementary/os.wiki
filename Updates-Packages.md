## Updates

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
Snaps are removed, not supported and cannot be installed

### NixPkgs
Vanilla NixPkgs does works, but is not tested, supported or recommended.
This is only here so no ones asks.

### AppImages
AppImages are not supported.

"Modern" AppImages using fuse3 will work like on any other distro.
Legacy type2 AppImage will usually not work at all.

### Virtualization (host)
To run VMs, you have three options:

#### Virt-Manager (Flatpak)
The virt-manager flatpak is really easy to install, but is limited:

- No host network (session networking)
- USB and devices passthrough can be problematic without custom udev/polkit rules

Install (flathub):
```
flatpak install org.virt_manager.virt_manager org.virt_manager.virt_manager.Extension.Qemu
```

If no qemu sessions show up in virt-manager, run 
```
flatpak run org.virt_manager.virt-manager -c "qemu:///session" --show-host-summary
```
and check `Autoconnect`

#### Boxes (Flatpak)

Gnome Boxes is available on flathub: https://flathub.org/en/apps/org.gnome.Boxes

#### Virtualization System Extension

The extension only comes with the services and cli tool.
Install virt-manager (GUI only) from flatpak, and connect it to the extension qemu.

This has all qemu fonctionalities


## Enabling optional features

To see available features, run : `sudo sysupdate features`

- Features starting with `ext-` are extra optional packages
- Features starting with `driver-` are out-of-tree kernel modules

To enable one, run `sudo updatectl enable --now {full-feature-name}`
Then reboot.

Once enable, the feature will auto-update with the base system

- ext-virt : Qemu and virt-related packages 
- ext-devel : Packages required to develop elementaryOS itself, also include make, ninja and common build tools
- driver-nvidia : Nvidia-open driver from Ubuntu Restricted
- driver-broadcom: WL driver from Ubuntu Restricted