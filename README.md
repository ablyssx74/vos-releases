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

## Upgrading from r55 or older: one step first

The signing key of the releases changed with r56 (the passphrase of the first key was lost). A system installed from the r55 installer, or an earlier one, still trusts the first key, so `sudo upgrade-system --check` stops with `the manifest signature is not valid; refusing`. A system installed from the r56 installer or later needs nothing.

Once, on the old system:

```
sudo sh -c 'curl -fsSL https://raw.githubusercontent.com/ablyssx74/vos-releases/main/release.pub -o /etc/vos/release-r56.pub && echo "PUBKEY=/etc/vos/release-r56.pub" >> /etc/vos/upgrade.conf'
cat /etc/vos/release-r56.pub
```

The file must read exactly:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEA/2C8xR7y5YKeNIogxd2SzbJZ9S83IFVBJRaUnbQVMJ4=
-----END PUBLIC KEY-----
```

If it does not, remove the `PUBKEY=` line you added. Then `sudo upgrade-system --check`, `sudo upgrade-system --yes` and a reboot. `/etc` is kept across upgrades, so the step is not repeated. The old slot stays in the boot menu as the way back.

After the upgrade: files copied by hand into `/system` or `/usr` earlier can hide the image's new version of the same file. If a fix is missing, look for an old copy in `/data/system-layer/upper` or `/data/usr-layer/upper`; moving it out of the way and rebooting shows the image's file. The same goes for a program from `vos-bundle` that replaces a file of the image: `sudo vos-bundle remove NAME` restores the image's file.

## Signing key

Releases from r56 on are signed with the key in [`release.pub`](release.pub) (Ed25519). Systems installed from the r56 installer have it built in. A system installed earlier trusts the previous key and needs `PUBKEY=` set once to upgrade (see the r56 release notes).
