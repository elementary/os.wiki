# Download

Pinebook Pro images of elementary OS are only officially available as [Early Access Builds](https://builds.elementary.io). Once you have access, download one of the listed Pinebook Pro `.img.xz` files and its corresponding SHA256 checksum file.

# Verify

Using a terminal in the same directory as the files, verify the downloaded image:

```shell
sha256sum -c <sha256.txt filename>
```

This should result in some output like `elementaryos-6.0-daily-pinebookpro-20200801.img.xz: OK`. If this verification fails, **do not continue** and instead re-download the `.img.xz` file and try this verification step again.