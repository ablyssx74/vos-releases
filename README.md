# UNOFFICIAL V\OS Stateless releases

System images for **V\OS Stateless**, the read-only, A/B-slot build of [V\OS](https://v-os.dev).

> **UNOFFICIAL.** Stateless V\OS is my own experiment with A/B partitioning, a read-only system and a different kernel and
> scheduler, built on [V\OS](https://v-os.dev) ([source](https://github.com/VitruvianOS/Vitruvian)). It is not made, supported or
> endorsed by the V\OS project. The desktop, the Welcome page and the artwork are V\OS's; what is new here is the stateless
> layout, the kernel and the tools around them. Report problems with it in this repository's issues, not to the V\OS project.

An installed system upgrades itself from here:

```
sudo upgrade-system --check    # is there a newer image?
sudo upgrade-system            # download, verify the signature, install into the idle slot
```

Each release holds three files: `manifest`, `manifest.sig` (its Ed25519 signature) and the system image
(`vos-system-<version>.squashfs`). `upgrade-system` refuses a manifest whose signature does not match the release key
built into the system, and an image whose size or SHA-256 does not match the manifest.

The newest release and what changed in it are on the [landing page](https://ablyssx74.github.io/vos-releases/)
(the system's Help page, with the latest release shown at the top).

After an upgrade: files copied by hand into `/system` or `/usr` earlier can hide the image's new version of the same file. If a fix is missing, look for an old copy in `/data/system-layer/upper` or `/data/usr-layer/upper`; moving it out of the way and rebooting shows the image's file. The same goes for a program from `vos-bundle` that replaces a file of the image: `sudo vos-bundle remove NAME` restores the image's file.

## Signing key

Releases from r56 on are signed with the key in [`release.pub`](release.pub) (Ed25519). Systems installed from the r56 installer have it built in.
