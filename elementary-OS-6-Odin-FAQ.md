Thank you for your interest in elementary OS 6! We’ve been compiling some of the most frequently-asked questions about the release here.

## Can I upgrade from OS 5.1?

We recommend backing up your data and reinstalling elementary OS. For more details, please see [Release Upgrades](./Release-Upgrades).

## Is AppCenter empty? Where are the apps?

### AppStream Data

The first time AppCenter is opened, it may need to download the AppStream data—the catalog of apps and their information—before showing them. We're tracking [an issue](https://github.com/elementary/os/issues/527) to improve this experience. In the meantime, try closing and re-opening AppCenter or restarting your device once after installing to ensure you're able to see the apps.

### Third-Party Curated Apps

The other reason you may think AppCenter is missing apps is because third-party app developers are in control of porting their apps from elementary OS 5 to OS 6 and the new Flatpak packaging format. We worked to provide updated documentation and guidance for developers in the months up to the release during the beta cycle, but some decided to wait until after the release to do that work. We are now seeing AppCenter apps rapidly returning to AppCenter in OS 6, and the best news: now that these apps are Flatpaks, they will carry forward to future releases without additional work from the developer.

### Ubuntu Repository Packages

Lastly, you may notice that apps that are packaged by Ubuntu as Debian packages in the Ubuntu LTS repositories are no longer available in AppCenter. This is due to the vastly improved experience with Flatpak packages and the common user complaints that the Ubuntu repositories were outdated and lagged behind feature updates and fixes. If you're looking to install the most up-to-date apps that were not explicitly designed for elementary OS, we recommend [Flathub](https://flathub.org) where apps are typically kept up to date and oftentimes provided by the app authors themselves. After installing one app from Flathub, that app's updates and all other apps from Flathub will show up in AppCenter. Ubuntu repository packages remain available for developers via `apt` in the Terminal.

## Why won't the installer or OS boot on my hardware?

elementary OS 6 builds on an Ubuntu core. Ubuntu 20.04.3 LTS has been delayed due to an issue booting on certain EFI hardware, including some Dell machines. We were unaware of this when releasing OS 6, but are now aware and tracking the upstream issue—and we'll release an updated ISO once the issue is fixed and Ubuntu 20.04.3 LTS is released.

In the meantime, there are a few workarounds that can be attempted; see [the issue](https://github.com/elementary/triage/issues/74).