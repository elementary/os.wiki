To rebase elementary OS on a new Ubuntu release, use the following process:

We will use a switch from Ubuntu `jammy` to Ubuntu `lunar` as an example.

### Setting up Metapackage builds

1. Clone https://github.com/elementary/metapackages
    1. Create a new branch for the new Ubuntu release (e.g. `lunar`) from the previous Ubuntu release branch (e.g. `jammy`)
    2. In the new branch, in `update.cfg` replace instances of previous Ubuntu release with the new one.
    3. Commit and push new branch to repo
2. Clone https://github.com/elementary/seeds
    1. Create a new branch for the new Ubuntu release (e.g. `lunar`) from the previous Ubuntu release branch (e.g. `jammy`)
    2. In the new branch, in `.github/workflows/update.yml` replace instances of previous Ubuntu release with the new one.
    3. You may also need to change the container image that the workflow uses if the current one (usually `rolling`) doesn't point to a version that is the same or newer than the Ubuntu release we're trying to build against.
    4. Update the instances of the previous Ubuntu release with the new one in `STRUCTURE`
    5. Commit and push new branch to repo
3. Clone https://github.com/elementary/platform
    1. Create a new branch for the new Ubuntu release (e.g `lunar`) from the previous Ubuntu release branch (e.g `jammy`)
    2. In the new branch, in `.github/workflows/update.yml` replace instances of previous Ubuntu release with the new one.
    3. You may also need to change the container image that the workflow uses if the current one (usually `rolling`) doesn't point to a version that is the same or newer than the Ubuntu release we're trying to build against.
    4. Commit and push new branch to repo
