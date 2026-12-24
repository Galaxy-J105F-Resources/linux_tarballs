# Samsung Galaxy J1 Mini LTE (SM-J105F) server

Alpine Linux on mainline Linux. Tested on the SM-J105F only; the
[install guide](https://github.com/Galaxy-J105F-Resources/linux_guides/blob/main/install.md) says which other models the installer accepts.

- **Download:** [Releases](https://github.com/Galaxy-J105F-Resources/linux_tarballs/releases)
- **[Install](https://github.com/Galaxy-J105F-Resources/linux_guides/blob/main/install.md)** (erases the phone, including Android)
- **[Update](https://github.com/Galaxy-J105F-Resources/linux_guides/blob/main/update.md)** a phone that already runs it
- [All guides](https://github.com/Galaxy-J105F-Resources/linux_guides): users, desktop, Docker

| File | What it is for |
|---|---|
| `twrp-j1minilte-<version>.zip` | TWRP recovery (unofficial build), for Heimdall or Odin |
| `j1minilte-server-<version>.zip` | Install with TWRP |
| `j1minilte-update-<version>.tar` | Update from the running system with `j1-update` |
| `j1minilte-kernel-source-<version>.tar.gz` | Kernel patches, config and build scripts of that release |
| `SHA256SUMS` | Check your download |

## Sources

- **Kernel:** [Galaxy-J105F-Resources/linux](https://github.com/Galaxy-J105F-Resources/linux), and the source archive of each release.
- **TWRP** is built from the [official source](https://github.com/TeamWin/android_bootable_recovery), unmodified. Two changes to the image: ADB in recovery needs no authorisation, and since 3.1.1-r2 it has the device tree for hardware revision 4 (a copy of the revision 3 one with another `sprd,sc-id`, as in Samsung's source).
  - Its kernel (Linux 3.10.100, `j1minilte_defconfig`): [kernel_samsung_sharkls, `cm-14.1`](https://github.com/Galaxy-J105F-Resources/kernel_samsung_sharkls/tree/cm-14.1)
  - Its Wi-Fi module: [android_vendor_sprd, `wcn/wifi/sc2331`](https://github.com/Galaxy-J105F-Resources/android_vendor_sprd/tree/cm-14.1/wcn/wifi/sc2331)

The other files here are the phones' package repository. Leave them in place.
