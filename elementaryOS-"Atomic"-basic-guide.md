# elementaryOS Atomic basic guide

Work-in-progress guide for contributors and technical users.
Not made for end users


## Building locally

To build elementaryOS locally, you need the following runtime dependencies:
- podman
- just
- fzf (optional)
- zstd

First start by creating local signing keys with `just regenkey`
To start a build, run `just do-daily` to start a build based on the daily ppa, or `just do-stabe` to start a stable ppa build.

This should take between 20 and 30 minutes, following builds will be faster.

It will result in a bootable iso.

Local builds **CANNOT** use elementaryOS features, to test out a new feature make a PR, an ISO will be built by the CI/CD.


### Lexicon

elementaryOS atomic uses a bunch of new technologies you might never have heard from before.

<details>
<summary>Open Lexicon</summary>

| Program          | Use                                                                                          | Docs                                                                           |
|------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| mkosi            | Builds the OS image itself, the parition layout and signing keys                             | https://github.com/systemd/mkosi/blob/main/mkosi/resources/man/mkosi.1.md      |
| repart           | Used to install OS images to disk at runtime or inspect them                                 | https://www.freedesktop.org/software/systemd/man/latest/systemd-repart.html    |
| sysupdate        | Updates your system                                                                          | https://www.freedesktop.org/software/systemd/man/latest/systemd-sysupdate.html |
| updatectl        | User-friendly CLI to sysupdate, also let's you enable features                               | https://www.freedesktop.org/software/systemd/man/latest/repart.d.html          |
| sysexts          | Overlay over /usr, letting you modify /usr at runtime, without actually changing it          | https://www.freedesktop.org/software/systemd/man/latest/systemd-sysext.html    |
| erofs            | True read-only filessysext with verity, used for /usr                                        | https://docs.kernel.org/filesystems/erofs.html                                 |
| tmpfiles/factory | Tmpfiles let's you copy/link configs at runtime so they stay in sync with the expected image | https://www.freedesktop.org/software/systemd/man/latest/tmpfiles.d.html#       |

</details>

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

## Hardware support

### Installation
Requires a full disk to be wiped, same disk dual boot is not supported

- UEFI only
- 4gb ram minimum
- 45gb disk mimimum
- SSD (recommended)
- TPM2 (optional)
- SecureBoot (optional)

### Flashing
For flashing, an USB3 is highly recommended, USB2 will work, but will take quite a long time.
The USB drive must be at least 8GB, and flashed with a standard flashing app (no Ventoy or similar).
[Impression](https://flathub.org/en/apps/io.gitlab.adhami3310.Impression) is well tested with elementaryOS atomic.
Others, like BalenaEtcher, FedoraWriter and many more should also work.


### Proprietary support via features
- Nvidia-Open (Only for modern-ish GPUs, see [compatible GPUs list](https://github.com/nvidia/open-gpu-kernel-modules#compatible-gpus))
- Broadcom wifi

### Adding boot arguments
> This is incomplete and untested, help wanted
Check this for now:
https://gitlab.gnome.org/GNOME/gnome-build-meta/-/snippets/7081


## Debugging

### Disabling all sysexts before startup
In systemd-boot, press `e` to edit the current entry, and add the `systemd.mask=systemd-sysext.service` option

### Enable usroverlay
Enabling an usroverlay can be usefull for testing configurations or software than must be installed in /usr.
This may result in catastrophic failures, use at your own risk.

Create a mutable overlay:
> You can also make it persist across reboot by creating /var/lib/extensions.mutable/usr instead
```
sudo systemd-sysext unmerge
sudo mkdir -p /run/extensions.mutable/usr
sudo systemd-sysext merge --mutable=yes
```

You can now add/modify files in `/usr`, they are stored in `/var/lib/extensions.mutable/usr`.

Delete that overlay (and all it's data):
```
sudo rm -rf /var/lib/extensions.mutable/
sudo systemd-sysext refresh
```

#### Installing ephemeral APT packages

> Warning: Installing APT packages might mess up your system by adding files to /etc
> This is ONLY for debuging and elementaryOS devs, NOT for package management

First, enable an [ephemeral mutable sysext](https://github.com/elementary/os/wiki/elementaryOS-%22Atomic%22-basic-guide#enable-usroverlay)

Then:
> You must re-run this after each upgrade to re-sync the package DB
```
sudo addgroup --system ssl-cert
sudo rm -rf /var/lib/dpkg
sudo tar -xzvf /usr/share/factory/dpkg/dpkg.tar.gz -C /
sudo /usr/bin/apt update
```

You can now test out packages that will be auto-discarded on reboot </br>

`sudo /usr/bin/apt install cowsay`



### Common errors

#### Failed to resolve $BOOT: Required key not available

EFI wasnt mounted properly at boot
```
sudo mkdir -p /efi
sudo mount /dev/nvme0n1p1 /efi
sudo systemd-sysupdate list
```

### No such target (updating/installing features)

Directly after running `sudo updatectl enable --now {feature}`, run `sudo systemctl status systemd-sysupdated`.
There should be a clear error

### Changing release variant
This is to switch between daily, proposed and stable
This is **not** recommended outside of debugging
> While you *can* switch to daily images with this method, please still consider [sponsoring elementary](https://github.com/sponsors/elementary) so we can keep making them!

1. Get a root shell
```
run0
```

2. Set your new variant (daily, proposed or stable)
```
NEW_STREAM=stable
cp /etc/os-release /tmp/os-release
sed -i "s/^VARIANT_ID=.*/VARIANT_ID=${NEW_STREAM}/" /tmp/os-release
```

3. Update to the new variant
```
SYSTEMD_OS_RELEASE=/tmp/os-release sysupdate update
```

## Security

### Auto-unlock ssh keyring on login
> Make sure you understand the security implication first

1. Install secret-tools (ex: from brew.sh)
`brew install libsecret`

2. Enable auto-unlock for key
`secret-tool store --label="Unlock password for: id_edxxxx" unique "ssh-store:$HOME/.ssh/id_edxxxx"`

### TPM2
WIP


## Extra reading

### Is atomic the same as immutable?
https://secureblue.dev/faq#immutable

### More about how atomic distro should be made
https://0pointer.net/blog/fitting-everything-together.html

### Other similar projects to follow
- [GnomeOS](https://os.gnome.org/); Has a similar update mechanism, but build with buildstream, without mkosi
- [KDELinux](https://linux.kde.org/); Built from ArchLinux with mkosi
- [Nuraeco's Duranium](https://gitlab.postmarketos.org/postmarketOS/duranium-build); Build from nura with mkosi
- [Zirconium](https://github.com/zirconium-dev/zirconium); Really similar to elementaryOS, but from Fedora