3. Wait for the GitHub actions runs to complete on both repositories.
4. The new branch of https://github.com/elementary/metapackages should be committed to by the GitHub actions.
    1. Take note of any removed packages from these commits. This forms the list of packages that need to be built in Launchpad for the new codename. (e.g. https://github.com/elementary/metapackages/compare/noble...resolute)
5. Force an import of the metapackages repository on Launchpad: https://code.launchpad.net/~elementary-os/elementaryos/+git/metapackages
6. Create a new recipe from this repository pointing to the new codename branch, this should be named like `seed-metapackages-lunar-daily`
7. Enable the new codename for the `overlay` package and request a build: https://code.launchpad.net/~elementary-os/+recipe/os-patches-enabler
8. Enable the new codename for the `icons` package and request a build: https://code.launchpad.net/~elementary-os/+recipe/icons-daily
9. Wait for the builds to complete and publish! :tea:

### Building the Docker container

1. Once the Launchpad builds above are completed, clone https://github.com/elementary/docker
2. Copy the previous unstable (`horus-unstable`) folder to a new codename (e.g. `ubuntu-lunar-unstable`)
3. Modify the Dockerfile in the new folder, replacing the old codename with new `jammy` -> `lunar`
4. Do a test build of the Docker image with:
```
docker build .
```
5. If there are no failures, add the new folder name to the lists in `.github/workflows/ci.yml` and `.github/workflows/test.yml`
7. Push the changes to the repository

**Note:** Once some of the packages have been built against this codename as per below, you may optionally symlink `development-target` to have the GitHub CI workflows run against the new codename.

### Building the important packages
Next is juggling package dependencies to get things published to the PPA in the right order. You may wish to locally run the Docker container created above and test these packages build against new library versions before enabling the Launchpad recipes. 

1. Enable the new codename for the `granite7` package, and request a build: https://code.launchpad.net/~elementary-os/+recipe/granite-7-daily
2. If the GTK3 version of `granite` is still relevant at the time of reading, enable the new codename and request a build: https://code.launchpad.net/~elementary-os/+recipe/granite-daily
3. Wait for the granite packages to build and publish before continuing :tea: 
4. Enable the new codename for the `gala` package, and request a build: https://code.launchpad.net/~elementary-os/+recipe/gala-daily
5. Wait for gala to build and publish before continuing :tea:
6. Enable the new codename for the `wingpanel` package, and request a build: https://code.launchpad.net/~elementary-os/+recipe/wingpanel-daily
7. Enable the new codename for the `settings` package, and request a build: https://code.launchpad.net/~elementary-os/+recipe/settings-daily

### Other packages

Once the above important packages have been built and published, it should be possible to enable the new codename for all other packages without bumping into too many dependency issues. These should probably be built at least in this group order. Here's a (possibly incomplete/outdated) list:

#### Libraries
- https://code.launchpad.net/~elementary-os/+recipe/gala-daily
- https://code.launchpad.net/~elementary-os/+recipe/granite-7-daily
- https://code.launchpad.net/~elementary-os/+recipe/granite-9-daily
- https://code.launchpad.net/~elementary-os/+recipe/livechart2-daily
- https://code.launchpad.net/~elementary-os/+recipe/pantheon-wayland-daily

#### Configs etc
- https://code.launchpad.net/~elementary-os/+recipe/default-settings-daily
- https://code.launchpad.net/~elementary-os/+recipe/elementary-fonts-daily
- https://code.launchpad.net/~elementary-os/+recipe/wallpapers-daily
- https://code.launchpad.net/~elementary-os/+recipe/plymouth-theme-daily
- https://code.launchpad.net/~elementary-os/+recipe/session-settings-daily
- https://code.launchpad.net/~elementary-os/+recipe/sound-theme-daily
- https://code.launchpad.net/~elementary-os/+recipe/stylesheet-daily
- https://code.launchpad.net/~elementary-os/+recipe/vala-lint-daily

#### Shell Components
- https://code.launchpad.net/~elementary-os/+recipe/bluetooth-daemon-daily
- https://code.launchpad.net/~elementary-os/+recipe/greeter-daily
- https://code.launchpad.net/~elementary-os/+recipe/initial-setup-daily
- https://code.launchpad.net/~elementary-os/+recipe/installer-daily
- https://code.launchpad.net/~elementary-os/+recipe/notifications-daily
- https://code.launchpad.net/~elementary-os/+recipe/onboarding-daily
- https://code.launchpad.net/~elementary-os/+recipe/pantheon-agent-polkit-daily
- https://code.launchpad.net/~elementary-os/+recipe/portals-daily
- https://code.launchpad.net/~elementary-os/+recipe/dock-daily

#### Panel and its plugins
- https://code.launchpad.net/~elementary-os/+recipe/wingpanel-daily
- https://code.launchpad.net/~elementary-os/+recipe/panel-bluetooth-daily
- https://code.launchpad.net/~elementary-os/+recipe/panel-datetime-daily
- https://code.launchpad.net/~elementary-os/+recipe/panel-keyboard-daily
- https://code.launchpad.net/~elementary-os/+recipe/panel-network-daily
- https://code.launchpad.net/~elementary-os/+recipe/panel-nightlight-daily
- https://code.launchpad.net/~elementary-os/+recipe/panel-notifications-daily
- https://code.launchpad.net/~elementary-os/+recipe/panel-power-daily
- https://code.launchpad.net/~elementary-os/+recipe/quick-settings-daily

- https://code.launchpad.net/~elementary-os/+recipe/slingshot-daily
- https://code.launchpad.net/~elementary-os/+recipe/wingpanel-indicator-sound-daily

#### System Settings and its plugins
- https://code.launchpad.net/~elementary-os/+recipe/settings-daemon-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-applications-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-bluetooth-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-datetime-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-desktop-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-display-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-keyboard-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-locale-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-mouse-touchpad-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-network-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-notifications-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-onlineaccounts-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-power-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-printers-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-screentime-limits-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-security-privacy-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-sharing-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-sound-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-system-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-useraccounts-daily
- https://code.launchpad.net/~elementary-os/+recipe/settings-wacom-daily

#### Deb Apps
- https://code.launchpad.net/~elementary-os/+recipe/appcenter-daily
- https://code.launchpad.net/~elementary-os/+recipe/calendar-daily
- https://code.launchpad.net/~elementary-os/+recipe/code-daily
- https://code.launchpad.net/~elementary-os/+recipe/files-daily
- https://code.launchpad.net/~elementary-os/+recipe/feedback-daily
- https://code.launchpad.net/~elementary-os/+recipe/mail-daily
- https://code.launchpad.net/~elementary-os/+recipe/photos-daily
- https://code.launchpad.net/~elementary-os/+recipe/shortcut-overlay-daily
- https://code.launchpad.net/~elementary-os/+recipe/sideload-daily
- https://code.launchpad.net/~elementary-os/+recipe/tasks-daily
- https://code.launchpad.net/~elementary-os/+recipe/terminal-daily

#### Flatpak Apps
⚠️ By the time you read this we should be using flatpak preload instead!
- https://code.launchpad.net/~elementary-os/+recipe/calculator-daily
- https://code.launchpad.net/~elementary-os/+recipe/camera-daily
- https://code.launchpad.net/~elementary-os/+recipe/epiphany-daily
- https://code.launchpad.net/~elementary-os/+recipe/evince-daily
- https://code.launchpad.net/~elementary-os/+recipe/fileroller-daily
- https://code.launchpad.net/~elementary-os/+recipe/screenshot-tool-daily
- https://code.launchpad.net/~elementary-os/+recipe/music-daily
- https://code.launchpad.net/~elementary-os/+recipe/videos-daily