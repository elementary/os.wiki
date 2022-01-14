# NOTE: This is a brainstorming/planning doc and not indicative of any concrete plans. There may be issues, but it's serving as a starting point for talking about and attempting to solve the need.

## Related tech

- PackageKit offline upgrades
- distinst recovery partition
- OSTree (eventually)
- [ubuntu-release-upgrader](https://code.launchpad.net/ubuntu-release-upgrader)
- [pop-upgrade](https://github.com/pop-os/upgrade)
- Marius's [upgrade WIP upgrade tool](https://github.com/meisenzahl/upgrade)

## Cassidy's thoughts (in no particular order):

- Offline upgrade (whether using PackageKit offline upgrades or something like a recovery partition) is probably most ideal
- Flatpaks should be easy migration
- Bail if custom PPAs? Or big warning.
- Stand-alone "OS 7 Upgrade" app might be the best route so there's less need to push out updates to AppCenter, System Settings, etc.
  - Would also be much more explicitly opt-in
  - How would we distribute? Could we basically do a non-sandboxed Flatpak? Probably getting ahead of myself here, though…
- But does OS 6/Ubuntu 20.04 support the PackageKit stuff we'd need for offline upgrades?