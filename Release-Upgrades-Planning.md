# NOTE: This is a brainstorming/planning doc and not indicative of any concrete plans. There may be issues, but it's serving as a starting point for talking about and attempting to solve the need.

## Related tech

- PackageKit offline updates
  - Fedora and GNOME OS (and GNOME Software) support this, but use it for all distro updates afaict; can we use it for just an OS version upgrade?
- distinst recovery partition
  - I don't think it's practical as we don't have this partition already on OS 6
- OSTree (eventually)
  - Endless OS (Debian-based builds, build tools convert Debian-to-OSTree)
  - Fedora Silverblue with RPM-OSTree
- [ubuntu-release-upgrader](https://code.launchpad.net/ubuntu-release-upgrader)
  - Runs in-session, not sure if it supports LTS→LTS, but might serve as a reference
- [pop-upgrade](https://github.com/pop-os/upgrade)
  - afaict does the same approach as ubuntu-release-upgrader, possibly with more safeguards
  - probably not usable for us, but might serve as another reference
- Marius's [upgrade WIP upgrade tool](https://github.com/meisenzahl/upgrade)
  - also in-session atm; edits sources and does apt upgrade

## Cassidy's thoughts (in no particular order):

- Offline upgrade is probably most ideal
  - (whether using PackageKit offline upgrades or something like a recovery partition)
  - upgrading in place can break icons, fonts, etc. and can fail hard if interrupted
  - But does OS 6/Ubuntu 20.04 support the PackageKit stuff we'd need for offline upgrades?
- Flatpaks should be an easy migration; everything should be self-contained
- Bail if custom PPAs? Or big warning, and comment out the non-stock sources
  - Are there other situations we'd want to bail/warn on? Installer-like checks for:
    - Power connected
    - Minimum space required
- Stand-alone "OS 7 Upgrade" app might be the best route?
  - less need to push out updates to AppCenter, System Settings, etc.
  - much more explicitly opt-in
  - How would we distribute? Could we basically do a non-sandboxed Flatpak? Probably getting ahead of myself here, though…
- We'll avoid packaging changes from OS 6 to 7 as much as possible to reduce possibilities of breakage