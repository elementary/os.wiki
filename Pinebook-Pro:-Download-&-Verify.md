Pinebook Pro images are only officially available as [Early Access Builds](https://builds.elementary.io).

1. Download one of the .img.xz files and the corresponding sha256 checksum file.
2. Using a terminal in the same directory as the files, verify the downloaded image with one of the following commands depending on which checksum file you downloaded:
    * `sha256sum -c <sha256.txt filename>`
3. This should result in some output like `elementaryos-6.0-daily-pinebookpro-20200801.img.xz: OK`. If the verification fails, **do not continue** and instead re-download the .img.xz file and try the verification step again.
