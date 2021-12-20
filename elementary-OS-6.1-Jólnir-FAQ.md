Thank you for your interest in elementary OS 6.1! We’ve been compiling some of the most frequently-asked questions about the release here.

<details><summary><strong>
Can I upgrade from OS 6?
</strong></summary>

Yes! Open AppCenter and select _Update All_ to be upgraded to elementary OS 6.1.

If you’re coming from an older version of elementary OS (e.g. elementary OS 5.1), we recommend backing up your data and reinstalling. For more details, please see [Release Upgrades](./Release-Upgrades).
</details>

<details><summary><strong>
Is AppCenter empty? Where are the apps?
</strong></summary>

### AppStream Data

The first time AppCenter is opened, it may need to download the AppStream data—the catalog of apps and their information—before showing them. In the meantime, try closing and re-opening AppCenter or restarting your device once after installing to ensure you're able to see the apps.

We're tracking [an issue](https://github.com/elementary/os/issues/527) to improve this experience.

### Third-Party Curated Apps

Third-party app developers are responsible for porting their apps to the Flatpak packaging format for OS 6.1 and beyond. Now that these apps are Flatpaks, they will carry forward to future releases without additional work from the developer.

### Ubuntu Repository Packages

Apps that are packaged by Ubuntu as Debian packages in the Ubuntu LTS repositories are not available in AppCenter in OS 6.1 due to common user complaints that the Ubuntu repositories were outdated and lagged behind feature updates and fixes, combined with the vastly improved experience with Flatpak packages.

If you're looking to install the most up-to-date apps that were not explicitly designed for elementary OS, we recommend [Flathub](https://flathub.org) where apps are typically kept up to date and oftentimes provided by the app authors themselves. After installing one app from Flathub, that app's updates and all other apps from Flathub will show up in AppCenter.

Ubuntu repository packages remain available e.g. for developers via `apt` in the Terminal.
</details>

<details><summary><strong>
Why can't I install in a virtual machine?
</strong></summary>

We do not recommend installing in a virtual machine, as it won't perform as well as a full install. If you _are_ attempting to install in a virtual machine like VirtualBox, you may encounter [an issue](https://github.com/elementary/installer/issues/491) where the machine does not make the window large enough; you can try enabling EFI if possible but understand you may encounter other issues.

We've also heard that GNOME Boxes offers a better default virtual machine experience with elementary OS than other virtual machine software, but your experience may vary.
</details>

<details><summary><strong>
Where can I report an issue or feedback I have?
</strong></summary>

elementary OS is developed 100% in the open on our [GitHub organization]. If you're on elementary OS, we recommend using the built-in **Send Feedback** tool to ensure your issue or feedback goes to the right place:

1. Open **System Settings** → **System** → **Send Feedback** (or search for “feedback” in the Applications Menu)
2. Select what you think is the closest match from the list provided
3. Follow the instructions in your web browser to file an issue

If you're not on elementary OS:

1. Visit our [GitHub organization] to view a list of all repositories
2. Use the “Find a repository…” search to search for the closest match for where you're seeing an issue
3. On a specific repository, select the “Issues” tab
4. Search the list for key words from your issue; try a few different ways of phrasing it
5. If you find your issue has already been reported, use the built-in :+1: reaction on the issue to mark it as affecting you, otherwise select the “New issue” button and follow the directions

In either case, we may transfer your issue to the correct repository or mark it as a duplicate to keep the list of issues as organized as possible.

[GitHub organization]: https://github.com/elementary
</details>