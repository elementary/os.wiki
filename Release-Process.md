# Update AppData Release Tag


# Create a GitHub Release Tag

```
https://github.com/danrabbit/release-automation/releases/new?tag=v1.0.1;body=Changelog+contents
```

# Update Debian Changelog

```
dch -mv 1.0.1 changelog contents
dch -a more changelog contents
dch -a Yet another line of changelog contents
dch -r bionic
```

# Trigger a Launchpad Build
