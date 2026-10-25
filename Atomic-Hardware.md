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


## Security

### Auto-unlock ssh keyring on login
> Make sure you understand the security implication first

1. Install secret-tools (ex: from brew.sh)
`brew install libsecret`

2. Enable auto-unlock for key
`secret-tool store --label="Unlock password for: id_edxxxx" unique "ssh-store:$HOME/.ssh/id_edxxxx"`

### TPM2
WIP