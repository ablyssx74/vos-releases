# V\OS Stateless releases

System images for **V\OS Stateless**, the read-only, A/B-slot build of [V\OS](https://v-os.dev).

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
