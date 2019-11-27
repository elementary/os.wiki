To ensure publicized ISOs are generally usable and of good quality, we QA them using the following process.

## General Checklist :memo:

Verify: 
- [ ] Live session, installer, and installed OS work correctly with loDPI
- [ ] Live session, installer, and installed OS work correctly with HiDPI
- [ ] Wi-Fi works on as many device models as possible (Intel Wi-Fi, Broadcom, etc.)*
- [ ] Boot and install with UEFI
- [ ] Boot and install with legacy BIOS
- [ ] ISO can be booted and installed with secure boot on and with secure boot off
- [ ] Sources lists are valid and points to the correct repositories (stable, no daily, AppCenter, patches, bionic in Ubuntu repos)
- [ ] Default wallpaper is correct :camera:
- [ ] Install with encryption
- [ ] Install without encryption

\* _**Note:** some Broadcom devices will not have Wi-Fi in the live session until the "Install third-party software" box is checked_ 