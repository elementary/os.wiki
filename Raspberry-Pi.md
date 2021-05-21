# :warning: Disclaimer :warning:

**elementary OS images for Raspberry Pi are considered highly experimental.** We have not committed to providing stable releases of these images at this time or in the future; for now, they will remain experimental and only officially offered via [Early Access builds](https://builds.elementary.io). Please read the known limitations below for these images for more information.

Only the **Raspberry Pi 4** and **Raspberry Pi 400** with at least 4 GB RAM are currently supported.

---

See the wiki sidebar (below on mobile) for instructions for downloading, installing, etc.

## Known limitations

### Current known Raspberry Pi specific issues

* **First-party Flatpak apps like Calculator, Camera, Mail, and Web are not pre-installed.** We don't yet have ARM builds for Flatpak, so in the meantime, you can `sudo apt install` these apps from Terminal.
* Night light does not work.

### elementary OS 6.0 known issues

Due to the fact the Raspberry Pi images are based on the upcoming release of elementary OS 6.0. The same known issues will apply. See here for a current (but not complete) list:
https://builds.elementary.io/