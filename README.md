<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/public/images/logo.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/public/images/logo_dark.svg">
  <img src="docs/public/images/logo.svg" alt="Awesome Android Root Logo" width="120" height="120" />
</picture>

# Awesome Android Root with stars

**Community-curated Android rooting knowledge base**

<sub>800+ root apps, Magisk / KernelSU / APatch / LSPosed (Xposed) modules, and step-by-step rooting guides.</sub>

[![Website](https://img.shields.io/badge/Website-awesome--android--root.xyz%E2%86%97-blue?style=for-the-badge\&logo=googlechrome\&logoColor=white)](https://awesome-android-root.xyz/)

[![GitHub Repo stars](https://img.shields.io/github/stars/awesome-android-root/awesome-android-root?logo=github\&style=for-the-badge\&color=blue\&cacheSeconds=3600)](https://github.com/awesome-android-root/awesome-android-root)
[![Apps and Modules](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fawesome-android-root.xyz%2Fcount.json\&query=%24.total\&label=apps%20%26%20modules\&color=blue\&logo=android\&style=for-the-badge)](https://awesome-android-root.xyz/apps-and-modules/)
[![Codeberg Mirror](https://img.shields.io/badge/Codeberg-Mirror-2185D0?style=for-the-badge\&logo=codeberg\&logoColor=white)](https://codeberg.org/awesome-android-root/awesome-android-root/)

</div>

<p align="center">
  <a href="#start-here">Start Here</a> &middot;
  <a href="#apps-and-modules">Apps &amp; Modules</a> &middot;
  <a href="#guides-and-documentation">Guides</a> &middot;
  <a href="#contributing">Contributing</a> &middot;
  <a href="#community">Community</a> &middot;
  <a href="#sponsors">Sponsors</a>
</p>

***

## What is Awesome Android Root?

Awesome Android Root is a community-curated knowledge base for **rooting Android devices and making good use of root access**. It has three parts:

| Part                        | What you get                                                                                                                                 |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Rooting guides**          | Magisk, KernelSU, APatch, LSPosed, bootloader unlocking, and device walkthroughs for Pixel, Samsung, Xiaomi, OnePlus, Nothing, and Motorola. |
| **Apps & modules database** | 800+ curated entries with source links, store badges, and license info.                                                                      |
| **Tutorials, FAQs & fixes** | Ad blocking, debloating, Play Integrity, bootloop recovery, and more.                                                                        |

Every entry links to its primary source (GitHub, F-Droid, or the project site) and carries license and framework badges, so you can check a tool before you install it.

### Entry badges

| Badge                  | Meaning                 |
| :--------------------- | :---------------------- |
| `[M]`                  | Works with Magisk       |
| `[K]`                  | Works with KernelSU     |
| `[A]`                  | Works with APatch       |
| `[LSP]`                | LSPosed (Xposed) module |
| `FOSS` / `Proprietary` | License type            |
| `⭐`                    | Widely trusted resource |

## Start Here

New to rooting? Follow this order:

1. Read the [FAQ](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md) to confirm your goals, warranty trade-offs, and device limits.
2. Check whether your phone supports [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md), then compare Magisk, KernelSU, and APatch in the [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md).
3. Follow the [Rooting Guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) and keep [Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) open in case of a bootloop or failed integrity check.
4. Prefer to keep the bootloader locked? See [Temporary Root](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md) (supported builds only) or [Non-Root Alternatives](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/non-root-alternatives.md) (Shizuku, ADB, VPN/DNS filtering, and more).

## Website

The site is the easiest way to browse. It adds instant search across every app, module, and guide, per-category navigation, and installs as a PWA.

**[Open awesome-android-root.xyz ↗](https://awesome-android-root.xyz)**

## Apps and Modules

Entries live in [`docs/apps-and-modules/`](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md), the source of truth for the collection. Each category is mirrored on the [website ↗](https://awesome-android-root.xyz/apps-and-modules/) with search.

| Category                                                                                                                                    |                                      Site                                     | Covers                                                                                                    |
| :------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------- |
| **[Root Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md)**      |  [Open ↗](https://awesome-android-root.xyz/apps-and-modules/root-management)  | Root managers, temporary root, module managers, metamodules, LSPosed, Zygisk, root hiding, Play Integrity |
| **[System](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/system.md)**                        |       [Open ↗](https://awesome-android-root.xyz/apps-and-modules/system)      | System tweaks, VBMeta, System UI and OEM frameworks, boot and startup, app and package management         |
| **[Performance & Battery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance.md)**    |    [Open ↗](https://awesome-android-root.xyz/apps-and-modules/performance)    | Performance tuning, kernels, memory, battery and charging                                                 |
| **[Privacy](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/privacy.md)**                      |      [Open ↗](https://awesome-android-root.xyz/apps-and-modules/privacy)      | Privacy tools, device ID and location spoofing, app isolation                                             |
| **[Security](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/security.md)**                    |      [Open ↗](https://awesome-android-root.xyz/apps-and-modules/security)     | Security tools and firewalls                                                                              |
| **[Ad Blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking.md)**              |    [Open ↗](https://awesome-android-root.xyz/apps-and-modules/ad-blocking)    | Hosts-based ad blockers and DNS filtering                                                                 |
| **[App Modifications](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/app-modifications.md)**  | [Open ↗](https://awesome-android-root.xyz/apps-and-modules/app-modifications) | App patchers, social and browser mods, media and camera tools, signature verification                     |
| **[Debloating](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/debloating.md)**                |     [Open ↗](https://awesome-android-root.xyz/apps-and-modules/debloating)    | Remove bloatware and unwanted system apps                                                                 |
| **[File Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/file-management.md)**      |  [Open ↗](https://awesome-android-root.xyz/apps-and-modules/file-management)  | Root file managers, cleaners, partition tools                                                             |
| **[Backup & Restore](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/backup.md)**              |       [Open ↗](https://awesome-android-root.xyz/apps-and-modules/backup)      | Full app and data backups, recovery                                                                       |
| **[Customization](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/customization.md)**          |   [Open ↗](https://awesome-android-root.xyz/apps-and-modules/customization)   | Themes, launchers, status bar, fonts, display                                                             |
| **[Audio](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/audio.md)**                          |       [Open ↗](https://awesome-android-root.xyz/apps-and-modules/audio)       | Audio enhancement, control, and effects                                                                   |
| **[Networking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/networking.md)**                |     [Open ↗](https://awesome-android-root.xyz/apps-and-modules/networking)    | VPN and proxy modules, network tools, Wi-Fi, Bluetooth, NFC                                               |
| **[Gaming](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/gaming.md)**                        |       [Open ↗](https://awesome-android-root.xyz/apps-and-modules/gaming)      | Gaming optimization, FPS unlockers, game tools                                                            |
| **[Development & Automation](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/development.md)** |    [Open ↗](https://awesome-android-root.xyz/apps-and-modules/development)    | Terminal, ADB, developer tools, Linux environments, automation                                            |
| **[General Utilities](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/utilities.md)**          |     [Open ↗](https://awesome-android-root.xyz/apps-and-modules/utilities)     | Sync, power, sharing, communication, toolboxes                                                            |

## Guides and Documentation

| Section                                                                                                                           | Contents                                                                                                                                           |
| :-------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[Rooting Guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)**         | Introduction, root framework comparison, Magisk / KernelSU / APatch / LSPosed setup, bootloader unlocking, custom recovery, device-specific guides |
| **[General Guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/index.md)**         | Ad blocking, debloating, stopping Play Store auto-updates                                                                                          |
| **[FAQ](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md)**                                    | Common questions before and after rooting                                                                                                          |
| **[Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)**             | Bootloops, Magisk / KernelSU / APatch issues, Play Integrity, banking apps                                                                         |
| **[Non-Root Alternatives](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/non-root-alternatives.md)** | Root-like features without root (Shizuku, ADB, and more)                                                                                           |
| **[Community Resources](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/resources.md)**               | Firmware, tooling, communities, emergency help                                                                                                     |
| **[Contributing](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/contributing.md)**                   | How to add apps, modules, and guides                                                                                                               |
| **[About and Legal](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/about.md)**                       | Mission and legal disclaimer                                                                                                                       |

## Contributing

Fixes and additions are welcome. A new entry must meet this bar:

* **Maintained.** Updated within the last 18 months.
* **Primary source.** A working link to the project itself, not a mirror.
* **Accurate.** A factual description, no marketing copy.
* **Tagged.** A license badge (`FOSS` or `Proprietary`) and framework badges (`[M]` `[K]` `[A]` `[LSP]`).
* **Unique.** No duplicates.
* **Starred sparingly.** `⭐` is reserved for widely trusted resources.

Read the **[Contributing Guide ↗](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/contributing.md)** and the **[PR template ↗](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/.github/PULL_REQUEST_TEMPLATE.md)**, then open a pull request. For questions, use [Issues](https://github.com/awesome-android-root/awesome-android-root/issues) or [Discussions](https://github.com/awesome-android-root/awesome-android-root/discussions).

## Community

| Platform        | Purpose                          | Link                                                                                 |
| :-------------- | :------------------------------- | :----------------------------------------------------------------------------------- |
| **Website**     | Browse apps, modules, and guides | [awesome-android-root.xyz](https://awesome-android-root.xyz)                         |
| **GitHub**      | Source and discussions           | [GitHub Repo](https://github.com/awesome-android-root/awesome-android-root)          |
| **Codeberg**    | Mirror                           | [Codeberg Repo](https://codeberg.org/awesome-android-root/awesome-android-root/)     |
| **Issues**      | Bug reports and entry requests   | [GitHub Issues](https://github.com/awesome-android-root/awesome-android-root/issues) |
| **X / Twitter** | Updates and news                 | [@awsm\_and\_root](https://x.com/awsm_and_root)                                      |

## Sponsors

<p align="center">
  <a href="https://addy.io/?ref=awesome-android-root"><img src="docs/public/images/addy-logo.svg" alt="addy.io" width="160" height="66"></a>
  <br>Thanks to <a href="https://addy.io/?ref=awesome-android-root">addy.io</a> for supporting this project.
</p>

## License and Disclaimer

* Licensed under [MIT](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/LICENSE).
* Read the full [Legal Disclaimer](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/legal-disclaimer.md).

> \[!WARNING]
> **Educational reference only. Proceed at your own risk.**
> Rooting can void your warranty, break device security (Knox, Play Integrity), and lock you out of banking and DRM apps. Do not root a mission-critical device, and never start without a verified backup.

> \[!NOTE]
> This project is **maintained by `HUMANS`**. AI is used for coding, formatting, and proofreading, never for content creation or curation. Read the [AI Manifesto ↗](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/AI_Manifesto.md) for details.

***

<div align="center">

[![Views](https://img.shields.io/endpoint?style=for-the-badge\&url=https://gist.githubusercontent.com/fynks/83a908bf10243ac78d86addf810cac71/raw/views.json)](https://github.com/awesome-android-root/awesome-android-root/graphs/traffic)

**Built by [Awesome Android Root](https://github.com/awesome-android-root/awesome-android-root)**

</div>

# FAQ

**Common questions answered** about Android rooting, root methods, device compatibility, and best practices. Use the exact device, firmware and root framework requirements rather than Android version alone.

:::tip Quick Help
Looking for troubleshooting? Visit our [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) for step-by-step fixes.
:::

## Table of Contents

### Getting Started

* [What is Rooting?](#what-is-rooting)
* [Is Rooting Safe?](#is-rooting-safe)
* [Should I Root My Device?](#should-i-root-my-device)
* [Which Root Method Should I Use?](#which-root-method-should-i-use)

### Technical Questions

* [Root Methods Comparison](#root-methods-comparison)
* [Bootloader and Security](#bootloader-and-security)
* [Understanding Android Partitions](#understanding-android-partitions)
* [OTA Updates and Root](#ota-updates-and-root)

### Compatibility

* [Will My Apps Still Work?](#will-my-apps-still-work)
* [Can I Use Banking Apps?](#can-i-use-banking-apps)
* [What About Warranty?](#what-about-warranty)
* [Device-Specific Considerations](#device-specific-considerations)

### After Rooting

* [What Should I Do After Rooting?](#what-should-i-do-after-rooting)
* [How to Manage Modules Safely?](#how-to-manage-modules-safely)
* [How to Unroot?](#how-to-unroot)

***

## Getting Started

### What is Rooting?

**Rooting grants superuser (su) access** to your Android device, similar to administrator privileges on a PC. It allows apps and scripts to perform system-level operations that are normally restricted.

**What You Can Do:**

* **System Modification:** Remove bloatware, customize UI, install system-wide ad blockers
* **Advanced Backups:** Complete app data backups with Neo Backup or Swift Backup
* **Automation:** Enhanced Tasker automation with root actions
* **Performance Tuning:** Custom kernels, CPU/GPU governors, memory management
* **Privacy Control:** Firewall apps, per-app permissions, network monitoring
* **Module System:** Install Magisk/KernelSU modules for systemless modifications

**Popular Uses:**

* System-wide ad blocking ([AdAway guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md))
* Complete device backups ([backup apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/backup))
* Custom recovery and ROM installation ([guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/custom-rom-installation.md))
* Removing carrier bloatware ([debloating guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md))
* Advanced theming and customization ([customization apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/customization))
* Enhanced privacy controls ([privacy apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/privacy))

**Related Resources:**

* [Essential Root Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md)
* [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md)
* [Complete Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)

***

### Is Rooting Safe?

**Rooting is not risk-free, even when the instructions are correct.** Compatibility changes, firmware mistakes and privileged apps can affect security, data and essential services.

**Benefits:**

* Full control over your device
* Remove manufacturer restrictions
* Install powerful customization
* Enhanced privacy and security options (if configured properly)

**Risks:**

* **Warranty:** Coverage depends on manufacturer terms, region, local law and whether modification caused the fault
* **Data Loss:** Bootloader unlock wipes all data
* **Bricking:** Recovery can require a data wipe, authorized service or board-level repair; a working fastboot connection does not guarantee a safe restore
* **Security:** Root access can be exploited by malicious apps if not managed carefully
* **App Compatibility:** Some apps check for root/unlocked bootloader (banking, DRM, mobile payments)

**Permanent Changes:**

* **Samsung KNOX:** Installing custom binaries such as Magisk can trip the irreversible Warranty Bit (0x1)
* **Bootloader Unlock:** Some devices record unlock status permanently
* **Device History:** Relocking does not necessarily erase unlock/tamper records

**Is It Safe for You?**

Consider rooting if:

* You're comfortable with technical procedures
* You can afford potential app compatibility issues
* You don't rely solely on apps requiring device integrity
* You want deep customization and control

Avoid rooting if:

* You need banking/payment apps that strictly check device integrity
* Your device is under warranty you want to keep
* You're not comfortable troubleshooting issues
* You use corporate MDM/enterprise apps

**Safety Practices:**

* Follow device-specific guides from trusted sources (XDA, official docs)
* Back up everything before starting
* Use official root tools (Magisk, KernelSU, APatch)
* Only grant root to trusted apps
* Keep backups of stock firmware

**Learn More:**

* [Bootloader Unlock Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md)
* [Legal Disclaimer](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/legal-disclaimer.md)
* [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)

***

### Should I Root My Device?

**Ask yourself these questions:**

**1. Why do you want root?**

* If you have specific needs root fulfills → Consider it
* If you just want to "try it out" → Maybe wait and research more
* If you're unsure what you'd use it for → Probably not yet

**2. What are your must-have apps?**

* Banking, mobile payment, DRM streaming apps may have issues
* Corporate/work apps often don't allow rooted devices
* Gaming apps with anti-cheat may detect root

**3. Is your device supported?**

* Check if bootloader can be unlocked (US Samsung often cannot)
* Verify root method compatibility for your device
* Research your specific model on XDA Forums

**4. Do you need alternatives to root?**

Many customizations don't require root anymore:

* **ADB Commands:** Debloating, some system tweaks
* **Shizuku:** Grant ADB-level permissions to apps without root
* **DNS-based Ad Blocking:** NextDNS, AdGuard DNS (no root)
* **Launcher Customization:** Icon packs, gestures (no root)
* **Work Profile:** Separate work/personal apps with Shelter

**Alternatives Without Root:**

* [Non-Root Alternatives Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/non-root-alternatives.md) - Comprehensive options
* [Android Ad Blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md) - Including DNS-based methods
* [App Debloating Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md) - ADB-based debloating

**Decision Flowchart:**

```
Need system-level modifications? → Yes → Root likely needed
    ↓ No
Can you achieve goal with ADB/Shizuku? → Yes → Try non-root first
    ↓ No
Will you lose critical apps? → Yes → Consider non-root alternatives
    ↓ No
Comfortable troubleshooting? → Yes → Root is viable option
    ↓ No
Research more and ask community
```

***

### Which Root Method Should I Use?

Choose based on your device's kernel support, module needs, and bootloader state:

* **Magisk (default for most stock ROMs):** Patches the ramdisk in `init_boot`, `boot`, `vendor_boot`, or Samsung's `AP` archive without replacing the kernel. Largest module ecosystem and built-in Zygisk. Note that **MagiskHide was removed in Magisk v24**; current builds use **Zygisk** and **DenyList** (which reverts Magisk mounts in selected processes rather than hiding root on its own).
* **KernelSU (supported GKI 2.0+ kernels or custom kernels):** Enforces root access in the kernel so unpermitted apps do not see `su`, uses per-app **App Profiles** to unmount overlays, and requires a **metamodule** for file mounting since KernelSU 3.0.
* **APatch (advanced users on ARM64 kernels 3.18 to 6.12):** Patches the kernel inside `boot.img` directly, protects access with a **SuperKey**, and supports both Android modules (APM) and kernel patch modules (KPM).
* **Temporary root (locked bootloader on specific vulnerable builds):** Uses loaders such as DirtyFrag or GhostLock to grant in-memory root until the next full reboot; see [Temporary Root Without Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md).

For Xposed/`libxposed` ART hooking on any of the three persistent frameworks, pair a single Zygisk provider with **[LSPosed (`lsposed.zip`) or open-source Vector](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)**. See the [Root Methods Comparison](#root-methods-comparison) table below and the full [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) for side-by-side details.

***

## Technical Questions

### Root Methods Comparison

**Full breakdown:** [Root Framework Comparison Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md)

| Feature                 | Magisk                                                                | KernelSU                                       | APatch                       | Temporary root                                 |
| :---------------------- | :-------------------------------------------------------------------- | :--------------------------------------------- | :--------------------------- | :--------------------------------------------- |
| **Installation Method** | Patch `init_boot` / `boot` / `vendor_boot` / recovery or Samsung `AP` | Supported LKM or integrated kernel             | Patch kernel in `boot.img`   | Run a compatible DirtyFrag or GhostLock loader |
| **Bootloader**          | Unlocked                                                              | Unlocked for standard install                  | Unlocked                     | Locked on supported vulnerable builds          |
| **Across Full Reboot**  | Persistent (recovery installs need special boot combo)                | Persistent                                     | Persistent                   | Ends on reboot; session must be re-run         |
| **Module System**       | Magisk modules + built-in Zygisk                                      | KernelSU modules + metamodule (for mounts)     | APM + KPM kernel modules     | Loader-dependent                               |
| **Access Isolation**    | DenyList reverts Magisk mounts per process                            | Kernel-enforced `su` visibility + App Profiles | SuperKey + per-app exclusion | No Integrity or hiding guarantee               |
| **OTA Handling**        | Inactive-slot flow on supported A/B devices                           | LKM inactive-slot install or repatch           | Repatch updated `boot.img`   | Updates often patch the underlying CVE         |

**Guides:** [Magisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) · [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) · [APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md) · [Vector / LSPosed](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md) · [Temporary Root](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md)

***

### Bootloader and Security

**Q: What is a bootloader?**

The bootloader is the first program that runs when you power on your Android device. It loads the operating system and verifies its integrity.

**Q: Why do I need to unlock the bootloader?**

An unlocked bootloader allows you to:

* Flash custom recovery (TWRP, OrangeFox)
* Install custom ROMs
* Install a standard persistent root image
* Flash modified boot images

**Q: Is unlocking the bootloader safe?**

Unlocking has important consequences:

* **Wipes all data** - backup first
* **May affect warranty**, depending on terms and local law
* **Permanent flags** on some devices (Samsung KNOX)
* **Security implications** - easier for thieves to access data if device is stolen

**Q: Can I lock the bootloader after rooting?**

Generally no, or not recommended:

* Locking with custom software can hard brick your device
* Some ROMs support locking (GrapheneOS, CalyxOS)
* Always flash stock firmware before locking

**Q: Can I root without unlocking the bootloader?**

The standard Magisk, KernelSU and APatch installation paths require permission to boot modified images, normally through bootloader unlocking. Firmware-specific exploits can sometimes grant temporary privileges, but there is no general "no-unlock" method.

Treat named exploits, CVE numbers and affected-patch claims as unverified until backed by the original disclosure and reproducible device-specific evidence. A locked bootloader does not make an exploit APK safe, and temporary root does not guarantee that banking apps, Knox services or attestation will remain unaffected. Do not stay on vulnerable firmware solely to retain root.

**Learn More:**

* [Root Without Unlocking the Bootloader: DirtyFrag and GhostLock](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md)
* [Bootloader Modification & Temporary Root Solutions](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/temporary-root-solutions.md)
* [Complete Bootloader Unlock Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md)
* [OEM Unlock Policies by Manufacturer](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md)

***

### Understanding Android Partitions

**Q: What's the difference between boot.img and init\_boot.img?**

| Partition          | Used On                                                           | Contains                              | When to Patch                                                        |
| :----------------- | :---------------------------------------------------------------- | :------------------------------------ | :------------------------------------------------------------------- |
| **boot.img**       | Devices with kernel here; ramdisk location varies                 | Kernel, and sometimes generic ramdisk | Magisk if boot ramdisk is here; APatch patches this kernel image     |
| **init\_boot.img** | Many devices launched with Android 13+; not every upgraded device | Generic ramdisk, not kernel           | Magisk where this partition exists and the device guide specifies it |

**Important:** Follow the framework and model-specific guide. Upgrading to Android 13+ does not automatically add `init_boot`. Some Magisk devices use recovery; Samsung commonly uses a patched AP archive. See [upstream Magisk installation](https://github.com/topjohnwu/Magisk/blob/master/docs/install.md) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24.

**Q: What are A/B partitions?**

Modern devices use A/B (seamless) update system:

* Two sets of partitions (slot A and slot B)
* System updates install to inactive slot
* If update fails, device boots from working slot
* Enables updates without downtime

**Q: What is vbmeta and AVB?**

* **AVB (Android Verified Boot):** Security feature that verifies system integrity
* **vbmeta partition:** Contains verification metadata
* **dm-verity:** File-level verification system

**Modern Magisk typically doesn't require disabling AVB.** Only disable if your specific ROM/kernel requires it.

***

### OTA Updates and Root

**Q: Can I receive OTA updates after rooting?**

Often, but the update path depends on the device, updater, root framework, and whether stock partitions were modified. Back up data and obtain the matching stock firmware before updating.

**Magisk on supported A/B devices:**

1. Disable problematic modules. If the update needs stock images, use **Magisk → Uninstall → Restore Images**. **Do not reboot.** If a required stock backup is missing, use the device's documented update method. Upstream notes that Pixel and Googlebook devices normally receive a full OTA when modified, so restoration is not needed there.
2. Apply the OTA and wait for installation/optimization to finish. **Do not reboot yet.**
3. Select **Install → Install to Inactive Slot (After OTA)** if available.
4. Follow Magisk's completion instructions; current upstream directs you to the system updater's **Restart now** button.
5. Verify the updated build and root before restoring modules.

See the [upstream OTA instructions](https://github.com/topjohnwu/Magisk/blob/master/docs/ota.md) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24. This is not a universal Samsung or custom-ROM update procedure. Never use inactive-slot installation as a general repair action.

**Non-A/B devices:** follow the device's stock update instructions and reinstall root from the appropriate new-build image if supported. Samsung uses its [separate manual firmware upgrade procedure](https://topjohnwu.github.io/Magisk/install.html#upgrading-the-os).

**KernelSU:** follow the [installation mode's OTA procedure](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md), or repatch the verified image from the updated firmware.

**APatch:** follow its [OTA instructions](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md) and use the updated firmware's stock `boot.img`, not `init_boot.img`. Do not reuse an older image on the new build.

**Q: Will OTA break root?**

It can replace the patched image and switch slots. Root survival is not guaranteed. If you already rebooted, check the running build and slot instead of flashing both slots.

[OTA Update Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)

***

## Compatibility

### Will My Apps Still Work?

**Most apps work fine,** but some categories check for root or unlocked bootloader:

**Apps That Usually Work:**

* Social media (Instagram, Twitter, Facebook)
* Messaging (WhatsApp, Telegram, Signal)
* Browsers (Chrome, Firefox, Brave)
* Entertainment (YouTube, Spotify, most games)
* Productivity apps

**Apps That May Have Issues:**

* Banking and financial apps
* Mobile payment (Google Pay, Samsung Pay)
* DRM streaming (Netflix in some regions)
* Corporate/enterprise apps with MDM
* Games with anti-cheat (Pokemon GO, Call of Duty Mobile)

**Mitigation:**

* Review the app's requirements and the exact failing signal; DenyList and optional community modules do not guarantee compatibility
* Keep apps updated; clear data only when necessary, since it can erase registration, credentials or local content

**Reality Check:** Some apps with hardware-backed attestation (STRONG Play Integrity) cannot be fooled on unlocked bootloaders.

***

### Can I Use Banking Apps?

**It depends on the service, device state and current app policy.** No root framework or module stack can guarantee compatibility, even if a test app reports passing Play Integrity.

* **Play Integrity** verdicts, **Play Protect certification**, and an app's own root checks are separate.
* On Android 13+, `MEETS_DEVICE_INTEGRITY` requires hardware-backed evidence of a locked bootloader and a certified manufacturer image. `MEETS_STRONG_INTEGRITY` adds requirements including recent security updates. See [Google's verdict definitions](https://developer.android.com/google/play/integrity/verdicts).
* Test the actual app, but do not rely on today's result to predict future access. Updates and server-side policies can change behavior.
* A work profile does not give the phone a different bootloader or attestation state.
* Do not import leaked attestation keys or repeatedly clear banking/Google Play Services data as routine troubleshooting.

Start with [Play Integrity and Banking Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md). For mission-critical banking, payments or work access, keep an unmodified supported device or use the service's official web option.

***

### What About Warranty?

**There is no universal warranty rule.** Manufacturer commercial warranties, carrier terms and statutory consumer rights differ by region. Modification-related damage may be excluded without eliminating all rights for unrelated hardware faults.

* On supported Samsung devices, installing Magisk trips the **irreversible Knox Warranty Bit**. Restoring stock firmware does not reset it; affected Knox-dependent services may remain unavailable. See [Magisk's Samsung warnings](https://github.com/topjohnwu/Magisk/blob/master/docs/install.md#samsung-devices) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24.
* Read the current warranty and unlock warning for your exact model and country.
* Do not assume relocking restores warranty coverage or erases an unlock record.
* Some devices have irreversible DRM/provisioning consequences; verify the manufacturer's warning before unlocking.

[Legal Disclaimer](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/legal-disclaimer.md) · [Device-Specific Considerations](#device-specific-considerations)

***

### Device-Specific Considerations

**Google Pixel:**

* Easy to root, excellent community support
* Magisk: Pixel 6 uses `boot`; Pixel 7 and later normally use `init_boot`. Confirm the exact model and framework.
* Factory images readily available
* [Pixel Root Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-pixel-phone.md)

**Samsung:**

* Installing Magisk trips the irreversible Knox Warranty Bit (0x1)
* US/Canada models usually cannot unlock
* Requires Odin for flashing
* [Samsung Root Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-samsung-phone.md)

**Xiaomi/Redmi/POCO:**

* Mi Unlock eligibility and waiting periods vary by account, region, model and current HyperOS policy; follow the actual tool message
* Beware Anti-Rollback (ARB) protection
* MIUI heavily modified, some compatibility issues
* [Xiaomi Root Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-xiaomi-phone.md)

**OnePlus:**

* Generally root-friendly on non-carrier variants
* OxygenOS/ColorOS merge changed partition layouts; check `.500`/`.501`/`.503` anti-rollback (ARB) warnings on 2026 OxygenOS 16 builds before flashing older images
* Unbrick packages (MSMDownloadTool / EDL) require authorized accounts on newer models
* [OnePlus Root Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-oneplus-phone.md)

**Nothing Phone:**

* Official unlock supported across Phone (1/2/2a/3/3a) and CMF series
* Partition targets (`boot` vs `init_boot`) and SoC tooling (Snapdragon vs Dimensity) vary by model
* [Nothing Phone Root Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-nothing-phone.md)

**Motorola:**

* Official unlock via Motorola website
* Voids warranty explicitly
* Good community support
* [Motorola Root Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-motorola-phone.md)

***

## After Rooting

### What Should I Do After Rooting?

**Immediate Steps:**

1. **Verify root works:**
   * Install a trusted root checker app or Termux and grant it access in your root manager first
   * Test: `su -c "id"` in Termux
   * Should show `uid=0(root)`

2. **Configure root manager:**
   * Grant root only to trusted apps; current Magisk releases require an explicit grant in the Superuser tab before an app calls `su`
   * Enable Zygisk only if a trusted module requires it; use one implementation
   * Configure DenyList if you want Magisk modifications reverted in selected processes; it is not a root-hiding guarantee

3. **Make a backup:**
   * TWRP/OrangeFox: Only if your exact device/build is supported and data decrypts; recovery backups may omit internal storage
   * Swift Backup: App data backup
   * Copy to external storage/cloud

4. **Essential apps to install:**
   * See our [complete starter kit](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules) for must-have apps
   * [AdAway](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking) - System-wide ad blocking
   * [Backup apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/backup) - Complete backups
   * [File managers](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/file-management) - Root-enabled file access
   * [Firewall tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/security) - Network control
   * [Browse the 800+ app and module collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules) for more

**Next Steps:**

1. **Debloat system:**
   * Remove manufacturer bloatware
   * Disable unused system apps
   * [Debloating Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)

2. **Install useful modules (Magisk):**
   * Start with essential modules only
   * Test one at a time
   * [Essential Root Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md)

3. **Configure ad blocking:**
   * System-wide with AdAway or hosts file
   * DNS-based blocking
   * [Ad Blocking Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md)

4. **Set up automation:**
   * Tasker with root actions
   * Scheduled backups
   * Custom scripts

**Safety Reminders:**

* Only grant root to apps you trust
* Keep backups updated
* Test changes before making multiple modifications
* Know how to recover from bootloop

***

### How to Manage Modules Safely?

**Best Practices:**

1. **Install one module at a time:**
   * Install module
   * Reboot
   * Test for 24 hours
   * Verify no issues before installing next

2. **Read module descriptions carefully:**
   * Check compatibility with your device/ROM
   * Read recent reviews/issues
   * Verify module is actively maintained
   * Check last update date

3. **Keep modules updated:**
   * Check for updates regularly
   * Read changelog before updating
   * Some updates may break compatibility

4. **Know how to remove problematic modules:**
   * Magisk: [Safe Mode](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) uses early key timing that can differ from Android's safe mode
   * If authorized ADB and the Magisk command are available, `adb shell magisk --remove-modules` removes all Magisk modules and automatically reboots
   * Decrypting recovery: create a `disable` marker inside the suspect module directory first, rather than deleting it. KernelSU `initrc` injections can still run
   * [Emergency Recovery Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)

**Red Flags (Avoid These Modules):**

* No source code available (closed source)
* Requests excessive permissions
* Poor reviews or many issue reports
* Unresolved compatibility/security reports; an old release date alone does not prove abandonment
* Claims to do impossible things

**Recommended Module Sources:**

* The module author's upstream releases (Magisk no longer has its old built-in centralized module repository)
* GitHub (open source, verifiable)
* XDA Developers (established developers)
* [Curated Root Apps List](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md)

**Troubleshooting Modules:**

* [Module Conflicts](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)
* [Bootloop from Modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)

***

### How to Unroot?

**Complete Unroot Process:**

**Method 1: Using Magisk (supported non-Samsung devices)**

Open Magisk and choose **Uninstall → Complete Uninstall**. **Restore Images** is not a complete uninstall. Verify the manager's installed status and use your device's instructions to confirm the firmware state; a root-checker denial alone does not prove the device is stock. Play Integrity may still fail with an unlocked bootloader.

If Magisk was installed on Samsung, follow [Magisk's full-firmware recovery instructions](https://topjohnwu.github.io/Magisk/install.html#samsung-devices) instead of restoring individual stock partitions. Recovery can wipe data and cannot undo the Knox warranty bit.

**Method 2: Restore the Image Actually Modified**

On devices where individual image restoration is supported, follow the exact model's instructions and restore the matching stock image to every affected partition and slot, including any partition flashed by mistake. APatch patches `boot`; Magisk can modify `boot`, `init_boot`, `vendor_boot` or recovery. Do not flash both slots or choose an image by Android version alone. Restoring an image may leave root-related files or settings behind; consult the framework's uninstall instructions. See [Emergency Recovery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md).

**Method 3: Stock Firmware Restoration**

A factory reset alone erases user data, not patched boot images. Use a reset only if the manufacturer's restore process requires it.

1. **Flash complete stock firmware:**
   * Pixel: Android Flash Tool or factory images
   * Samsung: Odin with full firmware
   * Xiaomi: Mi Flash Tool
   * OnePlus: Model-specific supported restore package; legacy MSM tools are not universal

2. **Factory reset only if required:**
   * Check the exact restore procedure and confirm your data backup before agreeing to a wipe

**Method 4: Relock Bootloader (Advanced)**

:::danger Warning
Relocking bootloader with modified software can **hard brick** your device!
:::

**Only relock if:**

* Stock firmware fully restored
* All partitions verified
* You understand the risks

Follow only the manufacturer/model-specific relock procedure after restoring and successfully booting the complete signed firmware. Do not copy a generic lock command from another device guide.

**Important Notes:**

* Relocking wipes data again
* Samsung KNOX 0x1 flag remains even after relock
* Some devices won't accept relocking after unlock
* Test device boots properly before relocking

**After Unrooting:**

* Root apps will stop working
* System modifications revert (with stock firmware)
* Play Integrity may still fail on unlocked bootloader
* Banking apps may start working (depends on checks)

***

## Community and Support

### Where Can I Get Help?

**Having issues?** Visit our [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) for step-by-step solutions.

**Community Resources:**

**Forums:**

* [XDA Forums](https://xdaforums.com/) - Device-specific forums, ROM discussions
* [r/AndroidRoot](https://reddit.com/r/AndroidRoot) - General rooting help
* [r/Magisk](https://reddit.com/r/Magisk) - Magisk-specific
* [r/Awesome\_Android\_Root](https://reddit.com/r/Awesome_Android_Root) - This project's community

**Official Project Trackers & Releases:**

* [Magisk GitHub](https://github.com/topjohnwu/Magisk) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24
* [KernelSU GitHub](https://github.com/tiann/KernelSU) ⭐ 21,308 | 🐛 81 | 🌐 Kotlin | 📅 2026-12-02
* [Vector (Open-Source LSPosed Fork) GitHub](https://github.com/JingMatrix/Vector) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30
* [APatch GitHub](https://github.com/bmax121/APatch) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02
* [LSPosed Official Site (`lsposed.org`)](https://lsposed.org/) & [Downloads (`lsposed.zip`)](https://lsposed.zip/)

**When Asking for Help:**

Provide complete information:

```
Device: [Model + variant]
Firmware: [Android version, build number, security patch]
Root: [Framework/fork + manager version + installation mode]
Kernel/slot: [Kernel release/KMI + active slot if known]
Modules: [Installed modules + last change]
Issue: [Detailed description]
Steps Tried: [What you've already attempted]
Logs: [Relevant redacted logs; never share tokens, keyboxes or private identifiers]
```

**Good example:**

```
Device: Samsung Galaxy S24 Ultra SM-S928B
Firmware: Android 16, One UI 8.0, Build S928BXXS4BYC2
Root: Magisk 30.2 via Odin patched AP
Issue: Bootloop after installing audio modification module
Steps Tried: Entered Safe Mode to disable modules, verified device boots without modules
Logs: Attached exported Magisk log (redacted)
```

***

## Quick Reference

### Essential Commands

**ADB Commands:**

```bash
adb devices                    # List connected devices
adb reboot bootloader         # Reboot to bootloader
adb reboot recovery           # Reboot to recovery
adb reboot fastboot           # Reboot to fastbootd
adb shell                     # Open device shell
adb push file.zip /sdcard/    # Copy file to device
adb pull /sdcard/file.zip     # Copy file from device
```

**Fastboot Commands:**

```bash
fastboot devices              # List devices in fastboot
fastboot getvar product        # Read product identifier (where supported)
fastboot getvar current-slot   # Read active slot on supported A/B devices
fastboot reboot               # Reboot device
# Flash/unlock/wipe commands intentionally omitted: use the exact device guide
```

**Root Verification:**

```bash
# In Termux or ADB shell
su -c "id"                    # Should show uid=0(root)
su -c "magisk --version"      # Check Magisk version
```

***

### Useful Resources

**Guides:**

* [Complete Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)
* [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md)
* [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)
* [Non-Root Alternatives](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/non-root-alternatives.md)

**Apps:**

* [Featured Root Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md)
* [All Root Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md)

**General Android:**

* [Ad Blocking Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md)
* [App Debloating](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)
* [Stop Auto-Updates](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/stop-android-app-auto-updates-play-store.md)

**Legal:**

* [Legal Disclaimer](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/legal-disclaimer.md)
* [Contributing Guidelines](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/contributing.md)

***

**Have more questions?** Check our [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) or [join the community](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/resources.md)!

# Root Framework Comparison

This page compares installation models and tradeoffs, not release inventories. Check the current upstream requirements and exact-device installation instructions before making changes.

**Related guides:**

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)
* [Magisk Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md)
* [KernelSU Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md)
* [APatch Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md)
* [Temporary Root Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md)

::: warning Before you root
Unlocking the bootloader usually wipes data, weakens device security, and can break OTA, warranty, DRM, wallet, banking, and work-profile apps. Keep a stock firmware package and a recovery plan ready.
:::

## Current status

| Project                                                                                       | Authoritative requirements                                                                                                                                                                                                                                                                   | Installation details                                                      |
| --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [Magisk](https://github.com/topjohnwu/Magisk) ⭐ 64,477 \| 🐛 63 \| 🌐 Kotlin \| 📅 2026-11-24 | [Upstream installation guide](https://topjohnwu.github.io/Magisk/install.html) and [release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 \| 🐛 63 \| 🌐 Kotlin \| 📅 2026-11-24                                                                                             | Device-specific image/firmware patching; special Samsung workflow         |
| [KernelSU](https://github.com/tiann/KernelSU) ⭐ 21,308 \| 🐛 81 \| 🌐 Kotlin \| 📅 2026-12-02 | [Installation requirements](https://kernelsu.org/guide/installation.html) and [release assets](https://github.com/tiann/KernelSU/releases) ⭐ 21,308 \| 🐛 81 \| 🌐 Kotlin \| 📅 2026-12-02                                                                                                   | Supported kernel/KMI, matching manager and installation mode              |
| KernelSU variants                                                                             | Each fork's current README and releases; see [variant selection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md)                                                                                                               | Kernel and manager compatibility are not interchangeable across forks     |
| [APatch](https://github.com/bmax121/APatch) ⭐ 8,269 \| 🐛 64 \| 🌐 Kotlin \| 📅 2026-12-02    | [Supported versions/configuration](https://github.com/bmax121/APatch#supported-versions) ⭐ 8,269 \| 🐛 64 \| 🌐 Kotlin \| 📅 2026-12-02 and [install requirements](https://github.com/AndroidPatch/APatchDocs/blob/main/docs/install.md#install-requirements) ⭐ 136 \| 🐛 0 \| 📅 2026-11-28 | Kernel-containing `boot.img`, supported architecture/kernel configuration |

**Maintenance rule:** verify these upstream requirements whenever updating a recommendation. Avoid copying transient version/kernel ranges here; if a release-specific restriction is needed, cite the exact release and record the verification date. Commit activity or a version badge alone does not establish device compatibility or safety.

## Quick recommendation

| If you want...                                                          | Choose                                                                                                                                                        | Why                                                                                                           |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| A broadly documented starting point                                     | **Magisk**                                                                                                                                                    | Broad compatibility and a large module ecosystem; recovery still depends on the device                        |
| Kernel-level authorization and profiles                                 | **KernelSU** or a supported variant                                                                                                                           | Verify current kernel/KMI requirements, manager and installation mode                                         |
| A kernel unsupported by official KernelSU                               | Research a device-supported custom kernel or variant                                                                                                          | Verify current requirements; a fork is not automatically compatible                                           |
| KernelPatch features such as KPM kernel hooks                           | **APatch**                                                                                                                                                    | Verify upstream architecture, kernel and configuration requirements; protect the SuperKey                     |
| Root without unlocking the bootloader (temporarily)                     | **[DirtyFrag or GhostLock](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md)** | Session-only root on exact vulnerable builds; modified files may persist, and Knox behavior is not guaranteed |
| Maximum reliability for banking, wallet, enterprise, or anti-cheat apps | **No root**                                                                                                                                                   | No framework can guarantee Play Integrity or app-specific checks                                              |

## Quick comparison

Temporary root is a **method**, not a fourth framework. Some loaders use KernelSU by late-loading a compatible module on a supported locked-bootloader build.

| Area                   | Magisk                                                                                                                                     | KernelSU                                                                      | APatch                                                                        | Temporary root (e.g. DirtyFrag / GhostLock)                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Install model**      | Patches `boot.img`, `init_boot.img`, recovery, or `vendor_boot.img`                                                                        | LKM module into the stock kernel, or a KernelSU-enabled kernel                | Patches the stock `boot.img` with KernelPatch                                 | Runs a compatible exploit loader; some late-load KernelSU                         |
| **Bootloader**         | Normally unlocked                                                                                                                          | Normally unlocked for standard installation                                   | Normally unlocked                                                             | Can stay locked on supported builds                                               |
| **Best for**           | Beginners, daily drivers, module-heavy setups                                                                                              | Power users on GKI devices                                                    | KernelPatch use cases and edge cases                                          | Session root on a specific vulnerable build                                       |
| **Main requirement**   | Unlocked bootloader; check [upstream Android support](https://github.com/topjohnwu/Magisk) ⭐ 64,477 \| 🐛 63 \| 🌐 Kotlin \| 📅 2026-11-24 | Verify upstream kernel/KMI requirements and Manager result                    | Verify upstream architecture, kernel range and `CONFIG_KALLSYMS` requirements | Exact vulnerable kernel and compatible loader, profile or module                  |
| **Full reboot**        | Root returns with the required boot sequence; recovery installs need special steps                                                         | Root normally returns after standard installation                             | Root normally returns                                                         | Active root ends; some loaders can re-run it                                      |
| **Modules**            | Magisk modules, Zygisk modules                                                                                                             | Systemless mounts require a compatible metamodule; check the selected variant | APModules and KPModules; check release-specific module support                | Compatible session modules if the loader supports them; some provide a shell only |
| **Root control**       | Explicit MagiskSU grants in the Superuser tab                                                                                              | App Profiles with fine-grained privileges                                     | SuperKey-based access control                                                 | Depends on loader and manager; some offer only a root shell                       |
| **Hiding / integrity** | No built-in hiding (upstream FAQ states this directly)                                                                                     | App Profiles and optional tools; no guarantee                                 | Kernel-level, but no guarantee                                                | Locked bootloader does not guarantee Integrity or app compatibility               |
| **OTA behavior**       | Re-patch or use the inactive-slot flow                                                                                                     | Depends on device and installation mode                                       | Depends on device and install path                                            | Update may patch the vulnerability or break the loader                            |
| **Troubleshooting**    | Easiest, largest community                                                                                                                 | Medium, kernel knowledge helps                                                | Hardest, smallest ecosystem                                                   | Device- and loader-specific; failed exploits can crash or reboot                  |

A full reboot ends active temporary root, but files and settings changed during the session can remain. Check the loader's current target list and back up before use.

## Framework notes

### Magisk

**Best default.** Magisk is the most mature and widely documented root solution: MagiskSU, Magisk modules, MagiskBoot, and optional Zygisk for code in app processes.

**Choose a channel deliberately:** stable ![Magisk stable](https://img.shields.io/github/v/release/topjohnwu/Magisk?label=stable) or the beta line ![Magisk including betas](https://img.shields.io/github/v/release/topjohnwu/Magisk?include_prereleases\&label=incl.%20betas). Check the [release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 for Android and Zygisk support. The current app can patch supported firmware packages and grants superuser access ahead of time rather than showing interactive root prompts.

**Use Magisk when:**

* You are rooting for the first time.
* You need the highest chance that guides, modules, and fixes already exist for your device.
* You value a documented module recovery path. Magisk Safe Mode and `adb shell magisk --remove-modules` have different prerequisites; the command removes all modules and reboots.

**Watch out for:**

* Patch the correct image for your device on that same device. Never flash a patched image made by someone else.
* Upstream does not hide root. The official FAQ says "Magisk no longer handles root hiding", so hiding is entirely a community-module concern.
* On Samsung, Magisk trips Knox and the first install requires a full data wipe.

### KernelSU

**Best for supported kernels.** KernelSU grants root from kernel space, only permitted apps can see `su`, and App Profiles allow tighter control than classic superuser prompts.

**Install model:** LKM keeps the existing kernel and patches the device's verified ramdisk image, often `boot` or `init_boot`. Do not choose the partition from the Android version alone. GKI mode replaces the kernel; check the release assets and device-specific instructions before choosing a compatible build. Upstream's [GKI build guide](https://kernelsu.org/guide/how-to-build.html) is archived.

**Variants matter:** if the official Manager reports `Unsupported`, research a device-compatible kernel instead of forcing installation. Use the compact [variant selection table](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) and each fork's current requirements; this page does not maintain a second feature matrix.

**Watch out for:**

* Official KernelSU uses a metamodule for systemless file mounts; scripts, properties and policy rules can work without one.
* KMI or security-patch-level mismatch can bootloop. Match both.
* Knox protections may block LKM on Samsung. A compatible custom kernel is not guaranteed and installing one may permanently trip Knox.

### APatch

**Best as an advanced alternative.** APatch is KernelPatch-based, runs root control in kernel space, and supports APModule plus KPModule for kernel code injection (inline-hook and syscall-table-hook).

**Requirements:** check the [official README](https://github.com/bmax121/APatch#supported-versions) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02 and [installation requirements](https://github.com/AndroidPatch/APatchDocs/blob/main/docs/install.md#install-requirements) ⭐ 136 | 🐛 0 | 📅 2026-11-28 for architecture, kernel/configuration and device restrictions. Android version or manufacturer alone does not establish support.

**Use APatch when:**

* Your exact kernel and device meet upstream requirements and you need KPM or KernelPatch behavior.
* Magisk and KernelSU are a poor fit for your firmware.

**Watch out for:**

* APatch always patches `boot.img`. Do not patch `init_boot.img` or other partitions.
* SuperKey has higher privileges than root. Use a strong key (8 to 63 characters, letters and numbers, no weak keys).

## Device guidance

Choose by **bootloader unlockability, firmware availability, kernel support, and recovery options**, not by brand alone.

| Device family                                                                                                                                   | Device-specific requirements                                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Google Pixel](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-pixel-phone.md)           | Carrier eligibility, factory image, slot handling and anti-rollback                                                                                                                                           |
| [Samsung Galaxy](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-samsung-phone.md)       | Model/region unlock eligibility, AP patching, Download Mode/Odin and permanent Knox effects                                                                                                                   |
| [Xiaomi / Redmi / POCO](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-xiaomi-phone.md) | Current Mi Unlock permission/waiting rules, firmware region and ARB                                                                                                                                           |
| [OnePlus](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-oneplus-phone.md)              | Exact OxygenOS/ColorOS build, unlock restrictions, partitions and rollback limits                                                                                                                             |
| [Nothing / CMF](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-nothing-phone.md)        | Exact model/build, image layout and firmware availability                                                                                                                                                     |
| [Motorola](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-motorola-phone.md)            | Unlock-code eligibility, carrier restrictions and matching firmware                                                                                                                                           |
| ASUS, OPPO, Realme, vivo, Honor                                                                                                                 | OPPO and Realme use a discretionary Deep Test approval app, many models have no official unlock at all, and ASUS/Honor policies vary by model and region. Verify the current OEM policy before planning root. |

::: danger Samsung Knox
On Knox-protected Samsung devices, installing custom binaries can trip the irreversible warranty fuse and break Knox-dependent features such as Samsung Wallet/Pay, Secure Folder, and Samsung Pass. Relocking or flashing stock firmware normally does not restore them. Locked-bootloader temporary root does not guarantee fuse or service behavior.
:::

## Play Integrity and root detection

No root framework can promise that banking, wallet, streaming, work-profile or anti-cheat apps keep working. Use the canonical [Play Integrity and banking-app guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) for requirements and diagnosis. Optional tools such as [SUSFS](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/susfs-guide.md) have their own kernel requirements and do not guarantee invisibility.

## Sideloading and app installs (2026)

Root users install managers, modules, and tools as APKs, so Google's developer verification rollout matters:

* Enforcement started **30 September 2026** in Brazil, Indonesia, Singapore, and Thailand, across Google Play and several OEM stores. Global expansion across certified devices is planned for **2027**.
* In enforced regions, apps from unverified developers no longer install through the normal path. Two paths remain: **ADB installs are exempt**, and the "advanced flow" (Developer Options, allow apps from unverified developers, restart, one-time 24 hour wait) keeps normal sideloading working.
* Custom ROMs without Google Play Services are not affected.

Practically: keep ADB working on your device, and expect an extra step when installing APKs from GitHub or F-Droid on certified firmware.

## Safe install checklist

Before installing or migrating:

* [ ] Back up internal storage and app data.
* [ ] Download the exact current firmware for your build.
* [ ] Save stock `boot.img`, `init_boot.img`, `vendor_boot.img`, `vbmeta.img`, and recovery image if present.
* [ ] Confirm bootloader unlock steps and whether unlock wipes data.
* [ ] Confirm fastboot or download-mode access and restore commands.
* [ ] Check your device forum for known bootloops, slot issues, OTA quirks, and anti-rollback or fuse-blowing updates. Pause system updates while you verify.
* [ ] Match kernel version, KMI, and security patch level before flashing anything kernel-related.
* [ ] Install only one root framework at a time.

## Migration guide

::: warning Do not stack root frameworks
Switch cleanly. Mixing patched images, modules, and managers from multiple frameworks is a common cause of bootloops and broken OTAs.
:::

### Magisk to KernelSU

1. Export your module list and app root settings.
2. Disable or uninstall risky modules.
3. Fully uninstall Magisk or restore the affected stock images using the device-specific procedure. On Samsung, follow Magisk's full-firmware instructions rather than restoring individual partitions.
4. Install KernelSU using the verified ramdisk image and partition, or a trusted device-compatible KernelSU-enabled kernel.
5. Install KernelSU Manager.
6. Install a compatible metamodule if your modules need system-file mounts.
7. Reinstall modules one at a time and configure App Profiles.

### Magisk to APatch

1. Back up your current stock `boot.img`.
2. Fully uninstall Magisk or restore the affected stock images using the device-specific procedure. On Samsung, follow Magisk's full-firmware instructions.
3. Confirm kernel support first: Verify upstream architecture, kernel range and `CONFIG_KALLSYMS` requirements.
4. Patch the stock `boot.img` with APatch Manager (not `init_boot.img`).
5. Set a strong SuperKey and keep it private.
6. Flash the patched `boot.img` and test root before adding modules.

### KernelSU/APatch to Magisk

1. Remove modules and document app permissions.
2. Restore the matching stock images for each affected partition and slot using the device's instructions. If Magisk was previously installed on Samsung, follow its full-firmware recovery procedure instead of restoring individual partitions.
3. Patch the correct image with Magisk on the target device; Samsung uses its separate AP-tar workflow.
4. Flash, boot, then reinstall only the modules you need.

## Decision checklist

Pick **Magisk** if you are new to rooting, rely on many Magisk or Zygisk modules, or do not know your kernel version.

Pick **KernelSU** if your device is GKI 2.0 (kernel 5.10+) or has a trusted KernelSU-enabled kernel, you can match KMI and security patch level, and you want App Profiles.

Consider **KernelSU Next** or **SukiSU Nova** if official KernelSU does not support your kernel or you want SUSFS. Verify the fork and available builds for your exact device first.

Pick **APatch** if your device is ARM64 with a 3.18 to 6.12 kernel, you accept the SuperKey risk, and you need KPModule or KernelPatch features.

Pick **no root** if banking, wallet, enterprise, or anti-cheat reliability matters more than customization, or you cannot restore stock firmware yourself.

## FAQ

**Which is best overall?**
Magisk for most users. KernelSU for GKI power users. KernelSU Next or SukiSU Nova for non-GKI kernels. APatch for KernelPatch use cases.

**Is Magisk still maintained?**
Yes. Compare the stable ![Magisk stable](https://img.shields.io/github/v/release/topjohnwu/Magisk?label=stable) and beta-inclusive ![Magisk including betas](https://img.shields.io/github/v/release/topjohnwu/Magisk?include_prereleases\&label=incl.%20betas) channels with the [release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 before updating.

**Does Android 17 change the choice?**
Check each project's release notes and the actual device kernel. Magisk supports Android 17 Zygisk in releases that include that change; KernelSU LKM support depends on the KMI and architecture. APatch's documented kernel ceiling is 6.12, so devices using 6.18 are out of scope.

**Which hides root best?**
None reliably. Magisk upstream explicitly does not handle hiding. Kernel-level solutions plus SUSFS reduce userspace traces, but modern apps use many signals beyond `su` visibility.

**Do Magisk modules work on KernelSU or APatch?**
Some do, some do not. Mounting method, Zygisk needs, SELinux changes, and service scripts all matter. Test one module at a time.

**Will OTA updates work?**
Sometimes. Keep exact-build stock images and follow the device and framework OTA instructions. A supported A/B update may allow an inactive-slot installation before reboot; root persistence is not guaranteed.

**Can I relock the bootloader after rooting?**
Usually no. Relocking with modified partitions can brick or wipe the device. Return fully stock first and follow device-specific instructions.

## Official resources

* **Magisk:** [GitHub](https://github.com/topjohnwu/Magisk) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 · [Docs](https://topjohnwu.github.io/Magisk/) · [Install guide](https://topjohnwu.github.io/Magisk/install.html) · [FAQ](https://topjohnwu.github.io/Magisk/faq.html)
* **KernelSU:** [GitHub](https://github.com/tiann/KernelSU) ⭐ 21,308 | 🐛 81 | 🌐 Kotlin | 📅 2026-12-02 · [Docs](https://kernelsu.org/) · [Installation](https://kernelsu.org/guide/installation.html) · [Metamodules](https://kernelsu.org/guide/metamodule.html)
* **APatch:** [GitHub](https://github.com/bmax121/APatch) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02 · [Docs](https://apatch.dev/) · [Installation](https://apatch.dev/install.html) · [KernelPatch](https://github.com/bmax121/KernelPatch) ⭐ 1,628 | 🐛 63 | 🌐 C | 📅 2026-12-01
* **KernelSU Next:** [GitHub](https://github.com/KernelSU-Next/KernelSU-Next) ⭐ 5,051 | 🐛 30 | 🌐 C | 📅 2026-12-02
* **Google:** [Play Integrity verdicts](https://developer.android.com/google/play/integrity/verdicts) · [GKI release builds](https://source.android.com/docs/core/architecture/kernel/gki-release-builds)
* **In this repo:** [SUSFS Root Hiding Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/susfs-guide.md) · [Temporary Root Solutions](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/temporary-root-solutions.md)

::: tip Final rule
When in doubt, start with Magisk. Pick KernelSU or a variant only if your exact build is supported and hiding or per-app control matters more than module choice.
:::

# Rooting Guides

Practical tutorials for unlocking an Android bootloader, choosing between Magisk, KernelSU, and APatch, and completing device-specific root workflows safely.

## Quick Navigation

> \[!TIP]
> **Want guide for a specific device?**
> Select your manufacturer in the [**Device-Specific Guides section ↗**](#device-specific-guides)

::: info Steps
**Ready to begin?** Choose your path:

* [Prerequisites and Safety](#prerequisites-and-safety) - Critical preparations
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Required first step for persistent root
* [Universal Rooting Process](#universal-rooting-process) - Standard unlocked-bootloader installation
* [Device-Specific Guides](#device-specific-guides) - Tailored instructions for your device
* [Root Method Comparison](#choosing-a-root-method) - Frameworks and temporary root
* [Root Without Unlocking the Bootloader](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md) - DirtyFrag and GhostLock temporary root
  :::

> \[!NOTE]
> **Need help?**
> Visit [Troubleshooting](#troubleshooting) or [FAQ](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md)

## Understanding Root Access

Root access grants **superuser (administrator) privileges** within Android. The device's boot chain, kernel, SELinux policy and root solution still impose limits; root does not unlock every hardware feature or security boundary.

### What Root Enables

* Gain elevated access to supported portions of the Android system.
* Modify system behavior where the device, boot chain, kernel and root solution permit it.
* Access functions otherwise restricted to privileged processes.
* Use [root-dependent tools and system modifications](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules), including supported backup, firewall and module workflows.

### Benefits vs Risks

| Potential benefit                                                                                                                                               | Limit or risk                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Privileged system modifications                                                                                                                                 | Incorrect images, policies or modules can cause boot failure or data loss      |
| [Ad blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md), firewalls and permission tools | Root granted to an untrusted app can expose data and bypass protections        |
| Supported app/data backups and tuning                                                                                                                           | Hardware, kernel, encryption and app restrictions still apply                  |
| Root-dependent modules                                                                                                                                          | Banking, work, DRM and Play Integrity checks may reject the device             |
| Persistent root on supported firmware                                                                                                                           | OTAs may replace patched images and require a device-specific update procedure |

**Warranty and unlocking are separate questions.** Bootloader unlocking and root installation are different modifications; either may affect manufacturer service terms. Consequences depend on manufacturer, model, country and the modification involved, and local statutory consumer protections may still apply. Some Samsung modifications trip a permanent Knox hardware warranty bit; this is not a universal consequence of Android root. Check [unlocking risks](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) and the [Samsung guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-samsung-phone.md) for those distinctions.

### Is Rooting Right for You?

Proceed only if a root-dependent task justifies the maintenance and security tradeoffs, you have a supported device and you can recover it. If you rely on apps that reject modified devices or cannot tolerate a wipe or downtime, keep the device stock or use a separate test device.

## Prerequisites and Safety

### Critical Warnings

::: danger BEFORE MODIFYING THE DEVICE
Back up before unlocking or flashing: unlocking normally erases user data. Wrong images, partitions, slots or rollback levels can prevent booting. Root and modules can change persistent data even after root is removed. Keep matching stock firmware off-device and know the exact-model recovery procedure.

Read the [bootloader guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) for unlock consequences and restrictions. Permanent Knox effects are covered in the [Samsung guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-samsung-phone.md); warranty terms are not universal.
:::

### Essential Requirements

This is the canonical preparation checklist for the framework and manufacturer guides. A custom recovery is **optional**, and only needed when the chosen device-specific method requires it.

### Pre-Rooting Checklist

1. **Identify the target:** record exact model, codename, carrier/region, firmware build and kernel; verify unlock eligibility and upstream framework requirements.
2. **Back up off-device:** copy photos, app data where supported, authenticator recovery codes and other irreplaceable data. Confirm what can actually be restored.
3. **Prepare the connection:** charge to at least 50%, use a reliable data cable and computer, and install current [Android Platform Tools](https://developer.android.com/studio/releases/platform-tools) plus [OEM USB drivers](https://developer.android.com/studio/run/oem-usb) if required. Follow the [bootloader guide's setup](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) for ADB/Fastboot.
4. **Obtain matching files:** download the selected manager from upstream and exact-build stock firmware for the model and region. Keep original images and the complete restore package off-device.
5. **Verify the method:** use the [manufacturer guide](#device-specific-guides) and framework instructions to identify the image, destination partition, intended slot and anti-rollback requirements. Do not choose by Android version alone.
6. **Plan failure recovery:** know the hardware boot-mode sequence, the device-specific stock restore procedure and any tool/account restrictions. If the required files or recovery path are unavailable, stop.

## Choosing a Root Method

<span id="check-your-device-first"></span> <span id="quick-comparison"></span> <span id="decision-guide"></span>

Use the [framework comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) to compare installation models, requirements and tradeoffs. Verify current upstream requirements before choosing Magisk, KernelSU or APatch; an unlockable bootloader alone does not establish compatibility.

If the bootloader must remain locked, use the separate [temporary/session-root guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md). It applies only to explicitly supported vulnerable builds and is not a fallback flashing method.

## Universal Rooting Process

This four-step flow describes standard unlocked-bootloader installations, not [temporary root](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md). Image and partition selection is device- and framework-specific; APatch needs the kernel in `boot.img`. Check the exact firmware and instructions rather than choosing by Android version alone.

### Step 1: Unlock Bootloader

An unlocked bootloader is normally required for these installation methods. First back up your data, enable Developer Options and check the OEM unlock requirements for your exact model. Follow the manufacturer's device-specific unlocking procedure; not every device uses fastboot, and Samsung uses download mode.

> \[!CAUTION]
> Unlocking normally **erases all data**. Installing Magisk or other custom images on Samsung can permanently trip Knox and disable Knox-dependent features.

**[How to unlock an Android bootloader](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md)**

### Step 2: Install Custom Recovery (Optional) {#step-2-install-custom-recovery-optional-but-recommended}

A custom recovery is not required for the usual Magisk or KernelSU image-patching workflow. Install or temporarily boot one only when a build and method are verified for your exact device. Modern layouts may lack a separate recovery partition, and a recovery may not decrypt `/data`.

Do not assume `fastboot flash recovery` or `fastboot boot` is supported. Check the device-specific instructions and recovery plan first: [Custom Recovery Installation Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-install-custom-recovery.md).

### Step 3: Install Root Solution

Use the selected framework's installation guide with the manufacturer-specific requirements. These are separate workflows, not interchangeable patch/flash recipes.

#### Option A: Magisk (Recommended for Most Users)

Follow the [Magisk guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md), especially [image selection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md). It may use `boot`, `init_boot`, `vendor_boot` or recovery depending on the device; Samsung uses a distinct AP-tar/Download Mode workflow.

#### Option B: KernelSU

Follow the [KernelSU guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md). Verify the selected variant, kernel/KMI, manager and LKM or integrated-kernel method before installation.

#### Option C: APatch

Follow the [APatch guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md) and official requirements. It patches the **kernel-containing `boot.img`**, not `init_boot`; the presence of a separate ramdisk partition does not change that target.

### Step 4: Post-Root Configuration

1. **Verify root:** grant only a trusted test app access in your root manager. Current Magisk releases require an explicit Superuser grant before the app calls `su`.
2. **Back up important data:** keep an independent copy of the exact-build stock firmware and check what your backup tool can actually restore.
3. **Add modules selectively:** follow [module safety](#module-safety). Enable Zygisk or a KernelSU metamodule only if a module requires it.
4. **Check app compatibility:** DenyList and App Profiles control different exposures but do not guarantee banking, Play Integrity or other app checks. See [Play Integrity troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md).

**Recommended Next Steps:**

* [Block Ads System-Wide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md)
* [Debloat Your Device](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)
* [Install LSPosed / Vector Framework](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)
* [Browse apps and modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)

### Module Safety

* Install only modules from sources you trust, after checking framework, device and build requirements. Modules execute privileged code and can alter persistent files.
* Add one module at a time, reboot when required and test before adding another. Keep a record and a recoverable copy of configuration.
* Learn the framework's module-disable/safe-mode procedure **before** testing. A reboot or uninstall does not necessarily undo data changes. See [troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) for diagnosis and recovery.

## Device-Specific Guides

Detailed rooting instructions tailored for specific manufacturers and models. Device-specific steps and app screenshots can lag upstream: verify the current [Magisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) or [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) workflow, firmware, partition and recovery instructions before flashing.

### [Google Pixel Series](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-pixel-phone.md)

### [Samsung Galaxy Series](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-samsung-phone.md)

### [Xiaomi Devices](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-xiaomi-phone.md)

### [OnePlus Devices](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-oneplus-phone.md)

### [Motorola Devices](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-motorola-phone.md)

### [Nothing Phone Series](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-nothing-phone.md)

> \[!TIP]
> **Can't find your device?** Check [XDA Developers Forums](https://forum.xda-developers.com/) or search device-specific Telegram groups. Most devices with unlockable bootloaders follow the universal process above.

> \[!NOTE]
> **ASUS (ROG/Zenfone), Realme/OPPO:** Check the [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) for device-specific root method recommendations.

## Troubleshooting

### Common Issues and Solutions

For failure diagnosis, use [troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md): [bootloops](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md), root permission failures, USB detection and [Play Integrity/app compatibility](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md). Check the relevant framework's rescue steps before trying a wipe or firmware flash.

### Emergency Recovery

Stop making changes and identify the last image, slot or module changed. Use the exact-device restore procedure and matching firmware; do not switch slots or flash another partition at random. Samsung Magisk installations may require full-firmware recovery, not individual stock images. Continue with [emergency recovery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) or your [manufacturer guide](#device-specific-guides).

**Factory Reset Protection (FRP)**

FRP is an anti-theft lock that activates after a factory reset and requires the Google account that was on the device. If you are locked out:

1. Sign in with the Google account that was previously synced to the device
2. If you no longer have access, use [Google account recovery](https://accounts.google.com/signin/recovery)
3. If the device was bought second-hand or you cannot prove ownership, contact the manufacturer with proof of purchase

There is no supported way around FRP on a device you cannot prove you own.

## Additional Resources

### Framework and Advanced Guides

**LSPosed / Vector Framework**

ART hooking frameworks for running Xposed and `libxposed` modules on rooted devices:

* **Vector (Open-Source):** [GitHub](https://github.com/JingMatrix/Vector) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30 - Actively maintained GPL-3.0 fork supporting Android 8.1 through Android 17 Beta, `libxposed` API 101/102 (`v2.2`), and legacy Xposed modules with auditable source code
* **Official LSPosed (Closed-Source 2.x):** [lsposed.zip](https://lsposed.zip/) ([lsposed.org](https://lsposed.org/)) - Actively maintained closed-source releases (`v2.2.2`) from the original LSPosed team, supporting Android 8.1 through Android 17 QPR3, `libxposed` API 101/102, and legacy Xposed modules
* Requires one active Zygisk provider (Magisk's built-in Zygisk, or ZygiskNext / ReZygisk / NeoZygisk on Magisk, KernelSU, and APatch)

> \[!IMPORTANT]
> See our [Complete LSPosed / Vector Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md) for side-by-side differences between `lsposed.zip` (closed-source) and Vector (open-source), API compatibility, installation, and module scope configuration.

**Custom ROM Installation**

Replace stock Android with custom or privacy-focused ROMs:

* Requires an unlocked bootloader and the recovery or fastboot workflow specified by the ROM
* Popular options: LineageOS, PixelOS, crDroid, CalyxOS, and GrapheneOS (Pixel-only; officially designed for locked-bootloader verified boot without root)
* Reduces OEM bloatware and extends software support on eligible hardware

**[Custom ROM Installation Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/custom-rom-installation.md)**

### Root Hiding & Play Integrity Resources

Play Integrity is what most banking and DRM apps check, so root hiding matters after rooting. The
curated tools live in the [Root Hiding & Play Integrity category](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management),
and the current module stack and configuration steps are documented in
[Play Integrity and Banking Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md).

> \[!TIP]
> Check the tool list first, then follow the troubleshooting page for your root framework.

## Community and Support

### **Official Resources**

* [GitHub Repository](https://github.com/awesome-android-root/awesome-android-root) - Source code and issues
* [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) - Common problems and fixes
* [FAQ](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md) - Common questions
* [Root Apps Collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules) - Curated apps and modules
* [X (Twitter) Updates](https://x.com/awsm_and_root) - Project news & updates

### **External Communities**

* [XDA Forums](https://xdaforums.com/) - Device-specific forums (largest Android modding community)
* [r/AndroidRoot](https://www.reddit.com/r/androidroot/) - Rooting help and discussion
* [r/Magisk](https://www.reddit.com/r/Magisk/) - Magisk-specific support
* [r/KernelSU](https://www.reddit.com/r/KernelSU/) - KernelSU community
* **Telegram Groups** - Device-specific and framework-specific groups (search for your device)

### When Asking for Help

Include this information for faster troubleshooting:

* **Device model** and exact variant (e.g., Pixel 8 Pro `husky`, not just "Pixel 8")
* **Android version** and build number (e.g., Android 16 QPR2, build BP1A)
* **Root method and installed version** as shown in the manager
* **Modules installed** (list all active Magisk/KernelSU/APatch modules)
* **Exact error messages** (screenshots or copy-pasted text)
* **Steps already tried** (so helpers don't suggest things you've done)
* **Screenshots** of error states if applicable

# Troubleshooting

Use this guide to diagnose a rooted Android device by symptom first: bootloop, missing root, module failure, integrity or detection problem, or a recovery/flash issue. Start with the least destructive check and keep the exact device model, build number and root framework in mind before restoring images or wiping data.

:::danger Emergency First
If your device won't boot, jump to [Emergency Recovery](#emergency-recovery) immediately.
:::

## Quick Navigation

### Emergency Issues

* [Device Won't Boot (Bootloop)](#device-won-t-boot-bootloop)
* [Root Not Working](#root-not-working)
* [Bricked Device Recovery](#bricked-device-recovery)

### Root Method Issues

* [Magisk Troubleshooting](#magisk-troubleshooting)
* [KernelSU Troubleshooting](#kernelsu-troubleshooting)
* [APatch Troubleshooting](#apatch-troubleshooting)

### Specific Problems

* [Bootloader and Fastboot Issues](#bootloader-and-fastboot-issues)
* [OTA Update Problems](#ota-update-problems)
* [Play Integrity and Banking Apps](#play-integrity-and-banking-apps)
* [App Detection and Compatibility](#app-detection-and-compatibility)
* [Device-Specific Issues](#device-specific-issues)
* [Performance and Optimization](#performance-and-optimization)

### Problem directory

| Problem                                        | Start here                                                                                                                                                                                                                                                                                                  |
| :--------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bootloop                                       | [Emergency recovery](#emergency-recovery), then [Magisk bootloop recovery](#device-won-t-boot-bootloop).                                                                                                                                                                                                    |
| Root disappeared or is not detected            | [Root not working](#root-not-working), then the guide for [Magisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) or [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md). |
| A module will not install or causes a bootloop | [Magisk module troubleshooting](#magisk-modules-not-working) or [KernelSU module troubleshooting](#modules-don-t-install-don-t-work).                                                                                                                                                                       |
| Play Integrity, banking apps or root detection | [Play Integrity and banking apps](#play-integrity-and-banking-apps) and the [root-management tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md).                                                                                       |
| Cannot boot recovery or flash an image         | [Bootloader and Fastboot Issues](#bootloader-and-fastboot-issues), [bricked-device recovery](#bricked-device-recovery) and the [custom recovery guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-install-custom-recovery.md).                       |

***

## Emergency Recovery

### Device Won't Boot (Bootloop)

**Stop flashing and record the last change.** Do not factory-reset, change slots, disable verification or relock the bootloader as a first response. Those actions can destroy data or make recovery harder.

1. **If the bootloop followed a module install:** try the framework's safe mode. [Magisk Safe Mode](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) needs early key timing that may differ from Android's safe mode. KernelSU/APatch have their own rescue procedures; do not assume identical key combinations.
2. **If ADB is already authorized and Magisk's command is available:** remove Magisk modules with the following command. This removes **all** modules, not just the suspect module, and automatically reboots:
   ```bash
   adb shell magisk --remove-modules
   ```
   ADB is normally unavailable during early boot. An `unauthorized` or offline device cannot run this command.
3. **If a compatible custom recovery can decrypt `/data`:** disable only the suspect module. In the recovery's privileged terminal, replace `MODULE_ID` with its actual directory name:
   ```sh
   ls /data/adb/modules
   touch /data/adb/modules/MODULE_ID/disable
   ```
   The `disable` marker belongs **inside each module directory**, not in `/data/adb/modules/disable`. If `/data` is encrypted or empty, stop rather than formatting it to access modules. KernelSU module `initrc` injections may still run; see its [rescue guide](https://kernelsu.org/guide/rescue-from-bootloop.html).
4. **If the bootloop followed image/kernel flashing:** restore the exact-build original for every partition and slot actually changed. Magisk can target `boot`, `init_boot`, `vendor_boot` or recovery; APatch patches the kernel in `boot`. If Magisk was installed on Samsung, upstream warns against restoring individual stock partitions; follow its full-firmware recovery procedure.
5. **If needed, restore matching stock firmware** using the exact model/region guide. Check anti-rollback restrictions and whether the procedure wipes data. HOME\_CSC is not a backup or a guarantee of data preservation. Modern Qualcomm/OnePlus rescue may require authorized service access.

**Read-only checks in bootloader fastboot:**

```bash
fastboot devices
fastboot getvar product
fastboot getvar current-slot
```

Do not flash both A/B slots with one image: the inactive slot may contain a different build or a working fallback. Restore only the documented target slot/partition. `fastboot boot recovery.img` is supported only on some devices and needs an exactly compatible image.

A factory reset erases data but does not restore a damaged kernel or remove every root modification. Use it only when the device-specific recovery instructions require it and you accept the loss.

**Upstream references:** [Magisk installation](https://github.com/topjohnwu/Magisk/blob/master/docs/install.md) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24, [Magisk module markers](https://github.com/topjohnwu/Magisk/blob/master/docs/guides.md) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24, [KernelSU rescue](https://kernelsu.org/guide/rescue-from-bootloop.html).

***

### Root Not Working

**Symptoms:** Apps report "no root," access is denied, or the manager shows N/A.

**Basic Verification:**

1. **Check Root Manager Status**
   * **Magisk:** Check whether the app shows "Installed". If it shows N/A, verify the image and slot; a recovery-based installation also needs its special boot sequence
   * **KernelSU:** Check supported/enabled status and matching manager/kernel integration before changing any image
   * **APatch:** App shows KernelPatch status. Check SuperKey configuration
   * In current Magisk releases, explicitly grant a trusted test app access in the Superuser tab before testing with `su`

2. **Verify shell access**
   Grant the ADB shell root access first if the manager requires it, then test:
   ```bash
   adb shell su -c "echo Root works"
   ```
   Revoke the shell grant afterward if not needed. If `su` is not found, check installation status and the requesting app's root permissions/profile. KernelSU can hide `su` from unapproved apps; this result alone does not prove root is absent.

**Solutions by Root Method:**

**Magisk:**

1. **Reinstall to Current Slot**
   * Download the latest stable Magisk APK from [official GitHub](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24
   * If root still works, open → Install → Direct Install. If installed status is N/A and root is unavailable, patch a matching stock image instead. Use inactive-slot installation only during the documented OTA flow.
   * Reboot
   * See [complete Magisk guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) for detailed instructions

2. **Ensure Correct Target Image**
   * For Magisk, verify the actual ramdisk image and device-specific workflow: `boot`, `init_boot`, `vendor_boot` or recovery may apply. The presence of `init_boot` or an Android version alone does not determine the target. Samsung uses a separate AP-tar workflow.
   * Extract from your exact firmware build

3. **Enable Zygisk (if needed)**
   * Settings → Enable Zygisk
   * DenyList reverts Magisk modifications in selected processes; it does not guarantee root hiding
   * Reboot after changes

4. **Check Module Conflicts**
   * Disable all modules and re-enable one at a time
   * See [Emergency Recovery](#emergency-recovery)

5. **Android 16 QPR2 Compatibility**
   * Check the [release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 for your Android build and Zygisk requirements before updating or re-patching.

**KernelSU:**

* KernelSU officially supports Android GKI 2.0 devices (kernel 5.10+). Older kernels (4.14+) are also supported, but the kernel will need to be built manually.
* Match kernel to your ROM/firmware version and vendor partition
* Use the compatible Manager for your chosen KernelSU variant
* Check the current release assets for an LKM matching your kernel branch/KMI
* See [complete KernelSU guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) for installation help

**APatch:**

* APatch supports ARM64 kernels 3.18–6.12 subject to required kernel configuration and device restrictions; it is not universal.
* Do not run APatch together with Magisk or KernelSU on the same active slot. Use one root stack at a time.
* Follow [official APatch guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md) for your device/ROM

**Clean Re-install (Magisk):**

Extract the correct image from your installed firmware, patch it on the same device, and flash only the partition/slot specified by your device guide. Samsung uses the separate patched AP-tar workflow. Do not overwrite both slots or use someone else's patched image. Recovery ZIP installation is deprecated upstream and is not appropriate for every device.

***

### Bricked Device Recovery

**Determine Brick Type:**

* **Soft brick (recoverable):** Can reach fastboot/download/recovery; device shows signs of life. High recovery chance
* **Hard brick:** No response, no LEDs, not detected by PC. Recovery depends on SoC; professional help may be required

**Soft Brick Recovery:**

1. **Enter Recovery/Bootloader**
   * Try all key combinations (see [Device Won't Boot](#device-won-t-boot-bootloop))

2. **Flash Stock Firmware**
   * **Pixel:** Factory images/Android Flash Tool
   * **Samsung:** Odin with full firmware. HOME\_CSC may preserve data in supported workflows but is not guaranteed. Installing Magisk trips the permanent Knox Warranty Bit
   * **Xiaomi:** Mi Flash Tool with fastboot ROM. Beware Anti-Rollback (ARB)
   * **OnePlus:** MSMDownloadTool or fastboot packages

3. **Factory Reset if System Corrupted**
   ```bash
   fastboot -w
   fastboot reboot
   ```

**Hard Brick Options:**

Recovery options vary by SoC/manufacturer:

* **Qualcomm EDL (9008):** Requires test points or special cable; many devices require authorized accounts
* **OnePlus MSM tools:** Full unbrick to factory state (legacy models)
* **Samsung Smart Switch Emergency Recovery:** Limited success, model-dependent
* **Professional services:** JTAG/ISP/board-level repair for valuable devices

**Prevention:**

* Confirm firmware/build numbers match exactly
* Keep device charged; don't interrupt flash operations
* Always back up before flashing

***

## Magisk Troubleshooting

### Installation Fails

#### Error: "Cannot patch boot image"

Check that the file was fully extracted from firmware for the exact device/build and that there is enough free storage. `file boot.img` can identify an image format, but cannot prove it belongs to your device.

* Confirm the correct Magisk target in [upstream installation instructions](https://github.com/topjohnwu/Magisk/blob/master/docs/install.md) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24. Samsung normally requires patching the AP archive rather than an arbitrary standalone image.
* For OTA payloads, prefer a full package and extract the required partition using [payload-dumper-go](https://github.com/ssut/payload-dumper-go) ⭐ 3,654 | 🐛 1 | 🌐 Go | 📅 2026-09-23. Incremental payloads may need source images.
* Compare published checksums where available. A checksum you compute yourself detects later file changes, not authenticity by itself.
* Save the patching log and report the image format and exact error. Do not try random firmware, switch to recovery patching blindly, or patch on a different phone.

***

#### Error: "Installation failed! This device is not supported"

**Solutions:**

1. **Update Magisk**
   * Check the official [release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 for your firmware and Android build
   * Do not assume a beta or another root framework supports your device without checking its requirements

2. **Check device compatibility**
   * Some devices need special Magisk builds
   * Search XDA for device-specific versions

3. **Try KernelSU or APatch as alternative**
   * Some devices incompatible with Magisk
   * KernelSU or APatch may work where Magisk doesn't

***

### Magisk Modules Not Working

Check Magisk's installed status, then inspect the module's compatibility notes, install output and any module-specific logs. Use Magisk's log export instead of assuming `/cache/magisk.log` exists.

1. Disable the suspect module and reboot. If needed, disable all optional modules, then re-enable one at a time.
2. Confirm required dependencies and whether the module needs Zygisk. Use only one Zygisk implementation.
3. Check for overlapping mounts/hooks with other modules and whether the module supports the current ROM/Android release.
4. If the manager's module list disappears, verify that the device booted the expected slot/framework before reinstalling anything.
5. If Android cannot boot, use [module recovery](#device-won-t-boot-bootloop). Do not format encrypted data to reach the module directory.

A successful ZIP installation does not prove the module mounted or its scripts completed. Include the install output and minimal reproducing module set in a bug report.

***

### DenyList / Root Hiding Not Working

Magisk's DenyList reverts Magisk changes in selected processes; it does not promise undetectable root or passing Play Integrity. First verify the target process selection, current Magisk version and whether a Zygisk module is involved.

* For built-in Zygisk, enable it only when needed and reboot after changing settings.
* For standalone Zygisk, follow its instructions about disabling built-in Zygisk; never run multiple implementations together.
* If using a third-party hiding module, follow **that release's** DenyList enforcement requirements. For example, Shamiko uses the list but requires enforcement disabled; this is not the configuration for ordinary enforced DenyList.
* Test one strategy at a time and record the change. Do not delete `ro.secure`/`ro.debuggable` or install more modules blindly.
* Avoid clearing banking-app data without knowing how to reactivate it. Hiding the manager APK does not change hardware attestation.

Continue with [Play Integrity and Banking Apps](#play-integrity-and-banking-apps) to distinguish integrity verdicts from app-specific checks.

***

### Magisk Broke OTA Updates

If the updater rejects the package, check whether stock boot/recovery images were restored and read-only partitions remain unmodified. Restore Images is not the same as Complete Uninstall.

Use the [supported A/B flow](#ota-survival-with-magisk-a-b-devices), including its **do not reboot** steps, or the device-specific full-update procedure. If installation already failed, identify which build and slot still boot before restoring any image. Never flash the new build's boot image over an older system as a generic fix.

***

## KernelSU Troubleshooting

### Installation Issues

#### Error: "No KernelSU detected" / App shows "Unsupported"

**Causes:**

* Wrong kernel flashed
* Kernel doesn't have KernelSU built-in
* LKM module not loaded

**Solutions:**

1. **Verify kernel**
   ```bash
   adb shell uname -r
   # Kernel version alone does not prove KernelSU is installed
   ```

2. **Understand running modes**
   * **GKI mode:** Replace the kernel with a compatible KernelSU-enabled kernel. Upstream's GKI build guide is archived, and official release assets vary.
   * **LKM mode:** Load KernelSU into a supported kernel. Patch the verified ramdisk image for the device and firmware, not a partition chosen solely from Android version.
   * Kernel and Android release labels need not match. Check KMI, device support and firmware before patching or flashing.

3. **Use ksud tool to patch**
   * Check the [KernelSU guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) and the tool's help. Host `ksud` patches an image; on-device flash and OTA flags are not PC-side options.

4. **Consider a custom kernel (advanced)**
   * Verify the exact device, kernel/KMI, firmware, anti-rollback rules and recovery plan before building or flashing
   * Follow the device kernel maintainer's and KernelSU's instructions

***

### Modules Don't Install / Don't Work

**Diagnosis:**

1. **Check whether the module needs mounting**
   * KernelSU requires a compatible **metamodule** for system-file mounts; scripts, properties and policy rules can work without one
   * Open KernelSU Manager → Modules and verify a metamodule is active if the module needs it

2. **Check module compatibility**
   * Many modules use a Magisk-like format, but scripts and mount assumptions may be incompatible
   * Some Magisk modules are incompatible

**Solutions:**

1. **If system-file mounting is needed, install a metamodule first**
   * Install a metamodule from the [official module repository](https://modules.kernelsu.org/) (filter "Metamodules only")
   * Install via KernelSU Manager → Modules
   * Reboot and try installing modules again

2. **Convert Magisk module**
   * Some modules work with minor changes
   * Check module developer notes

3. **Find KernelSU alternatives**
   * Growing KernelSU module ecosystem
   * Check KernelSU module repos

***

### KernelSU Not Surviving Reboots

First distinguish a temporary `fastboot boot` session from a persistent installation. Then check the manager's supported/working status, installed firmware build and current slot after reboot.

* Use the installation mode and kernel image that match your device's KMI and firmware.
* An OTA may switch slots and replace the patched image. Follow the current upstream OTA instructions or repatch the updated image.
* Do not flash both slots to make root "stick" and do not disable AVB as a generic fix.
* Save manager/installation logs before retrying. A kernel version string need not contain the word `KernelSU`.

***

### KernelSU-Next (Fork)

[KernelSU Next](https://github.com/KernelSU-Next/KernelSU-Next) ⭐ 5,051 | 🐛 30 | 🌐 C | 📅 2026-12-02 is maintained separately from KernelSU. Supported kernels, modes, manager protocol and mounting behavior can differ across releases. Match the manager to the kernel integration and read this fork's release notes; do not install a mainline manager or image solely because its version number is higher.

***

### App Profile Issues

**KernelSU combines per-app superuser authorization with configurable root profiles**

**Configuration:**

1. **Set up profiles**
   * KernelSU Manager → Superuser → select an app → edit its profile
   * Adjust root privileges or non-root mount visibility as needed
   * Only permitted apps can access `su`; this does not guarantee other apps cannot detect a modified device. KernelSU allows customization of su's uid, gid, groups, capabilities, and SELinux rules, hardening root privileges.

2. **Profile not applying**
   * Force stop app
   * Clear app cache
   * Reapply profile
   * Reboot

***

## APatch Troubleshooting

### Patching Fails

APatch patches the kernel in **`boot.img`**, not the generic ramdisk in `init_boot`. Use the boot image extracted from the exact installed firmware and preserve the original file.

| Symptom                   | Check before retrying                                                                      |
| :------------------------ | :----------------------------------------------------------------------------------------- |
| Unsupported image         | Correct `boot.img`, ARM64 architecture, supported kernel and required kernel configuration |
| Patching error or timeout | Full patch log, free storage and supported patching method for this release                |
| Verification failure      | Image source, extraction integrity and exact error; do not disable AVB blindly             |
| Flash rejected            | Bootloader state, target partition/slot and model-specific flash requirements              |

Set a strong, unique **SuperKey** according to the current manager's validation rules. Treat it like a password: never publish it in screenshots, logs or issue reports.

The [upstream README](https://github.com/bmax121/APatch) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02 lists ARM64 kernels 3.18–6.12 and `CONFIG_KALLSYMS` requirements, with additional device restrictions. Use the installed release's instructions for recovery or desktop patching rather than assuming Magisk procedures apply. Do not combine APatch with another root framework on the same active installation.

***

### APatch Module System

APatch supports **APM** Android modules for systemless changes and **KPM** kernel patch modules that execute in the kernel. APM compatibility does not imply KPM compatibility.

Use the documentation and release notes for the installed APatch version before changing mount behavior or adding undocumented marker files. Install one module at a time and retain a recovery path. Kernel code can compromise the entire device; never load an untrusted KPM merely to test whether it fixes an app.

[APatch upstream README and releases](https://github.com/bmax121/APatch) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02

***

### APatch Not Persistent

Confirm that you installed a patched **boot** image rather than merely booting it temporarily. APatch patches the kernel, which is not in `init_boot`.

Check the active slot and whether an OTA replaced the image. Use the boot image from the currently installed build and follow [APatch's installation instructions](https://apatch.dev/install.html). Do not flash both slots, disable verification indiscriminately, or combine root frameworks on the same active installation.

### APatch OTA Updates

Root survival with APatch is image-based, so OTAs usually require repatching the stock `boot.img` from the newly installed build, not an older firmware package or `init_boot.img`.

***

## Bootloader and Fastboot Issues

### Bootloader Won't Unlock

Check the exact model, carrier, region and current firmware's unlock eligibility before trying commands. Enabling USB debugging is not the same as enabling OEM unlocking, and neither overrides carrier/manufacturer restrictions.

* **Samsung:** inspect OEM Lock and KnoxGuard status in Download Mode using the [upstream prerequisites](https://github.com/topjohnwu/Magisk/blob/master/docs/install.md#samsung-devices) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24. A missing OEM unlock option may reflect a model, region or firmware restriction, not a missing driver.
* **Pixel/Nothing/OnePlus:** follow the exact device guide. Do not use `unlock_critical` as a fallback when ordinary unlock fails.
* **Xiaomi:** confirm current account/region eligibility and use the official Mi Unlock tool. Follow its actual wait message; a fixed wait period from an old guide is not a guarantee.
* **Motorola:** check the manufacturer's unlock-code eligibility for the exact variant.

Unlocking normally wipes user data. Do not pay for an alleged universal unlock or downgrade around a security restriction: rollback protection can make the device unbootable. If the supported unlock path is unavailable, stop and seek model-specific guidance rather than issuing more flash commands.

[Bootloader unlock guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md)

***

### fastboot/ADB Not Recognized

Use current [SDK Platform Tools](https://developer.android.com/studio/releases/platform-tools), a data-capable cable and a direct USB port. Check which executable runs (`where adb` on Windows; `command -v adb` on Linux/macOS) to avoid conflicting old installations.

| Result                                 | Next check                                                                                     |
| :------------------------------------- | :--------------------------------------------------------------------------------------------- |
| `adb devices -l` shows `unauthorized`  | Unlock Android and accept the RSA authorization prompt; reconnect if needed                    |
| ADB shows `offline`                    | Reconnect, then try `adb kill-server` and `adb start-server`                                   |
| No ADB device in bootloader mode       | Expected: use `fastboot devices`; USB debugging does not enable fastboot                       |
| Fastboot works but flash command fails | Record the exact error; check lock state, partition name and bootloader vs userspace fastbootd |
| Recovery has only sideload             | That recovery may not offer an interactive ADB shell                                           |

**Bootloader `fastboot` vs userspace `fastbootd`:** `adb reboot bootloader` enters the hardware bootloader (used for `boot`, `init_boot`, `vendor_boot`, and unlock commands). `adb reboot fastboot` (or `fastboot reboot fastboot`) enters [userspace `fastbootd`](https://source.android.com/docs/core/ota/dynamic_partitions/implement#fastbootd) inside recovery, which is required when flashing logical partitions inside `super` (`system`, `product`, `vendor`). Flashing a dynamic partition from the hardware bootloader fails with `Partition not found`.

**Windows:** install signed OEM/Google USB drivers appropriate to the device and mode. Check Device Manager while in Android, recovery and bootloader, since each may need a different driver. Do not disable driver-signature enforcement as routine advice.

**Linux:** install distribution-maintained Android udev rules and configure your user's device-access group. Reconnect after applying rules. Avoid world-writable USB rules or running all ADB sessions as root.

**macOS:** Platform Tools normally needs no extra USB driver. Do not disable System Integrity Protection (SIP) for ADB/fastboot troubleshooting.

Samsung Download Mode uses Odin-compatible tooling rather than standard fastboot on most Galaxy devices.

***

### AVB and Verified Boot Errors

Capture the exact error and distinguish the expected unlocked-bootloader warning from a verification failure. Check model, build, slot, image type and rollback restrictions first.

Restore the matching original image or documented firmware package if a flash caused the failure. Do not flash empty/random `vbmeta` files, disable verification on both slots, or relock a modified device to dismiss a warning.

Most Magisk installations do not need AVB disabled. Only follow a verification-disable procedure if the exact device/ROM instructions require it; it weakens verified boot and may force a data wipe. See [Magisk installation](https://github.com/topjohnwu/Magisk/blob/master/docs/install.md) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24.

***

## OTA Update Problems

### OTA Survival with Magisk (A/B Devices)

Follow the [upstream OTA guide](https://github.com/topjohnwu/Magisk/blob/master/docs/ota.md) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 and any device-specific exceptions. Back up data and stock images first; disable suspect modules. This flow requires working root, a supported A/B updater, and unmodified read-only partitions.

1. If the update needs stock images, choose **Uninstall → Restore Images** in Magisk. **Do not reboot.** If a required stock backup is unavailable, stop and use the device's documented full-update method. Upstream notes that Pixel and Googlebook devices normally receive a full OTA when modified, so restoration is not needed there.
2. Install the OTA in the system updater and wait until installation/optimization is complete. **Do not reboot yet.**
3. In Magisk choose **Install → Install to Inactive Slot (After OTA)**, if offered. Do not use this option before installing the OTA.
4. Follow the completion instructions from your Magisk version. Current upstream instructions direct you back to the system updater's **Restart now** button to enter the updated slot.
5. Verify the new build and root status before re-enabling modules individually.

If the device already rebooted, do not blindly patch the inactive slot. Identify the running build and repatch its matching image. If the OTA failed to boot, restore using the device guide rather than flashing one boot image to both slots.

### Non-A/B Devices

The upstream seamless OTA flow above is for supported A/B devices. For a non-A/B device, follow its documented update procedure and, if supported, patch the appropriate image from the new build. **Restore Images** is not a full uninstall. Samsung uses its [separate manual firmware upgrade procedure](https://topjohnwu.github.io/Magisk/install.html#upgrading-the-os), not a generic fastboot flow.

### OTA Survival with APatch

Root survival with APatch is image-based, so OTAs usually require repatching the stock `boot.img` from the newly installed build, not an older firmware package or `init_boot.img`.

***

## Play Integrity and Banking Apps

### Understanding Play Integrity

Play Integrity verdicts, Play Protect certification, DRM/Widevine status and an app's own root checks are different signals. Passing one does not establish that the others will pass.

* **MEETS\_BASIC\_INTEGRITY:** a basic integrity verdict, not proof of a locked or certified device.
* **MEETS\_DEVICE\_INTEGRITY:** device integrity requirements vary by Android version; on Android 13+ this includes hardware-backed evidence of a locked bootloader and a certified manufacturer image.
* **MEETS\_STRONG\_INTEGRITY:** adds stronger requirements, including recent security updates on Android 13+; a key file alone is not sufficient.

Use the [official verdict definitions](https://developer.android.com/google/play/integrity/verdicts) to interpret results. An app can enforce additional checks and policy. There is no permanent compatibility guarantee for a modified device.

### Current Module Stack (2026)

There is no universally recommended stack. First reproduce the problem with optional modules disabled and identify whether the failure is root detection, device certification, an integrity verdict, or app registration.

* Use **one** supported Zygisk implementation if a module needs it. Disable Magisk's built-in Zygisk when the standalone implementation instructs you to do so.
* Check upstream versions and configuration requirements before adding a hiding or integrity module. Stacking overlapping hooks can cause crashes and obscure the cause.
* Magisk DenyList, KernelSU App Profiles and [SUSFS](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/susfs-guide.md) address different exposure surfaces; none guarantees an app will accept the device.
* Never download leaked attestation keys or treat rotating keyboxes as routine maintenance. Key material may be stolen, revoked or privacy-sensitive.
* Use a maintained Play Integrity test app and record the exact verdict and time. Legacy SafetyNet/YASNAC results are not authoritative for Play Integrity.
* Check **Play Store → Settings → About → Play Protect certification** separately. Certification does not guarantee Wallet, DRM or banking compatibility.

See the [root-management tool index](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md) for project links, not a promise of compatibility. If payments or work access are essential, use an unmodified supported device or the service's supported web option. A work profile does not change the bootloader or hardware attestation state.

***

## Device-Specific Issues

### Google Pixel (6/7/8/9/10 Series)

**Common Issues:**

1. **Patching wrong image**
   * **Magisk:** Pixel 6 uses `boot`; Pixel 7 and later normally use `init_boot`. Check the exact firmware and framework; APatch still patches `boot`.
   * Patching a ramdisk partition with the wrong framework can fail or prevent boot
   * Extract from the factory image archive, or a full OTA `payload.bin` with payload-dumper-go

2. **Pixel 10 Series**
   * The Pixel 10 series, launched in August 2025, ships with Android 16 pre-installed.
   * Verify the exact model, kernel branch and root framework requirements. Rooting does not require an integrity-spoofing stack.
   * For Magisk, confirm the documented `init_boot` workflow for the exact model

3. **Android 16 QPR2 Rooting Issues**
   * Check the [Magisk release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 for support for your exact Android build
   * After certain 2026 firmware updates, some users lost root and re-rooting failed, resulting in bootloops.
   * If rooting fails after a firmware update, try waiting for a Magisk update that addresses your specific build

4. **OTA updates**
   * Use "Install to Inactive Slot (After OTA)" method
   * Keep track of which build is installed in each slot; do not overwrite the fallback unnecessarily

5. **Fastbootd for flashing**
   ```bash
   # Use userspace fastboot for dynamic partitions
   adb reboot fastboot
   # Or from bootloader
   fastboot reboot fastboot
   ```

**Resources:**

* [How to Root Pixel Phone](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-pixel-phone.md)

***

### Samsung Galaxy (S21-S25, Fold/Flip)

Samsung support varies by model, region, carrier and firmware. Do not infer unlock eligibility from the Galaxy series name or assume an older One UI guide applies to a newer build.

1. **Check Download Mode first:** verify OEM Lock/KnoxGuard state and the bootloader binary revision using [Magisk's Samsung prerequisites](https://github.com/topjohnwu/Magisk/blob/master/docs/install.md#samsung-devices) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24. Missing unlock controls may be a firmware restriction; do not downgrade blindly.
2. **Understand irreversible effects:** installing Magisk trips the Knox Warranty Bit. Returning to stock does not reset it; Knox-dependent services may remain unavailable.
3. **Use the correct AP workflow:** patch the AP archive from your exact firmware on the target device and follow the matching Odin instructions. First installation requires a data wipe. HOME\_CSC is only appropriate in documented upgrade scenarios and cannot guarantee data preservation.
4. **Respect rollback protection:** do not flash a lower bootloader binary revision or mix BL/AP/CP files from unrelated builds.
5. **Prepare recovery before updating:** verify that your exact firmware has a documented upgrade/root path. Do not skip security updates indefinitely to retain root; consider restoring supported stock firmware instead.

[How to Root Samsung Phone](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-samsung-phone.md)

***

### Xiaomi/Redmi/POCO

**Common Issues:**

1. **Mi Unlock waiting period**
   * Eligibility and waiting periods depend on the current policy, region and account; follow the tool's message
   * Must use Mi Account linked to device
   * Some regions have restrictions

2. **Anti-Rollback (ARB)**
   * Flashing older firmware can hard brick
   * Check ARB version in fastboot ROM
   * Avoid any flash option that relocks the bootloader unless the exact stock restoration guide requires it

3. **HyperOS-specific issues**
   * HyperOS (successor to MIUI) heavily modified; some modules incompatible
   * Battery optimization aggressive; whitelist root apps
   * Security features may interfere with root

4. **A/B vs A-only partitions**
   * Varies by model
   * Check partition layout before flashing

**Resources:**

* [How to Root Xiaomi Phone](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-xiaomi-phone.md)

***

### OnePlus

**Common Issues:**

1. **OxygenOS/ColorOS merge**
   * Newer models use ColorOS base
   * Partition structure changed
   * Follow model-specific guides carefully

2. **MSMDownloadTool**
   * Legacy models: Full unbrick capability
   * Newer models: Availability varies
   * Returns device to factory state

3. **Regional differences**
   * Some regions have locked variants
   * Check model number carefully

**Resources:**

* [How to Root OnePlus Phone](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-oneplus-phone.md)

***

### Nothing Phone & CMF Series {#nothing-phone-1-2-2a}

**Common Issues:**

1. **Official unlock supported**
   * Enable OEM unlocking in Developer Options across Phone (1/2/2a/3/3a) and CMF Phone models
   * Standard `fastboot flashing unlock` process wipes all user data

2. **Model-specific partition and SoC differences**
   * Phone (1) and Phone (2) patch `boot.img`; newer Android 13+ launch models (`2a`, `3`, `3a`, CMF) typically use `init_boot.img` for Magisk and `boot.img` for KernelSU/APatch
   * Snapdragon models (`1`, `2`, `3`, `3a`) and MediaTek Dimensity models (`2a`, `2a Plus`, CMF) use different low-level unbrick tools

3. **Nothing OS updates**
   * Incremental OTAs fail if stock partitions are modified; keep matching stock images for your exact Nothing OS build

**Resources:**

* [How to Root Nothing Phone](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-nothing-phone.md)

***

### Motorola

**Common Issues:**

1. **Official unlock available**
   * Motorola provides unlock codes
   * Check Motorola Developer site
   * Warranty void after unlock

2. **Regional restrictions**
   * Some carrier variants cannot be unlocked
   * China models may have restrictions

3. **Rescue and Smart Assistant**
   * Official rescue tool for soft bricks
   * Requires official firmware packages

**Resources:**

* [How to Root Motorola Phone](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-motorola-phone.md)

***

## Performance and Optimization

### Battery Drain After Rooting

**Common Causes:**

* Wakelocks from modules or root apps
* Background services not optimized
* Kernel settings too aggressive

**Solutions:**

1. **Identify wakelocks**
   ```bash
   # Check wakelock stats
   adb shell dumpsys batterystats

   # Or use apps
   # BetterBatteryStats, Wakelock Detector (root)
   ```

2. **Optimize root apps**
   * Limit apps with root access
   * Disable root for apps that don't need it
   * Check system battery usage first; aggressive background restrictions can break notifications

3. **Kernel tuning**
   * Use conservative governor profiles
   * Limit max CPU frequency if needed
   * Adjust I/O scheduler

4. **Module audit**
   * Disable unnecessary modules
   * Some modules cause wakelocks
   * Test with modules disabled

***

### Performance Tuning

**CPU/GPU Optimization:**

1. **Governor selection**
   * Available governors depend on the kernel; names do not guarantee battery or performance results
   * Keep the stock policy as a baseline and change one setting at a time

2. **Frequency scaling**
   ```bash
   # Check current governor
   cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

   # Available governors
   cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors

   # Set governor (requires root app or script)
   # Do not change governors until you understand this kernel's policy and recovery path
   ```

3. **Thermal management**
   * Monitor thermals during stress tests
   * Don't disable thermal throttling permanently
   * Use gaming profiles only during actual gaming

**Apps for Performance:**

* [Performance & Gaming Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance.md)
* [Battery Management Tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance.md)

**Storage Optimization:**

1. **Trim/FSTRIM**
   * Most modern ROMs do this automatically
   * Can manually trigger via root apps

2. **I/O Scheduler**
   * Modern blk-mq kernels expose options such as `mq-deadline`, `kyber`, `bfq`, or `none`
   * Device and kernel dependent

**Warning:** Performance tuning can affect stability and battery life. Test changes thoroughly and revert if issues occur.

***

## App Detection and Compatibility

### Banking Apps Detecting Root

Read the app's supported-device policy and check whether it fails with optional modules disabled. Root detection is separate from Play Integrity; follow [the diagnostic section](#play-integrity-and-banking-apps) instead of installing a bundle of hiding modules.

Avoid repeatedly clearing banking-app data: this can remove device registration and require reactivation. Work profiles do not hide the device's hardware state. For essential access, use an unmodified supported phone or an official web-banking option.

***

### Apps Crashing After Root

**Common causes:**

| Cause                              | Solution                                                                                    |
| :--------------------------------- | :------------------------------------------------------------------------------------------ |
| Module or Zygisk hook conflict     | Reboot with modules disabled first, then re-enable one at a time to isolate the culprit     |
| Root or mount detection            | Configure Magisk DenyList, KernelSU App Profile umount, or APatch exclusion for the app     |
| Modified system or SELinux state   | Remove offending system overlays or restore unmodified stock partitions                     |
| Attestation / Play Integrity check | Diagnose separately via [Play Integrity and Banking Apps](#play-integrity-and-banking-apps) |

**Diagnostic:**

```bash
# Check app crash logs
adb logcat | grep "FATAL EXCEPTION"

# Check module logs
su -c "logcat -d | grep -F com.example.app"
```

***

### Netflix/Streaming Apps Issues

Check Play Protect certification, app support, Widevine provisioning/security level and the actual playback error separately. Root hiding and Play Integrity modules do not restore DRM keys or guarantee HD playback.

Use supported, up-to-date app releases. Do not downgrade to arbitrary APKs as a generic fix. If DRM provisioning was affected by unlocking, consult the manufacturer or restore supported stock firmware; some device-specific changes are irreversible.

***

## Logs and Diagnostics

### Collecting Logs for Help

Use the root manager's built-in log export or bugreport function first. Magisk log paths vary; `/cache/magisk.log` is not a reliable universal location.

```bash
# Finite capture of available Android log buffers
adb logcat -b all -d > logcat.txt
# Quote the filter so the host shell does not expand it
adb logcat -d '*:E' > errors.txt
# Kernel log, only if root is authorized and kernel policy permits
adb shell su -c dmesg > kernel.log
# Comprehensive report; can contain sensitive personal information
adb bugreport bugreport.zip
```

If the phone cannot boot or ADB was not authorized, these commands may not work. Compatible recovery or a privileged shell may expose previous-boot crash data in `/sys/fs/pstore`; availability depends on kernel configuration. Do not wipe the phone just to collect logs.

Record the time of failure, reproduction steps, exact build, kernel, root manager version and module list. Redact serial numbers, account details, tokens, network identifiers and personal app content before sharing. Inspect bugreports locally and share only relevant extracts when possible.

***

## When to Give Up and Restore

**Consider unrooting if:**

* Critical apps won't work despite all efforts
* Unstable after multiple fix attempts
* Can't pass security checks needed for work
* More hassle than benefit

**Clean unroot procedure:**

1. **Backup data**
   * Copy important files
   * Export app data
   * Note customizations

2. **Uninstall root**
   * Magisk → Uninstall → Complete Uninstall
   * Or flash stock boot image

3. **Restore firmware if needed**
   * A factory reset alone does not remove patched boot images
   * Wipe data only if the documented restoration process requires it

4. **Relock only if explicitly supported**
   ```bash
   # Do not run a generic relock command.
   # Restore and boot a fully manufacturer-signed firmware set first.
   # Follow the exact model's relock procedure; expect data loss.
   ```

If you unroot because of banking, payment, or workplace MDM policies, see [Non-Root Alternatives](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/non-root-alternatives.md) for ADB, Shizuku, DNS ad blocking, and debloating tools that work on a locked stock device.

***

## Getting Help

### How to Ask for Help

When asking for help in forums or communities, provide complete information:

**Essential Information:**

```
Device: [Model name and number]
Firmware: [Android version, build number, security patch]
Bootloader: [Unlocked/Locked]
Root Method: [Framework/fork, exact manager version, installation mode]
Kernel/Slot: [Kernel release/KMI, active slot if known]
Modules: [Module list and most recent change]
Recovery: [TWRP/OrangeFox/Stock]

Problem: [Detailed description of what happened]
Steps Taken: [What you've already tried]
Error Messages: [Exact error text or screenshots]
Logs: [Attach logcat, dmesg if available]
```

**Good Example:**

```
Device: OnePlus 12 CPH2581
Firmware: OxygenOS 16.0.0.402 (Android 16)
Bootloader: Unlocked
Root: KernelSU Next (LKM via init_boot)
Recovery: Stock

Problem: Device bootloops after installing audio module
Steps Taken: Booted Safe Mode to disable modules, confirmed clean boot
Error: Stuck on boot animation when module is enabled
```

### Where to Get Help

**XDA Forums**

* Device-specific forums, ROM and kernel threads: [xdaforums.com](https://xdaforums.com/)

**Reddit Communities**

* [r/AndroidRoot](https://reddit.com/r/AndroidRoot)
* [r/Magisk](https://reddit.com/r/Magisk)
* [r/LineageOS](https://reddit.com/r/LineageOS)
* [r/Awesome\_Android\_Root](https://reddit.com/r/Awesome_Android_Root)

**GitHub Issues (Upstream Bugs Only)**

* Magisk: [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24
* KernelSU: [tiann/KernelSU](https://github.com/tiann/KernelSU) ⭐ 21,308 | 🐛 81 | 🌐 Kotlin | 📅 2026-12-02
* APatch: [bmax121/APatch](https://github.com/bmax121/APatch) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02

### Best Practices

**Before Posting:**

1. Search existing threads for your issue
2. Read device-specific guides
3. Check recent posts for similar problems
4. Gather relevant logs and redact personal data, serial numbers, tokens and key material

**When Posting:**

1. Use descriptive titles
2. Post in correct section/forum
3. Attach logs as files (not inline text)
4. Include screenshots when relevant
5. Be patient and respectful

**After Getting Help:**

1. Follow up with results
2. Mark solutions that worked
3. Help others with similar issues
4. Contribute back to community

***

## Additional Resources

### Quick Links

**Essential Guides:**

* [Complete Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)
* [Bootloader Unlock](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md)
* [Custom Recovery Installation](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-install-custom-recovery.md)
* [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md)
* [Root Without Unlocking the Bootloader (DirtyFrag and GhostLock)](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md)

**Device Guides:**

* [Pixel](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-pixel-phone.md)
* [Samsung](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-samsung-phone.md)
* [Xiaomi](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-xiaomi-phone.md)
* [OnePlus](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-oneplus-phone.md)
* [Nothing](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-nothing-phone.md)
* [Motorola](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-motorola-phone.md)

**Root Apps:**

* [Essential Root Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)
* [Ad Blockers](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking.md)
* [Backup Tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/backup.md)

**General Resources:**

* [Non-Root Alternatives](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/non-root-alternatives.md)
* [FAQ](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md)
* [Contributing](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/contributing.md)
* [About](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/about.md)

***

**Need more help?** Visit our [FAQ page](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md) for conceptual questions or join our [community discussions](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/resources.md).

# Temporary Root

DirtyFrag and GhostLock can provide temporary root on specific vulnerable Android builds while the bootloader stays locked. Neither works on every device, and a full reboot ends the active root session. This page is the installation and usage guide; the [temporary-root solutions page](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/temporary-root-solutions.md) is the project directory that compares temporary root with MediaTek and Samsung boot-chain research tools.

> \[!CAUTION]
> Back up your data and check recovery options first. An exploit, incompatible module or failed recovery can cause crashes, bootloops or data loss. Do not downgrade or skip security updates just to keep root.

> \[!TIP]
> Our sister project [Awesome Temporary Root](https://awesome-temporary-root.pages.dev/) ([GitHub](https://github.com/fynks/awesome-temporary-root) ⭐ 268 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-02) maintains device/build lists, tool links and module reports. Use it alongside the loader's own instructions.

## On this page {#table-of-contents}

* [DirtyFrag and GhostLock](#how-the-temporary-root-tools-actually-work)
* [Check your device](#match-the-exact-target)
* [Find device and tool information](#all-apps-and-projects-for-ghostlock)
* [Run a session safely](#run-a-session-safely)
* [Modules and managers](#modules-and-managers)
* [If a run fails](#if-a-run-fails)
* [Temporary root vs normal root](#ghostlock-vs-normal-rooting-magisk-kernelsu-apatch)
* [FAQ](#faq)

## What is temporary root? {#what-is-ghostlock-in-plain-english}

A temporary-root tool uses a vulnerability to grant root for the current boot without flashing a boot image. Some tools set up a KernelSU-compatible manager for root apps and modules; others provide only a root shell. Shizuku or ADB may help run a tool, but shell access is not root by itself.

## DirtyFrag and GhostLock {#how-the-temporary-root-tools-actually-work}

* **DirtyFrag** needs a vulnerable kernel. Tools that load KernelSU also need a compatible kernel module.
* **GhostLock** needs a loader matched to the device and kernel. Its exploit is a race, so a failed attempt can reboot the device.

Choose a tool that supports your device and firmware or kernel profile under its documented rules; a matching Android version alone is not enough. A compatibility check is useful, but passing it does not guarantee a successful root session.

<details>
<summary id="research-foundations-supporting-projects">Technical details and sources</summary>

DirtyFrag ([CVE-2026-43284](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/43xxx/CVE-2026-43284.json) ⭐ 3,354 | 🐛 52 | 📅 2026-12-02) uses a page-cache write. GhostLock ([CVE-2026-43499](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/43xxx/CVE-2026-43499.json) ⭐ 3,354 | 🐛 52 | 📅 2026-12-02) uses a futex priority-inheritance race. Kernel configuration, vendor backports and device-specific profiles affect both methods. See the [sister project's overview](https://awesome-temporary-root.pages.dev/guide/#what-is-temporary-root) for more details.

</details>

## What temporary root can do {#what-ghostlock-root-can-do}

* Grant root to approved apps when the loader provides a compatible manager.
* Run some compatible modules during the session.
* Be run again after a full reboot if the exact build is still supported.

## What temporary root cannot do {#what-ghostlock-root-cannot-do}

* Unlock the bootloader or allow unsigned custom ROMs, recoveries or kernels to be flashed.
* Guarantee that banking apps, Play Integrity or Knox services will work.
* Undo files, apps or settings changed during the session just by rebooting.

> \[!WARNING]
> **Temporary does not mean harmless.** The exploit grants full root: anything root can change during the session - files, apps, settings, security state - can persist after the session ends. A reboot only ends the root access, not the changes made while it was active.

## Soft reboot vs full reboot

A **full reboot** ends the active root session. Disable any loader's start-on-boot option first if you do not want it to run the exploit again. Files and settings changed while rooted may remain.

A **soft reboot** restarts Android without normally restarting the kernel, so it usually keeps a late-loaded root session. Some tools can fail or trigger a full reboot; follow the loader's instructions.

## Check your device {#match-the-exact-target}

Record your model, firmware build and full kernel release, then compare them with the loader's support rules. Some tools match an exact build; others use a documented kernel profile. **Settings > About phone** shows the model and build; a terminal or ADB can show the kernel. An update can change support, so check again before running a tool after an OTA.

<details>
<summary>Find the exact details with ADB</summary>

```bash
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop ro.build.display.id
adb shell getprop ro.build.version.release
adb shell uname -r
```

Save the output before starting. A kernel-interface label such as `android14-6.1` does not necessarily mean the phone runs Android 14.

</details>

## Find device and tool information {#all-apps-and-projects-for-ghostlock}

Use the [project directory](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/temporary-root-solutions.md) to compare tool families, then the maintained sections of [Awesome Temporary Root](https://awesome-temporary-root.pages.dev/guide/) to find support information and the original loader instructions.

| Looking for             | Sister project sections                                                                                                                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Device support          | [All devices](https://awesome-temporary-root.pages.dev/guide/#supported-devices) · [Live upstream tables](https://awesome-temporary-root.pages.dev/guide/#live-upstream-tables)                                  |
| Samsung or Pixel        | [Samsung Galaxy](https://awesome-temporary-root.pages.dev/guide/#samsung-galaxy) · [Google Pixel](https://awesome-temporary-root.pages.dev/guide/#google-pixel)                                                  |
| OnePlus, OPPO or Realme | [OnePlus, OPPO and Realme](https://awesome-temporary-root.pages.dev/guide/#oneplus-oppo-and-realme)                                                                                                              |
| vivo or iQOO            | [vivo and iQOO](https://awesome-temporary-root.pages.dev/guide/#vivo-and-iqoo)                                                                                                                                   |
| Other manufacturers     | [Xiaomi, ASUS, Nothing and Honor](https://awesome-temporary-root.pages.dev/guide/#xiaomi-asus-nothing-and-honor) · [Amazon, NVIDIA and Meta](https://awesome-temporary-root.pages.dev/guide/#amazon-nvidia-meta) |
| Tools and modules       | [Tools and managers](https://awesome-temporary-root.pages.dev/guide/#tools-and-managers) · [Modules](https://awesome-temporary-root.pages.dev/guide/#modules)                                                    |
| Help                    | [Quick start](https://awesome-temporary-root.pages.dev/guide/#quick-start) · [Troubleshooting and FAQ](https://awesome-temporary-root.pages.dev/guide/#troubleshooting-and-faq)                                  |
| Contribute              | [Report a result](https://awesome-temporary-root.pages.dev/guide/#contributing-and-disclaimer) · [Sources](https://awesome-temporary-root.pages.dev/guide/#sources)                                              |

## Device support at a glance

Read the testing status as well as the model name. A tested build, an experimental run and a generated profile are not interchangeable. Confirm that your firmware and kernel match the loader's current requirements; do not force a similar but unsupported profile.

## Run a session safely

1. **Back up and plan recovery.** Know how to reach your device's recovery or service options before starting.
2. **Install the documented tool and dependencies.** Download from the project's own release page. Some loaders need Shizuku or ADB and a specific KernelSU-compatible manager; others provide a shell only.
3. **Run the tool for your exact target.** Follow its instructions and do not force an unsupported profile. Do not launch another attempt while one is still running; follow its retry instructions.
4. **Verify root before adding modules.** Use the loader or manager's check. If a tool provides `su`, you can also verify it with ADB below.
5. **Test modules one at a time.** Leave autorun off until you know they work, and keep the loader's module-disable option available if it has one.

<details>
<summary>Verify a manager-based session with ADB</summary>

```bash
adb shell su -c id
```

A successful result starts with `uid=0(root)`. A shell-only loader may use a different verification command; follow its documentation.

</details>

## Modules and managers

Use the manager named by your loader. A manager alone does not exploit the device, and not every module works with temporary root. See the [module reports](https://awesome-temporary-root.pages.dev/guide/#modules), but treat them as device-specific rather than guarantees.

> \[!CAUTION]
> Do not use a manager's install, flash or patch-boot-image action on a locked device. Writing a modified protected image can make it unbootable.

<details>
<summary>Why some modules do not work</summary>

A late-loaded KernelSU session starts after Android has booted, so modules that depend on early-boot stages may not run correctly. A compatible manager also needs the `ksud` binary expected by its loader; some loaders require it to be packaged as `libksud.so`.

</details>

## If a run fails

* **Unsupported or not vulnerable:** stop and recheck the exact build. Do not downgrade firmware to force support.
* **Panic or reboot:** let the device start normally and follow the loader's retry instructions. A failed run is not proof that another attempt is safe in the same boot.
* **Success reported but no root:** check that the named manager is installed and follow the tool's troubleshooting instructions.
* **Bootloop after a module:** full reboot, disable loader autorun and use its module-disable option if available. Use safe mode if needed; if the device cannot start, follow its recovery instructions or seek service support. Do not delete `/data/adb`; it contains ADB keys and other data and does not stop active root.

## Temporary root vs normal root {#ghostlock-vs-normal-rooting-magisk-kernelsu-apatch}

Temporary root is an access method, not a separate root framework. Some loaders use KernelSU for the session.

|             | Normal Magisk, KernelSU or APatch install | DirtyFrag or GhostLock                                           |
| ----------- | ----------------------------------------- | ---------------------------------------------------------------- |
| Bootloader  | Normally unlocked                         | Can stay locked on supported builds                              |
| Setup       | Patch and flash the appropriate image     | Run a matching loader; no boot-image flash                       |
| Full reboot | Root normally returns                     | Active root ends; a loader can re-run it                         |
| Modules     | Depend on the framework and device        | Compatible session modules only; some loaders offer a shell only |
| Updates     | May need a new patched image              | May patch the vulnerability or break the loader                  |

## Safety and security {#is-it-safe-risks-and-common-sense}

Use tools only on devices you own or are authorized to modify. Check the project's release and recovery instructions, and verify published hashes or signatures when available. A locked bootloader does not guarantee fuse behavior, app compatibility or protection from a bad root module.

## FAQ

**Can I keep temporary root after an update?**

Maybe. An OTA can patch the vulnerability or change the kernel profile. Check the loader's support list before updating and again before running it.

**How do I stop temporary root?**

Disable any automatic re-run in the loader, then perform a full reboot. Review and undo any files or settings changed during the session separately.

**Do I need a computer?**

It depends on the loader. Some work on-device; others need ADB, Shizuku or an initial computer setup.

**Will banking apps or Knox work?**

There is no guarantee. Results depend on the device, modifications and each app's checks.

## Related pages

* [Awesome Temporary Root](https://awesome-temporary-root.pages.dev/) ([GitHub](https://github.com/fynks/awesome-temporary-root) ⭐ 268 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-02) - maintained support information and module reports
* [Temporary-root project directory](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/temporary-root-solutions.md) - project comparison and separately categorized bootloader research
* [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) - compare standard root installations
* [Legal & Safety](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/legal-disclaimer.md) · [Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)

[↑ Back to top](#table-of-contents)

# Non-Root Alternatives

Rooting is not always possible or worth the tradeoffs. Locked bootloaders, warranty terms, banking apps, work profiles, and Play Integrity checks all argue against it. Current Android versions expose many system functions without root, and actively maintained tools cover the most common root use cases: debloating, ad blocking, app control, automation, and backups.

Staying unrooted also keeps Play Integrity in its strongest state, which banking, payment, and tap-to-pay apps rely on.

## Quick Assessment

**Common reasons to stay non-root:**

* Locked bootloader (US Samsung, carrier devices)
* Warranty concerns
* Banking and payment apps
* Work devices with MDM
* Security concerns

## Foundation Technologies

### 1. ADB (Android Debug Bridge)

**What:** Direct device control from a computer over USB or Wi-Fi.

**Setup:**

1. Install [Platform Tools](https://developer.android.com/studio/releases/platform-tools)
2. Enable Developer Options (tap Build Number 7 times)
3. Enable USB Debugging
4. Connect the device and authorize the computer

**Pros:**

* Full app control
* System settings access
* No permanent modifications

**Cons:**

* Requires a PC for initial setup
* Command line knowledge needed
* Limited to user-space access

### 2. Wireless Debugging (Android 11+)

**What:** Cable-free ADB access.

**Setup:**

1. Developer Options → Wireless Debugging
2. Pair with a QR code or pairing code: `adb pair [IP]:[PORT]`
3. Connect: `adb connect [IP]:[PORT]`

**Pros:**

* No cable needed
* Starts Shizuku without a PC
* Pairing persists across reboots

**Cons:**

* Android 11+ only
* Same Wi-Fi network required
* Re-pairing may be needed after network changes

### 3. Shizuku

**What:** A privileged process started with ADB or wireless debugging. Apps granted the Shizuku permission can call system APIs through it, with ADB-level privileges and no root.

**Setup:**

1. Install Shizuku from the [GitHub release](https://github.com/RikkaApps/Shizuku) ⭐ 35,353 | 🐛 561 | 🌐 Kotlin | 📅 2025-06-18 (most current) or Google Play
2. Android 11+: enable Wireless Debugging and start Shizuku from the app
3. Android 7-10: run the ADB start command shown in the app from a PC
4. Android 13+: enable auto-start on a trusted WLAN so the service restarts after reboot (current releases)

**Pros:**

* Works wirelessly after setup
* Powers many root-like apps
* Supports current Android releases

**Cons:**

* Initial setup required
* Stops after a reboot unless auto-start applies
* User-level access, not root
* Not all apps support it

**Note:** Several Shizuku versions now exist. The official RikkaApps app is the default choice, but its releases are infrequent and wireless debugging changes on recent Android versions can break it. Community forks add boot auto-start, watchdog restarts, and compatibility fixes. See the [Shizuku forks list](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/development.md) for all maintained options. Most forks keep the same API, so Shizuku-compatible apps work with them unchanged.

### 4. Dhizuku

**What:** A device-owner alternative to Shizuku by the Hail developer. It survives reboots without root and without wireless debugging.

**Catch:** Android only allows a device owner on a device with no accounts, so it suits freshly provisioned devices. Activation uses ADB once (`dpm set-device-owner`). Supported by Hail and a small set of apps.

[GitHub](https://github.com/iamr0s/Dhizuku) ⭐ 4,513 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-01

## Solutions by Need

### Debloating

#### Universal Android Debloater Next Generation

Cross-platform GUI (Windows, macOS, Linux) written in Rust that uses ADB to debloat non-rooted devices. Maintains curated package lists with safety ratings and supports reversible disable and per-user uninstall.

[GitHub](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) ⭐ 10,476 | 🐛 294 | 🌐 Rust | 📅 2026-12-01

**Pros:**

* Pre-configured safe lists
* Batch operations
* Reversible changes

**Cons:**

* Requires a PC
* Can break features if used carelessly

#### Canta

On-device debloater that uses Shizuku and the same Universal Debloat List as UAD-ng, so no PC is needed. Requires Android 9+.

[GitHub](https://github.com/samolego/Canta) ⭐ 8,016 | 🐛 42 | 🌐 Kotlin | 📅 2026-12-02 | [F-Droid](https://f-droid.org/packages/io.github.samolego.canta/)

**Note:** On Android 16+, use a maintained [Shizuku fork](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/development.md) if the official app fails to start Canta.

#### App Manager

Full package manager with Shizuku support: disable or uninstall system apps, block components, and manage permissions.

[GitHub](https://github.com/MuntashirAkon/AppManager) ⭐ 9,785 | 🐛 199 | 🌐 Java | 📅 2026-11-03

#### BakaBlocker

On-device debloater and background firewall that removes bloatware (`--user 0`) and restricts background app activity (`AppOps`) without root or a PC using its built-in Wireless Debugging Auto-Bridge. Requires Android 10+ (Android 11+ for PC-free setup).

[GitLab](https://gitlab.com/YKupriyanov/BakaBlocker) | [Codeberg](https://codeberg.org/11010001101001/BakaBlocker)

**Quick ADB alternative:**

```bash
# Disable an app (reversible)
adb shell pm disable-user --user 0 com.package.name

# Re-enable if needed
adb shell pm enable com.package.name
```

**Safety:** Always disable before uninstalling. Disabling critical apps can break the device, so change one app at a time.

### Ad Blocking

#### Method 1: Private DNS (simplest)

**Setup:** Settings → Network & internet → Private DNS → `dns.adguard.com` (or any DoT provider)

**Pros:**

* Zero setup
* System-wide
* No battery impact
* Does not use the VPN slot

**Cons:**

* Cannot block all ads
* No fine control
* Easily bypassed by apps with hardcoded DNS

#### Method 2: RethinkDNS

Local DNS filter (DoH, DoT, DNSCrypt), per-app firewall, and WireGuard proxifier in one FOSS app, with custom blocklists and per-app rules.

[GitHub](https://github.com/celzero/rethink-app) ⭐ 6,024 | 🐛 668 | 🌐 Kotlin | 📅 2026-12-01 | [F-Droid](https://f-droid.org/packages/com.celzero.bravedns/)

#### Method 3: PersonalDNSFilter

Lightweight local DNS-based blocker using host lists. Filtering runs fully on the device with no data sent anywhere.

[GitHub](https://github.com/IngoZenz/personaldnsfilter) ⭐ 963 | 🐛 68 | 🌐 Java | 📅 2026-11-28 | [F-Droid](https://f-droid.org/en/packages/dnsfilter.android/)

#### Method 4: AdGuard for Android

Commercial app with local VPN filtering, custom filters, and per-app rules. Requires Android 9+.

[GitHub](https://github.com/AdguardTeam/AdguardForAndroid) ⭐ 1,981 | 🐛 237 | 📅 2026-11-24

#### Method 5: Browser-based

Firefox for Android supports the full uBlock Origin extension, which gives desktop-level blocking with custom filters.

* [Firefox for Android](https://www.mozilla.org/en-US/firefox/android/)
* [uBlock Origin on AMO](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/)

#### Method 6: Patched apps (ReVanced, Morphe)

ReVanced patches YouTube and other apps to remove ads and add features. Non-root builds need [GmsCore](https://github.com/ReVanced/GmsCore) ⭐ 4,837 | 🐛 38 | 🌐 Java | 📅 2026-07-04 for Google sign-in. [Morphe](https://morphe.software) is a newer patcher from former ReVanced Extended contributors with its own MicroG-RE fork.

**Limits to accept:**

* VPN-based methods occupy the single VPN slot and cannot run alongside another VPN
* First-party ads (for example YouTube in-app ads) need app-specific patches
* System-wide hosts-file blocking still requires root

### Firewall and Network Control

#### RethinkDNS

Per-app firewall with connection logging, DNS filtering, and optional WireGuard tunnels.

#### NetGuard

Per-app internet blocking on Wi-Fi and mobile data with traffic logging. Free, no root required.

[GitHub](https://github.com/M66B/NetGuard) ⭐ 4,052 | 🐛 1 | 🌐 Java | 📅 2026-08-01

#### TrackerControl

Monitors and blocks trackers per app using the Disconnect list, DuckDuckGo Tracker Radar, and an in-house list built from analyzing about two million apps. Can also detect tracker libraries inside app code.

[GitHub](https://github.com/TrackerControl/tracker-control-android) ⭐ 2,775 | 🐛 11 | 🌐 Java | 📅 2026-12-01 | [F-Droid](https://f-droid.org/packages/net.kollnig.missioncontrol.fdroid/)

**Note:** All three use the local VPN API, so only one can run at a time, and fully blocking system apps remains limited without root.

### App Management and Freezing

#### App Manager with Shizuku

* Component blocking (activities, services, receivers)
* Permission and App Ops management
* Batch operations
* APK extraction and ADB backup support (v4.1+)

Free with an optional premium tier.

#### Hail

Freezes apps by disabling, hiding, or suspending them, which cuts background activity and saves battery. Works with Shizuku, Dhizuku, device owner, or root.

[GitHub](https://github.com/aistra0528/Hail) ⭐ 7,586 | 🐛 183 | 🌐 Kotlin | 📅 2026-11-26 | [F-Droid](https://f-droid.org/packages/com.aistra.hail/)

**Built-in options:** Settings → Apps can disable user apps, and Android 11+ auto-revokes permissions for apps not used in months.

### App Isolation and Cloning

Android work profiles run a second, isolated profile on the same device. Apps installed there cannot read main-profile contacts, files, or accounts, and can be frozen when not in use.

* **[Island](https://github.com/oasisfeng/island) ⭐ 4,019 | 🐛 754 | 🌐 Java | 📅 2025-04-24** - Original work profile sandbox app
* **[Shelter](https://github.com/PeterCxy/Shelter) ⭐ 3,716 | 🐛 166 | 🌐 Java | 📅 2026-09-27** - FOSS work profile manager. In maintenance mode, still adapted to new Android versions. [F-Droid](https://f-droid.org/packages/net.typeblog.shelter/)
* **[Insular](https://f-droid.org/en/packages/com.oasisfeng.island.fdroid/)** - F-Droid build of Island

**Caveats:** isolated apps cannot access main-profile data, and banking or device-admin apps may refuse to run inside a work profile. Some OEMs also offer native dual-app cloning.

### App Patching and Modding

#### LSPatch

Rootless Xposed framework that patches an APK to embed the Vector runtime, so modules run inside the patched app without root or Zygisk. Supports modern libxposed modules and legacy Xposed modules.

The original LSPosed/LSPatch repo was archived in December 2023. Use the maintained [JingMatrix/LSPatch](https://github.com/JingMatrix/LSPatch) ⭐ 4,490 | 🐛 15 | 🌐 Kotlin | 📅 2026-11-15 fork.

#### ReVanced Manager

Patches YouTube, YouTube Music, and other apps with community patches (ad removal, SponsorBlock, and more). Non-root installs need GmsCore for Google account sign-in.

[Manager](https://github.com/ReVanced/revanced-manager) ⭐ 30,309 | 🐛 238 | 🌐 Kotlin | 📅 2026-07-29 | [Download](https://revanced.app/download)

**Caveats:** patched apps must be re-patched after each update, carry a different signature from store builds, and some apps detect patched copies.

### Automation

#### Tasker (power users)

The most capable automation app with about 250 actions, a large plugin ecosystem, and intent handling. Paid, with a steep learning curve.

[Website](https://tasker.joaoapps.com/)

#### MacroDroid (beginners)

Wizard-based automation with about 80 triggers and 150 actions. Free tier allows five macros; a one-time purchase unlocks unlimited.

[Website](https://www.macrodroid.com/)

### Backup

#### Built-in and Google One

Android's system backup covers apps, settings, SMS, and call history on many devices (varies by OEM and Android version).

#### SMS Backup & Restore

Backs up SMS, MMS, and call logs to local storage or cloud drives (Google Drive, Dropbox, OneDrive) with scheduled backups. Free, actively maintained.

[Website](https://www.synctech.com.au/sms-backup-restore/)

#### Swift Backup

Backs up APKs, SMS, and call logs without root. Full app-data backup still requires root. Wi-Fi backup and restore with Shizuku works on Android 11+, and v5.1.0 adds Android 17 support.

[Website](https://swiftapps.org/)

#### App Manager

Extracts APKs from installed apps for archival or sideloading.

**Limit:** `adb backup` is deprecated and heavily restricted since Android 12, so there is no full no-root app-data backup.

### Privacy and Permissions

* **Built-in controls:** one-time permissions and auto-revoke for unused apps (Android 11+), photo picker (Android 14+), per-app permission settings
* **App Manager + Shizuku:** App Ops and permission control beyond the stock UI
* **TrackerControl:** identifies which trackers and companies each app contacts, with per-tracker blocking

### Utilities

* **[scrcpy](https://github.com/Genymobile/scrcpy) ⭐ 156,367 | 🐛 2,965 | 🌐 C | 📅 2026-12-01** - Mirrors and controls the device from a PC over USB or Wi-Fi with low latency. Nothing is installed on the phone.
* **[Termux](https://github.com/termux/termux-app) ⭐ 66,180 | 🐛 665 | 🌐 Java | 📅 2026-11-05** - Terminal emulator with a package ecosystem and SSH server. Install from [F-Droid](https://f-droid.org/en/packages/com.termux/); the Play Store build is deprecated. Termux:API adds device APIs.

### App Stores and Updates

* **[Obtainium](https://github.com/ImranR98/Obtainium) ⭐ 22,189 | 🐛 394 | 🌐 Dart | 📅 2026-11-23** - Automatically updates sideloaded apps from GitHub releases, websites, and other sources
* **[Neo Store](https://github.com/NeoApplications/Neo-Store) ⭐ 5,786 | 🐛 126 | 🌐 Kotlin | 📅 2026-10-23** - Modern F-Droid client
* **[Aurora Store](https://github.com/AuroraOSS/AuroraStore) ⭐ 101 | 🐛 4 | 🌐 Kotlin | 📅 2026-12-01** - Unofficial Play Store client with anonymous account support. The shared anonymous account pool can be unavailable, so be ready to log in with a personal Google account as a fallback.
* **[F-Droid](https://f-droid.org/)** - FOSS app repository

### Customization

* **[Lawnchair](https://github.com/LawnchairLauncher/lawnchair) ⭐ 14,070 | 🐛 852 | 🌐 Java | 📅 2026-12-01** - Pixel-style launcher with icon packs, icon shaping, and Material You theming
* **[Material Files](https://github.com/zhanghai/MaterialFiles) ⭐ 9,605 | 🐛 632 | 🌐 Kotlin | 📅 2026-10-15** - File manager with archive, SMB, and SFTP support
* **[HeliBoard](https://github.com/HeliBorg/HeliBoard) ⭐ 6,731 | 🐛 900 | 🌐 Kotlin | 📅 2026-11-15** and **[FlorisBoard](https://github.com/florisboard/florisboard) ⭐ 8,817 | 🐛 476 | 🌐 Kotlin | 📅 2026-11-18** - Open-source keyboards
* KWGT and KLWP widgets (paid)
* Android 14+ supports system-wide icon packs and fonts via Settings on supported devices

**Limit:** System-wide overlay theming and boot animations still require root.

## Non-Root Toolkit

1. **Shizuku** - Foundation for ADB-level privileges without a PC
2. **App Manager** - Complete app control
3. **UAD-ng or Canta** - Debloating
4. **RethinkDNS** - DNS ad blocking and firewall
5. **Hail** - Freezing background apps
6. **Shelter or Insular** - App isolation
7. **MacroDroid or Tasker** - Automation
8. **SMS Backup & Restore** - Message backups

## Key ADB Commands

```bash
# Disable an app (reversible)
adb shell pm disable-user --user 0 [package]

# Re-enable a disabled app
adb shell pm enable [package]

# Uninstall for the current user (system apps return after factory reset)
adb shell pm uninstall --user 0 [package]

# Restore a system app uninstalled for the current user
adb shell cmd package install-existing [package]

# Grant a runtime permission
adb shell pm grant [package] [permission]

# Force stop
adb shell am force-stop [package]

# Restrict background activity
adb shell cmd appops set [package] RUN_ANY_IN_BACKGROUND ignore
```

## Limitations

**Still requires root:**

* Magisk, KernelSU, or APatch modules
* System partition or boot image modification
* System-wide LSPosed/Xposed modules (LSPatch only patches individual apps)
* Custom kernels and CPU tuning
* System-wide hosts-file ad blocking
* Full app-data backup
* Deep battery hibernation and kernel-level controls

## Decision Guide

### Stay Non-Root If:

* Banking or payment apps are essential
* Work device or MDM present
* Warranty matters
* Play Integrity must stay untouched
* You are not comfortable with the risk

### Consider Root If:

* You need systemless mods
* You want system-wide LSPosed modules
* You require kernel control
* You need system-wide hosts-file ad blocking
* Full app-data backup is essential

## Quick Start Guide

1. Enable Developer Options (tap Build Number 7 times)
2. Install Platform Tools on your PC
3. Enable USB Debugging and Wireless Debugging
4. Install Shizuku and start it (wireless debugging on Android 11+, trusted-WLAN auto-start on Android 13+)
5. Install App Manager and grant it Shizuku access
6. Set Private DNS for ad blocking (for example `dns.adguard.com`)
7. Debloat carefully with UAD-ng or Canta

## Pro Tips

* Combine methods for better coverage (Private DNS plus browser blocking)
* Always disable apps before uninstalling them
* Keep Platform Tools handy for emergencies
* Document changes so they can be reversed
* Test one change at a time
* Back up before major changes

## Resources

* [UAD-ng Wiki](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/wiki) ⭐ 10,476 | 🐛 294 | 🌐 Rust | 📅 2026-12-01
* [Platform Tools](https://developer.android.com/studio/releases/platform-tools)
* [ADB Command Reference](https://developer.android.com/studio/command-line/adb)
* [Shizuku Documentation](https://shizuku.rikka.app/)

# docs/apps-and-modules/index.md

<div align="center" class="apps-intro">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="/images/logo.svg">
  <source media="(prefers-color-scheme: dark)" srcset="/images/logo_dark.svg">
  <img src="/images/logo.svg" alt="Awesome Android Root Logo" width="120" height="120" />
</picture>

# Best Android Root Apps & Modules

<p class="apps-lede">Explore 800+ Android apps and modules, including root tools and framework-specific modules. Browse by task, then check compatibility, license and official source before installing.</p>

<div class="quick-nav">

[Browse by Category](#browse-by-category)  •  [Starter Kit](#starter-kit-must-have-apps)  •  [Glossary](#glossary)  •  [Safety](#safety-legal)

</div>
</div>

> \[!TIP]
> **New to rooting?** Start with the [Complete Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) before exploring the
> lists below. For privacy-friendly installs, use the F-Droid ecosystem: install
> [Droid-ify](https://github.com/Droid-ify/client/releases) ⭐ 7,843 | 🐛 209 | 🌐 Kotlin | 📅 2026-11-22 (modern F-Droid client) and enable the
> [IzzyOnDroid](https://apt.izzysoft.de/fdroid/) repo for many additional packages.

> \[!NOTE]
> Every entry links to its **Source Code** page (GitHub/GitLab etc.) for `FOSS` apps, otherwise to its
> **Google Play Store** listing. The inline badges identify framework and licensing metadata: `[M]` Magisk,
> `[K]` KernelSU, `[A]` APatch, `[LSP]` LSPosed, `FOSS`, and ⭐ featured entries.

***

## Browse by Category

Apps and modules are grouped by **what you want to accomplish**, not by whether they are apps or modules. Each category combines root apps, Magisk modules, KernelSU modules, APatch modules and LSPosed modules for that topic.

| Category                                                                                                                                | What you will find                                                                     |
| :-------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------- |
| [Root Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md)      | Root managers, module managers, temporary root, LSPosed, Zygisk and root-hiding tools. |
| [System](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/system.md)                        | Systemless tweaks, boot and startup tools, permissions, AppOps and package management. |
| [Performance & Battery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance.md)    | Kernel, CPU, memory, battery, charging and process-management tools.                   |
| [Privacy](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/privacy.md)                      | Privacy controls, app isolation, location tools and device-ID management.              |
| [Security](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/security.md)                    | Firewalls, security utilities and tools for inspecting rooted devices.                 |
| [Ad Blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking.md)              | Hosts-based blockers, DNS filtering and anti-tracking modules.                         |
| [App Modifications](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/app-modifications.md)  | App patchers, media, browser, social and LSPosed modifications.                        |
| [Debloating](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/debloating.md)                | Tools for safely reviewing, freezing and removing unwanted system apps.                |
| [File Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/file-management.md)      | Root file managers, cleaners, partition and storage tools.                             |
| [Backup & Restore](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/backup.md)              | App/data backup, migration and recovery utilities.                                     |
| [Customization](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/customization.md)          | Themes, fonts, launchers, display, navigation and status-bar changes.                  |
| [Audio](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/audio.md)                          | Audio effects, enhancement, routing and device-specific audio tools.                   |
| [Networking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/networking.md)                | VPN, proxy, DNS, Wi-Fi, Bluetooth and NFC utilities.                                   |
| [Gaming](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/gaming.md)                        | Gaming performance, FPS, input and device-tuning tools.                                |
| [Development & Automation](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/development.md) | Terminals, ADB, scripting, automation and Android development tools.                   |
| [General Utilities](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/utilities.md)          | Sync, power, sharing and practical root utilities.                                     |

> \[!TIP]
> Looking for tutorials instead of tools? Browse the [Rooting Guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) or the
> [General Guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/index.md).

***

## Starter Kit: Must have Apps

|                                                                                                                                      App                                                                                                                                      | Why it's essential                                       |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------- |
|           **[Magisk](https://github.com/topjohnwu/Magisk) ⭐ 64,477 \| 🐛 63 \| 🌐 Kotlin \| 📅 2026-11-24** <br><small> [Root Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md) </small>           | If you chose Magisk, this is your manager.               |
| **[App Manager](https://github.com/MuntashirAkon/AppManager) ⭐ 9,785 \| 🐛 199 \| 🌐 Java \| 📅 2026-11-03** <br><small> [System → App & Package Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/system.md) </small> | Inspect and manage apps with root privileges.            |
|                                        **[MiXplorer](https://mixplorer.com/)** <br><small> [File Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/file-management.md) </small>                                        | A powerful file manager with full root access.           |
|                                               **[AdAway](https://adaway.org/)** <br><small> [Ad Blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking.md) </small>                                               | Open-source system-wide ad blocker.                      |
|                       **[Droid-ify](https://f-droid.org/packages/com.looker.droidify)** <br><small> [System → App & Package Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/system.md) </small>                      | A modern F-Droid client for installing open-source apps. |

***

## Glossary

### Entry Tags

| Tag           | Meaning                                                  |
| :------------ | :------------------------------------------------------- |
| ⭐             | Community-recommended (most trusted/popular in category) |
| `FOSS`        | Free and Open Source Software (source code available)    |
| `Proprietary` | Closed-source software or unclear licensing              |

### Framework & Module Badges

| Badge   | Framework               | Requires                                                                                                                 |
| :------ | :---------------------- | :----------------------------------------------------------------------------------------------------------------------- |
| `[M]`   | Magisk Module           | [Magisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md)     |
| `[K]`   | KernelSU Module         | [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) |
| `[A]`   | APatch Module           | [APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md)     |
| `[LSP]` | LSPosed / Xposed Module | [LSPosed](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)   |

### Store & Source Icons

| Icon | Source                             |
| :--- | :--------------------------------- |
| 🌱   | Available on F-Droid / IzzyOnDroid |
| ▶️   | Available on Google Play Store     |

### Ordering of Entries

1. ⭐ (Community-recommended) entries first
2. Alphabetical order within each (sub-)category

<details>
<summary><b>Common Rooting Terms</b></summary>

* **Bootloader** - Low-level software that starts your OS (must be unlocked for root)
* **Temporary Root** - Root that exists in memory for the current boot only (e.g. GhostLock/CVE-2026-43499 tools); lost on reboot, no bootloader unlock needed
* **Recovery** - Special mode for system modifications (TWRP, CWM)
* **Systemless Root** - Root method that doesn't modify system partition
* **Zygisk** - Feature for advanced app hooking and hiding
* **DenyList** - Feature to hide root from specific apps
* **Play Integrity** - Google's security check (replacing SafetyNet)
* **Knox** - Samsung's security platform (trips when bootloader unlocked)

</details>

***

## Resources and Help

### Official Channels

| Platform         | Purpose                       | Link                                                                        |
| :--------------- | :---------------------------- | :-------------------------------------------------------------------------- |
| **Website**      | Browse apps, modules & guides | [awesome-android-root.xyz](https://awesome-android-root.xyz)                |
| **GitHub**       | Source, discussions & issues  | [GitHub Repo](https://github.com/awesome-android-root/awesome-android-root) |
| 𝕏 **X/Twitter** | Updates & news                | [@awsm\_and\_root](https://x.com/awsm_and_root)                             |

### Quick Help Paths

* First time here? Start at the [Introduction](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/rooting-guides) & the
  [4-Step Rooting Process](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/rooting-guides)
* Unsure about a term? Open the [Glossary](#glossary)
* Want tools? Jump to [Browse by Category](#browse-by-category)
* Need a walkthrough? Browse the [Rooting Guides Index](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)
* Common questions? Check the [FAQs](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md)
* Need fixes? See the [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)

### Contribute and Participate

* ⭐ Star the [repo](https://github.com/awesome-android-root/awesome-android-root) (boosts discovery)
* Report [issues](https://github.com/awesome-android-root/awesome-android-root/issues)
* Suggest new apps/modules
* Improve formatting / dead link cleanup

> Read the [Contributing Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/contributing.md) before major PRs.

***

## Safety & Legal

> \[!IMPORTANT]
> **Educational reference only. Proceed at your own risk.**
> Rooting can void warranty, break security (Knox/Integrity), and lock out banking/DRM apps. **Avoid
> proceeding** if this is a mission-critical device or if you lack a verified backup.

### Pre-Flash Checklist

* [ ] **Backups:** Full app data and internal storage images.
* [ ] **Firmware:** Matching factory boot/vbmeta images on hand.
* [ ] **Tools:** Latest `platform-tools` (ADB/Fastboot) installed.
* [ ] **Access:** Alternate path available (Custom Recovery or 2nd device).

### Risk Mitigation

* **Systemless First:** Favor Magisk/KernelSU over invasive system partition mods.
* **One at a Time:** Change one variable and test before moving to the next.
* **Clean Rollback:** Keep pristine copies of original `boot` and `vbmeta` images.
* **Module Safety:** Check "Open Issues" and avoid overlapping mods (e.g., multiple ad-blockers).

<div align="center">

*Respect licenses, ToS, and local laws. Do not use root to unlawfully bypass paid features. See the
[Legal Disclaimer](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/legal-disclaimer.md) for details.*

</div>

# Root Management

**Root management** covers everything you need to install, run and maintain root on your Android device:
root managers for **Magisk, KernelSU and APatch**, temporary root solutions for locked-bootloader devices,
module managers and metamodules, the **LSPosed/Xposed and Zygisk** frameworks, and the tools that keep root
hidden from apps (**Play Integrity, SUSFS**). Apps and modules live together here because they solve the same
problem - controlling root access.

> \[!TIP]
> New to rooting? Read the [Complete Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/rooting-guides) first, then come back for the tools.

## Root Managers

* **[⭐ Magisk](https://github.com/topjohnwu/Magisk) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24** - Provides systemless root access and module management. `FOSS`
* **[⭐ KernelSU](https://github.com/tiann/KernelSU) ⭐ 21,308 | 🐛 81 | 🌐 Kotlin | 📅 2026-12-02** - Provides kernel-based root access and module management. `FOSS`
* **[APatch](https://github.com/bmax121/APatch) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02** - Provides kernel-based root access with userspace and kernel module support. `FOSS`
* **[SukiSU Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) ⭐ 7,608 | 🐛 25 | 🌐 Kotlin | 📅 2026-11-17** - KernelSU fork formerly known as SukiSU-Ultra, with KPM support, a bundled mount engine, built-in NyaZygisk, SUSFS controls and a theme store. `FOSS`
* **[KernelSU-next](https://github.com/KernelSU-Next/KernelSU-Next) ⭐ 5,051 | 🐛 30 | 🌐 C | 📅 2026-12-02** - Provides kernel-based root access, module management and SUSFS LKM support. `FOSS`
* **[BakaSU](https://github.com/Baka-SU/BakaSU) ⭐ 2,343 | 🐛 13 | 🌐 Kotlin | 📅 2026-12-02** - Kernel-based root solution formerly known as ReSukiSU, with metamodule mounting, tracepoint, manual and SUSFS inline hook modes, and built-in SUSFS management. `FOSS`
* **[FolkPatch](https://github.com/LyraVoid/FolkPatch) ⭐ 1,353 | 🐛 53 | 🌐 Kotlin | 📅 2026-12-01** - Manages root access and modules using an APatch-based interface. `FOSS`
* **[MKSU](https://github.com/5ec1cff/KernelSU) ⭐ 684 | 🐛 3 | 🌐 Kotlin | 📅 2026-10-31** - KernelSU maintainer's research branches where Magic Mount and the no-mount and no-tmpfs options were developed; builds are research releases rather than versioned forks. `FOSS`
* **[RKSU](https://github.com/rksuorg/KernelSU) ⭐ 663 | 🐛 7 | 🌐 Kotlin | 📅 2026-11-28** - KernelSU fork that keeps non-GKI and GKI 1.0 support, with Magic Mount, manual hooks and spoofed-package manager builds. `FOSS`
* **[FinaSU](https://github.com/LyraVoid/FinaSU) ⭐ 418 | 🐛 22 | 🌐 Kotlin | 📅 2026-11-30** - KernelSU fork with the built-in FolkZygisk engine, a Sui Shizuku backend, Folk-Mount with an optional NoMount backend, kernel-level hiding and a theme store. `FOSS`
* **[QuestStack](https://github.com/starseed12345/QuestStack) ⭐ 241 | 🐛 2 | 🌐 C# | 📅 2026-08-28** - Desktop workflow for Windows, Linux and macOS that roots Meta Quest 1 and Quest 2 headsets through the GhostLock chain and the CVE-2021-1931 ABL/fastboot bug, with temporary boot of a vulnerable ABL, verified backups, A/B slot handling and bootloader unlocking. `FOSS`
* **[KOWSU](https://github.com/KOWX712/KernelSU) ⭐ 238 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-29** - KernelSU fork with a re-themed manager and wider translation coverage; its manager can also administrate BakaSU kernels. `FOSS`
* **[YukiSU](https://github.com/Rouyashiki/YukiSU) ⭐ 215 | 🐛 0 | 🌐 C++ | 📅 2026-12-01** - Kernel-based root solution forked from SukiSU-Ultra with the userspace manager rewritten in C++, external MetaModule lifecycle and script integration, app profiles and dynamic manager support. `FOSS`
* **[Aster](https://github.com/LyraVoid/Aster) ⭐ 119 | 🐛 5 | 🌐 Kotlin | 📅 2026-12-01** - Root manager built on KernelPatch and continuing the APatch capability chain, with APM and KPM modules, a module repository and protected runtime operations. `FOSS`
* **[SakiSU](https://github.com/XingChenRS/SakiSU) ⭐ 82 | 🐛 0 | 🌐 Kotlin | 📅 2026-08-13** - KernelSU downstream for vivo and iQOO devices that adapts one generic LKM's vermagic at runtime and removes conflicting vendor modules from `vendor_boot`. `FOSS`
* **[KazeSU](https://github.com/KazeSU/KazeSU) ⭐ 44 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-01** - Kernel-based root solution in the SukiSU lineage, with per-app profiles, KPM modules, a built-in Zygisk, SUSFS tooling, themes and a kernel extension center in the manager. Install only the release APK whose name ends in `-release.apk`; other builds are rejected as unofficial. `FOSS`
* **[XECKernel Ultra](https://github.com/byBOOK10086/XECKernelPro) ⭐ 31 | 🐛 6 | 🌐 Kotlin | 📅 2026-12-01** - KernelSU fork with its own manager, per-app profiles, hot-loadable `kernelsu.ko` per KMI, a late-load route that avoids flashing boot, module backup and restore, and SUSFS support in GKI builds. GKI 2.0 kernels 5.10 and newer; older kernels use the KernelPatch or Magisk mount route. `FOSS`

## Temporary Root (Locked Bootloader)

<details>

<summary><strong>What is temporary root?</strong></summary>

Exploits such as **DirtyFrag (CVE-2026-43284)** and **GhostLock (CVE-2026-43499)** can grant root in memory on specific vulnerable builds while the bootloader stays locked. A full reboot clears the active root session, but files and settings changed during it may remain. Kernel crashes and bootloops are possible; a locked bootloader or patch date does not guarantee device support, Knox behavior or Play Integrity.

<br>
</details>

* **[GhostLock](https://github.com/YuKongA/ghostlock-app) ⭐ 3,412 | 🐛 441 | 🌐 Kotlin | 📅 2026-12-01** - Uses GhostLock and device-specific profiles for temporary root and KernelSU; some profiles require Shizuku. `FOSS`
* **[⭐ Root My Galaxy](https://github.com/BuSung-dev/Root-My-Galaxy) ⭐ 1,705 | 🐛 690 | 🌐 Kotlin | 📅 2026-09-03** - Temporary root via GhostLock on supported Samsung Galaxy device and firmware combinations, with the bootloader locked. `FOSS`
* **[DirtyFrag](https://github.com/mitschud/DirtyFrag) ⭐ 1,626 | 🐛 15 | 🌐 Java | 📅 2026-11-17** - Ephemeral root exploit for CVE-2026-43284 that grants in-memory root via page-cache and can load KernelSU without bootloader unlock. `FOSS`
* **[DFRoot](https://github.com/diabl0w/DFRoot) ⭐ 1,215 | 🐛 5 | 🌐 C | 📅 2026-11-06** - Uses DirtyFrag to late-load a KernelSU-compatible module on vulnerable Android 12L+ arm64 builds without Shizuku; Samsung requires its named manager fork. `FOSS`
* **[Root My Pixel](https://github.com/alex193a/Root-My-Pixel) ⭐ 531 | 🐛 32 | 🌐 Kotlin | 📅 2026-09-13** - Uses Shizuku, GhostLock and the ReSukiSU manager on exact supported Pixel builds. Source has no project-wide license. `Proprietary`
* **[GhostLock OnePlus](https://github.com/JoinChang/ghostlock-oneplus) ⭐ 505 | 🐛 57 | 🌐 C | 📅 2026-09-17** - Uses ADB and device-specific GhostLock profiles for supported OnePlus, OPPO and Xiaomi builds. Upstream restricts use to authorized research and education; source has no project-wide license. `Proprietary`
* **[RootMyS24](https://github.com/NanoTurtle1145/root-my-s24) ⭐ 161 | 🐛 28 | 🌐 Kotlin | 📅 2026-12-01** - Uses Shizuku with GhostLock or a timer exploit on selected Galaxy builds. The app is GPL-3.0, but its payload build chain is not included in the repository. `Proprietary`
* **[RootMyVivo](https://github.com/zenyxx-xd/RootMyVivo) ⭐ 140 | 🐛 79 | 🌐 Kotlin | 📅 2026-11-29** - Uses Shizuku or ADB for temporary root on supported vivo and iQOO builds; it can enable TCP debugging. Source has no project-wide license. `Proprietary`
* **[GhostSam](https://github.com/snothin/GhostSam) ⭐ 109 | 🐛 14 | 🌐 C | 📅 2026-10-15** - Runs DirtyFrag or GhostLock with ADB on supported Samsung builds. The [MocLG fork](https://github.com/MocLG/GhostSam) ⭐ 2 | 🐛 0 | 🌐 C | 📅 2026-10-10 has its own device profiles. `FOSS`
* **[DirtyInit](https://github.com/combeng6th/DirtyInit) ⭐ 74 | 🐛 4 | 🌐 C | 📅 2026-12-02** - Uses DirtyFrag to provide restricted init-context root commands on vulnerable Samsung builds through ADB; it is not a general su installer. `Proprietary`
* **[Shark](https://github.com/Yunnijian/Shark-Releases) ⭐ 73 | 🐛 10 | 📅 2026-12-02** - Uses Shizuku or Stellar and a POSIX-timer exploit to load a KernelSU-compatible module on selected vulnerable OnePlus, OPPO, Realme and iQOO builds. Some bundled component licensing is unclear. `Proprietary`
* **[SamTimer (yoro1836)](https://github.com/yoro1836/SamTimer) ⭐ 62 | 🐛 15 | 🌐 C | 📅 2026-11-08** - One-tap CVE-2026-98260 timer exploit for tested Samsung builds that late-loads a KernelSU-Next module through Shizuku, with auto-root after reboot and a safe-boot switch. Root lasts until reboot. Source has no project-wide license. `Proprietary`
* **[SamTimer (RiosWesley)](https://github.com/RiosWesley/SamTimer) ⭐ 48 | 🐛 1 | 🌐 C | 📅 2026-11-04** - Galaxy S24 Ultra port of the CVE-2026-98260 timer exploit that late-loads a KDP-patched KernelSU 3.2.5 module through Shizuku. Root lasts until reboot, and a failed run can leave the device unstable until one. Source has no project-wide license. `Proprietary`
* **[GhostLock Galaxy](https://github.com/wxxsfxyzm/GhostLock-Galaxy) ⚠️ Archived** - Runs GhostLock using ADB or Shizuku on specific Galaxy Z Fold6 kernel builds. `FOSS`
* **[Anchor](https://github.com/byemaxx/ghostlock-anchor) ⭐ 37 | 🐛 8 | 🌐 C | 📅 2026-10-26** - Runs the ghostlock-oneplus chain through local ADB on supported builds for authorized research and education. Initial TCP ADB setup needs a computer and may expose a network debugging port. `Proprietary`
* **[Root My Device (tqmane)](https://github.com/tqmane/Root-My-Device) ⭐ 12 | 🐛 8 | 🌐 C | 📅 2026-10-22** - Provides separate Shizuku-based GhostLock apps for exact Nothing Phone (3a) and OnePlus Pad 3 builds. `FOSS`
* **[Pixel Timer](https://github.com/Sirpixelalittle/Pixel-Timer) ⭐ 9 | 🐛 0 | 🌐 C | 📅 2026-11-08** - Runs the CVE-2026-98260 timer exploit through Shizuku to late-load KernelSU Next on one tested Pixel 8 Pro build and kernel. Root lasts until reboot, and a failed run can leave the device unstable until one. Source has no project-wide license. `Proprietary`
* **[Root My Device (WitAqua)](https://github.com/WitAqua-tools/Root-My-Device) ⭐ 7 | 🐛 0 | 🌐 Kotlin | 📅 2026-09-26** - Downloads matched GhostLock payloads for supported Xiaomi and Meta Quest builds and loads KernelSU temporarily. `FOSS`
* **[ANB Root](https://github.com/Chuniex-0631/honor-anb-an00-root) ⭐ 6 | 🐛 1 | 🌐 Java | 📅 2026-11-11** - Uses Shizuku and GhostLock to load KernelSU on specific HONOR 80 Pro Flat builds. `FOSS`

> \[!TIP]
> Our sister project [Awesome Temporary Root](https://awesome-temporary-root.pages.dev/) ([GitHub](https://github.com/fynks/awesome-temporary-root) ⭐ 268 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-02) maintains device/build sections, tools and module reports. Also see [Root Without Unlocking the Bootloader](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md) and [Bootloader Mods & Temporary Root Solutions](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/temporary-root-solutions.md).

## Bootloop Protection

* **[AshReXcue - Bootloop Protector](https://github.com/RipperHybrid/AshLooper) ⭐ 224 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-05** - Prevents boot loops caused by problematic root modules. `FOSS` `[M]` `[K]` `[A]`
* **[YetAnotherBootloopProtector](https://github.com/Magisk-Modules-Alt-Repo/YetAnotherBootloopProtector) ⭐ 212 | 🐛 6 | 🌐 Shell | 📅 2026-09-06** - Monitors for boot loops and SystemUI failures and attempts recovery. `FOSS` `[M]` `[A]`

## LSPosed & Xposed

> \[!NOTE]
> LSPosed allows you to use Xposed modules, that can modify or extend the functionality of your Android system and apps.

* **[⭐ Vector](https://github.com/JingMatrix/Vector) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30** - Provides an LSPosed-based hooking framework with dynamic module loading. `FOSS` `[M]`
* **[Vector-SR](https://github.com/byemaxx/Vector-SR) ⭐ 104 | 🐛 2 | 🌐 Java | 📅 2026-11-12** - Improves soft-restart recovery for Vector's ART hooking framework under Magisk or KernelSU with Zygisk. Android 8.1 to 17. `FOSS` `[M]` `[K]`
* **[LSPosed](https://lsposed.zip)** - Actively maintained closed-source ART hooking framework supporting libxposed and legacy Xposed modules through Zygisk on Android 8.1 to 17. `Proprietary`

> \[!TIP]
> See our [LSPosed installation guide ↗](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md) for setup instructions.

## Metamodules

> \[!NOTE]
> **Metamodules** provides the core mounting infrastructure for the module system. Unlike regular modules that modify system files, metamodules control *how* regular modules are installed and mounted.

* **[Meta-hybrid\_mount](https://github.com/Hybrid-Mount/meta-hybrid_mount) ⭐ 1,904 | 🐛 3 | 🌐 Rust | 📅 2026-12-01** - Three-engine mount orchestration (OverlayFS + Magic Mount + Kasumi LKM) with conflict monitor, SolidJS WebUI, auto-fallback, and EROFS storage backend support. `FOSS` `[K]` `[A]`
* **[⭐ NoMount](https://github.com/maxsteeel/nomount) ⭐ 782 | 🐛 6 | 🌐 C | 📅 2026-12-02** - Mountless module injection: kernel VFS path redirection with per-app UID isolation and a WebUI, so injected files never appear in `/proc/mounts`. Needs kernel integration; prebuilt modules cover GKI kernels. `FOSS` `[K]` `[A]`
* **[Magic Mount Metamodule](https://github.com/Tools-cx-app/meta-magic_mount-rs) ⭐ 650 | 🐛 6 | 🌐 Rust | 📅 2026-12-02** - Mounts root modules using an MKSU-based Magic Mount implementation. `FOSS` `[M]` `[K]` `[A]`
* **[ZeroMount](https://github.com/Enginex0/zeromount) ⭐ 148 | 🐛 3 | 🌐 Rust | 📅 2026-04-15** - Mountless module loading with Kernel-level VFS path redirection & SUSFS integration, WebUI, bootloop guard, and strategy fallback. `FOSS` `[M]` `[K]` `[A]`
* **[OverlayFS Enhanced](https://github.com/RipperHybrid/meta-overlayfsx) ⭐ 47 | 🐛 1 | 🌐 JavaScript | 📅 2026-12-01** - Manages modules on an ext4 image overlay with a WebUI, mount inspector and conflict detection. `FOSS` `[K]`
* **[NoMount Suite](https://github.com/Bouteillepleine/NoMount-Suite) ⭐ 34 | 🐛 1 | 🌐 Rust | 📅 2026-11-27** - Mountless module loading on the Prism kernel VFS engine, RRO theme overlays included, classifying every file under `/data/adb/modules/` at boot and programming the kernel over netlink. Needs a custom kernel carrying the Prism driver; beta, and OnePlus/Oppo `my_*` partitions still take a visible bind mount. `FOSS` `[M]` `[K]` `[A]`

## Module Managers

* **[⭐ MMRL](https://github.com/MMRLApp/MMRL) ⭐ 2,287 | 🐛 11 | 🌐 Kotlin | 📅 2026-11-12** - Manages module repositories. `FOSS` `[M]` `[K]` `[A]` | [▶️](https://play.google.com/store/apps/details?id=com.dergoogler.mmrl)
* **[WebUI X Portable](https://github.com/MMRLApp/WebUI-X-Portable) ⭐ 722 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-29** - Runs module WebUIs outside a module manager, with a DOM inspector, network monitor, file editor and plugin support across KernelSU, Magisk, APatch and ADB setups. `FOSS`
* **[KPatch Next Module](https://github.com/KernelSU-Next/KPatch-Next-Module) ⭐ 541 | 🐛 9 | 🌐 JavaScript | 📅 2026-03-05** - Standalone implementation of KPM (KernelSU Patch Module) support for Magisk/KernelSU with WebUI. `FOSS` `[M]` `[K]` `[A]`
* **[Magisk Manager for Recovery Mode](https://github.com/Rikj000/Magisk-Manager-for-Recovery-Mode) ⭐ 289 | 🐛 0 | 🌐 Shell | 📅 2026-04-04** - Manages Magisk modules from a custom recovery terminal. `FOSS` `[M]`
* **[ScopeView](https://github.com/Xposed-Modules-Repo/io.github.zhongjitianqianguai.scopeview) ⭐ 63 | 🐛 0 | 📅 2026-11-23** - Shows which LSPosed modules target an app and updates installed modules individually or in batch. `Proprietary` `[LSP]`
* **[Modules Manager](https://github.com/rushiranpise/lsposed-modules-manager) ⭐ 30 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-07** - Finds, installs and updates Xposed/LSPosed modules. Declares itself as a self-scoped module for updates but does not hook apps. `FOSS` `[LSP]`
* **[LSP Store](https://github.com/Xposed-Modules-Repo/io.github.tophtab.lspstore) ⭐ 20 | 🐛 0 | 📅 2026-11-21** - Updater and browser for LSPosed modules. `Proprietary` `[LSP]`
* **[AROMA-Next-Installer](https://github.com/Miustone/AROMA-Next-Installer) ⭐ 6 | 🐛 0 | 🌐 C | 📅 2026-12-02** - Provides a touch installer and file manager for custom recovery, with templates for root modules. `FOSS`

## Root Detection & Testing

* **[⭐ Android-Native-Root-Detector](https://github.com/reveny/Android-Native-Root-Detector) ⭐ 1,436 | 🐛 18 | 🌐 Kotlin | 📅 2026-04-11** - Detects root on Android devices. `FOSS`
* **[Duck Detector](https://github.com/eltavine/Duck-Detector-Refactoring) ⭐ 1,409 | 🐛 10 | 🌐 Kotlin | 📅 2026-12-02** - Android environment integrity inspection tool for root, hook, bootloader, SELinux, virtualization, and attestation signals. `FOSS`
* **[MagiskDetection](https://github.com/apkunpacker/MagiskDetection) ⭐ 1,104 | 🐛 5 | 📅 2026-05-10** - Collects proof-of-concept apps for detecting root and Magisk. `Proprietary`
* **[Detection](https://github.com/rushiranpise/detection) ⭐ 790 | 🐛 0 | 📅 2026-08-08** - Lists Android apps and tools that test a device for root, Xposed/LSPosed modules, custom ROMs, unlocked bootloaders, SafetyNet and Play Integrity, with package names and versions. `Proprietary`
* **[Chunqiu Detector](https://github.com/mingzun09/Chunqiu-Detector-Problem-solution) ⭐ 619 | 🐛 0 | 🌐 HTML | 📅 2026-11-20** - Solutions, scripts, and modules for bypassing and troubleshooting Chunqiu Detector checks on rooted Android devices. `FOSS`
* **[Key Attestation](https://github.com/VisionR1/KeyAttestation) ⭐ 601 | 🐛 1 | 🌐 Java | 📅 2026-10-17** - Generates, saves, parses and verifies Android key and ID attestation certificate chains for self-testing and diagnostics. `FOSS`
* **[DirtySepolicy](https://github.com/LSPosed/DirtySepolicy) ⭐ 489 | 🐛 0 | 🌐 Java | 📅 2026-05-29** - Queries the device SELinux policy from an app zygote and reports the dirty rules injected by userspace root and hooking solutions. `FOSS`
* **[GarudaDefender](https://github.com/kikyps/GarudaDefender) ⭐ 425 | 🐛 2 | 📅 2026-10-15** - RASP sample that reports root, hooking, emulator, debugger and memory-patch signals, shipped as an APK to test the framework's detection. `Proprietary`
* **[Securify](https://github.com/RabehX/Securify) ⭐ 170 | 🐛 7 | 🌐 Kotlin | 📅 2026-11-23** - Checks root-related modifications and Play Integrity results. `FOSS`
* **[Demo](https://github.com/JingMatrix/Demo) ⭐ 125 | 🐛 6 | 🌐 C++ | 📅 2026-10-01** - Asks whether a library is injected into its address space, mounts are missing from its mount table, or a dirty SELinux policy is present; the detection target paired with NeoZygisk. `FOSS`
* **[Kknd Root Detector](https://github.com/juanma0511/Kknd_Root_Detector) ⭐ 121 | 🐛 6 | 🌐 Kotlin | 📅 2026-12-01** - Deep root, hook framework, SELinux and system integrity detection combining native C++ and Kotlin checks. `FOSS`
* **[FOSS Root Checker](https://github.com/Chill-Astro/FOSS-Root-Checker) ⭐ 106 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-23** - Root checker that shows the checks it runs, with an offline build that leaves out the update checker. `FOSS`
* **[PIF Detector](https://github.com/IR0NBYTE/playIntegrityFixDetector) ⭐ 86 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-20** - Detects modifications, bypasses or fixes applied to the Google Play Integrity API. `FOSS` `[M]` `[K]` `[A]`
* **[⭐ Duck Detector Fork](https://github.com/rrr333nnn333/Duck-Detector-Refactoring) ⚠️ Archived** - Checks Android devices for root, hooking, boot-state, attestation and virtualization signals. `FOSS`
* **[Android-Device-Trust](https://github.com/reveny/Android-Device-Trust) ⭐ 58 | 🐛 0 | 🌐 Python | 📅 2026-08-20** - Android device attestation and fingerprinting tool. `FOSS`
* **[Play Integrity Alert](https://github.com/Xiddoc/PlayIntegrityAlert) ⭐ 45 | 🐛 2 | 🌐 Kotlin | 📅 2026-07-02** - Notifies when an app calls the Play Integrity API. `FOSS` `[LSP]`
* **[ZygoteNextProbe](https://github.com/XiaoTong6666/ZygoteNextProbe) ⭐ 23 | 🐛 0 | 🌐 Kotlin | 📅 2026-09-21** - Research probe that checks whether Android 17's `zygote_next` native isolated services leak a global mount view - potentially exposing Magisk/Zygisk/LSPosed mounts to apps. `FOSS`
* **[TB Checker](https://play.google.com/store/apps/details?id=krypton.tbsafetychecker)** - Safety checker that reports root, hooking, Play Integrity and SafetyNet attestation results. `Proprietary`

## Root Hiding & Play Integrity

<details><summary><strong>What is Play Integrity?</strong></summary>

A Google API that lets apps verify a device is "genuine" - unmodified, Play-certified, and bootloader-locked. Apps use it to block rooted/modified devices. Verdicts: `MEETS_BASIC_INTEGRITY` < `MEETS_DEVICE_INTEGRITY` < `MEETS_STRONG_INTEGRITY`.

</details>

<details><summary><strong>Why hide root?</strong></summary>

Banking, payment, and some streaming/game apps detect root and refuse to run. Hiding root lets them work on a rooted device.

</details>

<details><summary><strong>What's realistic in 2026?</strong></summary>

Since Google's mid-2025 changes, `DEVICE_INTEGRITY` requires a **locked bootloader on Android 13+**, and `STRONG_INTEGRITY` needs an **unrevoked hardware keybox** (increasingly scarce). For most rooted users, passing `BASIC` + `DEVICE` integrity (via PIF + TrickyStore) is the practical ceiling - chasing `STRONG` is a deep, often futile rabbit hole.

</details>

* **[TrickyStore](https://github.com/5ec1cff/TrickyStore) ⭐ 6,527 | 🐛 8 | 📅 2025-11-30** - Modifies the certificate chain for Android key attestation (keybox-based). The original/reference module. `Proprietary` `[M]` `[K]`
* **[⭐ Shamiko](https://github.com/LSPosed/LSPosed.github.io/releases) ⭐ 6,382 | 🐛 0 | 🌐 HTML | 📅 2026-07-29** - Hides Magisk root from detection. `Proprietary` `[M]`
* **[Play Integrity Fork (PIF)](https://github.com/osm0sis/PlayIntegrityFork) ⭐ 4,746 | 🐛 0 | 🌐 Shell | 📅 2026-11-29** - Spoofs device properties to help obtain a Play Integrity device verdict; results depend on Google and the configured fingerprint. `FOSS` `[M]` `[A]`
* **[⭐ HMA-OSS](https://github.com/frknkrc44/HMA-OSS) ⭐ 4,387 | 🐛 7 | 🌐 Kotlin | 📅 2026-12-01** - FOSS rewrite of Hide My Applist; hides your app list, settings, and package installers. `FOSS` `[LSP]`
* **[Play Integrity Fix (inject)](https://github.com/KOWX712/PlayIntegrityFix) ⭐ 4,276 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-28** - Actively maintained fork using injected GMS/Play Store spoofing with a WebUI. `FOSS` `[M]`
* **[Tricky Addon – Update Target List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List) ⭐ 3,573 | 🐛 5 | 🌐 TypeScript | 📅 2026-12-01** - KSU WebUI to configure TrickyStore's `target.txt`. `FOSS` `[K]` `[A]`
* **[Integrity-Box](https://github.com/MeowDump/Integrity-Box) ⭐ 2,895 | 🐛 2 | 🌐 HTML | 📅 2026-12-01** - Combines Play Integrity fixes with keybox and target management, property spoofing and system environment cleanup in one module with a WebUI. `FOSS` `[M]` `[K]`
* **[⭐ TEESimulator](https://github.com/JingMatrix/TEESimulator) ⭐ 2,863 | 🐛 20 | 🌐 C++ | 📅 2026-12-01** - Provides a software KeyMint for selected apps and signs attestations using a user-supplied keybox. `FOSS` `[M]` `[K]` `[A]`
* **[Zygisk Assistant](https://github.com/snake-4/Zygisk-Assistant) ⭐ 2,692 | 🐛 19 | 🌐 C++ | 📅 2026-05-04** - Hides root on KernelSU, Magisk and APatch using Zygisk. `FOSS` `[M]` `[A]`
* **[TEESimulator-RS](https://github.com/Enginex0/TEESimulator-RS) ⭐ 2,096 | 🐛 40 | 🌐 Kotlin | 📅 2026-07-11** - Fork of TEESimulator with native Rust certificate generation, key persistence, and AOSP-compliant attestation behavior. `FOSS` `[M]` `[K]` `[A]`
* **[YuriKey](https://github.com/dpejoh/yurikey) ⭐ 1,993 | 🐛 2 | 🌐 JavaScript | 📅 2026-11-22** - Configures keybox-based attestation with Tricky Store or TEESimulator for Play Integrity. `FOSS` `[M]` `[K]` `[A]`
* **[TrickyStore OSS](https://github.com/beakthoven/TrickyStoreOSS) ⭐ 1,599 | 🐛 19 | 🌐 Kotlin | 📅 2026-12-01** - Modifies Android key attestations using an optional keybox and configurable target apps. `FOSS` `[M]` `[K]`
* **[Specter](https://github.com/dpejoh/specter) ⭐ 855 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-30** - Unified Play Integrity and root hiding stack for Android. Successor of Yurikey. `FOSS` `[M]` `[K]` `[A]`
* **[OhMyKeymint](https://github.com/qwq233/OhMyKeymint) ⭐ 803 | 🐛 4 | 🌐 Rust | 📅 2026-12-01** - Custom keystore implementation for Android Keystore Spoofer. `FOSS` `[M]` `[K]`
* **[PlaycurlNEXT](https://github.com/daboynb/playcurlNEXT) ⭐ 771 | 🐛 0 | 🌐 Shell | 📅 2026-01-23** - Downloads and refreshes fingerprints for a supported Play Integrity Fix module. `FOSS` `[M]` `[K]`
* **[Duck ToolBox](https://github.com/eltavine/Duck-ToolBox) ⭐ 517 | 🐛 17 | 🌐 Rust | 📅 2026-11-30** - Provides a WebUI for Tricky Store, TEESimulator and OhMyKeymint configuration, Remote Key Provisioning CSR creation and verification, and Qualcomm Keymaster device ID provisioning. `FOSS` `[M]` `[K]` `[A]`
* **[Sensitive Props](https://github.com/Pixel-Props/sensitive-props) ⭐ 423 | 🐛 0 | 🌐 Shell | 📅 2026-09-12** - Modifies system properties and applies device-specific fixes to bypass SafetyNet/Play Integrity. `FOSS` `[M]` `[A]`
* **[ReZygisk's Treat Wheel](https://github.com/PerformanC/Treat-Wheel-Zygisk) ⭐ 374 | 🐛 5 | 🌐 C | 📅 2026-11-12** - Hides Magisk and root traces for ReZygisk. `FOSS` `[M]` `[K]` `[A]`
* **[fgetpriority](https://github.com/aerath-stuff/fgetpriority) ⭐ 302 | 🐛 4 | 🌐 C | 📅 2026-11-18** - Filters getpriority calls to assist app-list hiding; requires a matching loadable kernel module. `FOSS`
* **[COPG-VD](https://github.com/VD171/COPG-VD) ⭐ 185 | 🐛 1 | 🌐 Shell | 📅 2026-12-01** - Global device fingerprint spoofing for Play Integrity across the whole device, including system apps, with per-app scope and a WebUI. `FOSS` `[M]` `[K]` `[A]`
* **[UID Filter](https://github.com/longze777/UID-) ⭐ 104 | 🐛 0 | 🌐 C++ | 📅 2026-10-17** - Filters getpriority UID checks for selected apps using Zygisk on arm64 Android 13+. `FOSS`
* **[DirtySepolicy Bypass](https://github.com/flipphoneguy/DirtySepolicy_Bypass) ⭐ 93 | 🐛 9 | 🌐 C++ | 📅 2026-06-19** - Bypasses new DirtySepolicy on rooted Android devices to keep apps working. `FOSS` `[M]` `[K]` `[A]`
* **[RKP Manufacturer Auto-Match](https://github.com/Najip/RKP-Mfr-Auto-Match) ⭐ 61 | 🐛 0 | 🌐 HTML | 📅 2026-12-02** - Matches manufacturer properties to the active RKP keybox at boot for supported keystore modules. `FOSS` `[M]` `[K]` `[A]`
* **[Komodo Build Props](https://github.com/Elcapitanoe/Komodo-Build-Prop#komodo-build-props) ⭐ 40 | 🐛 1 | 🌐 Python | 📅 2026-12-02** - Spoofs your device as a Pixel 9 Pro XL (komodo). `FOSS` `[M]` `[A]`
* **[AuditPatch](https://github.com/silvzr/AuditPatch) ⭐ 12 | 🐛 0 | 🌐 Shell | 📅 2026-05-04** - Hooks `logd` to replace sensitive SELinux contexts in the audit log, fixing AVC log leak detection without SUSFS or ZygiskNext. `Proprietary` `[M]` `[K]`
* **[KernelNoSu](https://github.com/fatalcoder524/kernelnosu) ⭐ 2 | 🐛 0 | 🌐 C++ | 📅 2025-07-23** - Replaces KernelSU's kprobe-based su compatibility with a stealth su binary. Needs a kernel carrying the KernelNoSU core\_hook patch. `FOSS` `[K]`
* **[Always Strong](https://gitlab.com/Evokerr/AlwaysStrong)** - Bundles TEESimulator-RS and PlayIntegrityFork into a single module for strong integrity on rooted devices. `FOSS` `[M]` `[K]` `[A]`

> \[!TIP]
> Combine these with a proper [Zygisk implementation](#zygisk) for best results.

> \[!NOTE]
> KernelSU hides earlier: unpermitted apps cannot see `su`, and SUSFS hides paths and mounts in the kernel. That is why the SUSFS tools below list `[K]` only.

***

## Susfs

<details><summary><strong>What is SUSFS?</strong></summary>

SUSFS (Systemless User Space File System) is a kernel-level module that allows root-hiding and system modifications without altering the system partition. It provides a stealthy environment for modules to operate, making it harder for apps to detect root or modifications.

</details>

* **[⭐ SUSFS for KernelSU](https://github.com/sidex15/susfs4ksu-module) ⭐ 2,823 | 🐛 4 | 🌐 HTML | 📅 2026-11-22** - Provides userspace controls and root hiding for SUSFS-patched KernelSU kernels. `FOSS` `[K]`
* **[susfs4ksu-lkm](https://github.com/inforcqb/susfs4ksu-for-lkm/) ⭐ 478 | 🐛 7 | 🌐 C | 📅 2026-12-02** - SUSFS ported to a loadable kernel module (LKM) for GKI/CFI devices, loaded via KernelSU ksud. `FOSS` `[K]`
* **[⭐ BRENE](https://github.com/rrr333nnn333/BRENE) ⭐ 458 | 🐛 6 | 🌐 Shell | 📅 2026-12-02** - Provides root hiding and spoofing using SUSFS on patched KernelSU kernels. `FOSS` `[K]`
* **[SUSFS LKM Loader](https://github.com/matsuzaka-yuki/susfs-lkm-module) ⭐ 166 | 🐛 3 | 🌐 Python | 📅 2026-11-28** - KernelSU ZIP wrapper around a pinned inforcqb SUSFS LKM release, selecting the matching arm64 binary from `/proc/sys/kernel/osrelease` at install and every boot with no nearest-version fallback. `FOSS` `[K]`
* **[SUSFS Studio](https://github.com/LyraVoid/SUSFS-Studio) ⭐ 36 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-30** - Independent WebUI for SUSFS-capable devices with capability diagnostics, versioned rule archives and per-operation result reports. It does not install SUSFS itself. `FOSS` `[K]`
* **[SusDock](https://github.com/Nixie24/susdock) ⭐ 9 | 🐛 3 | 🌐 TypeScript | 📅 2026-11-07** - Picks and installs the prebuilt SUSFS loadable kernel module that matches the device from upstream releases, with a WebUI for status, updates, log level and boot autoload. KernelSU, arm64, Android 12+. `FOSS` `[K]`
* ~~ReSuSFS~~: Removed on author's request

> \[!TIP]
> New to SUSFS? The [SUSFS Root Hiding Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/susfs-guide.md) covers requirements, patched kernels versus the loadable kernel module, configuration and verification. For metamodules that avoid mounts entirely, see [NoMount](#metamodules).

***

## Zygisk

<details>

<summary><strong>What is Zygisk?</strong></summary>

A feature that lets modules inject code into Android's Zygote process for system-level modifications like root hiding and app patching.

<br>
</details>

* **[⭐ Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext) ⭐ 11,260 | 🐛 8 | 🌐 C | 📅 2026-11-08** - Provides a standalone Zygisk implementation for root managers and a WebUI. `Proprietary` `[M]` `[K]` `[A]`
* **[ReZygisk](https://github.com/PerformanC/ReZygisk) ⭐ 4,195 | 🐛 13 | 🌐 C | 📅 2026-12-02** - Provides a standalone Zygisk implementation with custom linkers and a status WebUI. `FOSS` `[M]` `[K]` `[A]`
* **[NeoZygisk](https://github.com/JingMatrix/NeoZygisk) ⭐ 2,684 | 🐛 11 | 🌐 C++ | 📅 2026-11-10** - Loads Zygisk modules using ptrace injection, with per-app mount isolation and trace-cleaning features. `FOSS` `[M]` `[K]` `[A]`
* **[YukiZygisk](https://github.com/Rouyashiki/YukiZygisk) ⭐ 176 | 🐛 0 | 🌐 C++ | 📅 2026-12-01** - Runs Zygisk and ZN native modules using a kernel-based implementation with a status and settings WebUI. `FOSS` `[M]` `[K]` `[A]`
* **[OnyxZygisk](https://github.com/OnyxZygisk/OnyxZygisk/) ⭐ 174 | 🐛 7 | 🌐 C++ | 📅 2026-11-27** - Loads Zygisk modules using ptrace, with a WebUI, hot-swappable FN modules and a denylist. `FOSS` `[M]` `[K]` `[A]`
* **[ZNNext](https://github.com/VeryBaaad/ZNNext) ⭐ 127 | 🐛 8 | 🌐 Rust | 📅 2026-12-02** - Loads Zygisk Next API modules on Android 5 and newer through Magisk, KernelSU or APatch. Not a Zygisk implementation itself. `FOSS` `[M]` `[K]` `[A]`
* **[VexZygisk](https://github.com/LxyaoX/VexZygisk/) ⭐ 92 | 🐛 2 | 🌐 C | 📅 2026-11-30** - Standalone implementation of Zygisk for KernelSU and APatch. `FOSS` `[M]` `[K]` `[A]`

<details><summary><strong>Comparison table</strong></summary><br>

|                     | **Magisk Built-in**                                    | **Zygisk Next**                             | **NeoZygisk**                                 | **ReZygisk**                                         |
| :------------------ | :----------------------------------------------------- | :------------------------------------------ | :-------------------------------------------- | :--------------------------------------------------- |
| **Key Advantage**   | Official & simple                                      | Detection evasion                           | Stealth / cleaning                            | Speed / open source                                  |
| **License**         | GPL-3.0                                                | Proprietary                                 | GPL-3.0                                       | GPL-3.0 / AGPL-3.0                                   |
| **Root Support**    | Magisk only                                            | Magisk, KSU, APatch                         | Magisk, KSU, KSU Next, APatch                 | Magisk, KSU, APatch                                  |
| **Hiding Approach** | Basic DenyList                                         | ZN Linker + anon memory + Shamiko           | Ptrace injection + unmounting                 | Custom linker + maps hiding                          |
| **Strengths**       | ✅ Stable, well-documented<br>✅ Widest arch (incl. x86) | ✅ Most feature-rich<br>✅ Largest community  | ✅ Hard to trace in memory<br>✅ Minimal & open | ✅ **Fastest (native C)**<br>✅ Fully open & auditable |
| **Trade-offs**      | ❌ Magisk-only<br>❌ Easily detected                     | ❌ Closed source<br>❌ ZN Linker experimental | ❌ 64-bit only<br>❌ Smaller community          | ❌ RC phase<br>❌ Some compat issues                   |

<br>
</details>

# System

**System** tools let you modify how Android itself works: system tweaks and **VBMeta** modules, System UI and
OEM framework mods (**AOSP, ColorOS, Flyme, Hisense, HyperOS, NothingOS, One UI, Onyx, OxygenOS, ZUI**), boot & startup
customization, **app & package management**, permissions (**AppOps**) and system diagnostics. Both apps and
Magisk/KernelSU/LSPosed modules are listed together per topic.

## App & Package Management

* **[⭐ App Manager](https://github.com/MuntashirAkon/AppManager) ⭐ 9,785 | 🐛 199 | 🌐 Java | 📅 2026-11-03** - A full-featured package manager and viewer for Android. `FOSS` | [🌱](https://f-droid.org/packages/io.github.muntashirakon.AppManager/)
* **[⭐ Droid-ify](https://github.com/Droid-ify/client) ⭐ 7,843 | 🐛 209 | 🌐 Kotlin | 📅 2026-11-22** - F-Droid client with Material UI and auto updating apps using root. `FOSS` | [🌱](https://f-droid.org/packages/com.looker.droidify)
* **[⭐ InstallerX-Revived](https://github.com/wxxsfxyzm/InstallerX-Revived) ⭐ 7,786 | 🐛 42 | 🌐 Kotlin | 📅 2026-12-02** - Installs APKs and split packages using Shizuku, root, Dhizuku or the system installer. `FOSS` `[LSP]`
* **[⭐ Hail](https://github.com/aistra0528/Hail) ⭐ 7,586 | 🐛 183 | 🌐 Kotlin | 📅 2026-11-26** - Disable / Hide / Suspend / Uninstall Android apps. `FOSS` | [🌱](https://f-droid.org/packages/com.aistra.hail/)
* **[Neo Store](https://github.com/NeoApplications/Neo-Store) ⭐ 5,786 | 🐛 126 | 🌐 Kotlin | 📅 2026-10-23** - Browses and installs apps from F-Droid repositories. `FOSS` | [🌱](https://f-droid.org/packages/com.machiav3lli.fdroid)
* **[Aurora Store](https://github.com/whyorean/AuroraStore) ⭐ 3,399 | 🐛 22 | 🌐 Kotlin | 📅 2026-12-01** - A Google Play Store client to search, view app details, and download APKs directly to your device. `FOSS` | [🌱](https://f-droid.org/packages/com.aurora.store/)
* **[⭐ Zygisk Detach](https://github.com/j-hc/zygisk-detach) ⭐ 2,230 | 🐛 2 | 🌐 Rust | 📅 2026-09-20** - Detaches installed apps from the Play Store by hooking Binder. `FOSS` `[M]` `[K]`
* **[Inure](https://github.com/Hamza417/Inure) ⭐ 2,025 | 🐛 1 | 🌐 Kotlin | 📅 2026-12-01** - Manages apps, APKs and app components with root or Shizuku; some features require a paid license. `FOSS` | [🌱](https://f-droid.org/en/packages/app.simple.inure/) | [▶️](https://play.google.com/store/apps/details?id=app.simple.inure.play)
* **[Universal Installer](https://github.com/pass-with-high-score/universal-installer) ⭐ 1,891 | 🐛 29 | 🌐 Kotlin | 📅 2026-11-30** - Install and manage APK packages with split APK support. `FOSS` `[LSP]`
* **[InxLocker](https://github.com/Chimioo/InxLocker) ⭐ 1,187 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-18** - Intercepts/forwards Android system application installation and uninstallation requests, redirecting them to your specified installer app. `FOSS` `[LSP]`
* **[Package Manager](https://github.com/SmartPack/PackageManager) ⭐ 883 | 🐛 76 | 🌐 Java | 📅 2026-11-29** - Manages system and user apps installed on an Android device. `FOSS` | [🌱](https://f-droid.org/packages/com.smartpack.packagemanager) | [▶️](https://play.google.com/store/apps/details?id=com.smartpack.packagemanager)
* **[PI (PackageInstaller)](https://github.com/SanmerApps/PI) ⭐ 710 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-01** - Package installer that installs and updates APKs through a root or Shizuku installation service. `FOSS`
* **[Thor](https://github.com/trinadhthatakula/Thor) ⭐ 679 | 🐛 19 | 🌐 Kotlin | 📅 2026-12-02** - Android App Manager and App Installer utility. `FOSS` | [🌱](https://apt.izzysoft.de/fdroid/index/apk/com.valhalla.thor) | [▶️](https://play.google.com/store/apps/details?id=com.valhalla.thor)
* **[BetterKnownInstalled](https://github.com/Pixel-Props/BetterKnownInstalled) ⭐ 600 | 🐛 0 | 🌐 Shell | 📅 2026-09-11** - Patches packages to fix DroidGuard UNKNOWN\_INSTALLED issues. `FOSS` `[LSP]`
* **[Buge App Manager](https://github.com/BugeStudioTeam/Buge-App-Manager) ⭐ 372 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-30** - Manages apps and permissions using Shizuku, Dhizuku, root or ADB. `FOSS`
* **[Let Me Downgrade](https://github.com/DavidBerdik/Let-Me-Downgrade) ⭐ 322 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Add support for downgrading apps on Android 12 through 15 QPR1. `FOSS` `[LSP]` | [🌱](https://f-droid.org/packages/com.berdik.letmedowngrade/) | [▶️](https://play.google.com/store/apps/details?id=com.berdik.letmedowngrade)
* **[Update Locker](https://github.com/Xposed-Modules-Repo/ru.mike.updatelocker/) ⭐ 256 | 🐛 7 | 📅 2026-03-10** - Block updates (and auto-updates) selected apps via popular markets including Google Play Market, Huawei AppGallery and Samsung Galaxy Store. `Proprietary`
* **[Disable Target API Block](https://github.com/buttercookie42/DisableTargetAPIBlock) ⭐ 241 | 🐛 2 | 🌐 Java | 📅 2025-10-18** - Allows installing apps that target old API levels on Android 14 and later. `FOSS` `[LSP]`
* **[Play Version Spoofer](https://github.com/byemaxx/PlayVersionSpoofer) ⭐ 176 | 🐛 0 | 🌐 Kotlin | 📅 2026-08-18** - Prevents the Google Play Store from automatically updating itself. `FOSS` `[LSP]`
* **[AlterInstaller](https://github.com/chenxiaolong/AlterInstaller) ⭐ 139 | 🐛 1 | 🌐 Java | 📅 2026-09-27** - Spoof Android package manager installer fields to bypass installation restrictions. `FOSS` `[M]` `[K]`
* **[BanUninstall](https://github.com/TinyHai/BanUninstall/) ⭐ 64 | 🐛 2 | 🌐 Kotlin | 📅 2026-07-19** - Prevents apps from being uninstalled or apps' data from being cleared. `FOSS` `[LSP]`
* **[VD-Installer](https://github.com/VD171/VD-Installer) ⭐ 30 | 🐛 0 | 🌐 Shell | 📅 2026-12-01** - Installs single, batch and split APKs (xapk/apkm/apks) from a root WebUI, with a Play Protect verifier toggle and install-source spoofing. `FOSS` `[M]` `[K]` `[A]`
* **[Updates Manager Extended](https://github.com/Senliast/xposed-modules/tree/main/Updates_Manager_Extended) ⭐ 26 | 🐛 0 | 🌐 Java | 📅 2026-11-24** - Allows to block app updates (including automatic updates) for specific apps, no matter from which app store they were installed. `FOSS` `[LSP]`
* **[Auto Uninstaller](https://github.com/meerazi/auto-uninstaller) ⭐ 13 | 🐛 0 | 🌐 JavaScript | 📅 2025-11-24** - Automatically uninstall blacklisted apps. `FOSS` `[K]` `[A]`
* **[pm-install-from-anywhere](https://github.com/1ndevelopment/pm-install-from-anywhere) ⭐ 1 | 🐛 0 | 📅 2026-10-09** - Lets the pm CLI install APKs from any filesystem path by relaxing SELinux rules. Tested on Android 14. `FOSS` `[M]` `[K]`
* **[App Manager](https://play.google.com/store/apps/details?id=com.lb.app_manager)** - A feature rich app manager with batch operation support. `Proprietary`
* **[AppDash: App Manager & Backup](https://play.google.com/store/apps/details?id=flar2.appdashboard\&hl=en)** - Makes it easy to manage APKs and apps installed on your device. `Proprietary`
* **[F-Droid Privileged Extension](https://gitlab.com/fdroid/privileged-extension)** - Enables F-Droid to install and delete apps without needing "Unknown Sources" & install updates in the background. `FOSS` | [🌱](https://f-droid.org/en/packages/org.fdroid.fdroid.privileged/)
* **[Ice Box](https://play.google.com/store/apps/details?id=com.catchingnow.icebox)** - Freeze and hide apps rarely used. `Proprietary`

> \[!TIP]
>
> Check out our **[Zygisk Detach Guide ↗](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/stop-android-app-auto-updates-play-store.md)**

## Boot & Startup

* **[Live Boot Module](https://github.com/symbuzzer/livebootmodule) ⭐ 471 | 🐛 7 | 🌐 Shell | 📅 2026-09-03** - Enables unix-style (verbose) boot animation for Android devices. `FOSS` `[M]` `[K]` `[A]`
* **[video-to-bootanimation](https://github.com/Magisk-Modules-Alt-Repo/video-to-bootanimation) ⭐ 133 | 🐛 12 | 🌐 Shell | 📅 2026-09-06** - Sets videos as Android boot animations. `FOSS` `[M]`
* **[Samsung Boot Animation Module](https://github.com/John0n1/SMbootFX) ⭐ 100 | 🐛 2 | 🌐 Shell | 📅 2026-10-05** - Custom boot animations for Samsung devices via Magisk. `FOSS` `[M]`
* **[fancyboot](https://github.com/Dr-TSNG/fancyboot) ⭐ 22 | 🐛 0 | 🌐 Rust | 📅 2026-09-09** - Takes over the boot animation through Zygisk Next to show live kernel and logcat output or play your own bootanimation.zip, with a WebUI for fonts, margins and log levels and on-device preview. Android 17 arm64, Zygisk Next 1.5.0+. `Proprietary` `[M]` `[K]` `[A]`
* **[BootStudio](https://github.com/gauthier1024/BootStudio) ⭐ 20 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-09** - Boot animation manager and creator that bind-mounts custom animations systemlessly through a module, with import/export, in-app live preview and a community store. Magisk, KernelSU and APatch; Samsung devices are not supported. `FOSS` `[M]` `[K]` `[A]`
* **[Bootanimation Module](https://github.com/readonlynux/bootanimation-module) ⭐ 16 | 🐛 1 | 🌐 JavaScript | 📅 2026-11-02** - A systemless boot animation replacer using early-boot (post-fs-data) bind-mounts, without requiring OverlayFS. OneUI (Samsung) ROMS are not supported. `FOSS` `[M]` `[K]` `[A]`
* **[Yuki Boot Animation](https://github.com/OhMyDitzzy/Yuki-Bootanim) ⭐ 4 | 🐛 0 | 🌐 Shell | 📅 2026-11-21** - Installs custom boot animations from its WebUI, supporting standard bootanimation.zip and Samsung .qmg files. `FOSS` `[M]` `[K]` `[A]`
* **[Live Boot](https://play.google.com/store/apps/details?id=eu.chainfire.liveboot)** - Get a Linux-like live boot screen on Android. `Proprietary`

## Permissions & AppOps

* **[Thanox](https://github.com/Tornaco/Thanox) ⭐ 3,386 | 🐛 474 | 🌐 Java | 📅 2026-11-19** - A system management tool that provide convenient functions like application startup management, background management, permission management etc. `FOSS` `[LSP]` | [▶️](https://play.google.com/store/apps/details?id=github.tornaco.android.thanos.pro\&hl=en\&gl=US)
* **[PermissionManagerX](https://github.com/mirfatif/PermissionManagerX) ⭐ 826 | 🐛 8 | 🌐 HTML | 📅 2026-12-01** - eXtended Permission Manager for Android to view and set Manifest Permissions and AppOps. `FOSS` | [🌱](https://f-droid.org/packages/com.mirfatif.permissionmanagerx) | [▶️](https://play.google.com/store/apps/details?id=com.mirfatif.permissionmanagerx)
* **[AppOps](https://play.google.com/store/apps/details?id=rikka.appops)** - Control the hidden appops conveniently. `Proprietary`
* **[Permission Ruler](https://play.google.com/store/apps/details?id=com.stefanosiano.permissionruler\&hl=en)** - Automatically manages app permissions when the screen is off for enhanced privacy. `Proprietary`

> \[!TIP]
> Check out [Firewall Tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/security.md) for network control of apps

## System Information & Diagnostics

* **[VD Google](https://github.com/VD171/VD-Google) ⭐ 153 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Shows locally stored Google RCS, Wallet and Play Integrity information without network access. `FOSS` `[M]` `[K]` `[A]`
* **[Infamick Script](https://github.com/Infamousmick/Infamick-script/) ⭐ 91 | 🐛 0 | 🌐 Shell | 📅 2026-04-15** - Provides access to system information and settings. `FOSS` `[M]` `[A]`
* **[Castro - system info](https://play.google.com/store/apps/details?id=com.itemstudio.castro)** - A huge collection of information about your device and a set of tools for monitoring its status. `Proprietary`
* **[Device Info HW](https://play.google.com/store/apps/details?id=ru.andr7e.deviceinfohw)** - A hardware and software information app for Android devices. `Proprietary`

## System Tweaks

* **[AnyWebView](https://github.com/neoblackxt/AnyWebView) ⭐ 352 | 🐛 2 | 🌐 Java | 📅 2026-11-25** - Detects every installed WebView and adds it to the Developer options WebView implementation list. `FOSS` `[LSP]` | [🌱](https://apt.izzysoft.de/packages/com.thinkdifferent.anywebview)
* **[TWRP A/B Retention Script](https://github.com/Magisk-Modules-Repo/twrp-keep) ⭐ 281 | 🐛 0 | 🌐 Shell | 📅 2026-08-08** - Keep TWRP installed after an A/B OTA. `FOSS` `[M]`
* **[Noogle Magisk](https://github.com/SelfRef/noogle-magisk) ⭐ 160 | 🐛 3 | 🌐 Shell | 📅 2026-11-13** - Magisk modules for removing/replacing Google applications on stock Android 11-15. `FOSS` `[M]`
* **[MiPushFramework](https://github.com/magisk317/MiPushFramework) ⭐ 140 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Provides Xiaomi system-level push service as com.xiaomi.xmsf on non-MIUI devices with notification rewriting and HyperIsland support. `FOSS` `[LSP]`
* **[Vanadium WebView & Browser](https://github.com/NoneBaiano/Vanadium-WebViewBrowser) ⭐ 84 | 🐛 10 | 🌐 Shell | 📅 2026-10-29** - Replaces the system WebView with Vanadium WebView and installs the Vanadium browser. `FOSS` `[M]` `[K]`
* **[Dsu Extended](https://github.com/kerneldroid/Dsu-Extended) ⭐ 52 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-01** - Installs GSIs over DSU with a pre-install compatibility check that reads the image and verifies Treble, ABI, SDK and storage before writing anything. Runs with root, Shizuku or Dhizuku. `FOSS`
* **[Secure Element Access](https://github.com/jqssun/android-se-access) ⭐ 38 | 🐛 0 | 🌐 Kotlin | 📅 2026-04-25** - Enable access to secure element for trusted apps. `FOSS`
* **[Cromite SystemWebView](https://github.com/hddq/magisk-cromite-webview) ⭐ 29 | 🐛 0 | 🌐 Shell | 📅 2026-11-06** - Replaces the Android System WebView with Cromite WebView. `FOSS` `[M]`
* **[HyperOS Accessibility Fix](https://github.com/chkndrp/hyperos-accessibility-fix) ⭐ 23 | 🐛 0 | 🌐 Shell | 📅 2026-11-26** - Stop HyperOS from randomly disabling accessibility services. `FOSS` `[M]` `[K]`
* **[Vanadium WebView Manager](https://github.com/LeanxModulostk/VanadiumWebviewManager) ⭐ 21 | 🐛 1 | 🌐 HTML | 📅 2026-11-13** - Installs and updates GrapheneOS Vanadium WebView, Browser and Config through a root-manager WebUI, sets Vanadium as the active system WebView and includes automatic bootloop recovery. Android 14+ arm64. `Proprietary` `[M]` `[K]` `[A]`
* **[Disable Low Ram Flag](https://github.com/Magisk-Modules-Alt-Repo/disable-low-ram) ⭐ 17 | 🐛 0 | 🌐 Shell | 📅 2026-05-11** - Disable Low‑RAM flag on Android Go devices. `FOSS` `[M]`
* **[Multi Userui Enabler](https://github.com/InsertX2k/multiuseruienabler) ⭐ 10 | 🐛 0 | 🌐 Shell | 📅 2025-12-19** - Attempts to enable the multi-user interface. `FOSS` `[M]`
* **[Block OTA Update](https://github.com/manhgdev/Block-OTA-Update) ⭐ 9 | 🐛 1 | 🌐 Shell | 📅 2026-08-11** - Blocks Pixel system-update prompts and background OTA flows with intent firewall rules. Other vendors need the manual block command; reboot required. `FOSS` `[M]` `[K]` `[A]`
* **[Asrish](https://github.com/otouotouotou/Asrish) ⭐ 7 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-27** - Adjusts per-app orientation, fullscreen, DPI and screenshot settings on Android 11+. `FOSS` `[LSP]`
* **[Legacy WebView Magisk](https://github.com/tangshui9527/legacy-webview-magisk) ⭐ 2 | 🐛 0 | 🌐 Shell | 📅 2026-09-11** - Build script that downloads an upstream AOSP Chromium prebuilt and produces a Magisk module replacing the system WebView on Android 5.1-7.1, where the RRO overlay and `webviewupdate` mechanisms used by Android 8+ modules do not exist. `FOSS` `[M]`
* **[CarOS Profile Switcher](https://github.com/Doezer/CarOS-Profile-Switcher) ⭐ 1 | 🐛 0 | 🌐 Shell | 📅 2026-11-30** - Switches Wi-Fi, Bluetooth, mobile data, CPU limit and battery saver between wired/wireless Android Auto and idle profiles, with a parking mode for a phone left plugged into a car. `FOSS` `[M]`

### VBMeta Mods

<details><summary><strong>What is VBMeta</strong></summary>

* VBMeta is a critical component of Android Verified Boot (AVB), a security feature designed to **ensure the integrity of the software running on an Android device during the boot process**.

<br>
</details>

* **[VBMeta Disguiser](https://github.com/Astoritin/VBMetaDisguiser) ⭐ 100 | 🐛 0 | 🌐 Shell | 📅 2025-11-22** - Spoofs verified-boot properties without changing hardware attestation results. `FOSS` `[M]` `[K]` `[A]`

## System UI & Framework

|                                                                         |                                 |                               |                                     |                         |                                     |               |                                           |                 |             |
| :---------------------------------------------------------------------- | :------------------------------ | :---------------------------- | :---------------------------------- | :---------------------- | :---------------------------------- | :------------ | :---------------------------------------- | :-------------- | :---------- |
| [AOSP (Android Open Source Project)](#aosp-android-open-source-project) | [ColorOS (Oppo)](#coloros-oppo) | [Flyme (Meizu)](#flyme-meizu) | [HyperOS (Xiaomi)](#hyperos-xiaomi) | [NothingOS](#nothingos) | [One UI (Samsung)](#one-ui-samsung) | [Onyx](#onyx) | [Oxygen OS (OnePlus)](#oxygen-os-oneplus) | [Pixel](#pixel) | [ZUI](#zui) |
|                                                                         |                                 |                               |                                     |                         |                                     |               |                                           |                 |             |

### AOSP (Android Open Source Project)

* **[⭐ PixelXpert](https://github.com/siavash79/PixelXpert) ⚠️ Archived** - Customizes system UI and framework settings on stock Google Pixel firmware; the project is archived. `FOSS` `[M]` `[LSP]`
* **[SystemUI Tuner](https://github.com/zacharee/Tweaker?tab=readme-ov-file) ⭐ 1,786 | 🐛 72 | 🌐 Kotlin | 📅 2026-11-04** - View and modify hidden settings on Android devices. `FOSS` `[M]`
* **[PIXELIFY NEXT](https://github.com/BasGame1/Pixelify-Next) ⭐ 349 | 🐛 3 | 🌐 Shell | 📅 2026-11-24** - Enables the Pixel UI and some Pixel-exclusive features. `FOSS` `[M]`
* **[PixelUpdater](https://github.com/PixelUpdater/PixelUpdater) ⭐ 240 | 🐛 7 | 🌐 Kotlin | 📅 2026-05-11** - Installs Google Pixel A/B OTA updates and patches Magisk afterward; incremental updates are not supported. `FOSS` `[M]`
* **[PixelXpert-Next](https://github.com/anirudhgupta109/PixelXpert-Next) ⭐ 143 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-01** - Continues PixelXpert customizations for Google Pixel stock firmware on Android 17+; uses both Xposed and Magisk. `FOSS` `[M]` `[LSP]`

### ColorOS (Oppo)

* **[LuckyTool](https://github.com/Xposed-Modules-Repo/com.luckyzyx.luckytool/blob/main/README_EN.md) ⭐ 2,005 | 🐛 8 | 📅 2026-04-26** - Adds functionality and optimizations to ColorOS. `Proprietary` `[LSP]`
* **[OShin](https://github.com/suqi8/OShin/blob/master/README_EN.md) ⭐ 1,340 | 🐛 73 | 🌐 Kotlin | 📅 2026-12-01** - Customizes the status bar, Control Center, launcher and lock screen on ColorOS 16. `FOSS` `[LSP]`
* **[ColorOSNotifyIcon](https://github.com/fankes/ColorOSNotifyIcon) ⭐ 308 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-28** - Normalizes ColorOS notification icons to the stock monochrome specification, including colorful third-party icons that ColorOS 15 and newer force to the app icon. `FOSS` `[LSP]`
* **[NeXtep](https://github.com/lujinxin/NeXtep) ⭐ 206 | 🐛 2 | 🌐 Kotlin | 📅 2026-11-22** - Adds a Smartisan OneStep-style side workspace to ColorOS 16/17 with a main window and three live task slots. `FOSS` `[LSP]`
* **[FCMFix ColorOS](https://github.com/ByteJuno/fcmfix-coloros) ⭐ 156 | 🐛 1 | 🌐 Java | 📅 2026-12-02** - Restores Google FCM push delivery on Chinese ColorOS 16/17 by lifting the background restrictions that block Google services. `FOSS` `[LSP]`
* **[OPCameraPro](https://github.com/Xposed-Modules-Repo/com.tlsu.opluscamerapro) ⭐ 156 | 🐛 0 | 📅 2026-05-31** - Adds AI functions and camera and photo tweaks to ColorOS and realme UI. `Proprietary` `[LSP]`
* **[AstraFlow](https://github.com/Xposed-Modules-Repo/com.astraflow.tool) ⭐ 67 | 🐛 0 | 📅 2026-11-21** - Enhances Fluid Cloud with live lyrics, resident capsules and status bar tweaks on ColorOS 16 and realme UI 7. `Proprietary` `[LSP]`
* **[ColorOS Mod](https://github.com/Xposed-Modules-Repo/com.rikumi.colorosmod) ⭐ 49 | 🐛 0 | 📅 2026-11-29** - Customizes the desktop, Control Center and system interface on ColorOS. `FOSS` `[LSP]`
* **[Oplus Launcher Radius Optimization](https://github.com/Qjj7679/Oplus-Luncher-RadiusOptimization) ⭐ 10 | 🐛 0 | 🌐 Kotlin | 📅 2026-04-23** - Adjusts the corner radius of recent-task cards in the ColorOS launcher. `FOSS` `[LSP]`
* **[Miband-OPlusBridge](https://github.com/Xposed-Modules-Repo/io.github.miam1ku.mibandoplusbridge) ⭐ 6 | 🐛 0 | 📅 2026-11-25** - Bridges Xiaomi bands paired over SPP into the ColorOS device space and OPPO Health, writing steps, heart rate and sleep there and forwarding notifications, calls and playback to the band. Requires LSPosed and root; Mi Band 11 verified. `FOSS` `[LSP]`

### Flyme (Meizu)

* **[Flyme Mod](https://github.com/Xposed-Modules-Repo/dev.rikumi.flymemod) ⭐ 21 | 🐛 0 | 📅 2026-11-27** - All-round Flyme experience enhancement covering the home screen, control center, notification center and status bar, lock screen and system cleanup. Sister project of ColorOS Mod, tested on Meizu 21 Pro and Meizu 22 with Flyme 12.6 on Android 16. `FOSS` `[LSP]`

### Hisense (E-ink)

* **[Hisense Mod](https://github.com/Xposed-Modules-Repo/io.github.asimon655.hisensemod) ⭐ 1 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-09** - Fixes Hisense A5 Pro CC firmware annoyances and adds e-ink lock screen icons with unread, missed call and SMS counts, now playing, monochrome status bar icons and system-wide e-ink notification styling. Needs root and Vector. Source has no project-wide license. `Proprietary` `[LSP]`

### HyperOS (Xiaomi)

* **[⭐ HyperCeiler](https://github.com/ReChronoRain/HyperCeiler/blob/main/README_en-US.md) ⭐ 5,861 | 🐛 311 | 🌐 Java | 📅 2026-12-02** - Customizes HyperOS system UI, launcher and other system apps on Android 15 and 16. `FOSS` `[LSP]`
* **[Pengeek](https://github.com/monwf/customiuizer) ⭐ 1,528 | 🐛 41 | 🌐 Java | 📅 2026-11-07** - Customizes the status bar, notifications, launcher and gestures on HyperOS 4 and Android 17+. `FOSS` `[LSP]`
* **[HyperChanger](https://github.com/ColdP/HyperChanger) ⭐ 426 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-02** - Customizes the Control Center, system UI, lock screen and camera on HyperOS 4. `FOSS` `[LSP]`
* **[Hyper Helper](https://github.com/HowieHChen/XiaomiHelper/blob/master/README_EN-US.md) ⭐ 387 | 🐛 8 | 🌐 Kotlin | 📅 2026-11-29** - Customizes HyperOS; developed on the China ROM for Xiaomi 15 Pro. `FOSS` `[LSP]`
* **[Hyper Unlocked](https://github.com/ukriu/HyperUnlocked) ⭐ 287 | 🐛 21 | 🌐 Shell | 📅 2026-10-17** - Enables selected camera, display and interface features on MIUI and HyperOS devices. `FOSS` `[M]` `[A]`
* **[HyperOSUnf\*cker](https://github.com/Enki013/hyperosunfcker) ⭐ 136 | 🐛 2 | 🌐 Kotlin | 📅 2026-11-10** - Unlocks hidden system performance, display, memory, battery, and visual settings on Xiaomi/POCO/Redmi devices. `FOSS` `[LSP]`
* **[HyperStar](https://github.com/YunZiA/HyperStar/blob/master/README_EN-US.md) ⭐ 134 | 🐛 6 | 🌐 Kotlin | 📅 2026-05-13** - Customizes the Xiaomi HyperOS Control Center. `FOSS` `[LSP]`
* **[Better Miui Express](https://github.com/Robotxm/BetterMiuiExpress) ⭐ 133 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-26** - Prevents MIUI/HyperOS's express widget from jumping to third-party applications such as Taobao and Cainiao, and uses a customized interface to display express details. `FOSS` `[LSP]`
* **[XiaoAi Plug](https://github.com/lm060719/XiaoAi-plug) ⭐ 84 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-23** - Hooks `com.miui.voiceassist` to allow changing the AI model. `FOSS` `[LSP]`
* **[XGoogle](https://github.com/Leekin2/XGoogle) ⭐ 38 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-13** - Brings Google Assistant/Gemini power-button trigger, Circle to Search, Hey Google voice activation, Google Lens, Android Auto and GMS restriction removal to Xiaomi HyperOS 4 China ROMs via LSPosed and an optional companion root module. `FOSS` `[K]` `[LSP]`
* **[Fingerprint Catalog](https://github.com/custombeta/fingerprint-cataloge) ⭐ 31 | 🐛 0 | 🌐 Kotlin | 📅 2026-07-03** - Allows you to create, upload, import, and apply your own fingerprint icons and animations on HyperOS. `Proprietary` `[LSP]`
* **[HyperSelect](https://github.com/Yilink1/HyperSelect) ⭐ 29 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-01** - Cleans up the HyperOS text selection menu, system share sheet and open-with list by hiding AI entries and reordering or hiding items, with changes applied without a reboot. `FOSS` `[LSP]`
* **[HyperDesktop Unlock](https://github.com/the-marox/HyperDesktopUnlock) ⭐ 28 | 🐛 0 | 🌐 Java | 📅 2026-11-23** - Unlocks Android 17's native external-display desktop mode on Xiaomi HyperOS 4 devices with DisplayPort Alt Mode, adding Quick Settings tiles, desktop keyboard shortcuts and an optional phone touchpad. `FOSS` `[LSP]`
* **[CustoMIUIzer A14](https://github.com/thetvplus/customiuizer-a14) ⭐ 23 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Customizes the system UI, launcher and gestures on HyperOS 1 with Android 14. `FOSS` `[LSP]`
* **[HyperOpen](https://github.com/qmryqmm/HyperOpen) ⭐ 23 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-26** - Rebuilds the HyperOS fingerprint-press quick-open panel with circular, ring and arc-fan layouts, draggable and custom icons, blur materials and shortcut actions for app launch, WeChat and Alipay scan and shell commands. Needs an under-display fingerprint and LSPosed. `Proprietary` `[LSP]`
* **[XApps](https://github.com/Leekin2/XApps) ⭐ 22 | 🐛 3 | 🌐 Java | 📅 2026-11-26** - Combines Google, Security and notification tweaks for HyperOS China ROMs in one module and LSPosed app. Android 15 and newer; supersedes XGoogle. `FOSS` `[M]` `[K]` `[A]` `[LSP]`
* **[HyperClipFix](https://github.com/Xposed-Modules-Repo/com.clipboardfix) ⭐ 17 | 🐛 0 | 📅 2026-12-02** - Fixes HyperOS 3.0+ clipboard history access for third-party input methods and unlocks fullscreen optimizations. `Proprietary` `[LSP]`
* **[MeowPower](https://github.com/Xposed-Modules-Repo/io.github.yuhj319.meowpower) ⭐ 16 | 🐛 1 | 🌐 Java | 📅 2026-12-02** - Unlocks HyperOS Security Center controls for charging protection, power saving, background cleanup and network limits. `Proprietary` `[LSP]`
* **[ZHITool](https://github.com/XZOWO/ZHITool) ⭐ 16 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-12** - Back screen toolkit for the Xiaomi 17 series: cast apps to the rear display, capture it, and show notifications or real-time lyrics. `FOSS` `[LSP]`
* **[FusionStatusBar](https://github.com/yudigaga/FusionStatusBar) ⭐ 9 | 🐛 1 | 🌐 Java | 📅 2026-11-25** - Customizes status bar icons, layout, clock, weather and device telemetry, Control Center layout and materials, and launcher gestures on MIUI and HyperOS. Android 13+. `Proprietary` `[LSP]`
* **[MI Screen HDR Enhanced](https://github.com/TIMENEXSakura/MI-Screen-HDR-Enhanced) ⭐ 7 | 🐛 0 | 🌐 Java | 📅 2026-10-26** - Keeps the HDR brightness data in Xiaomi screenshots after preview, cropping and framed exports, and flashes the root module its native patch needs. Android 14+ on ARM64. `FOSS` `[M]` `[K]` `[A]` `[LSP]`
* **[HyperControl (CineXaft)](https://github.com/CineXaft/HyperControl) ⭐ 6 | 🐛 0 | 🌐 Java | 📅 2026-11-28** - Adds status bar, Security Center and framework switches for HyperOS 2, including an AnyKernel kernel flasher and WeChat tweaks. `FOSS` `[LSP]`
* **[HyperOS 4 SmallWindow Input Filter](https://github.com/zilewang7/HyperOS4SmallWindowInputFilter) ⭐ 5 | 🐛 0 | 🌐 C++ | 📅 2026-10-28** - Restores the two-finger recents-drag small-window gesture on HyperOS 4 by loading an arm64 payload into the native HYOS `com.miui.home` process. Needs Zygisk Next 1.5.0+ and LSPosed 2.1.1+. `FOSS` `[LSP]`
* **[HyperControl (Orynnx)](https://github.com/Orynnx/HyperControl) ⭐ 3 | 🐛 0 | 🌐 Java | 📅 2026-09-22** - Rearranges Control Center media, brightness and volume controls on HyperOS with horizontal slider options. Verified only on Nubia NX667J with Android 14. `FOSS` `[LSP]`
* **[Madrid2flip](https://github.com/Aragamiz/Madrid2flip) ⭐ 1 | 🐛 1 | 🌐 Java | 📅 2026-12-02** - Ports Xiaomi 18 rear-screen features to the MIX Flip 2 on HyperOS 4; requires the accompanying system-resource module. `FOSS` `[LSP]`
* **[HyperSliderGuard](https://github.com/lmk26/HyperSliderGuard) ⭐ 0 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-23** - Disables or adjusts long-press expansion of the brightness and volume sliders in HyperOS Control Center. `Proprietary` `[LSP]`
* **[Janus](https://modules.lsposed.org/module/org.pysh.janus/)** - Enhances Xiaomi rear screens with multitasking, app shortcuts, gestures, notification mirroring, and power-saving features. `Proprietary` `[LSP]`

> \[!TIP]
> Check this resource for more [HyperOS Mods ↗](https://github.com/ImKKingshuk/Awesome-HyperOS) ⭐ 185 | 🐛 1 | 📅 2026-01-12

### NothingOS

* **[NothingTweaks](https://github.com/RevealedSoulEven/NothingTweaks) ⭐ 48 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-01** - Customizes the Nothing OS status bar and adds gestures such as double-tap to sleep. `FOSS` `[LSP]`

### One UI (Samsung)

* **[⭐ KnoxPatch](https://github.com/salvogiangri/KnoxPatch) ⭐ 1,554 | 🐛 7 | 🌐 Kotlin | 📅 2026-08-25** - Get Samsung apps/features working again in your rooted Galaxy device. For better experience, please also [read this ↗](https://github.com/salvogiangri/KnoxPatch?tab=readme-ov-file#knoxpatch-enhancer) ⭐ 1,554 | 🐛 7 | 🌐 Kotlin | 📅 2026-08-25 . `FOSS` `[LSP]`
* **[One UI X](https://github.com/SoClear/OneUIX) ⭐ 305 | 🐛 14 | 🌐 Kotlin | 📅 2026-11-26** - Removes restrictions and customizes the status bar, Quick Settings and native apps on Samsung's One UI. `FOSS` `[LSP]`
* **[Samsung Dex Standalone Mode](https://github.com/supermarsx/magisk-samsung-dex-standalone-mode) ⭐ 80 | 🐛 0 | 🌐 Shell | 📅 2026-06-30** - Systemlessly enable Samsung DeX standalone mode. `FOSS` `[M]`
* **[OneUI Settings Hook](https://github.com/HeheJuice/OneUI-Settings-Hook) ⭐ 50 | 🐛 3 | 📅 2026-11-02** - Customizes One UI Settings with a redesigned software-info page, privacy masking and app clone options. Closed source, APK only; One UI 7 to 9. `Proprietary` `[LSP]`
* **[One Design](https://github.com/Xposed-Modules-Repo/qyz.onedesign) ⭐ 47 | 🐛 0 | 📅 2026-08-29** - Customizes Samsung One UI themes, system apps and regional settings on Android 16+. `Proprietary` `[LSP]`
* **[OneLab](https://github.com/pigerzhu/OneLab) ⭐ 23 | 🐛 1 | 🌐 Java | 📅 2026-11-11** - One UI feature extensions and foldable app adaptations for Samsung devices. `FOSS` `[LSP]`

### Onyx

* **[OnyxTweaks](https://github.com/timschneeb/OnyxTweaks) ⭐ 68 | 🐛 1 | 🌐 Kotlin | 📅 2026-05-25** - Adds system UI, Android framework and Onyx Launcher tweaks on Onyx Boox e-ink devices running Android 12. `FOSS` `[LSP]`

### Oxygen OS (OnePlus)

* **[Oxygen-Customizer](https://github.com/DHD2280/Oxygen-Customizer/) ⭐ 459 | 🐛 23 | 🌐 Java | 📅 2026-11-30** - Customizes the OxygenOS, ColorOS and realme UI interface on supported versions 13 to 16; requires root. `FOSS` `[LSP]`

### Pixel

* **[Public Compute Services](https://github.com/KieronQuinn/PublicComputeServices) ⭐ 170 | 🐛 18 | 🌐 Kotlin | 📅 2026-08-22** - Configures alternative model repositories for Google AICore downloads so local AI features work, with device-configuration selection and Now Playing features. `FOSS` `[LSP]`
* **[PixelInjector](https://github.com/hxreborn/pixelinjector) ⭐ 52 | 🐛 4 | 🌐 Kotlin | 📅 2026-12-02** - Adds configurable Pixel system UI tweaks, including notification and Quick Settings controls. `FOSS` `[LSP]`
* **[PixelSuite](https://github.com/RovianDev/PixelSuite) ⭐ 22 | 🐛 1 | 🌐 Java | 📅 2026-11-28** - Adds app-drawer folders and grids, app renaming and icon replacement, power and volume gesture shortcuts, Pixel Studio screenshot tools and Files sorting on Pixel devices. Tested on Pixel 11 Pro with Android 17. `FOSS` `[LSP]`

### ZUI

* **[ZTool](https://github.com/qwqawa64/ZUX-ZTool) ⭐ 91 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-30** - Customizes ZUXOS status bar, lock screen and Control Center, with game-mode tweaks. `FOSS` `[LSP]`
* **[Unf\*\*k ZUI Tablet](https://github.com/Xposed-Modules-Repo/xyz.cirno.unfuckzui/) ⭐ 23 | 🐛 0 | 📅 2026-02-08** - Adjust notification icon size, restore AOSP-style installers/permissions, enforce screen rotation persistence, and allow package querying etc. `Proprietary` `[LSP]`
* **[BetterZUIKey](https://github.com/CommandPrompt-Wang/BetterZUIKey) ⭐ 16 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-01** - Overrides keyboard shortcuts on Lenovo ZUXOS devices. `FOSS` `[LSP]`

# Performance & Battery

**Performance & Battery** collects apps and modules that make a rooted Android faster and last longer:
CPU/GPU and general **performance optimization**, **kernel management**, **memory & RAM** tuning, **battery
optimization**, charging control and task & process management.

> \[!TIP]
> For gaming-specific tweaks, see [Gaming](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/gaming.md). For CPU/GPU management, see [Kernel Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance.md). For memory optimization, check [Memory Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance.md).

## Battery Optimization

* **[TSBattery](https://github.com/fankes/TSBattery) ⭐ 1,234 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-20** - Lowers the battery use of QQ, TIM and WeChat. `FOSS` `[LSP]`
* **[Plus Plus Battery](https://github.com/dijia1124/plusplusbattery) ⭐ 518 | 🐛 18 | 🌐 Kotlin | 📅 2026-12-02** - Real-time battery stats & health estimator for OnePlus/Oppo/Realme phones. `FOSS` | [🌱](https://f-droid.org/en/packages/com.dijia1124.plusplusbattery/)
* **[EnforceDoze](https://github.com/farfromrefug/EnforceDoze) ⭐ 376 | 🐛 24 | 🌐 Java | 📅 2026-07-26** - Enables Doze mode immediately after screen-off and disables motion sensing. `FOSS` | [🌱](https://f-droid.org/packages/com.akylas.enforcedoze/)
* **[NoWakeLock](https://github.com/NoWakeLock/NoWakeLock) ⭐ 328 | 🐛 4 | 🌐 Kotlin | 📅 2026-09-12** - Controls Android wakelocks on Android N and later. `FOSS` `[LSP]`
* **[⭐ FROSTY](https://github.com/Drsexo/Frosty) ⭐ 303 | 🐛 1 | 🌐 HTML | 📅 2026-11-10** - Freezes selected Google Mobile Services components and adjusts Doze settings to reduce battery use. `FOSS` `[M]` `[K]` `[A]`
* **[BatStats](https://github.com/mlm-games/BatStats) ⭐ 246 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-01** - Shows battery statistics using Shizuku or root. `FOSS`
* **[AntiWakeLock](https://github.com/binarynoise/XposedModulets/releases?q=AntiWakeLock) ⭐ 224 | 🐛 4 | 🌐 Kotlin | 📅 2026-11-29** - Disables selected wake locks and screen-on flags to reduce battery use. `FOSS` `[LSP]`
* **[GhostGMS](https://github.com/kaushikieeee/GhostGMS) ⭐ 179 | 🐛 4 | 🌐 Shell | 📅 2026-06-07** - Restricts selected Google Play Services tracking, reporting and background activity. `FOSS` `[M]`
* **[Battery Monitor](https://github.com/tswistak/Battery-Monitor) ⭐ 133 | 🐛 41 | 🌐 Kotlin | 📅 2026-12-02** - Shows battery status, notifications and usage history. `FOSS` | [🌱](https://f-droid.org/packages/codes.swistak.batterymonitor/)
* **[LSPDoze](https://github.com/Xposed-Modules-Repo/com.op.lspdoze) ⭐ 132 | 🐛 0 | 📅 2026-10-18** - Enables deep Doze after screen-off and supports OPPO, OnePlus and Realme deep sleep. `Proprietary` `[LSP]`
* **[Hyper Optimize](https://github.com/TatshSiow/HyperOptimize) ⭐ 84 | 🐛 0 | 🌐 Shell | 📅 2026-11-17** - Adjusts HyperOS system and kernel parameters to reduce power consumption. `FOSS` `[M]`
* **[Universal GMS Doze Fork](https://github.com/MarsPatrick/universal-gms-doze) ⭐ 83 | 🐛 0 | 🌐 Shell | 📅 2026-08-17** - Enables battery optimization for Google Play services. **Warning:** its installer and the [Plus fork](https://github.com/LeanxModulostk/universal-gms-doze) ⭐ 17 | 🐛 0 | 🌐 Shell | 📅 2026-10-26 delete files with gms in their names across /data/data, including other apps; Plus also disables Find My Device's admin receiver at boot. See [issue #167](https://github.com/awesome-android-root/awesome-android-root/issues/167). `FOSS` `[M]` `[K]` `[A]`
* **[HyperCool](https://github.com/yudharn/HyperCool) ⭐ 49 | 🐛 1 | 🌐 Shell | 📅 2026-12-02** - Tunes thermal and kernel parameters on Qualcomm and MediaTek phones to lower heat and battery drain, configured through a WebUI and applied on the next boot. Android 11+. `FOSS` `[M]` `[K]`
* **[ChargingRecord Evolution](https://github.com/f1owkang/CRecordEvolution) ⭐ 37 | 🐛 1 | 🌐 Go | 📅 2026-12-01** - Writes battery health, capacity, cycle count and live charging data into the root manager's module description, with a WebUI for history and trends. `FOSS` `[M]` `[K]` `[A]`
* **[Always Battery Saver](https://github.com/icepony/AlwaysBatterySaver) ⭐ 19 | 🐛 1 | 🌐 Java | 📅 2026-11-15** - Prevents Android from disabling Battery Saver while charging. `FOSS` `[LSP]`
* **[Battery Info Enabler](https://github.com/klab7/BatteryInfoEnabler) ⭐ 17 | 🐛 0 | 🌐 Kotlin | 📅 2026-08-30** - Unlocks native battery information on Pixel 6 and newer devices. `FOSS` `[LSP]`
* **[Auto Sleep](https://github.com/The-First-King/Auto-Sleep) ⭐ 10 | 🐛 0 | 🌐 Java | 📅 2026-11-18** - Scheduled sleep mode that enables airplane mode, turns off Wi-Fi/Bluetooth and forces Doze using root, then restores the previous states. `FOSS`
* **[Doze Disabler](https://github.com/draumaz/dozedisabler) ⭐ 7 | 🐛 0 | 🌐 Shell | 📅 2025-11-18** - Disables Doze battery optimizations at boot. `FOSS` `[M]`
* **[Battery Guru](https://play.google.com/store/apps/details?id=com.paget96.batteryguru)** - Battery optimization and monitoring. `Proprietary`
* **[Drowser](https://gitlab.com/juanitobananas/drowser)** - Stops selected apps when the screen turns off. `FOSS` | [🌱](https://f-droid.org/app/com.jarsilio.android.drowser)
* **[SaverTuner](https://codeberg.org/s1m/savertuner)** - Configures Android Battery Saver profiles; it [does not work on Xiaomi](https://codeberg.org/s1m/savertuner/issues/98#issuecomment-5777054). `FOSS` | [🌱](https://f-droid.org/packages/s1m.savertuner/)

> \[!TIP]
> For privacy benefits of reducing Google Services activity, also see [privacy tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/privacy.md).

## Charging & Power

* **[FastCharge Next](https://github.com/Dev97633/Fastcharge-next) ⭐ 56 | 🐛 0 | 🌐 Shell | 📅 2026-10-30** - Adjusts kernel and system charging-current settings on supported devices. `FOSS` `[M]` `[A]`
* **[ACC with WebUI](https://github.com/Infiniti151/acc-with-webui) ⭐ 16 | 🐛 0 | 🌐 Shell | 📅 2026-12-02** - Adds a WebUI to Advanced Charging Controller for limiting charging current, voltage, temperature and capacity to extend battery service life. `FOSS` `[M]` `[K]` `[A]`

## Kernel Management

* **[Kernel Flasher](https://github.com/fatalcoder524/KernelFlasher) ⭐ 547 | 🐛 8 | 🌐 Kotlin | 📅 2026-07-01** - Flashes AK3 files and backs up and restores kernels. `FOSS`
* **[KonaBess Next](https://github.com/KonaBess-Next/KonaBess-Next) ⭐ 287 | 🐛 30 | 🌐 Kotlin | 📅 2026-11-22** - Overclocks or undervolts GPUs on rooted Snapdragon devices with configurable voltage steps. `FOSS`
* **[Rv Kernel Manager](https://github.com/Rve27/RvKernel-Manager) ⭐ 262 | 🐛 11 | 🌐 Kotlin | 📅 2026-05-11** - Monitors device status and adjusts supported CPU, GPU and kernel settings. `FOSS` | [🌱](https://apt.izzysoft.de/fdroid/index/apk/com.rve.rvkernelmanager)
* **[Minimal Kernel Manager](https://github.com/zenithblue-oss/mkm) ⭐ 205 | 🐛 9 | 🌐 Kotlin | 📅 2026-11-18** - Android kernel management and system monitoring application. `FOSS` | [🌱](https://f-droid.org/packages/com.ivarna.fluxlinux/)
* **[PerfMTK](https://github.com/JUANIMAN/PerfMTK) ⭐ 120 | 🐛 30 | 🌐 Shell | 📅 2026-11-25** - Applies performance and power-efficiency optimizations on MediaTek devices with Mali GPUs. `FOSS` `[M]` `[A]`
* **[Zuan Kernel Manager](https://github.com/ZUANVFX01/ZKM/) ⭐ 108 | 🐛 2 | 🌐 Kotlin | 📅 2026-02-22** - Monitors and tunes kernel and system settings on rooted Android devices. `FOSS`
* **[Kernel Enhancer](https://github.com/RAAJK20Pro/KernelEnhancer) ⭐ 66 | 🐛 0 | 📅 2026-11-10** - Adjusts kernel parameters for performance and memory management. `Proprietary` `[M]`
* **[KernelSU Tuner](https://github.com/ylh440104/KernelSU-Tuner/blob/main/README.en.md) ⭐ 29 | 🐛 1 | 🌐 HTML | 📅 2026-11-10** - Tunes kernel parameters on rooted Android and keeps track of what it changed. `FOSS` `[M]` `[K]`
* **[Zuan Kernel Manager Next](https://github.com/zuanvfx02/zuan-kernel-manager-next) ⭐ 26 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-12** - Monitors and tunes CPU, GPU, memory and kernel settings on rooted Android devices. `FOSS`
* **[GKI KernelSU SUSFS (Bernstein94)](https://github.com/Bernstein94/AnyKernel3_FinaSu_SUSFS) ⭐ 3 | 🐛 0 | 🌐 C | 📅 2026-12-02** - Builds Android GKI kernels with selectable KernelSU variants and SUSFS. `FOSS`
* **[EX Kernel Manager](https://play.google.com/store/apps/details?id=flar2.exkernelmanager)** - Root tool for backup and flashing kernels, tweaking color, sound, gestures and other kernel settings. `Proprietary`
* **[Franco Kernel Manager](https://play.google.com/store/apps/details?id=com.franco.kernel)** - A complete toolbox for all devices with a rich interface that combines everything you need to manage, tweak and empower your device. `Proprietary`

## Memory & RAM

* **[ZRAM Module](https://github.com/FurLC/ZRAM-Module) ⭐ 80 | 🐛 0 | 🌐 Shell | 📅 2026-05-11** - Provides ZRAM compression algorithm support for Android devices. `FOSS` `[M]` `[K]`
* **[Magisk Swapspace](https://github.com/chkndrp/magisk-swapspace) ⭐ 51 | 🐛 0 | 🌐 Shell | 📅 2026-07-14** - Creates persistent swap space on Android. `FOSS` `[M]`
* **[SkyScene Add-on](https://github.com/WeirdMidas/SkySceneAddon) ⭐ 42 | 🐛 10 | 🌐 Shell | 📅 2026-10-10** - Optimizations for most memory management subsystems, as well as integrated intelligent memory expansion, a way to expand memory that mimics OEMs like Ram Plus. `FOSS` `[M]` `[K]`
* **[Swap Disabler](https://github.com/rompelhd/Swap-Disabler) ⭐ 25 | 🐛 0 | 🌐 Shell | 📅 2026-08-29** - Disables swap at system startup. `FOSS` `[M]`
* **[SwapBoost Pro](https://github.com/yadavnikhil03/SwapBoost-Pro) ⭐ 23 | 🐛 0 | 🌐 Shell | 📅 2026-06-16** - Configures zRAM, swap files and virtual-memory settings. `FOSS` `[M]`

## Performance Optimization

* **[FDE.AI](https://github.com/feravolt/FDE.AI-docs) ⭐ 701 | 🐛 0 | 🌐 HTML | 📅 2026-12-02** - Applies performance optimizations to Android devices. `Proprietary` `[LSP]`
* **[COPG](https://github.com/AlirezaParsi/COPG) ⭐ 446 | 🐛 1 | 🌐 JavaScript | 📅 2026-11-21** - Spoofs device properties for selected apps and games, with performance controls and a WebUI. `FOSS` `[M]` `[A]`
* **[Hydrostellaire](https://github.com/AestasBritannia/Hydro-Br-leur) ⭐ 308 | 🐛 9 | 🌐 Shell | 📅 2026-04-18** - A magisk module for devices running on Dimensity flagship platforms and OnePlus, Realme devices. `FOSS` `[M]`
* **[AZenith](https://github.com/Liliya2727/AZenith) ⭐ 154 | 🐛 14 | 🌐 Kotlin | 📅 2026-11-30** - Applies selectable performance profiles and tracks game frame times with an in-game overlay. `FOSS` `[M]` `[K]`
* **[Stellar Tweaks](https://github.com/kanaodnd/Stellar-Tweaks) ⭐ 112 | 🐛 1 | 📅 2026-09-19** - Adjusts scheduling to balance device performance and efficiency. `Proprietary` `[M]` `[K]` `[A]`
* **[Aether OptExt](https://github.com/NetizenNemo/Aether_OptExt) ⭐ 105 | 🐛 1 | 🌐 Rust | 📅 2026-11-26** - Pins app and game threads to chosen CPU cores through per-package and per-thread-name rules, with eBPF-accelerated process tracking and automatic allocation for apps without a rule. Built for the Aether scheduler. `FOSS` `[M]` `[K]`
* **[MaxManager](https://github.com/nader295/MaxManager) ⭐ 99 | 🐛 2 | 📅 2026-11-23** - Monitors and adjusts CPU, GPU, RAM, zRAM and thermal settings. `Proprietary` `[M]` `[K]`
* **[SpeedCool](https://github.com/Llucs/SpeedCool-Magisk-Module) ⚠️ Archived** - Adjusts performance and thermal settings. `Proprietary` `[M]`
* **[Dynamic System Tweaks Magisk Module](https://github.com/PS2ClassicsVault/Dynamic-System-Tweaks-Magisk-Module) ⭐ 48 | 🐛 1 | 🌐 Shell | 📅 2026-10-28** - Applies system performance tweaks on supported ARM devices running Android 10+. `FOSS` `[M]`
* **[TNF Tweaker](https://github.com/topnotchfreaks/tnf_tweaker) ⚠️ Archived** - Tweaks devices running the TopNotchFreaks and Zephyr kernels. `FOSS` `[K]`
* **[IA Optimizer](https://github.com/TeyZen18/IA_Optimizer) ⭐ 0 | 🐛 0 | 🌐 Rust | 📅 2026-11-20** - Adaptive performance and battery optimizer with a std-only Rust daemon and a Kotlin companion app. Eco/Balanced/Performance profiles, live telemetry, an in-game panel and charging controls; kernel writes are verified by read-back with automatic rollback. `FOSS` `[M]` `[K]` `[A]`
* **[⭐ 3C All-in-One Toolbox](https://play.google.com/store/apps/details?id=ccc71.at.free)** - Monitors and controls Android device settings and performance. `Proprietary`
* **[Scene](https://omarea.com/#/)** - Tunes CPU and GPU behavior and monitors performance, battery and apps from a root system toolkit. ROOT mode needs a paid license after a 15-day trial. `Proprietary`

## Task & Process Management

* **[TaskManager](https://github.com/RohitKushvaha01/TaskManager) ⭐ 730 | 🐛 5 | 🌐 C++ | 📅 2026-12-01** - Task Manager inspired from gnome system monitor for android.Must read [F-Droid inclusion](https://github.com/RohitKushvaha01/TaskManager/issues/24) ⭐ 730 | 🐛 5 | 🌐 C++ | 📅 2026-12-01 `FOSS` | [▶️](https://play.google.com/store/apps/details?id=com.rk.taskmanager)
* **[Shappky](https://github.com/YasserNull/shappky) ⭐ 667 | 🐛 19 | 🌐 Kotlin | 📅 2026-10-19** - Stops background apps using root or Shizuku permissions. `FOSS` `[M]`
* **[No More Background](https://github.com/adil192/no_more_background) ⭐ 397 | 🐛 13 | 🌐 Dart | 📅 2026-11-01** - Stops selected Android apps from running in the background. `FOSS` | [🌱](https://f-droid.org/en/packages/com.adilhanney.no_more_background/)
* **[Appzuku](https://github.com/northmendo/Appzuku) ⭐ 217 | 🐛 1 | 🌐 Java | 📅 2026-03-29** - Stops background apps using root or Shizuku permissions. `FOSS`
* **[KillMyApps](https://github.com/dedeadend/KillMyApps) ⭐ 139 | 🐛 1 | 🌐 Java | 📅 2026-11-21** - Terminates background processes through root or Shizuku to free RAM and save battery, with scheduled auto-kill and a Quick Settings tile. `FOSS`
* **[XMillet](https://github.com/univers629/XMillet) ⭐ 81 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-02** - Controls and monitors per-app freezing and power policies on Xiaomi HyperOS. `FOSS` `[LSP]`
* **[Greenify4Magisk/KSU Reborn](https://github.com/Drsexo/Greenify4Magisk-KSU-Reborn) ⭐ 66 | 🐛 0 | 🌐 Shell | 📅 2026-02-16** - Installs Greenify as a privileged system app to enable Boost Mode. `FOSS` `[M]` `[K]` `[A]`
* **[Operator](https://github.com/by-architect/Operator) ⭐ 55 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-18** - Monitors and terminates Android processes. `FOSS` | [🌱](https://apt.izzysoft.de/fdroid/index/apk/com.byarchitect.operator)
* **[Service Keeper](https://github.com/sklndev/Service-Keeper) ⭐ 45 | 🐛 3 | 🌐 Dart | 📅 2026-09-24** - Monitors background services, accessibility services and notification listeners, restarting or re-enabling them when the system kills them, with per-service intervals, boot persistence and an audit log. Uses Shizuku for privileged access. `FOSS`
* **[ProcessKeepAlive](https://github.com/Xposed-Modules-Repo/io.github.guys222.processkeepalive) ⭐ 43 | 🐛 0 | 📅 2026-11-30** - Prevents selected apps from being killed in the background by hooking the system framework on AOSP and LineageOS. `Proprietary` `[LSP]`
* **[Time Stop](https://github.com/TACPR/com.liuml.apptimelimiter) ⭐ 16 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-12** - Per-app usage limits finer than system screen time: daily and group quotas, session plans, schedules, PIN protection, cooldowns and in-window blocking panels. Uses LSPosed when a hook is active, otherwise accessibility plus usage access, with optional root or Shizuku force-stop. Android 8.1+. `FOSS` `[LSP]`
* **[LightFreeze](https://github.com/yudigaga/LightFreeze) ⭐ 4 | 🐛 0 | 🌐 Java | 📅 2026-11-21** - Freezes and unfreezes apps on demand with root or Shizuku, using tag-based rules, batch actions and optional event-driven refreezing through the libxposed system scope. Android 13+. `Proprietary` `[LSP]`
* **[ColorOSBgManager](https://github.com/Xposed-Modules-Repo/io.github.yukino1111.colorosbgmanager) ⭐ 1 | 🐛 0 | 📅 2026-11-30** - Controls per-app background freezing, autostart and power policies on ColorOS 16. `Proprietary` `[LSP]`

# Privacy

**Privacy** tools for rooted Android devices - root apps, Magisk modules, KernelSU modules, LSPosed modules and
other tools for improving privacy and controlling data access: hiding private files and apps, preventing
tracking, spoofing your device identity or location, and isolating apps from your data.

> \[!TIP]
> Related: [Security](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/apps-and-modules/security.md) tools and [Ad Blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/apps-and-modules/ad-blocking.md)
> stop trackers at the network level. See the [Glossary](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/apps-and-modules) for badge meanings.

## App Isolation

* **[TargetedHide](https://github.com/VisionR1/TargetedHide) ⭐ 61 | 🐛 0 | 🌐 C++ | 📅 2026-10-11** - Hides selected files, folders and packages from specific apps. `FOSS` `[LSP]`
* **[App Clone](https://github.com/doccstat/appclone) ⭐ 20 | 🐛 0 | 🌐 Java | 📅 2026-11-30** - Runs more copies of an app than Android's built-in app cloning allows, and lists, opens, freezes or removes each copy. Android 13+. `FOSS` `[LSP]`
* **[Insular](https://gitlab.com/secure-system/Insular)** - Isolates apps in a work profile using an Island fork. `FOSS` | [🌱](https://f-droid.org/packages/com.oasisfeng.island.fdroid)
* **[Shelter](https://gitea.angry.im/PeterCxy/Shelter)** - Isolate and clone apps in a work profile. `FOSS` | [🌱](https://f-droid.org/app/net.typeblog.shelter)

## Device ID & Spoofing

* **[Device Faker](https://github.com/Seyud/device_faker/) ⭐ 941 | 🐛 0 | 🌐 Rust | 📅 2026-11-30** - Spoofs device models separately for different apps using Zygisk. `FOSS` `[M]` `[K]`
* **[DeviceID/SSAID Changer](https://github.com/sidex15/deviceidchanger) ⭐ 292 | 🐛 4 | 🌐 HTML | 📅 2026-09-29** - Changes SSAID and device ID through a WebUI. `FOSS` `[M]` `[K]`
* **[SpoofMyDevice](https://github.com/BuSung-dev/SpoofMyDevice) ⭐ 199 | 🐛 16 | 🌐 Java | 📅 2026-07-19** - Builds, saves and applies spoofed Android device profiles to selected apps. `FOSS` `[LSP]`
* **[MACsposed](https://github.com/DavidBerdik/MACsposed) ⭐ 163 | 🐛 10 | 📅 2026-08-17** - Adds support for MAC Address spoofing to Android 12 through 15. `Proprietary` `[LSP]`
* **[DeviceSpoofLab](https://github.com/yubunus/DeviceSpoofLab-Magisk) ⭐ 157 | 🐛 1 | 🌐 Shell | 📅 2026-10-03** - Spoofs device identifiers and per-app Android ID through a configurable persona with a WebUI. Disable before updates; soft reboots may retain spoofed values. `FOSS` `[M]` `[K]` `[A]`
* **[DeviceSpoofLab-Hooks](https://github.com/yubunus/DeviceSpoofLab-Hooks) ⭐ 142 | 🐛 2 | 🌐 Java | 📅 2026-10-02** - Spoofs device identifiers, build properties, telephony, network, locale and WebView surfaces inside scoped app processes. `FOSS` `[LSP]`
* **[HideMyAndroid](https://github.com/Xposed-Modules-Repo/com.wowsoftware.hidemyandroid/) ⭐ 127 | 🐛 0 | 📅 2026-12-01** - Provides profile isolation and device spoofing. `Proprietary` `[LSP]`
* **[Privacy Kit](https://github.com/Xposed-Modules-Repo/com.sal.privacykit) ⭐ 98 | 🐛 0 | 📅 2026-10-15** - Per-app Android identifier spoofing for LSPosed. `Proprietary` `[LSP]`
* **[MAC Editor for Android](https://github.com/jqssun/android-mac-editor) ⭐ 72 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-16** - Changes the Wi-Fi MAC address on Android. `FOSS` `[LSP]`
* **[Geergit](https://github.com/pyshivam/geergit-discussion) ⭐ 69 | 🐛 14 | 📅 2026-05-03** - Changes device identifiers visible to apps. `Proprietary` `[LSP]`
* **[Telephony Spoofer](https://github.com/BrianWalczak/TelephonySpoofer) ⭐ 53 | 🐛 0 | 🌐 Java | 📅 2026-03-07** - Spoofs cellular information, including eSIM compatibility. `FOSS` `[LSP]`
* **[SSAID (Android ID Modifier)](https://github.com/HSSkyBoy/AndroidIDChange) ⭐ 49 | 🐛 0 | 🌐 Kotlin | 📅 2026-08-17** - Views, changes and backs up Android SSAIDs. `FOSS` `[LSP]`
* **[Mantle](https://github.com/get-mantle/Mantle) ⭐ 36 | 🐛 0 | 📅 2026-04-06** - Masks hardware IDs, advertising IDs, build properties, carrier and SIM data, Wi-Fi and Bluetooth MAC addresses, and location per app. `Proprietary` `[LSP]`
* **[VirtualRegion](https://github.com/Xposed-Modules-Repo/io.github.zhou6514ctrl.virtualregion) ⭐ 31 | 🐛 0 | 📅 2026-11-28** - Feeds apps a fake location, Wi-Fi, cell tower, Bluetooth, SIM, language and timezone setup, per app or system-wide, with saved setups and recorded routes. Not permitted for use in China. `Proprietary` `[LSP]`
* **[YumyHook](https://github.com/Xposed-Modules-Repo/com.yumito.yumyhook) ⭐ 23 | 🐛 0 | 📅 2026-10-09** - System-level device spoofing with anti-detection: fake build properties, SIM data, identifiers and location per app. `Proprietary` `[LSP]`
* **[Mantle Verify](https://github.com/get-mantle/Mantle-Verify) ⭐ 22 | 🐛 0 | 📅 2026-03-01** - Companion diagnostics app that shows the device, network and account identifiers regular apps can read, and confirms which spoofed values are active. `Proprietary`
* **[Privacy Kit Lite](https://github.com/Mohithash/privacy-kit-lite) ⭐ 7 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-13** - Local-only per-app Android identifier spoofing with configurable LSPosed runtime hooks. `FOSS` `[LSP]` | [🌱](https://f-droid.org/en/packages/com.sal.privacykit.lite/)
* **[DoppId](https://github.com/andrielc/doppid) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2026-11-29** - Gives selected apps their own `android_id`, advertising ID, app set ID and Widevine device ID, at the settings file and Binder level, while every other app keeps the real values. `FOSS` `[M]` `[K]`
* **[Device Changer](https://deviceschanger.org)** - Configures device identifiers, build fingerprint, and OS properties per app via Zygisk for QA and compatibility testing. `Proprietary` `[M]`

## Location & GPS

* **[XposedFakeLocation](https://github.com/noobexon1/XposedFakeLocation) ⭐ 799 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Allows you to spoof your device's location globally or for specific apps without using "mock location" from the developer options. `FOSS` `[LSP]`
* **[Hide Mock Location](https://github.com/auag0/HideMockLocation) ⚠️ Archived** - Hides mock-location settings from apps. `FOSS` `[LSP]`
* **[AnyDoor](https://github.com/zhaoyuxiangyyds-lab/AnyDoor) ⭐ 268 | 🐛 4 | 🌐 Java | 📅 2026-09-20** - GPS spoofing by hooking the system location service, hides Wi-Fi, cell and GNSS leaks, with map picker. `FOSS` `[LSP]`
* **[AnyWhere](https://github.com/cxOrz/AnyWhere) ⭐ 186 | 🐛 0 | 🌐 Java | 📅 2026-11-14** - Simulates location for testing location-based apps. `FOSS` `[LSP]`
* **[Location Joystick](https://github.com/fzer0x/LocationJoystick) ⭐ 172 | 🐛 0 | 📅 2026-09-09** - Spoofs location in real time using an on-screen joystick. `Proprietary` `[LSP]`
* **[HLocation](https://github.com/sparr-sherrya/hlocation-release) ⭐ 101 | 🐛 9 | 🌐 Kotlin | 📅 2026-11-30** - Location spoofing framework that synchronizes fake GPS and related environment signals across system and app processes for more consistent location virtualization. `FOSS` `[LSP]`
* **[Location Indicator Whitelist](https://github.com/gilbsgilbs/LocationIndicatorWhitelist) ⭐ 54 | 🐛 10 | 🌐 Kotlin | 📅 2026-11-27** - Hides the location indicator for selected apps on Android 12+. `FOSS` `[LSP]`
* **[LocationMax](https://github.com/Xposed-Modules-Repo/com.huaMax) ⭐ 23 | 🐛 0 | 📅 2026-09-15** - Simulates location on rooted Android devices. `Proprietary` `[LSP]`
* **[Fake GPS](https://github.com/Xposed-Modules-Repo/io.github.mwarevn.fakegps) ⭐ 19 | 🐛 0 | 📅 2026-11-20** - Spoofs GPS system-wide or per app, with route simulation, a joystick, track recording and replay, scheduled actions and sensor and network side-channel hiding. `Proprietary` `[LSP]`
* **[xPoint](https://github.com/hazbu/xPoint) ⭐ 9 | 🐛 2 | 🌐 Kotlin | 📅 2026-10-15** - Hooks `android.location.Location` and the Geocoder API to feed spoofed coordinates to scoped apps, persisting them across reboots through a content provider. Android 8.0+. `FOSS` `[LSP]`
* **[Latebris](https://github.com/ianlyoo/latebris) ⭐ 5 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-22** - Plays back a saved GPS position, Wi-Fi scan and LTE cell list together for testing location-dependent apps, scoped to chosen apps through LSPosed with the mock flag cleared. Android 12+. `FOSS` `[LSP]`

## Privacy Tools

* **[⭐ Amarok](https://github.com/deltazefiro/Amarok-Hider) ⭐ 3,367 | 🐛 64 | 🌐 Java | 📅 2026-08-11** - Hides selected files and apps. `FOSS` | [🌱](https://f-droid.org/zh_Hans/packages/deltazero.amarok.foss/)
* **[Tarnhelm](https://github.com/lz233/Tarnhelm) ⭐ 798 | 🐛 8 | 🌐 Kotlin | 📅 2026-08-13** - Cleans tracking parameters from shared links. `FOSS` `[LSP]`
* **[IAmNotADeveloper](https://github.com/xfqwdsj/IAmNotADeveloper) ⭐ 648 | 🐛 12 | 🌐 Kotlin | 📅 2026-12-01** - Hides the status of Android developer settings from apps. `FOSS` `[LSP]`
* **[FuseHide](https://github.com/XiaoTong6666/FuseHide) ⭐ 521 | 🐛 4 | 🌐 C++ | 📅 2026-11-30** - Hides chosen storage paths from MediaProvider on Android 12+ at runtime, and debugs/fixes `Android/data` Unicode casefold scenarios. `FOSS` `[LSP]`
* **[FuseFixer](https://github.com/5ec1cff/FuseFixer) ⭐ 519 | 🐛 2 | 🌐 C | 📅 2026-04-14** - Hooks the MediaProvider Fuse Daemon to stop apps probing package existence through `Android/data` directory quirks (Unicode casefold tricks). `FOSS` `[LSP]`
* **[PrivacyFlip](https://github.com/dorumrr/privacyflip) ⭐ 340 | 🐛 2 | 🌐 Kotlin | 📅 2026-11-19** - Automatically disables/enables Wi-Fi, Bluetooth, mobile data, location services, NFC, and even camera/microphone sensors based on lock/unlock state. `FOSS` | [🌱](https://f-droid.org/packages/io.github.dorumrr.privacyflip/)
* **[ScreenshotFaker](https://github.com/Huai-Tian/ScreenshotFaker) ⭐ 288 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-13** - Protects on-screen content from being captured in screenshots, recordings and screen sharing, with anti-detection features. `FOSS` `[LSP]`
* **[Ghost Mode](https://github.com/Foxlape/GhostMode) ⭐ 243 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-02** - Makes incoming calls unavailable while keeping mobile data active. `FOSS` `[LSP]`
* **[microG Installer Revived Again](https://github.com/spacealtctrl/microg_installer_revived_again) ⭐ 179 | 🐛 7 | 🌐 Vue | 📅 2026-11-01** - Installs microG components and MapsV1 as privileged system apps. `FOSS` `[M]` `[K]`
* **[DuckUSB](https://github.com/Bouteillepleine/DuckUSB) ⭐ 93 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-27** - Makes apps read USB debugging, wireless debugging and Developer Options as OFF while they stay enabled. `Proprietary` `[M]` `[K]` `[LSP]`
* **[Transparent Screenshot](https://github.com/Dszsu/Transparent_screenshot) ⭐ 63 | 🐛 0 | 🌐 Java | 📅 2026-11-03** - Hides app windows from screenshots, recordings and screen casting. `FOSS` `[LSP]`
* **[Doppel](https://github.com/akano12/Doppel) ⭐ 44 | 🐛 1 | 🌐 Java | 📅 2026-12-02** - Hands apps fake device IDs, location, contacts and other data instead of blocking the request, so they keep working, and lists each call with the real and fake value. Continues XPrivacyLua. Android 8.1+. `FOSS` `[LSP]`
* **[GreenDotHide](https://github.com/Dorian399/GreenDotHide) ⭐ 35 | 🐛 0 | 🌐 Java | 📅 2026-10-14** - Hides the green dot indicating sensitive permission use. Works only on MIUI/HyperOS. `FOSS` `[LSP]`
* **[VirtualNet](https://github.com/saadnahid7/VirtualNet) ⭐ 25 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-01** - Controls whether each app sees Wi-Fi, mobile data or both. `FOSS` `[LSP]`
* **[Oplus16 Hide Zoom Window](https://github.com/jhl337/Oplus16_HideZoomWindow) ⭐ 24 | 🐛 0 | 🌐 Java | 📅 2026-01-24** - Hides small windows from screenshots and screen recordings (designed for ColorOS 16). `FOSS` `[LSP]`
* **[ClipBait](https://github.com/pgntgz/ClipBait) ⭐ 20 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-26** - Intercepts clipboard reads in `system_server` and answers them with decoy text or blocks them, while the active input method's own paste still works. Android 10 to 17. `FOSS` `[LSP]`
* **[MIUI Blank Pass Ultra](https://github.com/a285865818-crypto/miui-blank-pass-ultra) ⭐ 11 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-28** - Returns empty data for selected app permissions while reporting them as granted; some access paths remain unblocked. `Proprietary` `[LSP]`
* **[Turn Off Sensors](https://github.com/KatelynTheStargazer/TurnOffSensors-Magisk) ⭐ 6 | 🐛 0 | 🌐 Shell | 📅 2026-05-12** - Disables device sensors on startup via the sensor\_privacy service on Android. `FOSS` `[M]`
* **[Stop Services](https://github.com/LeanxModulostk/Stop_Service) ⭐ 5 | 🐛 0 | 🌐 HTML | 📅 2026-12-01** - Stops a configurable list of logging and telemetry services at boot; its default list also includes thermal services. `Proprietary` `[M]` `[K]`
* **[Do Not Try Accessibility Reborn](https://github.com/zjz-Beiming/DoNotTryAccessibility-Reborn) ⭐ 0 | 🐛 0 | 🌐 Kotlin | 📅 2026-09-04** - Prevents blacklisted apps from seeing enabled accessibility services, with optional hiding of the installed service list and hot-reloading config. `FOSS` `[LSP]`
* **[MicroGPlus](https://bitgapps.io/extra)** - Installs microG services and other useful apps. `Proprietary` `[M]` `[K]`

# Security

**Security** tools for rooted Android devices - root apps, Magisk modules, KernelSU modules, LSPosed modules and
firewalls for hardening your device, controlling which apps can reach the network, and auditing what runs on it.

> \[!TIP]
> Related: [Privacy](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/apps-and-modules/privacy.md) covers data-access control and spoofing;
> [Networking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/apps-and-modules/networking.md) covers VPNs, proxies and connection tools.

## Firewalls & Filtering

* **[PCAPdroid](https://github.com/emanuele-f/PCAPdroid#pcapdroid) ⭐ 5,339 | 🐛 46 | 🌐 Java | 📅 2026-12-01** - Lets you track, analyze and block the connections made by the other apps in your device. `FOSS` | [🌱](https://f-droid.org/packages/com.emanuelef.remote_capture) | [▶️](https://play.google.com/store/apps/details?id=com.emanuelef.remote_capture)
* **[NetGuard](https://github.com/M66B/NetGuard) ⭐ 4,052 | 🐛 1 | 🌐 Java | 📅 2026-08-01** - Controls internet access per app and address over Wi-Fi and mobile data without root. `FOSS`
* **[AFWall+](https://github.com/ukanth/afwall) ⭐ 3,558 | 🐛 203 | 🌐 Java | 📅 2026-12-02** - Iptables-based firewall with per-app network control. `FOSS` | [🌱](https://f-droid.org/packages/dev.ukanth.ufirewall/) | [▶️](https://play.google.com/store/apps/details?id=dev.ukanth.ufirewall)
* **[ShizuWall](https://github.com/AhmetCanArslan/ShizuWall) ⭐ 2,617 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-28** - Android firewall without VPN powered by Shizuku / local ADB daemon / Root. `FOSS` | [🌱](https://f-droid.org/packages/com.arslan.shizuwall/) | [▶️](https://play.google.com/store/apps/details?id=com.arslan.shizuwall)
* **[Athena](https://github.com/Kin69/Athena) ⭐ 754 | 🐛 41 | 🌐 Kotlin | 📅 2026-12-02** - Material You (Material 3) firewall and ad blocker that works seamlessly on both rooted and non-rooted devices. `FOSS` | [▶️](https://play.google.com/store/apps/details?id=com.kin.athena)
* **[De1984 Firewall](https://github.com/dorumrr/de1984) ⭐ 534 | 🐛 2 | 🌐 Kotlin | 📅 2026-11-18** - A privacy-focused Firewall and Package Manager for Android devices. `FOSS` | [🌱](https://apt.izzysoft.de/fdroid/index/apk/io.github.dorumrr.de1984)
* **[Net Switch](https://github.com/Rem01Gaming/net-switch) ⭐ 362 | 🐛 4 | 🌐 JavaScript | 📅 2025-11-08** - Blocks selected apps from accessing the internet. `FOSS` `[M]` `[A]`
* **[Fyrypt](https://github.com/mirfatif/Fyrypt) ⭐ 86 | 🐛 2 | 📅 2026-12-01** - Android firewall with UID + PID rules, dnscrypt-proxy management, and per-app live network monitoring. `Proprietary`

## Security Tools

> \[!NOTE]
>
> **FLAG\_SECURE** is a window-level security flag in Android that **prevents the window's content from appearing in screenshots** or being captured during screen recordings.

* **[Always Trust User Certificates](https://github.com/NVISOsecurity/AlwaysTrustUserCerts) ⭐ 2,627 | 🐛 9 | 🌐 Shell | 📅 2026-11-30** - Copies installed user CA certificates into the system trust store so all apps trust them. Changes device-wide trust; Android 7 to 16. `Proprietary` `[M]` `[K]`
* **[StrykerOSS](https://github.com/zalexdev/strykerapp) ⭐ 2,213 | 🐛 40 | 🌐 Java | 📅 2026-10-17** - Bundles a curated set of network, wireless and web security tools into a single rooted-Android application for penetration testing. `FOSS`
* **[⭐ Move Certificate](https://github.com/ys1231/MoveCertificate) ⭐ 2,045 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-01** - Moves user certificates into the system trust store on Android 7 to 16. `FOSS` `[M]` `[K]` `[A]`
* **[SafetyCore Placeholder](https://github.com/daboynb/Safetycore-placeholder) ⭐ 1,446 | 🐛 0 | 📅 2026-09-28** - Placeholder APK that keeps Google SafetyCore from being installed or updated again, thanks to a signature mismatch. `FOSS`
* **[⭐ Enable Screenshot](https://github.com/LSPosed/DisableFlagSecure) ⭐ 1,434 | 🐛 11 | 🌐 Java | 📅 2026-11-20** - Enables screenshots in restricted apps and disables screenshot detection on Android 14+ and screen-recording detection on Android 15+. `FOSS` `[LSP]`
* **[⭐ Flag Secure Patcher](https://github.com/j-hc/FlagSecurePatcher) ⚠️ Archived** - Patches services jars on-device to disable screenshot restrictions and listeners. `FOSS` `[M]`
* **[CaptureSposed](https://github.com/99keshav99/CaptureSposed) ⭐ 321 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-01** - Disables the screenshot detection API on Android 14. `FOSS` `[LSP]`
* **[Cert-Fixer](https://github.com/pwnlogs/cert-fixer) ⭐ 295 | 🐛 0 | 🌐 Shell | 📅 2026-07-07** - Installs custom CA certificates to Android's system certificate store. `FOSS` `[M]`
* **[ih8SecureLock](https://github.com/j-hc/ih8SecureLock) ⭐ 223 | 🐛 4 | 🌐 C++ | 📅 2026-11-13** - Prevents apps from blocking or detecting screenshots using Zygisk. `FOSS` `[M]` `[K]`
* **[WPAForge](https://github.com/wlmosv-png/wpaforge) ⭐ 212 | 🐛 0 | 🌐 Java | 📅 2026-11-25** - Wi-Fi audit tool for rooted Android that builds candidates from the target SSID and hints and verifies each one with a real association, plus WPS PIN and split-halving attacks, LAN recon and offline `.cap`/`.hc22000` checks. `FOSS`
* **[AlternativeUnlockXposed](https://github.com/leohearts/AlternativeUnlockXposed) ⭐ 210 | 🐛 8 | 🌐 Kotlin | 📅 2026-10-13** - Unlock your Android phone with an alternative PIN. `FOSS` `[LSP]`
* **[VD-Infos](https://github.com/VD171/VD-Infos) ⭐ 201 | 🐛 0 | 🌐 C++ | 📅 2026-12-02** - Diagnostics app that shows what apps can read from your device: fingerprint, attestation, and root, tamper and hook detection signals. `FOSS` `[M]` `[K]` `[A]`
* **[Zygisk Cacerts](https://github.com/vvb2060/zygisk_cacerts) ⭐ 197 | 🐛 1 | 🌐 C++ | 📅 2026-01-14** - Replaces the local root certificate store with the AOSP CA certificate list. `Proprietary` `[M]` `[K]`
* **[TapDucky](https://github.com/iodn/tap-ducky) ⭐ 195 | 🐛 10 | 🌐 Dart | 📅 2026-11-28** - Runs DuckyScript on rooted Android devices with USB gadget support. `FOSS`  | [🌱](https://f-droid.org/en/packages/org.kaijinlab.tap_ducky/)
* **[Just Trust Me Pro](https://github.com/hang666/JustTrustMePro) ⭐ 191 | 🐛 7 | 🌐 Kotlin | 📅 2026-08-27** - Disables SSL certificate checking for the purposes of auditing an app with cert pinning. `FOSS` `[M]`
* **[⭐ SSL Killer](https://github.com/Xposed-Modules-Repo/com.simo.ssl.killer) ⭐ 179 | 🐛 0 | 📅 2026-08-04** - Bypasses SSL certificate pinning in supported apps. `Proprietary` `[LSP]`
* **[Biometric Bypass Module](https://github.com/hxreborn/biometric-bypass) ⭐ 165 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-01** - Fast-forwards face unlock by skipping the biometric confirmation step in System UI on Android 10+. `FOSS` `[LSP]` | [🌱](https://f-droid.org/packages/eu.rafareborn.biometricbypass)
* **[OneShot Extended](https://github.com/chickendrop89/OneShot-Extended) ⭐ 150 | 🐛 0 | 🌐 Python | 📅 2026-11-15** - Performs various WPS attacks without the requirement of monitor mode. `FOSS` `[M]` `[K]`
* **[Anti SafetyCore](https://github.com/Astoritin/AntiSafetyCore) ⭐ 138 | 🐛 1 | 🌐 Shell | 📅 2026-04-21** - Blocks Google from quietly installing Android System SafetyCore and Android System Key Verifier by holding the package names with differently signed placeholder apps. `FOSS` `[M]` `[K]` `[A]`
* **[Custom Certificate Authorities](https://github.com/Magisk-Modules-Alt-Repo/custom-certificate-authorities) ⭐ 97 | 🐛 4 | 🌐 Shell | 📅 2026-06-15** - Moves user-installed certificate authorities into the system trust store, making them trusted by all apps. `FOSS` `[M]`
* **[Android-FlagSecure-Disabler](https://github.com/BlassGO/Android-FlagSecure-Disabler) ⭐ 84 | 🐛 1 | 🌐 Shell | 📅 2026-05-13** - Disables secure-window and screenshot-observer restrictions, with a DRM compatibility workaround. `FOSS` `[M]` `[K]`
* **[CertBridge](https://github.com/Eikeitsu/CertBridge) ⭐ 76 | 🐛 0 | 🌐 Shell | 📅 2026-12-01** - Merges Reqable, ProxyPin and custom PEM certificates into the Android system trust store without rewriting the system partition, with a WebUI, hot mount and automatic APEX Conscrypt injection on Android 14+. Android 7-16. `FOSS` `[M]` `[K]` `[A]`
* **[Biometric App Lock](https://github.com/hxreborn/biometric-app-lock) ⭐ 72 | 🐛 14 | 🌐 Kotlin | 📅 2026-11-30** - Locks apps you choose behind fingerprint or face unlock. `FOSS` `[LSP]`
* **[FLAG\_SECURE-next](https://github.com/Dev97633/FLAG_SECURE-next) ⭐ 60 | 🐛 0 | 🌐 Kotlin | 📅 2026-01-15** - Disables FLAG\_SECURE globally, allowing secure windows to be screenshotted and recorded. `Proprietary` `[LSP]`
* **[NoShot Zygisk](https://github.com/LyraVoid/NoShot) ⭐ 34 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-26** - Removes FLAG\_SECURE capture restrictions for selected apps using Zygisk. `FOSS` `[M]` `[K]` `[A]`
* **[FreeUnlock](https://github.com/TheWhiteDog9487/FreeUnlock) ⭐ 23 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-14** - Disables Android's 72-hour requirement to unlock with a password. Weakens screen-lock security; state resets on reboot. `FOSS` `[LSP]`
* **[TrustAnyCert](https://github.com/gorkemgun/TrustAnyCert) ⭐ 19 | 🐛 0 | 🌐 HTML | 📅 2026-04-22** - Installs CA certificates into the system trust store from a WebUI, including an APEX bypass on Android 14 and newer. Changes trust for all apps. `FOSS` `[M]` `[K]` `[A]`
* **[Smali Patcher Reborn](https://github.com/saadnahid7/SmaliPatcherReborn) ⭐ 7 | 🐛 1 | 🌐 C# | 📅 2026-11-17** - Patches services.jar on the device to hide the mock-location flag, allow screenshots in secure windows and more on Android 10-17. `FOSS` `[M]` `[K]` `[A]`
* **[Custom Certificates](https://github.com/YujiaCheng1996/custom-certificates) ⭐ 5 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-27** - Adds custom certificates to the system trust store. `FOSS` `[M]` `[K]`
* **[PinGuard](https://github.com/khiqwq/PinGuard/blob/main/README_EN.md) ⭐ 2 | 🐛 0 | 🌐 Kotlin | 📅 2026-04-17** - Requires a fingerprint or password to unpin screen-pinned apps. `FOSS` `[LSP]`

# Ad Blocking

**Ad blocking** for rooted Android devices - root apps, Magisk modules, KernelSU modules, LSPosed modules and
hosts/DNS-based tools that block ads, trackers and malware system-wide, in every app and browser.

> \[!TIP]
> Use the [complete Android ad-blocking tutorial](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/general-guides/android-adblocking.md) for setup and
> troubleshooting. The sections below separate hosts-based blockers from DNS/network filters; see
> [firewall tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/security.md) for per-app filtering.

## Ad & Tracker Blocking

* **[⭐ AdAway](https://github.com/AdAway/AdAway) ⭐ 9,698 | 🐛 679 | 🌐 C | 📅 2026-11-11** - Blocks ads using a hosts file with root or a local VPN without root. `FOSS` | [🌱](https://f-droid.org/packages/org.adaway)
* **[BlockAds](https://github.com/pass-with-high-score/blockads-android) ⭐ 2,910 | 🐛 69 | 🌐 Kotlin | 📅 2026-11-30** - System‑wide ad, tracker, & malware filtering, custom blocklists, per‑app controls etc. `FOSS` | [🌱](https://f-droid.org/packages/app.pwhs.blockads)
* **[⭐ Bindhosts](https://github.com/bindhosts/bindhosts) ⭐ 1,578 | 🐛 16 | 🌐 JavaScript | 📅 2026-11-29** - Provides a self-updating systemless hosts file for ad blocking. `FOSS` `[M]` `[K]` `[A]`
* **[Systemless Hosts for KernelSU](https://github.com/symbuzzer/systemless-hosts-KernelSU-module) ⭐ 652 | 🐛 9 | 🌐 Shell | 📅 2025-09-26** - Provides the systemless hosts file that AdAway and similar blockers need on KernelSU and APatch. `FOSS` `[K]` `[A]`
* **[AdClose](https://github.com/Xposed-Modules-Repo/com.close.hook.ads/) ⭐ 574 | 🐛 5 | 📅 2026-04-08** - Blocks ads by intercepting ad SDK loading and advertising requests in apps. `Proprietary` `[LSP]`
* **[Magisk Ad Blocking Module](https://github.com/pantsufan/Magisk-Ad-Blocking-Module) ⭐ 572 | 🐛 18 | 📅 2026-12-02** - Blocks ads using a systemless hosts file. `FOSS` `[M]`
* **[Re-Malwack](https://github.com/ZG089/Re-Malwack) ⭐ 510 | 🐛 3 | 🌐 C | 📅 2026-11-14** - Blocks ads, malware and trackers using a configurable hosts file. `FOSS` `[M]` `[A]`
* **[F\*ck AD](https://github.com/hujiayucc/Fuck-AD) ⭐ 506 | 🐛 2 | 🌐 Kotlin | 📅 2026-09-15** - Blocks ads in supported Android apps. `FOSS` `[LSP]`
* **[StevenBlock](https://github.com/mikropsoft/StevenBlock) ⭐ 328 | 🐛 2 | 🌐 Shell | 📅 2026-11-11** - Blocks ads, trackers and malware using a systemless hosts file and configurable blocklists. `FOSS` `[M]` `[A]`
* **[BlockAds Module](https://github.com/pantsufan/BlockAds) ⭐ 219 | 🐛 2 | 📅 2026-12-02** - Blocks ads in Android apps using hosts files. `FOSS` `[M]` `[K]`
* **[Cubic-AdBlock](https://github.com/Vaz15k/Cubic-AdBlock) ⭐ 80 | 🐛 1 | 🌐 Python | 📅 2026-12-01** - Blocks ads using a hosts file. `FOSS` `[M]`
* **[Discover Ads Filter](https://github.com/hxreborn/discover-ads-filter) ⭐ 57 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-30** - Hides sponsored cards and ads from the Google Discover feed in the Pixel Launcher -1 screen and inside the Google app itself. `FOSS` `[LSP]`
* **[Magical Protection](https://github.com/programminghoch10/MagicalProtection) ⭐ 47 | 🐛 1 | 🌐 Shell | 📅 2026-09-09** - Blocks ads using a systemless hosts file. `FOSS` `[M]`
* **[Marketing Notification Blocker](https://github.com/lm060719/io.mo.mnblocker) ⭐ 47 | 🐛 1 | 🌐 Java | 📅 2026-11-30** - Blocks marketing and spam push notifications. `FOSS` `[LSP]`
* **[AdAway Helper](https://github.com/DEMONNICA/AdAway-Helper) ⭐ 18 | 🐛 0 | 🌐 Shell | 📅 2026-10-23** - Mounts a hosts file so AdAway can work on KernelSU and its variants. `FOSS` `[M]` `[K]` `[A]`
* **[Ads Kill](https://github.com/Shuoh118/Ads-kill) ⭐ 10 | 🐛 2 | 🌐 Java | 📅 2026-11-26** - Removes splash screens and in-app ads in scoped Android apps by hooking common ad SDKs and ad views. `FOSS` `[LSP]`
* **[AdGuard](https://adguard.com/en/adguard-android/overview.html)** - Blocks ads and trackers on Android. `Proprietary`
* **[Blokada](https://blokada.org/)** - Blocks ads using a local VPN. `Proprietary`

## DNS & Network Filtering

* **[AdGuardHome for Root](https://github.com/twoone-3/AdGuardHomeForRoot/blob/main/README_en.md#adguardhome-for-root) ⭐ 1,628 | 🐛 11 | 🌐 JavaScript | 📅 2026-12-01** - Runs AdGuard Home as a local DNS server to filter ads, trackers and malware. `FOSS` `[M]` `[A]`
* **[personalDNSfilter](https://github.com/IngoZenz/personaldnsfilter) ⭐ 963 | 🐛 68 | 🌐 Java | 📅 2026-11-28** - Filters ads, malware and tracking domains with a local DNS proxy supporting DoH and DoT. `FOSS` | [🌱](https://f-droid.org/packages/dnsfilter.android/)
* **[Pi-hole-for-Android](https://github.com/DesktopECHO/Pi-hole-for-Android) ⭐ 673 | 🐛 0 | 🌐 Shell | 📅 2025-12-26** - Pi-hole/Unbound Raspbian APK installer for Android 5.0+ devices. `FOSS`
* **[DNS Toggle](https://github.com/ELowry/DNSToggle) ⭐ 179 | 🐛 5 | 🌐 Kotlin | 📅 2026-11-22** - Toggles Private DNS through the Quick Settings panel. `FOSS`
* **[ForceDNS Cloudflare](https://github.com/LuferOS/forcedns_Magisk-kernelsu) ⭐ 14 | 🐛 2 | 🌐 Shell | 📅 2026-09-14** - Forces all standard DNS traffic (port 53) to use 1.1.1.1 via iptables. Overrides network DNS. `FOSS` `[M]` `[K]`
* **[Hosts Manager Lite](https://play.google.com/store/apps/details?id=awais.hostsmanager.lite)** - Edits the system hosts file. `Proprietary`

# App Modifications

This category covers app patchers (including YouTube), social and browser mods, media and camera tools, signature and verification changes, and LSPosed modules. Most entries require root or LSPosed.

> \[!NOTE]
> Clicking an entry opens its **Source Code** page (GitHub/GitLab etc.) for `FOSS` apps, otherwise the
> **Google Play Store** listing.

## App Patchers

* **[ReVanced Magisk Module by j-hc](https://github.com/j-hc/revanced-magisk-module) ⭐ 7,750 | 🐛 4 | 🌐 Shell | 📅 2026-12-01** - Builds patched app modules and non-root APKs using ReVanced or compatible patches. `FOSS` `[M]` `[K]`
* **[ReVanced Extended](https://github.com/NoName-exe/revanced-extended) ⭐ 4,263 | 🐛 4 | 🌐 Shell | 📅 2026-11-27** - Builds patched YouTube and YouTube Music apps for root and non-root installations. `FOSS` `[M]` `[K]`
* **[NexAlloy](https://github.com/NexAlloy/NexAlloy) ⭐ 3,217 | 🐛 4 | 🌐 Kotlin | 📅 2026-12-02** - Applies Morphe and ReVanced-based patches to supported apps, including YouTube. Requires root. `FOSS` `[LSP]`
* **[NexFusion](https://github.com/a092devs/NexFusion) ⭐ 51 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Applies runtime patches to supported apps without modifying or re-signing APKs. `FOSS` `[LSP]`
* **[⭐ Morphe](https://morphe.software/)** - Patches supported apps to add features and customizations. `FOSS`
* **[Lucky Patcher](https://www.luckypatchers.com/)** - App patcher and modifier (use with caution). `Proprietary`
* **[ReVanced](https://revanced.app/)** - Patches apps such as YouTube and Spotify to add features and customizations. `FOSS`

> \[!TIP]
> Also check out [Morphe Patches list ↗](https://morphe-patches.software/)

## App Mods

* **[FingerprintPay](https://github.com/eritpchy/FingerprintPay) ⭐ 4,599 | 🐛 5 | 🌐 Java | 📅 2026-10-31** - Enables fingerprint payment via WeChat, Alipay, Taobao, Tencent QQ, and UnionPay on phones that support fingerprint recognition. `FOSS` `[M]` `[A]` `[LSP]`
* **[PureNGA](https://github.com/chr233/PureNGA) ⭐ 1,165 | 🐛 7 | 🌐 Kotlin | 📅 2026-11-26** - Removes ads and sponsored content from the NGA forum app, with LSPatch support. `FOSS` `[LSP]`
* **[Nuke](https://github.com/dartcv/Nuke) ⭐ 757 | 🐛 71 | 📅 2026-10-21** - Adds feature extensions, interface customization and ad filtering to QQ, WeChat and Douyin. Closed source. `Proprietary` `[LSP]`
* **[Rboard Theme Manager](https://github.com/DerTyp7214/RboardThemeManagerV3) ⚠️ Archived** - Manages Gboard themes and sound settings. `FOSS` `[LSP]`
* **[⭐ GPhotosUnlimited](https://github.com/Rev4N1/GPhotosUnlimited) ⭐ 489 | 🐛 0 | 🌐 C++ | 📅 2026-11-30** - Spoofs a Pixel identity in Google Photos to change backup eligibility; verify storage usage with Google. `FOSS` `[M]` `[K]` `[A]`
* **[Deekseep](https://github.com/lllucccian/Deekseep) ⭐ 482 | 🐛 7 | 🌐 Java | 📅 2026-11-05** - Adds account, chat, image, interface, and local API tools to the official DeepSeek Android app. `FOSS` `[LSP]`
* **[AM++](https://github.com/Zennmn/AM-plus-plus/blob/main/README.en.md) ⭐ 445 | 🐛 26 | 🌐 Kotlin | 📅 2026-12-02** - Apple Music enhancements: tablet dual-pane player, lyric blur and custom lyric fonts, TTML lyric injection, song title correction and Liquid Glass navigation. `FOSS` `[LSP]`
* **[ReVanced Xposed Spotify](https://github.com/TheWinner02/ReVancedXposed_Spotify) ⭐ 303 | 🐛 1 | 🌐 Kotlin | 📅 2026-06-16** - Adds Spotify UI themes and a module menu through LSPosed. Root required; server checks since January 2026 break ad blocking and downloads. `FOSS` `[LSP]`
* **[Xposed Translate Text](https://github.com/tianci-sh/XPTranslateText) ⭐ 191 | 🐛 15 | 🌐 Java | 📅 2025-12-16** - Translates app text using on-device ML Kit, Gemini or Google APIs. `FOSS` `[LSP]`
* **[GMS Flags Reborn](https://github.com/polodarb/GMS-Flags-Reborn) ⭐ 181 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-15** - Views and overrides Google Phenotype feature flags in supported Google apps; requires root. `FOSS` `[LSP]`
* **[Play Store Adblock](https://github.com/hxreborn/playstore-adblock) ⭐ 145 | 🐛 1 | 🌐 Kotlin | 📅 2026-12-01** - Removes sponsored listings and ads from the Google Play Store. `FOSS` `[LSP]`
* **[GboardHook](https://github.com/chenyue404/GboardHook) ⭐ 142 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-07** - Modifies the number of clipboard items displayed and their expiration time. `FOSS` `[LSP]`
* **[Pixel Mask](https://github.com/kinginu/PixelMask) ⭐ 114 | 🐛 56 | 🌐 Kotlin | 📅 2026-11-04** - Spoofs a Pixel profile inside Google Photos to enable Pixel-specific features. `FOSS` `[LSP]`
* **[BetterHeybox](https://github.com/Mrmiaomrzh/BetterHeybox) ⭐ 111 | 🐛 11 | 🌐 Kotlin | 📅 2026-11-29** - Adds ad filtering, interface tweaks and downloads to Heybox (Xiaoheihe). `FOSS` `[LSP]`
* **[Pixelify Infinity](https://github.com/samson910022/pixelify-google-photos-modern) ⭐ 109 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-18** - Spoofs Pixel properties and feature flags in Google Photos; availability depends on Google. `FOSS` `[LSP]`
* **[AmznKiller](https://github.com/hxreborn/amznkiller) ⭐ 100 | 🐛 4 | 🌐 Kotlin | 📅 2026-11-23** - Hides sponsored content and ads in the Amazon Shopping app. `FOSS` `[LSP]`
* **[KGPT](https://github.com/eluea/KGPT) ⭐ 90 | 🐛 7 | 🌐 Java | 📅 2026-08-25** - Integrates generative AI such as ChatGPT into the keyboard. `FOSS` `[LSP]`
* **[XposedPhotosFix](https://github.com/RevealedSoulEven/XposedPhotosFIX) ⭐ 76 | 🐛 0 | 🌐 Java | 📅 2026-08-05** - Prevents Google Photos app from merging all folders into Camera and creates separate albums for each folder, useful for backups. `FOSS` `[LSP]`
* **[Yandex Maps Patcher](https://github.com/Xposed-Modules-Repo/ru.bluecat.yandexmapspatcher) ⭐ 70 | 🐛 0 | 📅 2026-07-26** - Hides ads and intrusive services in the Yandex Maps app. `Proprietary` `[LSP]`
* **[GText](https://github.com/comewhy/com.comewhy.gtext) ⭐ 62 | 🐛 0 | 📅 2026-11-25** - Replaces text that other apps display, using exact-match or regular-expression rules, including launcher app names and system UI text; an overlay lets you tap a word on screen to make a rule. Android 14 to 17. `Proprietary` `[LSP]`
* **[F\*\*k Solid Explorer](https://github.com/fzer0x/fucksolidexplorer) ⭐ 56 | 🐛 0 | 🌐 Kotlin | 📅 2026-01-23** - Unlocks premium features and removes ads in Solid Explorer. `FOSS` `[LSP]`
* **[Spicy EX](https://github.com/amarinne/spicy-ex) ⭐ 51 | 🐛 1 | 🌐 Java | 📅 2026-11-28** - Adds Spicy lyrics, translation and interface tweaks to Spotify. `FOSS` `[LSP]`
* **[SpotifyNext](https://github.com/Xposed-Modules-Repo/cc.meteormc.spotifynext) ⭐ 50 | 🐛 0 | 📅 2026-11-03** - Adds lyric, playback and ad-blocking tweaks to Spotify through an Xposed module. The source mirror ships no code or license. `Proprietary` `[LSP]`
* **[Enhance Google Phone](https://github.com/Rove24/EnhanceGooglePhone) ⭐ 46 | 🐛 2 | 🌐 Java | 📅 2026-10-04** - Unlocks call recording and other features in Google Phone. `FOSS` `[LSP]`
* **[MiFitnessAdAway](https://github.com/hao1196561270/MiFitnessAdAway) ⭐ 44 | 🐛 2 | 🌐 Java | 📅 2026-09-16** - Removes ads from Xiaomi Mi Fitness 3.0+. `FOSS` `[LSP]`
* **[Gboard Material Expressive Black](https://github.com/hxreborn/gboard-material-expressive-black) ⭐ 40 | 🐛 4 | 🌐 Kotlin | 📅 2026-12-01** - Adds a black Gboard background on Android 16. `FOSS` `[LSP]`
* **[Index Record](https://github.com/zimya/index_record) ⭐ 36 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-27** - Archives posts viewed in Zhihu, Weibo, Tieba, Douban, X, Threads, Reddit, Bluesky and other apps by hooking their network traffic, keeping local snapshots with reading history and diffs. `FOSS` `[LSP]`
* **[Ding](https://github.com/comewhy/io.github.comewhy.ding) ⭐ 34 | 🐛 1 | 📅 2026-12-02** - Adds message privacy, automation and interface controls to DingTalk. `Proprietary` `[LSP]`
* **[YouTube Hide Ads](https://github.com/MrxSiN/YouTubeHideAds) ⭐ 28 | 🐛 3 | 🌐 Brainfuck | 📅 2026-12-02** - Removes video, feed, search and Shorts ads from the official YouTube app, skips sponsor segments reported to SponsorBlock, and adds fullscreen brightness and volume swipes. `FOSS` `[LSP]`
* **[NSG Tweaks](https://github.com/h3nnes/nsg-tweaks) ⭐ 27 | 🐛 0 | 🌐 Java | 📅 2026-11-17** - Extends NSG (QuickTest) with additional columns, rows, signaling tools, and log-replay improvements. Current releases support qtrun v4.8.14, not the Google Play version. `FOSS` `[LSP]`
* **[KeyFlux](https://github.com/NawafCode/KeyFlux) ⭐ 25 | 🐛 4 | 🌐 Kotlin | 📅 2026-07-02** - Customizes Gboard with hidden features and clipboard enhancements. `FOSS` `[LSP]`
* **[AA Mods](https://github.com/ImNoammm/aa-mods) ⭐ 23 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-17** - Adds launcher start, a recents button, phone apps on the car screen and microG without telemetry to Android Auto using Vector. `FOSS` `[LSP]`
* **[GH FastPass](https://github.com/hxreborn/gh-fast-pass) ⭐ 21 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-01** - Closes the verification screen after a request is approved in the GitHub Android app. `FOSS` `[LSP]`
* **[VDExtra](https://github.com/git-morin/io.github.git_morin.vdextra) ⭐ 16 | 🐛 0 | 🌐 Nim | 📅 2026-11-25** - Adds UI translations and an extended bitrate range to the Virtual Desktop VR streaming app. Early stage and tested only on Quest 3 with Virtual Desktop 1.34.x; the app itself still needs a license. `FOSS` `[LSP]`
* **[Timeline Unlocker](https://github.com/SherlockChiang/ReLocationReportEnabler) ⭐ 15 | 🐛 11 | 🌐 Java | 📅 2026-11-21** - Lets GMS Location History / Timeline be enabled on devices whose SIM is registered in a region where Google has restricted the feature. `FOSS` `[LSP]`
* **[Yandex Music Downloader](https://github.com/errorman-awful/YMDownloaderXposed) ⭐ 13 | 🐛 4 | 📅 2025-12-11** - Downloads tracks from Yandex Music. `Proprietary` `[LSP]`
* **[Pixel Photos Evolved](https://github.com/MrxSiN/PixelPhotosEvolved) ⭐ 12 | 🐛 2 | 🌐 Brainfuck | 📅 2026-11-25** - Spoofs Pixel identities for Google Photos backup and adds Video Boost controls; storage eligibility is decided by Google. `FOSS` `[LSP]`
* **[Gboard+](https://github.com/Xposed-Modules-Repo/io.github.kvmy666.gboardplus) ⭐ 10 | 🐛 0 | 📅 2026-10-10** - Gboard toolbar with a clipboard vault for text and images, shortcuts, cursor and trackpad tools and screenshot capture. `Proprietary` `[LSP]`
* **[Gmail Hide Ads](https://github.com/MrxSiN/GmailHideAds) ⭐ 10 | 🐛 1 | 🌐 Brainfuck | 📅 2026-11-23** - Removes sponsored rows from Gmail by collapsing them before the list is measured. `FOSS` `[LSP]`
* **[Pulp](https://github.com/Xposed-Modules-Repo/io.github.mianxyz.fanqiecustomizer) ⭐ 7 | 🐛 0 | 📅 2026-11-23** - Customizes the Fanqie Novel interface and blocks reader ads and promotions. `Proprietary` `[LSP]`
* **[ReelsBlock](https://github.com/Xposed-Modules-Repo/io.github.sfsakhawat999.reelsblock) ⭐ 3 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-08** - Stops endless short-video scrolling: swiping to the next Short, Sample or Reel does nothing in YouTube, YouTube Music, Instagram and Facebook, and Shorts links are blocked in Chromium browsers, 1DM and Firefox. `FOSS` `[LSP]`
* **[1DM+ M3 Expressive Theme](https://github.com/Xposed-Modules-Repo/io.github.freesol916.idmtheme) ⭐ 2 | 🐛 0 | 📅 2026-12-01** - Adds wallpaper-based colors and customizable rounded dialogs to 1DM+. `Proprietary` `[LSP]`
* **[Oplati Name Fix](https://github.com/atorixa/oplati-name-fix) ⭐ 2 | 🐛 0 | 🌐 Java | 📅 2026-11-23** - Rewrites the name and avatar initials that the Oplati (by.lwo.oplati) app displays, without touching the account, server data or app data. Works with Vector and LSPosed on KernelSU, APatch or Magisk. `FOSS` `[LSP]`
* **[LSpot](https://codeberg.org/dapsvi/LSpot)** - Blocks ads in Spotify by intercepting OkHttp requests to ad endpoints. `FOSS` `[LSP]`

## Browser Mods

* **[BetterVia](https://github.com/JiGuroLGC/BetterVia) ⭐ 1,507 | 🐛 3 | 🌐 JavaScript | 📅 2026-11-29** - Changes Via browser whitelist, screenshot protection, components and themes. `FOSS` `[LSP]`
* **[⭐ ChromeXt](https://github.com/JingMatrix/ChromeXt) ⭐ 1,193 | 🐛 12 | 🌐 Kotlin | 📅 2026-12-01** - UserScript and DevTools support for Chromium-based and WebView-based browsers. `FOSS` `[LSP]`
* **[EdgeX](https://github.com/SoClear/EdgeX) ⭐ 180 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-24** - Adds UI tweaks and functional changes to Microsoft Edge on Android. `FOSS` `[LSP]`
* **[FoldDevtools](https://github.com/achyuki/FoldDevtools) ⭐ 49 | 🐛 1 | 🌐 Kotlin | 📅 2025-11-04** - Enables Chrome DevTools debugging for Android WebViews. `FOSS` `[LSP]`
* **[Fxxk-MiBrowser](https://github.com/DuhMatt/Fxxk-MiBrowser) ⭐ 44 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Redirects forced Xiaomi Browser links to the system default browser. `FOSS` `[LSP]`
* **[SBPlus](https://github.com/Xposed-Modules-Repo/com.sbplus.browser) ⭐ 3 | 🐛 0 | 🌐 Java | 📅 2026-11-22** - Adds a download bridge to third-party managers, userscript management, user-agent spoofing, region switching, bookmark import and export, and m3u8 media sniffing to Samsung Internet. `Proprietary` `[LSP]`

## Signature & Verification

* **[⭐ Core Patch N](https://github.com/LSPosed/CorePatch) ⭐ 3,628 | 🐛 11 | 🌐 Kotlin | 📅 2026-11-15** - Disables Android APK signature verification. `FOSS` `[LSP]`
* **[⭐ Pairipfix](https://github.com/ahmedmani/pairipfix) ⭐ 726 | 🐛 23 | 🌐 Java | 📅 2026-04-20** - Bypasses the "Get this app from Play" screen that appears when installing Android apps as an APK instead of from the Google Play Store. `FOSS` `[LSP]`
* **[F\*\*k Google License](https://github.com/JiGuroLGC/FuckGoogleLicense) ⭐ 247 | 🐛 0 | 🌐 Java | 📅 2026-08-16** - Bypasses Google license verification. `FOSS` `[LSP]`
* **[Core Patch N for One UI 9](https://github.com/igorcv88/CorePatch-OneUI9) ⭐ 9 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-05** - Bypasses APK signature and downgrade checks on Android 17 and One UI 9. Tested on Galaxy S25 Ultra with firmware S938BXXUCZZI4. `FOSS` `[LSP]`

## Social Media Mods

### Bilibili

* **[BBZQ](https://github.com/HSSkyBoy/BBZQ) ⭐ 699 | 🐛 10 | 🌐 Kotlin | 📅 2026-11-30** - Removes Bilibili ads and adds link-cleaning, copy and download controls on Android 9+. `FOSS` `[LSP]`
* **[Bilibili Innocent Lab](https://github.com/jichuo1/Bilibili_Innocent_Lab) ⭐ 197 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Filters Bilibili ads and content and adds playback, copy and interface controls. `FOSS` `[LSP]`
* **[Bili2233](https://github.com/ch6vip/lsposed-bili-sponsorblock) ⭐ 19 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-23** - Skips or mutes SponsorBlock segments during playback in the Bilibili international client using community segment data. `FOSS` `[LSP]`

### Discord

* **[RevengeXposed](https://github.com/revenge-mod/revenge-xposed) ⭐ 220 | 🐛 2 | 🌐 Kotlin | 📅 2026-10-24** - Bootstraps the Revenge bundle inside the Discord Android process and bridges its plugin system to the platform. Provides a root installation method for Revenge. `FOSS` `[LSP]`
* **[Revenge](https://github.com/revenge-mod/revenge-bundle-next) ⚠️ Archived** - Modifies the Discord Android client. Upstream is discontinued and archived. `FOSS`
* **[Kettu](https://github.com/C0C0B01/KettuXposed) ⭐ 53 | 🐛 0 | 🌐 Kotlin | 📅 2026-09-25** - A Discord mobile app client modification continuing Bunny's mission. `FOSS` `[LSP]`

### Facebook

* **[Chat Head Enabler](https://github.com/NeonOrbit/ChatHeadEnabler) ⭐ 101 | 🐛 1 | 🌐 Java | 📅 2025-12-06** - Lets you choose between chat head and bubble in Facebook Messenger. `FOSS` `[LSP]`
* **[Facebook App Ads Remover](https://github.com/Xposed-Modules-Repo/tn.loukious.facebookappadsremover) ⭐ 81 | 🐛 2 | 📅 2026-11-19** - Removes ads from Facebook app. `FOSS` `[LSP]`

### Line

* **[Knot](https://github.com/2b-zipper/Knot) ⭐ 180 | 🐛 1 | 🌐 Java | 📅 2026-11-30** - Adds message privacy, notification and interface controls to LINE. `FOSS` `[LSP]`

### QQ

* **[QAuxiliary](https://github.com/cinit/QAuxiliary) ⭐ 5,841 | 🐛 258 | 🌐 Java | 📅 2026-12-01** - Customizes QQ and TIM, based on QNotified. `FOSS` `[LSP]`
* **[XAutoDaily](https://github.com/LuckyPray/XAutoDaily) ⭐ 1,645 | 🐛 43 | 🌐 Kotlin | 📅 2026-11-29** - Automates check-ins and selected tasks in QQ and TIM. `FOSS` `[LSP]`
* **[QFun](https://github.com/oneQAQone/QFun) ⭐ 362 | 🐛 1 | 🌐 Java | 📅 2026-12-02** - Adds features such as anti-recall and interface customization to QQ and TIM. `FOSS` `[LSP]`
* **[TCQT Module](https://github.com/callng/TCQT) ⭐ 329 | 🐛 10 | 🌐 Kotlin | 📅 2026-12-01** - Intercepts and retains retracted messages in the Android QQ and TIM clients. `FOSS` `[LSP]`
* **[NewQStory](https://github.com/Xposed-Modules-Repo/lin.xposed/) ⭐ 157 | 🐛 0 | 📅 2026-06-20** - Adds features and tweaks to QQ. `Proprietary` `[LSP]`
* **[QWish](https://github.com/Xposed-Modules-Repo/top.qwish.xposed) ⭐ 14 | 🐛 0 | 📅 2026-11-23** - Adds anti-recall, message timestamps and group helpers to QQ, blocks some in-app ads, and loads online scripts and emoji packs. Android 8.1+ on arm64-v8a. `Proprietary` `[LSP]`

### Reddit

> \[!IMPORTANT]
>
> All Reddit patches require: [Morphe App ↗](https://morphe.software/)

* **[Morphe Reddit Patches](https://github.com/MorpheApp/morphe-patches#-patches-list) ⭐ 5,320 | 🐛 564 | 🌐 Java | 📅 2026-12-02** - Adds ad hiding, media downloads and interface controls to Reddit using Morphe. `FOSS`
* **[Patcheddit](https://github.com/wchill/patcheddit) ⭐ 876 | 🐛 19 | 🌐 Java | 📅 2026-12-02** - Adds Reddit patches for viewing deleted posts and comments and accessing banned subreddits. `FOSS`
* **[Adobo Patches](https://github.com/jkennethcarino/adobo/) ⭐ 321 | 🐛 32 | 🌐 Kotlin | 📅 2026-11-29** - Adds Reddit ad blocking and interface tweaks through Morphe or ReVanced. `FOSS`

### Telegram

* **[TMoe](https://github.com/cinit/TMoe) ⭐ 1,427 | 🐛 21 | 🌐 Java | 📅 2026-07-19** - Hides sponsored messages and removes copy restrictions in supported third-party Telegram clients. `FOSS` `[LSP]`
* **[Killergram](https://github.com/shatyuka/Killergram) ⭐ 592 | 🐛 0 | 🌐 Java | 📅 2026-10-25** - Removes sponsored messages from Telegram. `FOSS` `[LSP]`
* **[TeleVip](https://github.com/Xposed-Modules-Repo/com.my.televip/) ⭐ 347 | 🐛 0 | 📅 2026-07-11** - Modifies Telegram with options to hide seen status and unlock channel restrictions. `Proprietary` `[LSP]`
* **[Telegami](https://github.com/aoya111/Telegami) ⭐ 268 | 🐛 26 | 🌐 Kotlin | 📅 2026-12-01** - Hides Telegram activity indicators and preserves deleted or edited messages. `FOSS` `[LSP]`
* **[Telegram Speed Hook](https://github.com/araafroyall/Telegram-Speed-Hook) ⭐ 167 | 🐛 0 | 🌐 Java | 📅 2026-08-12** - Changes Telegram file and media download speeds. `FOSS` `[LSP]`
* **[GramSieve](https://github.com/Xposed-Modules-Repo/com.tianqianguai.gramsieve) ⭐ 82 | 🐛 0 | 🌐 Java | 📅 2026-12-02** - Filters messages and adds anti-recall and edit history features to Telegram. `FOSS` `[LSP]`
* **[Re: TeleVIP](https://github.com/Xposed-Modules-Repo/io.github.re_televip.televip) ⭐ 53 | 🐛 0 | 📅 2026-12-01** - Adds privacy controls, ad blocking and media-saving tools to Telegram and its forks. `Proprietary` `[LSP]`
* **[Telegram Tweaks](https://github.com/Xposed-Modules-Repo/ru.mike.telegramtweaks) ⭐ 30 | 🐛 1 | 📅 2026-06-29** - Removes Telegram action-bar stories and blocks the unmute button. `Proprietary` `[LSP]`

### Threads

* **[Threads Hide Ads](https://github.com/MrxSiN/ThreadsHideAds) ⭐ 22 | 🐛 2 | 🌐 Brainfuck | 📅 2026-11-26** - Removes ads from Threads app. `FOSS` `[LSP]`

### TikTok

* **[NukeApp-OSS](https://github.com/dartcv/NukeApp-OSS) ⭐ 296 | 🐛 7 | 🌐 Kotlin | 📅 2026-11-25** - Adds ad filtering, read-receipt controls and playback tweaks to Douyin. `FOSS` `[LSP]`
* **[Douyin Enhancer](https://github.com/twyora/DouyinEnhancer) ⭐ 224 | 🐛 7 | 🌐 Kotlin | 📅 2026-11-29** - Adds media saving, feed filtering and playback controls to Douyin. `FOSS` `[LSP]`
* **[Toki](https://github.com/MeiYongAI/Toki) ⭐ 138 | 🐛 3 | 🌐 Kotlin | 📅 2026-10-08** - Adds feed filters, playback controls, media tools and region settings to supported TikTok versions. `FOSS` `[LSP]`
* **[TiktokPatchXposed](https://github.com/hik0w/TiktokPatchXposed) ⭐ 98 | 🐛 12 | 🌐 Java | 📅 2026-11-14** - Adds ad blocking, downloads and interface customization to TikTok. `FOSS` `[LSP]`
* **[DouAi](https://github.com/yudigaga/DouAi) ⭐ 69 | 🐛 0 | 🌐 Java | 📅 2026-12-01** - Adds feed filtering, UI cleanup, playback gesture and speed controls, media download options and AI-assisted comment and message tools to Douyin (Chinese TikTok). `Proprietary` `[LSP]`
* **[TikTok AntiBurn](https://github.com/0mnr0/TikTokAntiBurn) ⭐ 54 | 🐛 2 | 🌐 Java | 📅 2026-11-15** - Overlays TikTok interface elements to reduce screen burn-in. `FOSS` `[LSP]`
* **[TikProfileBanner](https://github.com/vanquzie/TikProfileBanner) ⭐ 18 | 🐛 0 | 🌐 Java | 📅 2026-10-02** - Lifts the account allow-list check that hides TikTok's profile banner ("Add background") button. Targets TikTok 47.1.3. `FOSS` `[LSP]`
* **[TikFreed](https://github.com/Xposed-Modules-Repo/io.github.ba6_oss.tikfreed) ⭐ 13 | 🐛 0 | 📅 2026-11-03** - Overrides SIM, carrier, locale, timezone and GPS region parameters, hides ads and promotional cards, and adds playback speed and comment translation controls to the international TikTok client. `Proprietary` `[LSP]`

### WeChat

* **[WeChat Auxiliary](https://github.com/HdShare/WAuxiliary_Public) ⭐ 4,075 | 🐛 12 | 🌐 Kotlin | 📅 2026-10-01** - Various tweaks for WeChat. `Proprietary` `[LSP]`
* **[WeChatTablet](https://github.com/Xposed-Modules-Repo/top.hookvip.wxtablet) ⭐ 393 | 🐛 5 | 🌐 Kotlin | 📅 2026-09-28** - Enables the tablet interface and features in the WeChat mobile app. `Proprietary` `[LSP]`
* **[Wren](https://github.com/Xposed-Modules-Repo/top.haif.xposed) ⭐ 80 | 🐛 0 | 📅 2026-11-25** - Adds various chat and media tweaks to WeChat. `Proprietary` `[LSP]`
* **[Inkhide](https://github.com/Xposed-Modules-Repo/com.lu.wxmask272) ⭐ 53 | 🐛 0 | 📅 2026-11-10** - Hides selected contacts throughout WeChat. `Proprietary` `[LSP]`
* **[NewMiko](https://modules.lsposed.org/module/im.mingxi.miko/)** - Various tweaks related to  WeChat app. `Proprietary` `[LSP]`

### Weibo

* **[ReWeibo](https://github.com/Xposed-Modules-Repo/com.tianqianguai.reweibo) ⭐ 40 | 🐛 1 | 🌐 Java | 📅 2026-11-22** - Removes splash and timeline ads from Weibo Lite, forces a newest-first timeline, and saves your reading position so the feed reopens where you stopped. `Proprietary` `[LSP]`

### WhatsApp

* **[⭐ WAEnhancer](https://github.com/Dev4Mod/WaEnhancer) ⭐ 1,943 | 🐛 300 | 🌐 Kotlin | 📅 2026-12-02** - Adds privacy controls, deleted-message recovery and media downloads to WhatsApp. `FOSS` `[LSP]`
* **[WaEnhancer X](https://github.com/WaEnhancerX/WaEnhancerX) ⭐ 595 | 🐛 82 | 🌐 Kotlin | 📅 2026-11-28** - Adds privacy, anti-delete, media and interface controls to WhatsApp and WhatsApp Business. `FOSS` `[LSP]`
* **[WAPlus](https://github.com/RevealedSoulEven/WAPlusXposed) ⭐ 61 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-28** - Unlocks selected themes, icons and other customization features in WhatsApp and WhatsApp Business. `FOSS` `[LSP]`
* **[WaThemer](https://github.com/ayane-04/wathemer) ⭐ 23 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-30** - Themes WhatsApp with custom colors, chat bubble shapes, wallpapers, fonts, icons, system bars and a Liquid Glass mode. Requires Android 12+. `FOSS` `[LSP]`
* **[WaDeepDark](https://github.com/Dhangofa/WaDeepDark) ⭐ 10 | 🐛 0 | 🌐 Java | 📅 2026-07-15** - Forces black backgrounds in the official WhatsApp client on rooted devices. Needs LSPosed; Android 9 and newer. `FOSS` `[LSP]`
* **[F\*\*kMeta](https://github.com/fzer0x/FuckMeta) ⭐ 6 | 🐛 0 | 📅 2026-09-08** - Blocks Meta AI in WhatsApp, including its floating button, suggestions and prompt shortcuts. Closed source; Android 11 and newer with LSPosed. `Proprietary` `[LSP]`

### X/Twitter

* **[⭐ Piko Patches](https://github.com/crimera/piko) ⭐ 6,179 | 🐛 234 | 🌐 Java | 📅 2026-12-02** - Hides promoted posts, accounts, trends and suggestions in X using Morphe patches. `FOSS`
* **[Re:X](https://github.com/Xposed-Modules-Repo/one.dot.rex) ⭐ 397 | 🐛 0 | 📅 2026-11-27** - Customizes the X interface, colors and navigation and adds media downloads. `Proprietary` `[LSP]`
* **[XTQ](https://github.com/Xposed-Modules-Repo/com.tianqianguai.xtq) ⭐ 121 | 🐛 0 | 📅 2026-12-02** - Adds browsing history, translation and media downloads to X 12.35.0. `Proprietary` `[LSP]`
* **[XBlocker](https://github.com/bileizhen/xblocker) ⭐ 58 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-24** - Hides spam replies, promoted content and selected categories in the X Android app. `FOSS` `[LSP]`
* **[Twitter Hide Ads](https://github.com/MrxSiN/TwitterHideAds) ⭐ 28 | 🐛 0 | 🌐 Brainfuck | 📅 2026-11-13** - Stops promoted posts in the X Android app before they are drawn, re-resolving obfuscated targets per app version. `FOSS` `[LSP]`

### Zalo

* **[ZaloXposed](https://github.com/ElectroHeavenVN/ZaloXposed) ⭐ 37 | 🐛 0 | 🌐 Java | 📅 2026-11-29** - Adds anti-recall, anti-delete, ad hiding, tracking protection and UI tweaks to Zalo. Experimental. `FOSS` `[LSP]`
* **[Zalo Patch](https://github.com/amarinne/zalo-patch) ⭐ 23 | 🐛 4 | 🌐 Java | 📅 2026-11-25** - Cleans up Zalo interfaces, filters promotional notifications and blocks analytics and advertising services. Supports specific Zalo versions. `FOSS` `[LSP]`

> \[!TIP]
> Also check out [App Patchers section](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/app-modifications.md)

## Media & Camera Mods

* **[GlassMic](https://github.com/lm060719/io.mo.glassmic) ⭐ 92 | 🐛 4 | 🌐 Kotlin | 📅 2026-11-25** - Lets you route an imported audio file into target recording apps through AudioRecord/AAudio hooks. `FOSS` `[LSP]`
* **[xCam](https://github.com/hazbu/xCam) ⭐ 59 | 🐛 3 | 🌐 Kotlin | 📅 2026-10-15** - Replaces live camera feeds and photo captures with virtual media sources. `FOSS` `[LSP]`
* **[MYCAM](https://github.com/elementtime6969/mycam) ⭐ 32 | 🐛 2 | 📅 2026-12-02** - Replaces supported apps' camera feeds with local media or RTMP on rooted Android; offers an optional LSPosed mode and paid access. `Proprietary` `[LSP]`
* **[AlmaZoom](https://github.com/zz5644934-design/almazoom) ⭐ 30 | 🐛 3 | 🌐 Java | 📅 2026-11-27** - Extends digital zoom in Samsung Camera; specific One UI camera versions require Vector and the Xiaomi Camera version is experimental. `Proprietary` `[LSP]`
* **[VideoSpeed](https://github.com/MarsGao/io.github.MarsGao.speed) ⭐ 22 | 🐛 0 | 🌐 Java | 📅 2026-10-17** - Adjusts video playback speed across multiple apps. `FOSS` `[LSP]`
* **[CamSpoof](https://github.com/indramccaslin/CamSpoof) ⭐ 0 | 🐛 0 | 🌐 Java | 📅 2026-10-09** - Spoofs camera make and model in photo EXIF metadata without changing the system-wide device identity. `Proprietary` `[LSP]`

# Debloating

**Debloating** removes preinstalled bloatware and system apps you never asked for. These debloating apps and
Magisk/KernelSU modules work on rooted devices to uninstall, freeze or hide unwanted packages - improving
privacy, battery life and performance.

## Debloating Apps & Modules

> \[!TIP]
> **Related Guide**: [Complete Debloating Tutorial](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)

* **[⭐ Canta](https://github.com/samolego/Canta) ⭐ 8,016 | 🐛 42 | 🌐 Kotlin | 📅 2026-12-02** - Uninstall any app without root using [Shizuku](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/development.md). `FOSS` | [🌱](https://f-droid.org/en/packages/io.github.samolego.canta/) | [▶️](https://play.google.com/store/apps/details?id=io.github.samolego.canta)
* **[De-Bloater](https://github.com/sunilpaulmathew/De-Bloater) ⭐ 813 | 🐛 50 | 🌐 Java | 📅 2026-05-25** - Removes unwanted system apps using Magisk. `FOSS` | [🌱](https://f-droid.org/packages/com.sunilpaulmathew.debloater) | [▶️](https://play.google.com/store/apps/details?id=com.sunilpaulmathew.debloater)
* **[System App Nuker](https://github.com/ChiseWaguri/systemapp_nuker) ⭐ 274 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-28** - Debloats system apps through a WebUI. `FOSS` `[M]` `[A]`
* **[Scalpel](https://github.com/Enginex0/Scalpel) ⭐ 57 | 🐛 3 | 🌐 TypeScript | 📅 2026-03-23** - Removes system apps and promotes user apps to system apps through a WebUI. `FOSS` `[M]` `[K]` `[A]`
* **[EXA System App Remover](https://play.google.com/store/apps/details?id=exa.free.saux)** - Uninstalls unwanted system apps. `Proprietary`
* **[System app remover](https://play.google.com/store/apps/details?id=com.jumobile.manager.systemapp)** - Uninstalls apps, moves apps between storage locations and manages APK files. `Proprietary`

# File Management

**File management** for rooted Android devices - file managers with full root access, storage cleaning apps and
Magisk/KernelSU modules, and file & partition tools for power users.

> \[!TIP]
> Related: [Backup & Restore](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/apps-and-modules/backup.md) protects your files and app data before you clean or flash anything.

## Cleaning

* **[⭐ SD Maid 2/SE](https://github.com/d4rken-org/sdmaid-se) ⭐ 8,349 | 🐛 25 | 🌐 Kotlin | 📅 2026-12-01** - Removes orphaned app data, caches and duplicate files, with scheduled maintenance and root or ADB support. `FOSS` | [🌱](https://f-droid.org/en/packages/eu.darken.sdmse/) | [▶️](https://play.google.com/store/apps/details?id=eu.darken.sdmse)
* **[Cleaner Royall](https://github.com/araafroyall/Cleaner-Royall) ⭐ 255 | 🐛 0 | 🌐 HTML | 📅 2026-11-16** - Cleans files on Android devices. `Proprietary` `[LSP]`
* **[CZero](https://github.com/Xocio/CZero) ⭐ 191 | 🐛 0 | 📅 2026-11-22** - Cleans the cache of frequently used apps, and adds background suppression, empty-folder cleanup, and F2FS garbage collection. `FOSS` `[M]` `[K]` `[A]`
* **[ClearBox](https://github.com/FLYCOM-E/ClearBox) ⭐ 67 | 🐛 0 | 🌐 C | 📅 2026-11-27** - Cleans caches and files using configurable rules, including scheduled cleanup. `FOSS` `[M]` `[K]` `[A]`
* **[Cache Cleaner Widget](https://gitlab.com/Zinaro/CacheCleanerWidget)** - Clears app caches in one tap using root. `FOSS` | [🌱](https://f-droid.org/packages/com.zinaro.cachecleanerwidget/)

## File & Partition Tools

* **[USB Mass Storage](https://github.com/Enginex0/UsbMassStorage) ⭐ 88 | 🐛 4 | 🌐 Kotlin | 📅 2026-04-02** - Presents an Android device as a USB mass-storage drive. `FOSS` `[M]` `[K]` `[A]`
* **[StorageFixer](https://github.com/omersusin/StorageFixer) ⭐ 66 | 🐛 5 | 🌐 Java | 📅 2026-08-03** - Root app, with an optional Xposed module, that repairs the broken `Android/data`, `Android/obb` and `Android/media` directories and appops left by Android 16 QPR1+ on AOSP-based ROMs. `FOSS` `[LSP]`
* **[StorageRedirect](https://github.com/AcE77505/storage-redirect-module) ⭐ 19 | 🐛 1 | 🌐 Java | 📅 2026-10-20** - Redirects an app's external storage directories to its own private data directory, bypassing the Android 11+ FUSE forwarding layer. `FOSS` `[LSP]`
* **[HEX Editor](https://github.com/reiryuki/HEX-Editor-Magisk-Module) ⭐ 14 | 🐛 0 | 🌐 Shell | 📅 2026-10-18** - Allows HEX Editor to access all directories without permissive SELinux. `FOSS` `[M]` `[K]` `[A]`
* **[SD Flasher](https://github.com/theblazehen/sd_flasher) ⭐ 10 | 🐛 0 | 🌐 Kotlin | 📅 2025-12-28** - Flashes disk images and compressed archives to SD cards from Android. `FOSS`

## File Managers

* **[Material Files](https://github.com/zhanghai/MaterialFiles) ⭐ 9,605 | 🐛 632 | 🌐 Kotlin | 📅 2026-10-15** - Manages files with optional root access. `FOSS` | [🌱](https://f-droid.org/packages/me.zhanghai.android.files)| [▶️](https://play.google.com/store/apps/details?id=me.zhanghai.android.files)
* **[AnExplorer](https://github.com/1hakr/AnExplorer) ⭐ 2,067 | 🐛 37 | 🌐 Java | 📅 2026-06-02** - Browses and manages files on Android phones, tablets and TVs. `FOSS` | [▶️](https://play.google.com/store/apps/details?id=dev.dworks.apps.anexplorer)
* **[Fossify File Manager](https://github.com/FossifyOrg/File-Manager) ⭐ 1,914 | 🐛 109 | 🌐 Kotlin | 📅 2026-12-02** - Manages, searches, compresses and transfers files on Android. `FOSS` | [🌱](https://f-droid.org/packages/org.fossify.filemanager/) | [▶️](https://play.google.com/store/apps/details?id=org.fossify.filemanager)
* **[MP Manager](https://github.com/AbdurazaaqMohammed/MP-Manager) ⭐ 762 | 🐛 19 | 🌐 Java | 📅 2026-12-02** - Dual pane Android file manager with focus on APKs. `FOSS`
* **[NoStorageRestrict](https://github.com/Xposed-Modules-Repo/com.github.dan.nostoragerestrict) ⭐ 539 | 🐛 3 | 🌐 Java | 📅 2026-07-29** - Removes the restriction when selecting folders (Sdcard, Download, data and obb) through the file manager on Android 11 and higher. `FOSS`
* **[Ultimate File Manager Pro](https://github.com/Kilowatch/ultimate-file-manager-pro) ⭐ 362 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-02** - Dual-Pane File Manager for Android Mobile, Android TV, and Windows PC. `FOSS`
* **[Remember My Sort](https://github.com/hxreborn/remember-my-sort) ⭐ 119 | 🐛 6 | 🌐 Kotlin | 📅 2026-12-01** - Forces the native Android file picker to remember your sorting preferences. `FOSS` `[LSP]` | [🌱](https://apt.izzysoft.de/packages/eu.hxreborn.remembermysort)
* **[Sortify](https://github.com/xCaptaiN09/Sortify) ⭐ 41 | 🐛 0 | 🌐 Go | 📅 2026-11-15** - Automatically organizes files in your Download folder. `FOSS` `[M]` `[K]`
* **[⭐ MiXplorer](https://mixplorer.com/)** - Feature-rich file manager. `Proprietary`
* **[File Manager](https://play.google.com/store/apps/details?id=com.alphainventor.filemanager\&hl=en)** - Browses and manages files on Android devices. `Proprietary`
* **[File Manager - File Browser](https://play.google.com/store/apps/details?id=com.alc.filemanager)** - Browses, searches, copies, moves and renames files. `Proprietary`
* **[MT Manager](https://mt2.cn/)** - Manages files and provides reverse-engineering tools on Android. `Proprietary`
* **[Root Explorer](https://play.google.com/store/apps/details?id=com.speedsoftware.rootexplorer)** - File manager with root access. `Proprietary`
* **[RS File Manager File Explorer](https://play.google.com/store/apps/details?id=com.rs.explorer.filemanager)** - Browses and manages files on Android. `Proprietary`
* **[Solid Explorer](https://play.google.com/store/apps/details?id=pl.solidexplorer2)** - Manages files with root support. `Proprietary`
* **[Total Commander](https://play.google.com/store/apps/details?id=com.ghisler.android.TotalCommander)** - Manages files and archives on Android; see the [support forum](https://www.ghisler.ch/board/viewforum.php?f=22). `Proprietary`
* **[ZArchiver](https://play.google.com/store/apps/details?id=ru.zdevs.zarchiver)** - Creates and manages archives, including app backup archives. `Proprietary`

# Backup & Restore

**Backup & Restore** apps for rooted Android - full app + data backups (the kind only root can do), cloud and
local backup solutions, partition images and data recovery tools. Back up before flashing, debloating or
unlocking - always.

## Backup Apps & Tools {#backup-restore}

* **[DataBackup](https://github.com/XayahSuSuSu/Android-DataBackup) ⭐ 7,659 | 🐛 193 | 🌐 Kotlin | 📅 2026-12-01** - Backs up and restores app data with root, multi-user and cloud support on Android 7.0+. `FOSS` | [🌱](https://f-droid.org/zh_Hans/packages/com.xayah.databackup.foss/)
* **[Neo Backup](https://github.com/NeoApplications/Neo-Backup) ⭐ 3,961 | 🐛 234 | 🌐 Kotlin | 📅 2026-11-27** - Backs up and restores apps. `FOSS` | [🌱](https://f-droid.org/packages/com.machiav3lli.backup/)
* **[Restoid](https://github.com/hddq/restoid) ⭐ 217 | 🐛 15 | 🌐 Kotlin | 📅 2026-12-02** - Backs up files with restic encryption and deduplication, with root support for app data. `FOSS`
* **[VD-Backup](https://github.com/VD171/VD-Backup) ⭐ 108 | 🐛 6 | 🌐 Shell | 📅 2026-12-01** - Backs up and restores APKs, app data, OBB and media from a root-manager WebUI. `FOSS` `[M]` `[K]` `[A]`
* **[AppSnapshoter](https://github.com/TIIEHenry/AppSnapshoter/blob/main/README_EN.md) ⭐ 33 | 🐛 0 | 🌐 C | 📅 2026-11-15** - Backs up and restores apps, data, OBB and media files as compressed snapshots. `FOSS`
* **[⭐ Swift Backup](https://play.google.com/store/apps/details?id=org.swiftapps.swiftbackup)** - Backs up and restores apps and data with cloud storage support. `Proprietary`
* **[DiskDigger](https://play.google.com/store/apps/details?id=com.defianttech.diskdigger)** - Recovers data on Android devices. `Proprietary`
* **[Dumpster: Photo/Video Recovery](https://play.google.com/store/apps/details?id=com.baloota.dumpster)** - Restores deleted photos, videos, apps and other files. `Proprietary`

# Customization

**Customization** tools for rooted Android devices - themes and visual mods, launchers, status bar &
navigation tweaks, gestures, fonts & emojis, notifications, lockscreen/AOD and screen & display apps and
Magisk/KernelSU/LSPosed modules.

> \[!TIP]
> Must check [ROM & OEM customization](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/system.md) section for more theming and customization options.

## Fonts & Emojis

* **[Magisk-iOS-Emoji](https://github.com/Keinta15/Magisk-iOS-Emoji) ⭐ 415 | 🐛 13 | 🌐 Shell | 📅 2026-10-24** - Systemlessly replaces the emoji font with iOS Emoji. `FOSS` `[M]`
* **[MakeFontsGreatAgain](https://github.com/Numbersf/MakeFontsGreatAgain) ⭐ 359 | 🐛 13 | 🌐 C | 📅 2026-09-15** - Replaces system fonts with configurable Unicode ranges and Google Play Services masking. `FOSS` `[M]` `[K]`
* **[Unicode Font Set](https://github.com/Losketch/UnicodeFontSet-magisk-module/blob/main/README.en.md) ⭐ 79 | 🐛 1 | 🌐 Shell | 📅 2026-11-07** - Installs Unicode fonts and their system configuration files. `FOSS` `[M]` `[A]`
* **[FontCraft Pro](https://github.com/RipperHybrid/FontCraft) ⭐ 59 | 🐛 2 | 🌐 JavaScript | 📅 2026-11-04** - Installs custom fonts and emoji packs systemlessly from a root-manager WebUI. `FOSS` `[M]` `[K]` `[A]`
* **[KernelSU-iOS-Emoji](https://github.com/n4bi10p/Ios-emoji) ⭐ 41 | 🐛 15 | 🌐 Shell | 📅 2026-07-13** - Systemlessly replaces emoji font with iOS Emoji. `FOSS` `[K]`
* **[EvilFont](https://github.com/dedeadend/EvilFont) ⭐ 30 | 🐛 0 | 🌐 Shell | 📅 2026-09-09** - Replaces Arabic and Persian fonts with Teshrin and installs iOS emojis. `FOSS` `[M]` `[K]` `[A]`
* **[Apple Fonts & Emoji](https://github.com/kvmy666/iosEmojis-Font-module) ⭐ 14 | 🐛 0 | 🌐 Shell | 📅 2026-09-13** - Replaces the system Latin, Arabic and emoji fonts with SF Pro, SF Arabic, Geeza Pro or Cocon and Apple Color Emoji, each toggleable from a WebUI. `Proprietary` `[M]` `[K]`
* **[JetBrains Font](https://github.com/Mars-Wave/jetbrains-font-magisk-module) ⭐ 9 | 🐛 0 | 🌐 Shell | 📅 2026-11-26** - Installs the JetBrains Mono font systemlessly. `FOSS` `[M]`
* **[OneUI Emoji Pack](https://github.com/aloozchips/OneUIEmojiPack) ⭐ 9 | 🐛 0 | 🌐 Shell | 📅 2026-05-30** - Systemlessly replaces the AOSP emoji pack with the OneUI emoji pack. `FOSS` `[M]` `[K]` `[A]`
* **[MFFMv14](https://github.com/mistu01/MFFMv14) ⭐ 2 | 🐛 1 | 🌐 Python | 📅 2026-11-25** - Builds flashable font modules from user-supplied fonts, with automatic fixes for lockscreen clock colons, digit-width jitter and OEM quirks. Android 15+, built from a PC or Termux. `FOSS` `[M]` `[K]` `[A]`
* **[Noto Unicode Fallback](https://github.com/anemia004/noto-unicode-fallback-magisk) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-11-22** - Adds Noto Sans Math and Symbols 2 as fallback fonts for missing Unicode symbols. `FOSS` `[M]`
* **[Emoji Replacer](https://play.google.com/work/apps/details?id=com.htetz.emojireplacer)** - Replaces system emojis with styles from iOS, Samsung, Google and other sources. `Proprietary`
* **[Font Manager](https://play.google.com/store/apps/details?id=com.androidacy.fontmanager)** - Changes system fonts and emojis. `Proprietary`
* **[G-Font Installer](https://xdaforums.com/t/development-magisk-module-g-font-installer.4617743/)** - Installs Google fonts used by Google apps and Pixel devices. `Proprietary` `[M]`
* **[Nastaliq Urdu Font](https://xdaforums.com/t/module-font-nastaliq-urdu-font.4645787/)** - Adds a Nastaliq font for Urdu. `FOSS` `[M]`
* **[Oh My Font](https://gitlab.com/nongthaihoang/oh_my_font)** - A collection of typefaces for Android. `FOSS` `[M]`
* **[Twemoji-Remastered](https://codeberg.org/Snowy/Twemoji-Remastered)** - Systemlessly replaces your phone emojis with Twemoji (Twitter Emoji). `FOSS` `[M]`
* **[zFont 3](https://play.google.com/store/apps/details?id=com.htetznaing.zfont2\&hl=en)** - Changes fonts on supported Samsung, Xiaomi, OPPO and other Android devices. `Proprietary`

## Gestures & Controls

* **[XGesture](https://github.com/qpst4/XGesture) ⭐ 404 | 🐛 5 | 🌐 Kotlin | 📅 2026-12-02** - Gesture and one-hand navigation suite with edge panels, reachability cursor, floating-ball OCR, notification/OTP handling, app freezer and freeform windows, using Shizuku, root or an optional LSPosed module. `FOSS` `[LSP]`
* **[Volume Key Track Control Module](https://github.com/Hepolise/VolumeKeyTrackControlModule) ⭐ 89 | 🐛 12 | 🌐 Kotlin | 📅 2026-11-30** - Skips or plays and pauses tracks using volume keys. `FOSS` `[LSP]`
* **[Hide App from Recent](https://github.com/Young-Lord/hideRecent) ⭐ 88 | 🐛 1 | 🌐 Kotlin | 📅 2026-07-07** - Hides selected apps from the recent tasks list. `FOSS` `[LSP]`
* **[Recents](https://github.com/tymwitko/Recents) ⭐ 80 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-28** - Launcher-agnostic "Recents" menu for Android. `FOSS`
* **[Ogesture](https://github.com/tanujnotes/ogesture) ⭐ 57 | 🐛 2 | 🌐 Kotlin | 📅 2026-09-18** - Enables gesture navigation with third-party launchers. `FOSS` `[LSP]`
* **[Three-Finger-Screenshot](https://github.com/hxreborn/three-finger-swipe) ⭐ 48 | 🐛 6 | 🌐 Kotlin | 📅 2026-10-21** - Adds a configurable three-finger swipe for screenshots and system actions on Android 9 to 16. `FOSS` `[LSP]`
* **[OPPO/OnePlus side button enhancement](https://github.com/ItosEO/OplusKey) ⭐ 43 | 🐛 2 | 🌐 C++ | 📅 2025-11-02** - Runs custom shell scripts from OPPO and OnePlus side-button or alert-slider actions. `Proprietary` `[M]`
* **[Multi Finger Gesture X](https://github.com/EliLei/MultiFingerGestureX) ⭐ 12 | 🐛 0 | 🌐 Kotlin | 📅 2026-07-08** - Adds support for gestures using three or more fingers on Android 15+. `FOSS` `[LSP]`
* **[OPlusKey](https://github.com/Xposed-Modules-Repo/io.github.lo0kie.opluskey) ⭐ 11 | 🐛 0 | 📅 2026-11-18** - Remaps the OnePlus and OPPO side key to single-, double- and long-press actions. `Proprietary` `[LSP]`

## Launchers & Home Screen

* **[Activity Manager](https://github.com/sdex/ActivityManager) ⭐ 1,429 | 🐛 15 | 🌐 Kotlin | 📅 2026-12-02** - Lists installed app activities and creates shortcuts to launch them. `FOSS` | [🌱](https://f-droid.org/packages/com.activitymanager/)
* **[Google Shortcuts Launcher](https://github.com/WSTxda/Google-Shortcuts-Launcher) ⭐ 740 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-13** - Adds shortcuts to Google app features in the launcher app drawer. `FOSS`
* **[Pixel Launcher Enhanced](https://github.com/Mahmud0808/PixelLauncherEnhanced) ⭐ 636 | 🐛 9 | 🌐 Kotlin | 📅 2026-11-29** - Customizes home-screen grids, dock, folders and other settings in Pixel Launcher and Launcher3. `FOSS` `[LSP]`
* **[⭐ Lawnchair](https://github.com/Goooler/LawnchairRelease/) ⭐ 572 | 🐛 1 | 🌐 Java | 📅 2026-11-26** - Provides a customizable Pixel-style launcher. `FOSS`
* **[One UI Home 31](https://github.com/reiryuki/One-UI-Home-31-Magisk-Module) ⭐ 63 | 🐛 0 | 🌐 Shell | 📅 2026-11-09** - Ports Samsung's One UI Home launcher (target SDK 31) to non-One UI ROMs as a system module. Requires the One UI Core module; Android 8.0 to 12.1, not for Samsung devices. `Proprietary` `[M]` `[K]` `[A]`
* **[OnePlusPlusLauncher](https://github.com/oenderg/OnePlusPlusLauncher) ⭐ 54 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-23** - Adds search autofocus, keyboard launch and fuzzy matching to OnePlus System Launcher 16.6.9. `FOSS` `[LSP]`
* **[PigLauncher](https://github.com/dinopig1219/PigLauncher) ⭐ 19 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-25** - Unlocks dark folders, advanced textures and widget animations in POCO Launcher, and adds folder icon fill, home screen icon hiding and a predictive back speed fix. Targets `com.mi.android.globallauncher`, tested on the OS3 builds named upstream; source has no project-wide license. `Proprietary` `[LSP]`
* **[HyperDesk](https://github.com/LuigiColantuono/HyperDesk) ⭐ 2 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-06** - Applies icon packs and per-app icons to HyperOS and POCO launchers, and tweaks launcher and System UI visuals. HyperOS 2+; some hooks depend on the ROM build. `FOSS` `[LSP]`
* **[Launcher3 QuickLaunch](https://github.com/hddq/launcher3-quicklaunch) ⭐ 2 | 🐛 5 | 🌐 Java | 📅 2026-11-27** - Lets you press Enter in Launcher3's app drawer search to instantly launch the first search result. `FOSS` `[LSP]`
* **[HyperStack](https://github.com/cramqin/HyperStack) ⭐ 1 | 🐛 0 | 🌐 Java | 📅 2026-11-08** - Enables widget stacking on HyperOS 4 V8 launchers by flipping a hidden launcher preference. `FOSS`
* **[Root Activity Launcher](https://play.google.com/store/apps/details?id=tk.zwander.rootactivitylauncher)** - Launches app activities from home-screen shortcuts using root. `Proprietary`

## Lockscreen & AOD

* **[HyperLyric](https://github.com/limczhh/HyperLyric) ⭐ 370 | 🐛 5 | 🌐 Kotlin | 📅 2026-12-02** - Shows system lyrics in the status bar or HyperOS super island and restyles media cards. Android 13 to 16; lyrics need a separate source module. Upstream of HyperLyrics Enhanced. `FOSS` `[LSP]`
* **[ColorOS Live Lyrics Bridge](https://github.com/Andrea-lyz/ColorOS-Live-Lyrics-Bridge) ⭐ 225 | 🐛 7 | 🌐 Java | 📅 2026-12-01** - Bridges timed lyrics from supported players into the ColorOS/OPlus lock-screen lyric pipeline. `FOSS` `[LSP]`
* **[HyperLyrics Enhanced](https://github.com/juren233/HyperLyrics-Enhanced) ⭐ 143 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-02** - Shows HyperIsland and always-on display lyrics on HyperOS, with Apple Music enhancements and bundled Lyricon providers. `FOSS` `[LSP]`
* **[XMorph Clock](https://github.com/Mahmud0808/XMorphClock) ⭐ 76 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-01** - Replaces the stock lock screen clock with animated morphing faces, weather, widgets and user-placed elements with separate layouts for the large clock, small clock and always-on display. Android 12 to 17 on Pixel firmware and Pixel-based ROMs; manufacturer skins are not supported. `FOSS` `[LSP]`
* **[Dressroom Advanced](https://github.com/BlueOutside/Dressroom-Advanced) ⭐ 63 | 🐛 2 | 🌐 Java | 📅 2026-12-01** - Adds clock, widget and Now Bar controls to Samsung's Dressroom lock screen editor on One UI 9, with partial 8.5 support, plus variable font imports, live previews and separate cover and inner screen layouts. Android 16+. `Proprietary` `[LSP]`
* **[HyperGlow](https://github.com/amarinne/hyperglow) ⭐ 15 | 🐛 6 | 🌐 Kotlin | 📅 2026-11-30** - Animated lock screen and always-on display lyrics for HyperOS 3. `FOSS` `[LSP]`
* **[AOD Notify](https://github.com/Makish003/AodNotify) ⭐ 2 | 🐛 0 | 🌐 Java | 📅 2026-11-02** - Shows brief banners or up to four notification cards on the ColorOS 17 always-on display. Tested upstream on OnePlus 15T with the China ROM. `FOSS` `[LSP]`

## Notifications

* **[HyperIsland](https://github.com/1812z/HyperIsland/blob/main/README_EN.md) ⭐ 693 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-02** - Dynamic Island-style notifications for HyperOS 3, powered by LSPosed. `FOSS` `[LSP]`
* **[Punch-hole Download Progress](https://github.com/hxreborn/punch-hole-download-progress) ⭐ 288 | 🐛 10 | 🌐 Kotlin | 📅 2026-11-28** - Displays download progress as an animated ring around the camera cutout. `FOSS` `[LSP]` | [🌱](https://apt.izzysoft.de/fdroid/index/apk/eu.hxreborn.phdp)
* **[Dynamic Island](https://github.com/sampple-korea/dynamicisland) ⭐ 84 | 🐛 5 | 🌐 Java | 📅 2026-11-30** - Replaces the Now Bar capsule on Samsung One UI with an island that opens into cards for calls, timers, media and notifications. Android 15+. `FOSS` `[LSP]`
* **[Notification Icon Fix](https://github.com/Xposed-Modules-Repo/io.github.howard20181.notificationiconfix/) ⭐ 81 | 🐛 10 | 📅 2026-03-22** - Converts white notification icons into recognizable icons on AOSP, MIUI and HyperOS. `FOSS` `[LSP]`
* **[Auto Expand Notifications](https://github.com/kvmy666/-AutoExpandNotifications) ⭐ 40 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-29** - Expands notifications in the shade, lock screen and heads-up banners with per-app exclusions. `FOSS` `[LSP]`
* **[Aura](https://github.com/tgvdufuture/aura) ⭐ 28 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-26** - Lights the POCO X8 Pro rear LED ring with per-app and per-contact colors and animations while the screen is off. POCO X8 Pro on HyperOS 3. `FOSS`
* **[OneUisland](https://github.com/Spottq/OneUisland) ⭐ 22 | 🐛 5 | 🌐 Java | 📅 2026-10-28** - Replaces the One UI 9 Now Bar capsule with a dynamic island around the camera cutout, with live activities, a ColorOS-style media player and flashlight and voice recorder cards. Android 17. Source has no project-wide license. `Proprietary` `[LSP]`
* **[Notification Code](https://gitlab.com/n00byara/NotificationCode)** - Extracts authentication codes and other information from notifications. `FOSS` `[LSP]`

## Screen & Display

* **[Adaptive Theme: Auto Dark Mode by Ambient Light](https://github.com/xLexip/Adaptive-Theme) ⭐ 338 | 🐛 7 | 🌐 Kotlin | 📅 2026-11-30** - Switches light and dark mode based on the ambient light sensor. `FOSS` | [▶️](https://play.google.com/store/apps/details?id=dev.lexip.hecate)
* **[Anti Brightness Change](https://github.com/binarynoise/XposedModulets/blob/main/AntiBrightnessChange/README.md) ⭐ 224 | 🐛 4 | 🌐 Kotlin | 📅 2026-11-29** - Prevents every app from changing the screen brightness. `FOSS` `[LSP]` | [🌱](https://apt.izzysoft.de/fdroid/index/apk/com.programminghoch10.AntiBrightnessChange)
* **[DarQ Fork](https://github.com/Arora-Sir/DarQ-Reborn) ⭐ 148 | 🐛 6 | 🌐 Kotlin | 📅 2026-11-28** - Provides a per-app selectable force dark option for Android 10 and above. `FOSS`
* **[DPIS](https://github.com/Kwensiu/DPIS) ⭐ 126 | 🐛 10 | 🌐 Kotlin | 📅 2026-12-02** - Adjusts interface scale, smallest width and font size per app. `FOSS` `[LSP]`
* **[Pseudo DC Dimming](https://github.com/dantmnf/PseudoDCDimming) ⭐ 108 | 🐛 13 | 🌐 Java | 📅 2026-05-27** - Applies software brightness gain as an alternative low-brightness dimming mode on some OLED displays. `FOSS` `[LSP]`
* **[PureShot](https://github.com/kazutoiris/PureShot) ⭐ 31 | 🐛 1 | 🌐 Java | 📅 2026-10-14** - Hides status and navigation bars, popups, picture-in-picture windows and toasts. `FOSS` `[LSP]`
* **[Pointer Replacer](https://github.com/thesandipv/pointer_replacer) ⭐ 28 | 🐛 4 | 🌐 Kotlin | 📅 2026-11-01** - Replaces the touch indicator when Show Touches is enabled in Developer Options. `FOSS` `[LSP]`
* **[Lune Bridge](https://github.com/uraniam9/lune-bridge) ⭐ 15 | 🐛 0 | 🌐 Shell | 📅 2026-10-01** - Moves the conservative display limits in `framework-res` so Android's own compositor reaches candlelight warmth down to 1800+K, dimming below the panel minimum and flicker-safe low brightness, plus an optional notification quiet-hours half. Android 9+. `FOSS` `[M]` `[K]` `[A]`
* **[Rotation Suggestions Closed](https://github.com/Astoritin/RotationSuggestionsClosed) ⭐ 15 | 🐛 1 | 🌐 Shell | 📅 2025-12-28** - Hides the rotation suggestion button when the screen rotates. `FOSS` `[M]` `[A]`
* **[Keep Screen Off](https://github.com/Xposed-Modules-Repo/com.ncyxie.keepscreenoff) ⭐ 3 | 🐛 0 | 🌐 Kotlin | 📅 2026-09-03** - Stops selected apps from holding the screen awake by ignoring `FLAG_KEEP_SCREEN_ON` and screen wakelocks. `FOSS` `[LSP]`

## Status Bar & Navigation

* **[Smart Dock](https://github.com/axel358/smartdock) ⭐ 1,498 | 🐛 44 | 🌐 Kotlin | 📅 2026-05-21** - Provides an Android desktop launcher with multi-window support and keyboard shortcuts. `FOSS`
* **[Lyricon](https://github.com/tomakino/lyricon) ⭐ 867 | 🐛 39 | 🌐 Kotlin | 📅 2026-11-28** - Displays customizable, time-synced lyrics in the status bar using separate lyric providers. `FOSS` `[LSP]`
* **[NavTweaks](https://github.com/Magisk-Modules-Alt-Repo/HideNavBar) ⭐ 815 | 🐛 29 | 🌐 JavaScript | 📅 2026-06-23** - Fullscreen/Immersive Gesture Tweaks for Android 10-14. `FOSS` `[M]` `[A]`
* **[Quick-Tile Settings](https://github.com/RBN-Apps/Quick-Tile-Settings) ⭐ 471 | 🐛 16 | 🌐 Kotlin | 📅 2026-11-30** - Provides customizable Quick Settings tiles for managing Private DNS and USB Debugging. `FOSS` | [🌱](https://f-droid.org/packages/com.rbn.qtsettings)
* **[LyricProvider](https://github.com/tomakino/LyricProvider/tree/master) ⭐ 430 | 🐛 43 | 🌐 Kotlin | 📅 2026-11-28** - Provides lyrics to Lyricon. `FOSS` `[LSP]`
* **[MiNavBarImmerse](https://github.com/Ianzb/MiNavBarImmerse) ⭐ 204 | 🐛 0 | 🌐 Python | 📅 2026-11-08** - Optimizes the Xiaomi NavBar immersion by replacing the NavBar configuration file of third-party applications built into Xiaomi HyperOS 2.2. `FOSS` `[LSP]`
* **[HyperDuo](https://github.com/yixing233/HyperDuo) ⭐ 98 | 🐛 22 | 🌐 Java | 📅 2026-10-23** - Merges Wi-Fi, signal and battery icons into an iPhone-style trio glyph in the HyperOS status bar. Android 10 and newer; version 1.3 changed the package name. `FOSS` `[LSP]`
* **[Duo Status Bar](https://github.com/kvmy666/duoStatusBar) ⭐ 50 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-01** - Turns the battery, Wi-Fi and signal icons into one smooth, Apple-style element. `FOSS` `[LSP]`
* **[QS Boundless Tiles](https://github.com/hxreborn/qs-boundless-tiles) ⭐ 37 | 🐛 2 | 🌐 YAML | 📅 2026-12-01** - Keeps third-party Quick Settings tiles responsive on Android 13+. `FOSS` `[LSP]`
* **[BatteryRemapper](https://github.com/Dhangofa/BatteryRemapper) ⭐ 22 | 🐛 0 | 🌐 Java | 📅 2026-10-01** - Customizes the status-bar battery percentage. `FOSS` `[LSP]`
* **[Lost Xposed](https://github.com/uraniam9/lost-xposed) ⭐ 10 | 🐛 3 | 🌐 Kotlin | 📅 2026-09-30** - Composable status bar clock, per-app display settings and notification rules that filter messages before they are posted. `FOSS` `[LSP]`
* **[RamStatusBar](https://github.com/GJR787878/RamStatusBar) ⭐ 10 | 🐛 1 | 🌐 Java | 📅 2026-09-28** - Shows live RAM usage in the status bar clock and cycles CPU and GPU usage and temperature on tap. `FOSS` `[LSP]`
* **[HyperLock](https://github.com/LXRylex/HyperLock) ⭐ 2 | 🐛 0 | 🌐 Java | 📅 2026-11-09** - Adds a heart-shaped battery indicator and matching status-bar colors to HyperDuo on HyperOS. Requires HyperDuo; tested on Redmi Note 13 Pro 4G with HyperOS 3. `FOSS` `[LSP]`

## Themes & Visual Mods

* **[Iconify](https://github.com/Mahmud0808/Iconify) ⭐ 3,296 | 🐛 82 | 🌐 Kotlin | 📅 2026-11-29** - Customizes system UI elements on Android 12+ Pixel and AOSP-based ROMs using root. `FOSS` `[M]` `[A]`
* **[ColorBlendr](https://github.com/Mahmud0808/ColorBlendr) ⭐ 2,666 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-30** - Customizes system Material You colors. `FOSS` | [🌱](https://f-droid.org/en/packages/com.drdisagree.colorblendr/)
* **[HyperLight](https://github.com/KiminonawaResa/HyperLight#english) ⭐ 997 | 🐛 21 | 📅 2026-11-27** - Adds highlight blur effects to the HyperOS 3 launcher, notification shade and Control Center. `FOSS` `[LSP]`
* **[Global Icon Pack](https://github.com/RichardLuo0/global-icon-pack-android) ⭐ 427 | 🐛 4 | 🌐 Kotlin | 📅 2026-11-27** - Applies icon packs across supported apps. `FOSS` `[LSP]`
* **[Duo Fold Live](https://github.com/joeconsorti/duo-fold-live) ⭐ 188 | 🐛 19 | 🌐 Java | 📅 2026-11-11** - Animates the Galaxy Z Fold 8 opening and closing from the live hinge angle, with windowed glass, cover previews and a fade around Samsung's display handoff. Only tested on the SM-F971U with Android 17, and needs Shizuku plus Samsung's fold wallpapers. `FOSS`
* **[Duo Open](https://github.com/marcoazeem/duo-open) ⭐ 89 | 🐛 12 | 🌐 Kotlin | 📅 2026-10-25** - Frosted-glass fold effect for book-style foldables driven by the real hinge angle, drawn through an accessibility overlay above every window or as a live wallpaper. Android 13+, no root. `FOSS`
* **[HyperBackground](https://github.com/Solomonstery/HyperBackground) ⭐ 78 | 🐛 5 | 🌐 Kotlin | 📅 2026-09-29** - Customizes backgrounds, cards and device-info display in HyperOS 3 and 4 Settings and system apps. Android 13 and newer. `FOSS` `[LSP]`
* **[Glass Layer](https://github.com/Mahmud0808/GlassLayer) ⭐ 73 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-29** - Adds live liquid glass with refraction, blur, rim light and reflection to Quick Settings, notifications, the lock screen and system dialogs, with per-surface switches and styles that apply without a SystemUI restart. Android 16+, tested on PixelOS with Android 17. `FOSS` `[LSP]`
* **[Monetify](https://github.com/KaeruShi/Monetify) ⭐ 46 | 🐛 3 | 🌐 Kotlin | 📅 2026-06-22** - Applies dynamic colors and icon packs to supported apps on Android 12+. `FOSS` `[LSP]`
* **[LiquidVivo](https://github.com/Sleep-jay/LiquidVivo) ⭐ 45 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-01** - Adjusts blur, transparency and liquid glass effects across vivo OriginOS System UI. `FOSS` `[LSP]`
* **[HyperOS MTZ Studio](https://github.com/GloriousApps/HyperOS-MTZ-Studio) ⭐ 42 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-24** - MTZ theme workspace for HyperOS: import, translate, convert, compose and apply themes, with an optional root module for native MTZ import. `Proprietary`
* **[SplashScreenAdvanced](https://github.com/jichuo1/SplashScreenAdvanced/blob/main/README_EN.md) ⭐ 29 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-29** - Customizes Android's native splash screen: icons, backgrounds, duration and per-app overrides. `FOSS` `[LSP]`
* **[Lite Blur Control Center For HyperOS2](https://github.com/fakerieh/Lite-Blur-Control-Center-For-HyperOS2) ⭐ 24 | 🐛 1 | 🌐 Shell | 📅 2026-05-16** - Adds a lighter blur effect to the HyperOS 2 Control Center. `FOSS` `[M]`
* **[Project Themer](https://play.google.com/store/apps/details?id=com.drsants.eggproject)** - Provides tools and features for rooted devices. `Proprietary` `[M]`

# Audio

**Audio** apps and modules for rooted Android devices - system-wide **audio enhancement** (Viper-style
processing, Dolby and more), audio control tools and audio effects. All entries below are listed together
regardless of whether they are apps, Magisk modules, KernelSU modules or LSPosed modules.

## Audio Control

* **[LibrePods](https://github.com/librepods-org/librepods) ⭐ 31,067 | 🐛 382 | 🌐 Kotlin | 📅 2026-11-09** - Adds AirPods battery status, noise control and ear detection to non-Apple devices. `FOSS` `[LSP]` `[M]` `[K]`
* **[Audio jitter silencer](https://github.com/Magisk-Modules-Alt-Repo/audio-jitter-silencer) ⭐ 146 | 🐛 0 | 🌐 Shell | 📅 2026-11-29** - Disables adaptive charging, connectivity and audio-app battery optimizations to reduce audio jitter. `FOSS` `[M]`
* **[DisableAudioFocus](https://github.com/auag0/DisableAudioFocus) ⭐ 143 | 🐛 6 | 🌐 Kotlin | 📅 2025-11-17** - Disables audio focus so multiple apps can play audio simultaneously. `FOSS` `[LSP]`
* **[HyperEars](https://github.com/silverpoetry/HyperEars) ⭐ 141 | 🐛 26 | 🌐 Kotlin | 📅 2026-12-01** - Adds battery level and noise-control modes for third-party Bluetooth headphones to the HyperOS MiLink device center, so they show up next to Xiaomi earbuds. `FOSS` `[LSP]`
* **[SonyPods](https://github.com/Mercury000/SonyPods) ⭐ 45 | 🐛 6 | 🌐 Kotlin | 📅 2026-12-01** - System-level Sony headphone control for HyperOS devices. `FOSS` `[LSP]`
* **[HuaweiPods](https://github.com/Nshpiter/HuaweiPods) ⭐ 42 | 🐛 2 | 🌐 Kotlin | 📅 2026-11-14** - Huawei audio device integration for Xiaomi HyperOS. `FOSS` `[LSP]`
* **[No Volume Warnings](https://github.com/zahahah/No-Volume-Warnings) ⭐ 3 | 🐛 0 | 🌐 Shell | 📅 2026-06-27** - Disables the safe-media-volume warning on Pixel phones through a system product overlay. KernelSU may need a mounting metamodule. `FOSS` `[M]` `[K]`
* **[VirtuMic](https://gitlab.com/IndiDevs/VirtuMic)** - Virtual microphone manager that injects audio (files or other apps) into the system's recording flow. `FOSS` `[M]` `[K]` | (<https://github.com/IndiTheo/VirtuMic> ⭐ 1 | 🐛 1 | 🌐 Kotlin | 📅 2026-12-02) `FOSS`
* **[StreamVolumePermissionBypass](https://github.com/xxtvrxx233/OplusStreamVolumeBypass) ⭐ 0 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-23** - Allows selected apps to change stream volume on ColorOS and OxygenOS 14 to 17. `FOSS` `[LSP]`

## Audio Effects

* **[Audio Misc Settings](https://github.com/Magisk-Modules-Alt-Repo/audio-misc-settings) ⭐ 354 | 🐛 0 | 🌐 Shell | 📅 2026-10-26** - Sets 100 media volume steps, changes resampling quality and disables the audio effects framework. `FOSS` `[M]`
* **[Hi-Res Audio Enabler](https://github.com/reiryuki/Hi-Res-Audio-Enabler-Magisk-Module) ⭐ 214 | 🐛 0 | 🌐 Shell | 📅 2026-10-19** - Enables 24-bit or 32-bit audio output on supported devices. `FOSS` `[M]` `[A]`
* **[Hifi-maximizer-mod](https://github.com/yzyhk904/hifi-maximizer-mod) ⭐ 199 | 🐛 3 | 🌐 Shell | 📅 2026-08-31** - Adjusts settings intended to reduce jitter on digital audio outputs. `FOSS` `[M]`
* **[High Performance DAC](https://github.com/ahkehra/high_perf_dac) ⭐ 96 | 🐛 2 | 🌐 Shell | 📅 2026-01-08** - Tunes kernel-level audio settings on Qualcomm devices. `FOSS` `[K]`
* **[Audio SampleRate Changer](https://github.com/Magisk-Modules-Alt-Repo/audio-samplerate-changer) ⭐ 92 | 🐛 0 | 🌐 Shell | 📅 2026-08-31** - Changes audio sample rates in the system-wide mixer. `FOSS` `[M]`
* **[LHDC A2DP Enabler](https://github.com/Makuro-Arisaka/android17-lhdc-a2dp-universal) ⭐ 12 | 🐛 1 | 🌐 Shell | 📅 2026-11-30** - Makes Android 17's built-in LHDC codec produce sound on Qualcomm phones that negotiate LHDCv5 but stay silent, by declaring the A2DP ports on an AOSP bluetooth audio HAL module instead of the vendor offload path. `FOSS` `[M]` `[K]` `[A]`
* **[DSP AudioFix](https://github.com/ahmed-alnassif/DSP-AudioFix) ⭐ 7 | 🐛 0 | 🌐 Shell | 📅 2026-02-28** - Fixes distorted audio on Xiaomi MediaTek devices with Awinic smart amplifiers. `FOSS` `[M]` `[K]`
* **[Auto Samplerate Changer for Android](https://github.com/ArupEn1/Auto-Samplerate-Changer-Android) ⭐ 4 | 🐛 1 | 🌐 Shell | 📅 2026-11-19** - Follows each track's sample rate on a USB DAC, with a WebUI and optional bit-perfect mode. Needs root and a USB DAC. `FOSS` `[M]` `[K]` `[A]`

## Audio Enhancement

* **[ViPER4Android FX Redesign](https://github.com/WSTxda/ViperFX-RE-Releases) ⚠️ Archived** - Provides audio effects including equalizer and bass settings. `Proprietary` `[M]` `[A]`
* **[Equalizer314](https://github.com/bearinmindcat/Equalizer314) ⭐ 581 | 🐛 62 | 🌐 Kotlin | 📅 2026-11-03** - System-wide EQ with multiband compression, limiter, and audio-visual feedback. `FOSS` `[M]`
* **[⭐ ViPERFX\_RE](https://github.com/likelikeslike/ViPERFX_RE) ⭐ 447 | 🐛 1 | 🌐 C | 📅 2026-11-28** - Applies ViPER audio effects through reimplemented DSP modules for supported Android audio interfaces. `FOSS` `[M]` `[K]` `[A]`
* **[NLSound](https://github.com/Briclyaz/NLSound) ⭐ 351 | 🐛 2 | 🌐 Shell | 📅 2026-09-27** - Adjusts audio and microphone settings on Snapdragon devices. `FOSS` `[M]` `[A]`
* **[Audio Modification Library Ryuki Mod](https://github.com/reiryuki/Audio-Modification-Library-Ryuki-Mod-Magisk-Module) ⭐ 298 | 🐛 0 | 🌐 Shell | 📅 2026-10-20** - Enables supported audio mods to share the same needed files, such as audio\_effects. `FOSS` `[M]` `[A]`
* **[LightningDSP](https://github.com/zahahah/LightningDSP) ⭐ 34 | 🐛 0 | 🌐 Python | 📅 2026-12-02** - Applies system-wide audio effects with EQ, convolution and per-app volume control through a root module and app. KernelSU needs a mounting metamodule. `FOSS` `[M]` `[K]`

# Networking

**Networking** tools for rooted Android devices - VPN & transparent proxy modules (Clash, sing-box, v2ray and
more), network diagnostics, Wi-Fi & mobile data utilities and Bluetooth & NFC apps and modules.

> \[!TIP]
> Related: [Ad Blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/apps-and-modules/ad-blocking.md) covers DNS-level filtering;
> [Security](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/apps-and-modules/security.md) covers per-app firewalls.

## Bluetooth & NFC

* **[NFCGate](https://github.com/nfcgate/nfcgate) ⭐ 2,477 | 🐛 12 | 🌐 Java | 📅 2026-07-20** - Captures, analyzes and modifies NFC traffic. `FOSS` `[LSP]` | [🌱](https://f-droid.org/packages/de.tu_darmstadt.seemoo.nfcgate/)
* **[onHit](https://github.com/0penPublic/onHit) ⭐ 87 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-29** - Triggers NFC events without a physical tag. `FOSS` `[LSP]`
* **[KonamikU](https://github.com/C-F0x/KonamikU) ⭐ 75 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Reads, saves and emulates FeliCa cards on devices with NFC-F and HCE-F support. `FOSS` `[LSP]`
* **[MiConnectFilter](https://github.com/Wang2035/MiConnectFilter) ⭐ 0 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-29** - Filters Xiaomi earbuds fast-pair popups using an allowlist on HyperOS. `Proprietary` `[LSP]`
* **[NFC Card Emulator Pro (Root)](https://play.google.com/store/apps/details?id=com.yuanwofei.cardemulator.pro)** - NFC card emulator for access cards, elevator cards, meal cards, school cards, library cards, and other IC cards. `Proprietary`

## Network Tools

* **[MagicNet](https://github.com/LIghtJUNction/MagicNet#english-summary) ⭐ 238 | 🐛 2 | 🌐 Python | 📅 2026-12-02** - Enforces device-side network rules below the app layer rather than relying on apps to respect proxy settings. `FOSS` `[M]` `[K]` `[A]`
* **[TCP Optimiser Module](https://github.com/fatalcoder524/TCP_Optimiser_Module) ⭐ 159 | 🐛 4 | 🌐 JavaScript | 📅 2026-07-01** - Changes TCP congestion algorithms based on the active connection. `FOSS` `[M]` `[K]` `[A]`
* **[MultiRoute](https://github.com/Linoleic/MultiRoute) ⭐ 28 | 🐛 2 | 🌐 Kotlin | 📅 2026-12-02** - Routes selected apps through individual Wi-Fi, cellular or Ethernet connections using root. `FOSS` `[LSP]`
* **[VD-dropbear](https://github.com/VD171/VD-dropbear) ⭐ 27 | 🐛 0 | 🌐 Shell | 📅 2026-12-01** - Standalone, configurable rooted SSH (Dropbear) server with a WebUI and bundled sftp-server, scp and rsync. `FOSS` `[M]` `[K]` `[A]`
* **[Netcut](https://github.com/rajnishsubedi0/Netcut) ⭐ 26 | 🐛 1 | 🌐 Java | 📅 2026-10-18** - Cuts internet access for other devices on the local network through ARP spoofing, with ban, unban, protect and save lists. Requires root; use only on networks you own or are authorized to test. `FOSS`
* **[Network Utilities](https://play.google.com/store/apps/details?id=com.myprog.netutils)** - Provides network diagnostic tools. `Proprietary`

## VPN & Proxy

* **[FlClash](https://github.com/chen08209/FlClash) ⭐ 67,019 | 🐛 241 | 🌐 Dart | 📅 2026-11-26** - Provides a multi-platform proxy client based on Clash Meta. `FOSS`
* **[VPN Hotspot](https://github.com/Mygod/VPNHotspot) ⭐ 6,764 | 🐛 26 | 🌐 Kotlin | 📅 2026-11-30** - Shares a VPN connection over a hotspot or repeater. `FOSS`
* **[Surfing](https://github.com/GitMetaio/Surfing) ⭐ 2,550 | 🐛 85 | 🌐 Shell | 📅 2026-12-02** - Runs Clash/Mihomo, sing-box, V2Ray, Xray or Hysteria proxy services. `FOSS` `[M]` `[K]` `[A]`
* **[Box for Root](https://github.com/taamarin/box_for_magisk) ⭐ 2,535 | 🐛 82 | 🌐 Shell | 📅 2026-10-12** - Configures a transparent proxy on rooted Android devices using tools including Clash, sing-box, V2Ray, Hysteria and Xray. `FOSS` `[M]` `[K]` `[A]`
* **[Box4Magisk / KernelSU / APatch](https://github.com/CHIZI-0618/box4magisk) ⭐ 1,918 | 🐛 3 | 🌐 Shell | 📅 2026-09-30** - Deploys proxy cores including Clash, Mihomo, sing-box, V2Ray, Xray and Hysteria. `FOSS` `[M]` `[K]` `[A]`
* **[NetProxy-Magisk](https://github.com/Fanju6/NetProxy-Magisk) ⭐ 1,513 | 🐛 30 | 🌐 Go | 📅 2026-12-01** - Starts and stops a transparent proxy based on Xray. `FOSS` `[M]` `[A]`
* **[VPN Hide](https://github.com/okhsunrog/vpnhide) ⭐ 726 | 🐛 10 | 🌐 Rust | 📅 2026-12-01** - Hides VPN connections from selected apps using LSPosed and a compatible kernel or Zygisk backend. `FOSS` `[M]` `[K]` `[A]`
* **[Magisk Tailscaled](https://github.com/anasfanani/magisk-tailscaled) ⭐ 555 | 🐛 14 | 🌐 Shell | 📅 2025-11-04** - Runs Tailscale's daemon in userspace on rooted Android so it coexists with another active VPN. arm and arm64 only; MagicDNS does not work. `FOSS` `[M]` `[K]`
* **[AsteriskNG](https://github.com/Asterisk4Magisk/AsteriskNG) ⭐ 331 | 🐛 1 | 🌐 Kotlin | 📅 2026-12-02** - Runs Xray with VPN and root-based traffic-routing options. `FOSS` `[M]` `[K]`
* **[ZDT-D Root Module](https://github.com/GAME-OVER-op/ZDT-D) ⭐ 303 | 🐛 4 | 🌐 Kotlin | 📅 2026-12-01** - Provides traffic routing, DPI bypass, proxy chaining, DNS control and per-app network management. `FOSS` `[M]` `[K]` `[A]`
* **[AsteriskMETA](https://github.com/Asterisk4Magisk/AsteriskMETA) ⭐ 302 | 🐛 6 | 🌐 Kotlin | 📅 2026-12-02** - Runs Mihomo with VPN and root-based traffic-routing options. `FOSS` `[M]` `[K]`
* **[AsteriskBOX](https://github.com/Asterisk4Magisk/AsteriskBOX) ⭐ 241 | 🐛 7 | 🌐 Kotlin | 📅 2026-12-02** - Runs sing-box with VPN and root-based traffic-routing options. `FOSS` `[M]` `[K]`
* **[zapret for Magisk](https://github.com/sevcator/zapret-magisk) ⭐ 161 | 🐛 4 | 🌐 Shell | 📅 2026-11-21** - DPI bypass on Android with additional features. `FOSS` `[M]`
* **[SAM](https://github.com/5MayRain/SAM) ⭐ 155 | 🐛 10 | 🌐 HTML | 📅 2026-09-21** - Combines SmartDNS, AdGuardHome and mihomo. `FOSS` `[M]` `[K]`
* **[Happwner](https://github.com/Omegaplexx/Happwner) ⭐ 141 | 🐛 1 | 🌐 Kotlin | 📅 2026-11-20** - Decrypts and exports Happ proxy subscriptions for use in other VPN clients. `FOSS` `[LSP]`
* **[VPNHide Next](https://github.com/soranerai/vpnhide_next) ⭐ 116 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-01** - Hides VPN connections from selected apps using LSPosed and a matching kernel backend, whose source is private. `Proprietary` `[LSP]`
* **[NoVPNDetect Enhanced](https://github.com/BlueCat300/NoVPNDetectEnhanced/) ⭐ 108 | 🐛 0 | 🌐 Kotlin | 📅 2026-09-06** - Hides VPN status from selected apps by intercepting system APIs; some low-level detection methods are not covered. `FOSS` `[LSP]`
* **[NoVPNDetect](https://github.com/RuslanUC/NoVPNDetect) ⭐ 86 | 🐛 2 | 🌐 Kotlin | 📅 2026-04-12** - Prevents some apps from detecting your phone is connected to a VPN. `FOSS` `[LSP]`
* **[Github-direct](https://github.com/FxxkLocation/Github-direct) ⭐ 80 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-20** - Per-app connectivity module combining pollution-resistant DNS, verified endpoint candidates and transparent TCP/TLS relaying over IPv4 and IPv6, with fail-open rollback and a VPN backend for devices without root. GitHub is the validated profile; Google, YouTube, Discord and OpenAI routing stays experimental and off by default. `FOSS` `[M]` `[K]` `[LSP]`
* **[ZeroTier for KernelSU](https://github.com/powerAn2020/ZeroTierForKSU) ⭐ 70 | 🐛 6 | 🌐 Svelte | 📅 2026-11-30** - Runs a ZeroTier client from a module WebUI, with network and peer management through the legacy Central API. Magisk needs a standalone WebUI host. `FOSS` `[K]` `[A]`
* **[Shellscaled](https://github.com/KyuubiRan/Shellscaled) ⭐ 46 | 🐛 2 | 🌐 Go | 📅 2026-11-21** - Runs Tailscale's tailscaled daemon natively on rooted Android. `FOSS` `[M]` `[K]`
* **[WireGuard Plus](https://github.com/AliHaider704/wgplus) ⭐ 36 | 🐛 13 | 🌐 Java | 📅 2026-12-01** - Runs a userspace WireGuard and AmneziaWG tunnel for Telegram only, keeping Android's single VPN slot free for other apps. Rootless through LSPatch or rooted through LSPosed; a Windows build is included upstream. `FOSS` `[LSP]`
* **[Tailscale-android-cli](https://github.com/anasfanani/tailscale-android-cli) ⭐ 29 | 🐛 2 | 🌐 Go | 📅 2026-07-13** - Provides a Tailscale command-line interface for Android. `FOSS`
* **[Aurora](https://github.com/Tkocean/Aurora) ⭐ 8 | 🐛 0 | 🌐 Shell | 📅 2026-07-01** - Deploys sing-box and Mihomo proxy services on rooted Android. `FOSS` `[M]` `[K]` `[A]`

## Wi-Fi & Mobile Data

* **[Network Switch](https://github.com/aunchagaonkar/NetworkSwitch#installation) ⭐ 506 | 🐛 26 | 🌐 Kotlin | 📅 2026-09-27** - Changes 4G and 5G network modes. `FOSS` | [🌱](https://apt.izzysoft.de/packages/com.supernova.networkswitch)
* **[WiFi Password Manager](https://github.com/Khh-vu/wifi-password-manager) ⭐ 352 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-23** - Manages saved Wi-Fi networks and passwords using root or Shizuku. `FOSS` | [🌱](https://apt.izzysoft.de/packages/io.github.wifi_password_manager)
* **[VirtualAP](https://github.com/ravindu644/VirtualAP) ⭐ 158 | 🐛 4 | 🌐 C | 📅 2026-11-07** - Creates a Wi-Fi access point with a static gateway and selectable upstream on rooted Android. `FOSS` `[LSP]`
* **[NetToggle](https://github.com/Dhangofa/NetToggle) ⭐ 91 | 🐛 3 | 🌐 Java | 📅 2026-10-13** - Quick Settings tile that switches cellular network modes (5G Only, 4G/LTE Only, Preferred 5G/4G/3G, 2G Only) through root or Shizuku, with dual-SIM targeting. `FOSS` | [🌱](https://f-droid.org/packages/com.dhangofa.networktoggle)
* **[QCOM Band Menu](https://github.com/Fronsipswu/qcom-band-menu) ⭐ 87 | 🐛 4 | 🌐 C | 📅 2026-12-02** - Locks a Qualcomm phone to chosen network types and 4G/5G bands, and shows the serving cell, carrier aggregation and neighbour cells the modem reports. Root required. `FOSS`
* **[WiFi Password Viewer for MMRL](https://github.com/Googlers-Repo/wpd) ⭐ 43 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-10** - Displays saved Wi-Fi passwords in MMRL using WebUI X. `FOSS`
* **[Hyper 5G Switch](https://github.com/buffcow/Hyper5GSwitch) ⭐ 39 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-20** - Adds a 5G switch to the mobile network panel on supported HyperOS devices. `FOSS` `[LSP]`
* **[WifiCountryCode](https://github.com/mirukurusan/WifiCountryCode) ⭐ 36 | 🐛 2 | 🌐 Kotlin | 📅 2026-11-11** - Overrides the system Wi-Fi country code so channels blocked in the current region can be used. Android 10+ with the System Framework in scope. `FOSS` `[LSP]`
* **[Wi‑Fi Passwords Exporter](https://github.com/mlm-games/wifi-exporter) ⭐ 31 | 🐛 2 | 🌐 Rust | 📅 2026-09-15** - Exports saved Wi-Fi credentials as JSON using root. `FOSS`
* **[Nothing EUICC Force Enabler](https://github.com/reindex-ot/nothing-euicc#note-english) ⭐ 26 | 🐛 0 | 🌐 Shell | 📅 2026-02-14** - Forcibly enables eSIM on Nothing devices that do not officially support it. `FOSS` `[M]`
* **[Airplane Scheduler](https://github.com/probecat/airplane-scheduler-app) ⭐ 17 | 🐛 2 | 🌐 Kotlin | 📅 2026-11-26** - Schedules airplane mode and optional Wi-Fi changes using root or Shizuku. `FOSS` | [🌱](https://f-droid.org/packages/io.github.probecat.airplanescheduler/)
* **[Data SIM Switcher](https://github.com/jksalcedo/data-sim-switcher) ⭐ 10 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-08** - Quick Settings tile that switches the default mobile data SIM on dual-SIM devices through a root service started only for the tap, with no daemon or phone-state permissions. Android 7+. `FOSS`
* **[Hotspot Monitor](https://github.com/justakhi/hotspot-monitor) ⭐ 7 | 🐛 0 | 🌐 Dart | 📅 2026-11-24** - Monitors hotspot clients with per-device speeds, app and domain usage and history reports, and adds per-device telemetry when root is granted. Read-only and offline; the source is under the PolyForm Noncommercial license, which restricts commercial use. `Proprietary`

# Gaming

**Gaming** apps and modules for rooted Android - performance tweaks, FPS unlockers, resolution changers and
game-specific tools, mixing root apps, Magisk/KernelSU modules and LSPosed modules.

> \[!TIP]
> For overall device performance tuning, see [Performance and Optimization](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance.md). For CPU/GPU management, see [Kernel Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance.md).

## Game Modifications & Tools

* **[Bannerlator](https://github.com/The412Banner/Bannerlator) ⭐ 585 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-01** - Runs Windows games and apps on Android through Wine and Box64/Box86, with optional root-only performance extras. A personal build tuned for the author's devices. `FOSS`
* **[CatSmoker](https://github.com/catsmoker/catsmoker-app) ⭐ 156 | 🐛 1 | 🌐 Kotlin | 📅 2026-12-02** - Combines device spoofing to unlock higher graphics settings and FPS, resolution and DPI changes, etc. `Proprietary` `[LSP]`
* **[iUnlocker GLTool](https://github.com/i-Taylo/iUnlockerGL) ⭐ 114 | 🐛 18 | 🌐 Shell | 📅 2025-12-29** - Spoofs GPU information for game graphics unlocking and testing. `FOSS` `[M]`
* **[CheatDroid](https://android-cheats.com/)** - Edits the data games keep on the device (shared preferences, Unity PlayerPrefs, SQLite databases, raw files) and searches, edits and freezes values in a running game's memory. Requires root. `Proprietary`
* **[JoyCon Droid](https://joycondroid.gitbook.io/joycondroid)** - Uses an Android device as a Nintendo Switch controller. `FOSS`

## Gaming Optimization

* **[AsoulOpt](https://github.com/nakixii/Magisk_AsoulOpt) ⭐ 2,780 | 🐛 1 | 🌐 Shell | 📅 2026-09-18** - Adjusts game threads for supported Android games. `FOSS` `[M]`
* **[Uperf-Game-Turbo](https://github.com/yinwanxi/Uperf-Game-Turbo) ⭐ 1,594 | 🐛 0 | 🌐 Shell | 📅 2026-09-17** - Userspace performance controller for Android. `FOSS` `[M]`
* **[Encore Tweaks](https://github.com/Rem01Gaming/encore) ⭐ 540 | 🐛 3 | 🌐 C++ | 📅 2026-11-27** - Applies performance settings for gaming and daily use. `FOSS` `[M]` `[A]`
* **[FPS Unlocker](https://github.com/yadavnikhil03/GameUnlocker#fps-unlocker) ⭐ 53 | 🐛 12 | 🌐 C++ | 📅 2026-10-01** - Spoofs device identity to unlock higher frame-rate options in supported games. `FOSS` `[M]` `[A]`

# Development & Automation

**Development & Automation** tools for rooted Android devices - terminal & shell environments (**Termux**),
**ADB & debugging** helpers, developer tools (**Shizuku** and friends), full **Linux environments**,
automation apps (**Tasker, MacroDroid, Automate**) and hardware/sensor utilities.

## ADB & Debugging

* **[LADB](https://github.com/tytydraco/LADB) ⭐ 2,496 | 🐛 58 | 🌐 Kotlin | 📅 2026-07-26** - Local ADB shell with a built-in terminal interface. `FOSS` | [▶️](https://play.google.com/store/apps/details?id=com.draco.ladb)
* **[Wireless ADB Switch](https://github.com/Smooth-E/wireless-adb-switch) ⭐ 693 | 🐛 10 | 🌐 Kotlin | 📅 2026-09-30** - Toggles wireless debugging using a widget or Quick Settings tile. `FOSS` | [🌱](https://f-droid.org/ru/packages/com.smoothie.wirelessDebuggingSwitch)
* **[ADB Root](https://github.com/evdenis/adb_root) ⭐ 508 | 🐛 2 | 🌐 Shell | 📅 2026-06-19** - Runs the adbd daemon as root and skips USB authentication. `FOSS` `[M]`
* **[Enable MIUI ADB](https://github.com/Ylarod/enable-miui-adb) ⭐ 130 | 🐛 1 | 🌐 Shell | 📅 2026-10-14** - Enables adb install on MIUI/HyperOS without Xiaomi account login or SIM verification via a one-shot KernelSU/Magisk script. `FOSS` `[M]` `[K]` `[A]`
* **[altdb](https://github.com/Dr-TSNG/altdb) ⭐ 112 | 🐛 1 | 🌐 Rust | 📅 2026-11-27** - Runs a separate wireless ADB server over the local network with six-digit TLS pairing and a WebUI, leaving the system adbd and its authorizations untouched. Android 11+ arm64. `FOSS` `[K]`
* **[Wireless ADB Controller](https://github.com/Magisk-Modules-Alt-Repo/wadbd) ⭐ 106 | 🐛 1 | 🌐 Shell | 📅 2026-08-27** - Enables, disables and manages the wireless ADB daemon per session or at boot, with custom port and key support. `FOSS` `[M]` `[K]` `[A]`
* **[Debug Assistant](https://github.com/ThePedroo/DebugAssistant) ⭐ 40 | 🐛 0 | 🌐 Shell | 📅 2026-02-06** - Captures logcat logs across three boots. `FOSS` `[M]` `[A]`
* **[Loki](https://github.com/trinadhthatakula/Loki) ⭐ 29 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-01** - Logcat reader that captures, saves and shares another app's logs using root or Shizuku. `FOSS`
* **[Android-ADB-over-WiFi](https://github.com/warren-bank/Android-ADB-over-WiFi) ⭐ 26 | 🐛 3 | 🌐 Java | 📅 2026-02-04** - Toggles a rooted device's Android Debug Bridge daemon (adbd) between USB and WiFi mode. `FOSS` `[LSP]`
* **[Hotspot Wireless Debugging](https://github.com/droserasprout/io.drsr.hotspotadb) ⭐ 19 | 🐛 4 | 🌐 Kotlin | 📅 2026-07-18** - Enables wireless debugging over a Wi-Fi hotspot. `FOSS` `[LSP]`
* **[USBManager](https://github.com/TigerSpirit217/USBManager/blob/master/README_ENG.md) ⭐ 18 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-30** - Shows a USB mode picker when the phone is connected to a computer, with one-tap ADB toggles and optional auto-disable of USB debugging on unplug. `FOSS` `[LSP]`
* **[Log Catcher](https://github.com/hxreborn/Log-Catcher) ⭐ 8 | 🐛 0 | 🌐 TypeScript | 📅 2026-03-15** - Captures logcat and kernel messages during startup and archives them as timestamped tarballs after unlock. `FOSS` `[M]` `[K]` `[A]`
* **[ADBLive](https://github.com/pangziqiang/adblive) ⭐ 7 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-20** - Keeps wireless ADB alive on port 5555 with an LSPosed hook that blocks the system from disabling it or killing adbd, plus an optional KernelSU or Magisk watchdog that restores it every 10 seconds. `FOSS` `[LSP]`
* **[Auto USB MTP](https://github.com/Shuoh118/Auto-USB-MTP) ⭐ 2 | 🐛 1 | 📅 2026-09-24** - Hooks UsbDeviceManager and AdbService in the system framework on Android 12+ to automatically switch USB connections to MTP mode when a cable is plugged in. `Proprietary` `[LSP]`
* **[ira](https://github.com/KodateMitsuru/ira) ⭐ 0 | 🐛 0 | 🌐 C++ | 📅 2026-11-22** - Serves ADB over USB through a private FunctionFS daemon on KernelSU with ZygiskNext. `FOSS` `[K]`
* **[Logcat Extreme](https://play.google.com/store/apps/details?id=scd.lcex)** - Logcat reader and capture tool for rooted Android devices. `Proprietary`

## Automation

* **[FIRERPA (lamda)](https://github.com/firerpa/lamda) ⭐ 8,786 | 🐛 50 | 🌐 Python | 📅 2026-11-22** - On-device control platform driven by a Python client: remote desktop streaming, UI/OCR automation, traffic capture, built-in Frida and proxy/VPN networking. Runs with or without root. `FOSS`
* **[Eta](https://github.com/Mangi-11/Eta/blob/main/README_EN.md) ⭐ 3,315 | 🐛 111 | 🌐 Kotlin | 📅 2026-11-28** - System-level BYOK AI agent with direct Android API calls, a GUI agent, terminal and Alpine/Debian environments, Skills and MCP. Core features run without root; root and LSPosed add system access and assistant entry points. Android 14+. `FOSS` `[LSP]`
* **[Geto](https://github.com/T31n/Geto) ⭐ 1,407 | 🐛 30 | 🌐 Kotlin | 📅 2026-11-24** - Applies device settings automatically when selected apps are launched, using `WRITE_SECURE_SETTINGS` granted through Shizuku or root. `FOSS` | [🌱](https://f-droid.org/en/packages/com.android.geto/)
* **[Zafiro](https://github.com/niki914/zafiro) ⭐ 409 | 🐛 31 | 🌐 Kotlin | 📅 2026-11-28** - BYOK AI agent with phone control, native Shell and Python 3, and Skills and MCP support. Runs via Shizuku with root optional. `FOSS` `[LSP]`
* **[Rootless Store](https://github.com/Resilien-Mobile/RootlessStore) ⭐ 357 | 🐛 4 | 🌐 Kotlin | 📅 2026-12-02** - Manages and runs plugins and automations through the app shell, Shizuku/ADB or optional root. Inspect plugins before granting elevated access. `FOSS`
* **[crond4Android](https://github.com/powerAn2020/crond4android) ⭐ 43 | 🐛 0 | 🌐 JavaScript | 📅 2026-08-07** - Cron daemon for scheduled jobs on KernelSU, APatch, and Magisk. `FOSS` `[M]` `[K]` `[A]`
* **[⭐ MacroDroid](https://play.google.com/store/search?q=macrodroid\&c=apps)** - Automates tasks on Android. `Proprietary`
* **[⭐ Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm)** - Automates tasks on Android. `Proprietary`
* **[Automate](https://play.google.com/store/apps/details?id=com.llamalab.automate)** - Creates flowchart-based workflows to automate tasks, files and device settings. `Proprietary`

## Developer Tools

* **[SELinux Permissive](https://github.com/evdenis/selinux_permissive) ⭐ 273 | 🐛 1 | 🌐 Shell | 📅 2026-03-31** - Switches SELinux to permissive mode. `FOSS` `[M]`
* **[Nano for Android NDK](https://github.com/Magisk-Modules-Repo/nano-ndk) ⭐ 204 | 🐛 0 | 🌐 Shell | 📅 2026-10-26** - Installs the nano text editor for Android, with temporary use from custom recovery. `FOSS` `[M]`
* **[StethoX](https://github.com/5ec1cff/StethoX) ⭐ 182 | 🐛 0 | 🌐 Java | 📅 2026-09-11** - Inspects any app from Chrome DevTools over ADB: view hierarchy, screen mirroring, JavaScript that reaches the app's Java objects, and an option to hold an app at startup until you attach. `FOSS` `[LSP]`
* **[Dhizuku API for Xposed](https://github.com/iamr0s/Dhizuku-API-Xposed) ⭐ 150 | 🐛 0 | 🌐 Java | 📅 2026-11-17** - Adds Dhizuku support to apps. `FOSS` `[LSP]`
* **[SQLite3 for Android](https://github.com/rojenzaman/sqlite3-magisk-module) ⭐ 95 | 🐛 0 | 🌐 Shell | 📅 2026-07-15** - Provides a statically linked `sqlite3` binary for arm64-v8a, armeabi-v7a, x86 and x86\_64. `Proprietary` `[M]`
* **[Py2Droid](https://github.com/Mrakorez/py2droid) ⭐ 77 | 🐛 0 | 🌐 Python | 📅 2026-11-25** - Installs Python 3 and its standard library on Android. `FOSS` `[M]` `[A]`
* **[Bluetooth Hook](https://github.com/jingyu233/bluetoothhook#english) ⭐ 61 | 🐛 6 | 🌐 Kotlin | 📅 2025-12-22** - Injects virtual BLE devices into Bluetooth scan results for app debugging. `FOSS` `[LSP]`
* **[KSUPatcher](https://github.com/AkuaTech/ksupatcher) ⭐ 56 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-13** - Patches boot images for KernelSU or KernelSU-Next on device, including flashing to the inactive slot to survive OTA updates. `FOSS`
* **[AndroidSpect](https://github.com/thecybersandeep/androidspect) ⭐ 34 | 🐛 0 | 🌐 Kotlin | 📅 2026-05-23** - Live runtime audit for installed Android apps, serves a browser dashboard. `FOSS` `[LSP]`
* **[DuckPolicy](https://github.com/Xposed-Modules-Repo/com.strawing.duckdevicepolicy) ⭐ 34 | 🐛 0 | 📅 2026-11-29** - Makes apps see no device-policy restrictions on your own device. `Proprietary` `[LSP]`
* **[AA Experiments](https://github.com/HighwindBR/AA-Experiments) ⭐ 22 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-14** - Lists the hidden experiment flags inside the installed Android Auto app and lets you change their values, without patching or reinstalling it. `FOSS` `[LSP]`
* **[Covalent](https://github.com/PalmDevs/covalent) ⭐ 22 | 🐛 0 | 🌐 C++ | 📅 2026-10-22** - Modification framework for React Native apps that runs custom Hermes bytecode before the app's own, forces DevSupport on and exposes React Native DevTools for live inspection and editing. Targets React Native 0.86.3 with Hermes V1. `FOSS` `[LSP]`

### Shizuku Forks

The official Shizuku app sees infrequent releases, and community trackers report it breaks on the newest Android versions. These forks keep the Shizuku API, so compatible apps work with them unchanged. Forks share the official package name (except Shizako), so uninstall the current Shizuku before installing one. See the [awesome-shizuku catalog](https://github.com/timschneeb/awesome-shizuku) ⭐ 11,098 | 🐛 9 | 🌐 Python | 📅 2026-11-29 for the full ecosystem.

* **[Shizuku Fork](https://github.com/thedjchi/Shizuku) ⭐ 7,187 | 🐛 99 | 🌐 Kotlin | 📅 2026-07-15** - Fork with automatic startup, TCP mode, watchdog and stealth mode. Maintenance is currently paused, and many other forks build on it. `FOSS`
* **[Shizuku Next](https://github.com/rushiranpise/Shizuku-Next) ⭐ 2,751 | 🐛 23 | 🌐 Kotlin | 📅 2026-12-01** - Continuation of thedjchi's fork with improved setup, reliability, UI and additional start methods. `FOSS`
* **[ShizukuPlus](https://github.com/thejaustin/ShizukuPlus) ⭐ 1,966 | 🐛 69 | 🌐 Kotlin | 📅 2026-12-01** - Enhanced fork unifying root, ADB and Dhizuku privileges with an extended API suite and Android 16/17 compatibility fixes. `FOSS`
* **[shevery](https://github.com/HmnDev-Tech/shevery) ⭐ 1,828 | 🐛 6 | 🌐 Kotlin | 📅 2026-12-02** - Material 3 fork with autostart, TCP mode, Dhizuku, module support and a built-in terminal. `FOSS`
* **[Nightzuku](https://github.com/kerneldroid/Nightzuku) ⭐ 377 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-30** - Fork with a Material 3 Expressive UI and current Android SDK updates. `FOSS`
* **[⭐ Porter](https://github.com/d4rken-org/porter) ⭐ 366 | 🐛 7 | 🌐 Kotlin | 📅 2026-12-01** - Minimal maintained fork by the SD Maid developer that gives apps ADB access through the Shizuku APIs, with optional root and a compatibility companion for Shizuku-only apps. `FOSS`
* **[Shizako](https://github.com/cr1437/Shizako) ⭐ 178 | 🐛 4 | 🌐 Kotlin | 📅 2026-12-01** - Drop-in replacement that ships a distinct package name, since upstream's license forbids forks from using the stock application ID. `FOSS`
* **[Fork Shizuku](https://github.com/symbuzzer/fork-Shizuku) ⭐ 88 | 🐛 6 | 🌐 Kotlin | 📅 2026-10-03** - Easy-to-use variant of thedjchi's fork with watchdog auto-restart, TCP mode and stealth mode. `FOSS`

### Frida & Reverse Engineering

<details><summary>What is Frida?</summary>

Frida allows you to inject your own scripts into black box processes, enabling you to hook function calls, modify arguments and return values, and perform other runtime manipulations on applications.

</details><br>

* **[Florida](https://github.com/Ylarod/Florida) ⭐ 2,300 | 🐛 16 | 📅 2026-11-30** - Anti-detection build of frida-server for Android, patched and built automatically from Frida upstream. `FOSS`
* **[MagiskFrida](https://github.com/ViRb3/magisk-frida) ⭐ 1,491 | 🐛 5 | 🌐 Shell | 📅 2026-11-30** - Lets you run frida-server on boot with multiple root solutions. `FOSS` `[M]` `[K]` `[A]`
* **[MagiskHluda](https://github.com/Exo1i/MagiskHluda) ⭐ 436 | 🐛 4 | 🌐 Shell | 📅 2026-02-04** - Starts a Florida-based, less detectable frida-server on boot, with a web UI to start, stop and configure it. `Proprietary` `[M]` `[K]` `[A]`
* **[Undetected Frida](https://github.com/zer0def/undetected-frida) ⭐ 304 | 🐛 0 | 🌐 Shell | 📅 2026-11-30** - Frida builds with community anti-detection patches applied, also shipped as Magisk/KernelSU modules. `FOSS` `[M]` `[K]`
* **[Jezail](https://github.com/zahidaz/jezail) ⭐ 283 | 🐛 1 | 🌐 Kotlin | 📅 2026-02-26** - On-device pentesting toolkit that exposes a REST API and web interface for device control, app management, Frida, ADB and logcat on a rooted phone. `FOSS`
* **[ReShift](https://github.com/fzer0x/ReShift) ⭐ 23 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-30** - On-device Frida and Zygisk dynamic analysis suite with script repository management, memory inspection, an IL2CPP Unity dumper, local or cloud LLM script assistance and anti-detection stealth controls. `FOSS` `[M]` `[K]` `[A]`

## Hardware & Sensors

* **[Open Headunit](https://github.com/andreknieriem/open-headunit) ⭐ 3,599 | 🐛 61 | 🌐 Kotlin | 📅 2026-12-02** - Turns an Android phone or tablet into an Android Auto receiver over a USB wireless dongle, Wi-Fi Direct or a headunit hotspot. Root is optional and only needed to re-enable Android Auto's wireless startup receiver on 17.4 and newer. `FOSS` | [▶️](https://play.google.com/store/apps/details?id=com.andrerinas.headunitrevived)
* **[USB HID Client](https://github.com/Arian04/android-hid-client) ⭐ 469 | 🐛 19 | 🌐 Kotlin | 📅 2026-11-28** - Uses an Android device as a USB keyboard and mouse. `FOSS` | [🌱](https://apt.izzysoft.de/packages/me.arianb.usb_hid_client)
* **[Input Leaf](https://github.com/anasvhora284/input-leaf) ⭐ 85 | 🐛 15 | 🌐 Kotlin | 📅 2026-11-30** - Android client for Input Leap and compatible Deskflow setups that shares a PC's keyboard and mouse with a phone or tablet over Wi-Fi/LAN. Android 8.0+, no root required. `FOSS`
* **[GyroHook Project](https://github.com/AFan4724/GyroHook) ⭐ 67 | 🐛 0 | 🌐 Kotlin | 📅 2026-07-25** - Modifies Android gyroscope sensor data. `FOSS` `[M]`
* **[USB-Arsenal](https://github.com/ravindu644/USB-Arsenal) ⭐ 56 | 🐛 5 | 🌐 Kotlin | 📅 2026-11-26** - Shows a rooted phone to a computer as a USB drive, CD-ROM, network adapter, keyboard or mouse over one cable, and gives the port back to Android when stopped. Needs a kernel with USB configfs. `FOSS`
* **[HID Gadget Module](https://github.com/kelexine/hid-gadget-module) ⭐ 45 | 🐛 1 | 🌐 C | 📅 2026-09-16** - Enables USB Human Interface Device emulation. `FOSS` `[M]`
* **[OnePlus Flash Control](https://github.com/Bartixxx32/Opflashcontrol-app) ⭐ 31 | 🐛 8 | 🌐 Kotlin | 📅 2026-06-26** - Controls the brightness of dual-tone and quad-tone OnePlus LED flashes. `FOSS`
* **[Lifeline](https://github.com/techbysakh963/Lifeline) ⭐ 5 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-01** - Repairs a broken PC over a USB cable with your own AI (Claude, ChatGPT, Gemini or an API key): SSH through USB tethering, the phone as a USB keyboard that sees the screen through its camera (BIOS, GRUB), or booting the PC from ISOs stored on the phone. Every change on the PC needs your approval; keyboard and boot modes need USB HID / mass-storage gadget support in the kernel. `FOSS`

## Linux Environments

* **[⭐ Droidspaces](https://github.com/ravindu644/Droidspaces-OSS) ⭐ 2,696 | 🐛 14 | 🌐 Kotlin | 📅 2026-11-24** - Runs Linux environments on Android with init system support. `FOSS`
* **[Chroot Distro](https://github.com/Magisk-Modules-Alt-Repo/chroot-distro) ⭐ 511 | 🐛 29 | 🌐 Shell | 📅 2025-12-18** - Installs GNU/Linux distributions in a chroot on Android. `FOSS` `[M]` `[A]`
* **[DebDroid](https://github.com/NICUP14/DebDroid) ⭐ 278 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-15** - Debian Container Runtime for Android. `FOSS`
* **[Ubuntu Chroot](https://github.com/ravindu644/Ubuntu-Chroot) ⚠️ Archived** - Runs Ubuntu 24.04 in a chroot on Android. `FOSS` `[M]` `[K]` `[A]`
* **[Trixie.apk](https://github.com/DesktopECHO/trixie.apk) ⭐ 102 | 🐛 0 | 🌐 Java | 📅 2026-11-27** - Runs a Debian 13 server or desktop container on rooted Android 5.0+ devices. `FOSS`
* **[Boot Nethunter](https://github.com/cipherswami/boot-nethunter) ⭐ 70 | 🐛 0 | 🌐 Shell | 📅 2026-07-15** - Starts an existing Kali NetHunter chroot from Termux. `FOSS`
* **[NetHunter for KernelSU](https://github.com/SherlockChiang/Nethunter_for_KernelSU) ⭐ 57 | 🐛 2 | 🌐 Shell | 📅 2026-11-02** - Packages the Kali NetHunter apps, an arm64 Kali rootfs and helper binaries as a KernelSU module. Xiaomi 15 is the maintained target; other arm64 devices are experimental and need a metamodule for the `system/` files. `FOSS` `[K]`
* **[LinuxOnAndroid](https://github.com/HsOjo/LinuxOnAndroid) ⭐ 8 | 🐛 0 | 🌐 Shell | 📅 2026-10-14** - Runs a Linux rootfs on the host kernel in a private mount namespace with `pivot_root`, fresh `/proc` `/sys` `/dev` and a loop-mounted ext4 image, so mount-aware tools and services such as SSH, Tailscale, Samba and Podman behave correctly. `FOSS` `[M]`

## Terminal & Shell

* **[⭐ Termux](https://github.com/termux/termux-app) ⭐ 66,180 | 🐛 665 | 🌐 Java | 📅 2026-11-05** - Provides a terminal emulator and installable command-line packages for Android. `FOSS` | [🌱](https://f-droid.org/en/packages/com.termux)
* **[aShell You](https://github.com/DP-Hridayan/aShellYou) ⭐ 2,701 | 🐛 34 | 🌐 Kotlin | 📅 2026-12-02** - Android shell utility app with Material Design 3 UI, letting you run ADB, root and shell commands. `FOSS` | [🌱](https://apt.izzysoft.de/fdroid/index/apk/in.hridayan.ashell)
* **[ReTerminal](https://github.com/RohitKushvaha01/ReTerminal) ⭐ 668 | 🐛 12 | 🌐 C | 📅 2026-09-26** - Material 3 terminal emulator built on Termux's TerminalView, with multiple sessions, virtual keys and Alpine Linux support. `FOSS`
* **[Termux-Root-Recovery-Tool](https://github.com/Ishu43642/Termux-Root-Recovery-Tool) ⭐ 292 | 🐛 8 | 🌐 Shell | 📅 2026-03-17** - Flashes GSIs, fastboot ROMs, TWRP, boot images and vbmeta images from Termux. `FOSS`
* **[TermuxRootMods](https://github.com/rompelhd/TermuxRootMods) ⭐ 199 | 🐛 1 | 🌐 C++ | 📅 2026-05-12** - Integrates root access and custom shell startup into Termux. `FOSS` `[M]`
* **[Android 16 Linux Terminal VM Persistence](https://github.com/DigijEth/VM_Magisk_Module) ⭐ 21 | 🐛 0 | 🌐 Shell | 📅 2026-06-30** - Keeps the Android Linux terminal running in the background. `FOSS` `[M]`
* **[ssh-ksu](https://github.com/jtnqr/ssh-ksu) ⭐ 12 | 🐛 1 | 🌐 Shell | 📅 2026-11-30** - Statically compiled musl builds of OpenSSH, Bash, rsync, tmux, htop and nano for KernelSU and Magisk, running the SSH daemon in an isolated mount namespace with a WebUI for logs, config and host keys. `FOSS` `[M]` `[K]`
* **[TermRover CF Access](https://github.com/xboto/termrover-cfaccess) ⭐ 0 | 🐛 0 | 🌐 Java | 📅 2026-11-28** - Adds Cloudflare Access hosts, RSA SHA-2 user keys, custom terminal themes and analytics blocking to the TermRover SSH client. Scoped to TermRover. `FOSS` `[LSP]`

# General Utilities

**General utilities** for rooted Android that don't fit one narrow job: file sync & transfer, reboot & power
tools, sharing & intent tweaks, communication helpers and all-in-one power-user toolboxes.

## Communication & Messaging

* **[Basic Call Recorder](https://github.com/chenxiaolong/BCR) ⭐ 2,988 | 🐛 16 | 🌐 Kotlin | 📅 2026-11-19** - Automatically records incoming and outgoing calls on rooted devices or supported custom firmware; see [GUI for BCR ↗](https://github.com/nicorac/bcr-gui) ⭐ 388 | 🐛 13 | 🌐 TypeScript | 📅 2026-12-01. `FOSS` `[M]` `[K]`
* **[Xinyi Relay](https://github.com/magisk317/xinyi-relay) ⭐ 159 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Forwards SMS, app notifications and call notifications to multiple channels with rule filtering and auto OTP handling via LSPosed Enhanced mode. `FOSS` `[LSP]` | [▶️](https://play.google.com/store/apps/details?id=io.github.magisk317.xinyi.relay)
* **[XposedSmsCode by Rove24](https://github.com/Rove24/XposedSmsCode) ⭐ 29 | 🐛 0 | 🌐 Java | 📅 2026-09-06** - Automatically recognizes and parses SMS verification codes, copies them to the clipboard, and auto-fills them into active text fields. `FOSS` `[LSP]`
* **[ACR Phone](https://play.google.com/store/apps/details?id=com.nll.cb)** - Records calls using root on Android 10 and above. `Proprietary`
* **[Contacts Sync](https://play.google.com/store/apps/details?id=com.lb.contacts_sync)** - Syncs contact photos from WhatsApp using root. `Proprietary`
* **[XposedSmsCode](https://gitlab.com/magisk3171/XposedSmsCode)** - Recognizes SMS verification codes and copies or enters them automatically. `FOSS` `[LSP]` | [▶️](https://play.google.com/store/apps/details?id=com.github.tianma8023.xposed.smscode)

## General Toolboxes

* **[⭐ Essentials](https://github.com/sameerasw/essentials) ⭐ 4,092 | 🐛 235 | 🌐 Kotlin | 📅 2026-12-02** - Multi-purpose tweaks for display, notifications and alerts, security and privacy, sound and haptics, and app freezing. `FOSS`
* **[UotanToolbox NT](https://github.com/Uotan-Dev/UotanToolboxNT) ⭐ 2,842 | 🐛 3 | 🌐 C# | 📅 2026-11-25** - A modern toolbox for Android power users and geeks. `FOSS`
* **[SwitchAI - Switch AI Digital Assistant](https://github.com/WSTxda/SwitchAI) ⭐ 1,487 | 🐛 11 | 🌐 Kotlin | 📅 2026-10-17** - Selects and launches installed digital assistants. `FOSS`
* **[Zygisk Sui](https://github.com/XiaoTong6666/Sui) ⭐ 857 | 🐛 4 | 🌐 Java | 📅 2026-12-01** - Provides Shizuku-compatible privileged Android APIs and services through Zygisk; requires root. `FOSS` `[M]` `[K]` `[A]`
* **[APatch Utilities](https://github.com/lzghzr/APatch_kpm) ⭐ 456 | 🐛 2 | 🌐 C | 📅 2026-11-22** - Collection of utility modules for APatch. `FOSS`
* **[Kaorios Toolbox](https://github.com/Wuang26/Kaorios-Toolbox) ⚠️ Archived** - Toolbox for the Kaorios ROM with Play Integrity fix, device and per-app property spoofing, Google Photos unlimited backup, payload dumper and high-FPS unlock. `Proprietary`
* **[XposedModulets](https://github.com/binarynoise/XposedModulets) ⭐ 224 | 🐛 4 | 🌐 Kotlin | 📅 2026-11-29** - Provides a collection of small Xposed modules. `FOSS` `[LSP]`
* **[IslandRecorder](https://github.com/wxxsfxyzm/IslandRecorder) ⭐ 138 | 🐛 3 | 🌐 Kotlin | 📅 2026-12-01** - Records the screen through HyperOS Super Island with a countdown, timer and local-only storage. Needs root or Shizuku on Android 15 and newer. `FOSS`
* **[KernelSU Grant Toast](https://github.com/NativeStar/KernelSUGrantToast) ⭐ 65 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-21** - Shows a toast when KernelSU grants root access. `FOSS` `[K]`
* **[SvcHub](https://github.com/LimpidMo/SvcHub) ⭐ 41 | 🐛 0 | 🌐 Shell | 📅 2026-11-18** - Keeps Termux and binary services running and aggregates their WebUIs. `FOSS` `[M]` `[K]` `[A]`
* **[nebulaOS Toolkit](https://github.com/Smart-Home-User/XREAL-Beam-Pro-nebulaOS-Toolkit) ⭐ 7 | 🐛 0 | 🌐 Java | 📅 2026-08-12** - Control overlay for the XREAL Beam Pro trackpad adding one-handed gesture presets, spatial app launching, quick apps, QR/barcode scanning, media and volume controls and D-pad navigation. Shizuku, Sui or root enables the privileged input controls. `FOSS`
* **[GreaseMilkyway](https://play.google.com/store/apps/details?id=net.kollnig.greasemilkyway)** - Helps people with attention-related conditions such as ADHD manage their digital environment using an accessibility service. `FOSS` `[LSP]`
* **[System Tools Android](https://play.google.com/store/apps/details?id=com.redhome.sta)** - A system utility suite with many small tools for finer system work, including root utilities. `Proprietary`

> \[!TIP]
> If you are looking for classic root managers and module managers, start with [Root Management](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md). If you need shell commands or Linux tooling, see [Terminal and Shell Tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/development.md).

## Reboot & Power

* **[RebootNya](https://github.com/daisukiKaffuChino/RebootNya) ⭐ 303 | 🐛 6 | 🌐 Kotlin | 📅 2026-08-20** - Provides privileged reboot options using root or Shizuku. `FOSS`
* **[Advanced Power Menu](https://github.com/Xposed-Modules-Repo/com.sui.advancedpowermenu) ⭐ 15 | 🐛 0 | 📅 2026-10-14** - Adds reboot, recovery, bootloader, SystemUI restart and lockdown actions to the power menu. `Proprietary` `[LSP]`

## Sharing & Intent Tools

* **[HyperCopy](https://github.com/1812z/HyperCopy) ⭐ 208 | 🐛 4 | 🌐 Kotlin | 📅 2026-08-05** - Opens copied links, addresses and tracking numbers in matching apps using configurable rules. LSPosed or Shizuku; cloud rules are fetched online. `Proprietary` `[LSP]`
* **[⭐ CleanShare](https://github.com/hxreborn/cleanshare) ⭐ 139 | 🐛 11 | 🌐 Kotlin | 📅 2026-12-01** - Removes Direct Share's suggested contact/conversation shortcuts from Android's Share Sheet. `FOSS` `[LSP]`
* **[No Photo Picker API](https://github.com/yureitzk/NoPhotoPickerAPI) ⭐ 65 | 🐛 1 | 🌐 Kotlin | 📅 2026-02-19** - Bypasses the Android Photo Picker API and lets apps use the classic document/file picker. `FOSS` `[LSP]`
* **[ClipVault](https://github.com/kaduvert/AClipBoardManager) ⭐ 16 | 🐛 1 | 🌐 Kotlin | 📅 2026-10-15** - Keeps a searchable local clipboard history using a privileged service or LSPosed. `FOSS` `[M]` `[K]` `[LSP]`
* **[Clipboard Whitelist](https://github.com/fei-ke/ClipboardWhitelist) ⭐ 14 | 🐛 1 | 🌐 Kotlin | 📅 2025-09-03** - Lets whitelisted apps read the clipboard in the background on Android 10 and newer. `FOSS` `[LSP]`
* **[NoBrowser](https://github.com/SoL01St/exlindev) ⭐ 14 | 🐛 0 | 🌐 Kotlin | 📅 2026-11-30** - Opens links from supported apps in an external browser instead of their built-in browsers. `FOSS` `[LSP]`
* **[FerryQR](https://github.com/lcebot/ferryqr) ⭐ 5 | 🐛 0 | 🌐 Kotlin | 📅 2026-12-02** - Scans QR codes and opens them in the relevant app, with LSPosed support for selected in-app scanners. `FOSS` `[LSP]`

## Sync & File Transfer

* **[Rclone Magisk Module](https://github.com/NewFuture/rclone-fuse3-magisk) ⭐ 78 | 🐛 7 | 🌐 Shell | 📅 2026-11-08** - Runs Rclone with FUSE support for remote storage mounts. `FOSS` `[M]`
* **[Syncthing Live Update](https://github.com/MrxSiN/syncthing-liveupdate) ⭐ 3 | 🐛 0 | 📅 2026-11-23** - Turns Syncthing's sync progress into an Android Live Update in the status bar chip, lock screen and always-on display, without a second notification or REST polling. Android 16+ and Syncthing-Fork 2.1.x. `FOSS` `[LSP]`

# Community Resources

Use upstream READMEs and release notes to check requirements before downloading. Recent commits do not prove device compatibility, and a GitHub repository is not a security audit. Prefer tagged releases over CI artifacts unless debugging with the maintainer.

***

## Quick Navigation

* [Getting Started](#getting-started)
* [Core Tooling](#core-tooling)
* [Learning and Reference](#learning-and-reference)
* [Communities and Support](#communities-and-support)
* [Firmware and Device Data](#firmware-and-device-data)
* [Emergency and Recovery](#emergency-and-recovery)
* [Advanced Engineering](#advanced-engineering)
* [Official Project Links](#official-project-links)

***

## Getting Started

### Core checklist

| Step                | Description                       | Resource                                                                                                                                   |
| :------------------ | :-------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Learn Basics** | Understand what root access means | [What is Root?](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)                       |
| **2. Safety Check** | Review risks and benefits         | [Is Rooting Safe?](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md)                                    |
| **3. Device Guide** | Find your specific device         | [Device Guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)                       |
| **4. Preparation**  | Backup and unlock bootloader      | [Bootloader Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) |

### Android version compatibility

Android version alone does not determine which root framework works. Check the exact firmware, CPU architecture, kernel branch/KMI, partition layout, and upstream installation requirements.

| Framework         | Upstream requirements                                                                                                                                        | What to verify                                                                                                                                                                         |
| :---------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Magisk**        | Check Android and platform requirements in [upstream releases](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 \| 🐛 63 \| 🌐 Kotlin \| 📅 2026-11-24 | Ramdisk location and whether to patch `boot`, `init_boot`, `vendor_boot`, recovery, or Samsung AP firmware                                                                             |
| **KernelSU**      | Official GKI 2.0 support (kernel 5.10+); older 4.14+ kernels require manual builds                                                                           | Kernel compatibility and supported LKM/GKI installation mode in the [installation guide](https://kernelsu.org/guide/installation.html)                                                 |
| **KernelSU Next** | Separate fork with its own kernel integration requirements                                                                                                   | Exact kernel build, installation mode, and manager compatibility in [upstream documentation](https://github.com/KernelSU-Next/KernelSU-Next) ⭐ 5,051 \| 🐛 30 \| 🌐 C \| 📅 2026-12-02 |
| **APatch**        | ARM64, kernels 3.18–6.12, required kernel configuration                                                                                                      | `CONFIG_KALLSYMS` requirements and device restrictions in the [README](https://github.com/bmax121/APatch#supported-versions) ⭐ 8,269 \| 🐛 64 \| 🌐 Kotlin \| 📅 2026-12-02            |

Check the [Magisk release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 for changes relevant to your Android build and Zygisk. Support for an Android release does not imply support for every phone running it.

***

## Core Tooling

### Root solutions

| Solution                                                                                                                          | Purpose                                                            | Important limits                                                                 | Source                                                                                              |
| :-------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------- | :------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **[Magisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md)**          | Image-based root, systemless modules, built-in Zygisk              | DenyList is not a guarantee of undetectable root                                 | [GitHub](https://github.com/topjohnwu/Magisk) ⭐ 64,477 \| 🐛 63 \| 🌐 Kotlin \| 📅 2026-11-24       |
| **[KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md)**      | Kernel-based root with per-app profiles                            | Match the kernel; systemless mounting uses metamodules                           | [GitHub](https://github.com/tiann/KernelSU) ⭐ 21,308 \| 🐛 81 \| 🌐 Kotlin \| 📅 2026-12-02         |
| **[KernelSU Next](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md)** | Alternative kernel-based root implementation                       | Use this fork's own manager and compatibility instructions                       | [GitHub](https://github.com/KernelSU-Next/KernelSU-Next) ⭐ 5,051 \| 🐛 30 \| 🌐 C \| 📅 2026-12-02  |
| **[SukiSU Nova](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md)**   | KernelSU fork with KPM support and built-in SUSFS controls         | Developed independently of KernelSU; kernel support differs from upstream        | [GitHub](https://github.com/SukiSU-Nova/SukiSU-Nova) ⭐ 7,608 \| 🐛 25 \| 🌐 Kotlin \| 📅 2026-11-17 |
| **[APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md)**          | Kernel patching, Android modules and kernel patch modules          | ARM64 and kernel configuration requirements; protect the SuperKey                | [GitHub](https://github.com/bmax121/APatch) ⭐ 8,269 \| 🐛 64 \| 🌐 Kotlin \| 📅 2026-12-02          |
| **[LSPosed](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)**        | Actively maintained Xposed/`libxposed` ART hooking framework (2.x) | Closed-source releases (`lsposed.zip`); requires root + Zygisk                   | [lsposed.zip](https://lsposed.zip/) · [lsposed.org](https://lsposed.org/)                           |
| **[Vector](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)**         | Open-source GPL-3.0 ART hooking fork of LSPosed                    | Requires a supported root and Zygisk environment; not a standalone root solution | [GitHub](https://github.com/JingMatrix/Vector) ⭐ 13,420 \| 🐛 88 \| 🌐 Kotlin \| 📅 2026-11-30      |

> \[!WARNING]
> No root framework guarantees banking-app compatibility or invisibility. Exploit-based temporary root is firmware-specific and is not a general alternative to bootloader unlocking. Verify exploit claims independently before running an APK with kernel privileges.

### Zygisk implementations

| Tool                       | Purpose                                         | Compatibility            | Source                                                                                                   |
| :------------------------- | :---------------------------------------------- | :----------------------- | :------------------------------------------------------------------------------------------------------- |
| **Magisk Built-in Zygisk** | Default Zygisk in Magisk                        | Magisk 24+               | Built into [Magisk](https://github.com/topjohnwu/Magisk) ⭐ 64,477 \| 🐛 63 \| 🌐 Kotlin \| 📅 2026-11-24 |
| **ZygiskNext**             | Standalone Zygisk; closed source since v4-0.9.2 | Magisk, KernelSU, APatch | [GitHub](https://github.com/Dr-TSNG/ZygiskNext) ⭐ 11,260 \| 🐛 8 \| 🌐 C \| 📅 2026-11-08                |
| **ReZygisk**               | Transparent, open-source Zygisk fork            | Magisk, KernelSU, APatch | [GitHub](https://github.com/PerformanC/ReZygisk) ⭐ 4,195 \| 🐛 13 \| 🌐 C \| 📅 2026-12-02               |
| **NeoZygisk**              | Open-source Zygisk based on ptrace injection    | Magisk, KernelSU, APatch | [GitHub](https://github.com/JingMatrix/NeoZygisk) ⭐ 2,684 \| 🐛 11 \| 🌐 C++ \| 📅 2026-11-10            |

> \[!TIP]
> Use one Zygisk implementation at a time. ZygiskNext and ReZygisk require Magisk's built-in Zygisk to be turned off.

### Non-root privilege tools

| Tool           | Purpose                                                           | Root Required | Source                                                                                            |
| :------------- | :---------------------------------------------------------------- | :------------ | :------------------------------------------------------------------------------------------------ |
| **Shizuku**    | Delegated ADB/system API access without full root                 | No            | [GitHub](https://github.com/RikkaApps/Shizuku) ⭐ 35,353 \| 🐛 561 \| 🌐 Kotlin \| 📅 2025-06-18   |
| **Dhizuku**    | Delegates DeviceOwner permissions after separate owner activation | No            | [GitHub](https://github.com/iamr0s/Dhizuku) ⭐ 4,513 \| 🐛 2 \| 🌐 Kotlin \| 📅 2026-12-01         |
| **aShell You** | Modern ADB shell interface                                        | No            | [GitHub](https://github.com/DP-Hridayan/aShellYou) ⭐ 2,701 \| 🐛 34 \| 🌐 Kotlin \| 📅 2026-12-02 |

See the [awesome-shizuku catalog](https://github.com/timschneeb/awesome-shizuku) ⭐ 11,098 | 🐛 9 | 🌐 Python | 📅 2026-11-29 for the full Shizuku app ecosystem.

### Recovery and flashing tools

#### Web flashers

Browser-based flashers use WebUSB/Web Serial in Chrome or Edge. No desktop install needed, but drivers and device support still apply. Always follow the device-specific Wiki or manufacturer guide first.

| Tool                      | Purpose                                                                                | Platform          | Source                                                                                                   |
| :------------------------ | :------------------------------------------------------------------------------------- | :---------------- | :------------------------------------------------------------------------------------------------------- |
| **Android Flash Tool**    | Google's official web flasher for Pixel and AOSP devices                               | Web (Chrome/Edge) | [flash.android.com](https://flash.android.com/)                                                          |
| **LineageOS Flash Tools** | Official LineageOS WebUSB flasher with ADB, Fastboot, Odin and Amlogic modes           | Web (Chrome/Edge) | [flash.lineageos.org](https://flash.lineageos.org/) · [Docs](https://wiki.lineageos.org/web_flash_tools) |
| **SamFW OdinWeb**         | Official SamFW web Odin for Samsung Download Mode; flashes from ZIP without extracting | Web (Chrome/Edge) | [samfw.com/Odinweb](https://samfw.com/Odinweb)                                                           |

> \[!NOTE]
> LineageOS Flash Tools complement, not replace, the [LineageOS Wiki](https://wiki.lineageos.org/devices/) installation guides. SamFW OdinWeb is beta; verify firmware model, CSC and binary version before flashing.

#### Custom recoveries

| Recovery                 | Features                    | Compatibility                             | Source                                                               |
| :----------------------- | :-------------------------- | :---------------------------------------- | :------------------------------------------------------------------- |
| **TWRP**                 | Custom recovery and backups | Supported devices only; decryption varies | [twrp.me](https://twrp.me/)                                          |
| **OrangeFox**            | Enhanced UI, built-in tools | Select devices                            | [orangefox.download](https://orangefox.download/)                    |
| **PitchBlack**           | TWRP fork with extras       | Select devices                            | [pitchblackrecovery.com](https://pitchblackrecovery.com/)            |
| **AOSP Recovery Source** | Official base recovery      | Reference                                 | [AOSP](https://android.googlesource.com/platform/bootable/recovery/) |

#### Desktop and CLI flashers

| Tool                   | Purpose                                                                                                                             | Platform                                            | Source                                                                                               |
| :--------------------- | :---------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------- | :--------------------------------------------------------------------------------------------------- |
| **ADB & Fastboot**     | Core Android debug/flash tools                                                                                                      | All                                                 | [Android SDK](https://developer.android.com/studio/releases/platform-tools)                          |
| **Heimdall**           | Open-source Samsung flashing (maintained fork)                                                                                      | Linux; macOS and Windows untested by the maintainer | [SourceHut](https://git.sr.ht/~grimler/Heimdall)                                                     |
| **samloader**          | Samsung firmware download, decryption and Download Mode flashing                                                                    | Windows/macOS/Linux                                 | [GitHub](https://github.com/topjohnwu/samloader-rs) ⭐ 465 \| 🐛 5 \| 🌐 Rust \| 📅 2026-11-26        |
| **brokkr-flash**       | Cross-platform modern alternative for Odin (GUI)                                                                                    | Windows/macOS/Linux                                 | [GitHub](https://github.com/Gabriel2392/brokkr-flash) ⭐ 470 \| 🐛 0 \| 🌐 C++ \| 📅 2026-11-14       |
| **Odin**               | Samsung Download Mode flashing                                                                                                      | Windows                                             | Follow a trusted device guide; avoid repackaged binaries                                             |
| **Mi Flash Tool**      | Xiaomi fastboot flashing                                                                                                            | Windows                                             | Obtain via Xiaomi support/device documentation, not lookalike download sites                         |
| **MiUnlockTool**       | Third-party Xiaomi bootloader unlock client that signs in with your Xiaomi account; same official process, no waiting-period bypass | All (Python)                                        | [GitHub](https://github.com/MiForge/MiUnlockTool) ⭐ 1,651 \| 🐛 18 \| 🌐 Python \| 📅 2026-11-12     |
| **SP Flash Tool**      | MediaTek flashing with device-specific scatter/DA files                                                                             | Windows/Linux                                       | Use the device vendor's documented package                                                           |
| **MTK Client**         | Open-source MediaTek bypass/flash                                                                                                   | Python                                              | [GitHub](https://github.com/bkerler/mtkclient) ⭐ 1,645 \| 🐛 84 \| 🌐 Python \| 📅 2026-11-25        |
| **QFIL (Qualcomm)**    | Qualcomm EDL mode flashing                                                                                                          | Windows                                             | Qualcomm package                                                                                     |
| **QDL**                | Qualcomm's open-source EDL flasher; needs a matching flash loader                                                                   | Windows/macOS/Linux                                 | [GitHub](https://github.com/qualcomm/qdl) ⭐ 478 \| 🐛 22 \| 🌐 C \| 📅 2026-12-01                    |
| **LineageOS Recovery** | Official LineageOS recovery builds                                                                                                  | Device-specific                                     | [LineageOS Wiki](https://wiki.lineageos.org/devices/)                                                |
| **PixelFlasher**       | Desktop firmware, boot-image patching and flashing workflow                                                                         | Windows/macOS/Linux; check supported devices        | [GitHub](https://github.com/badabing2005/PixelFlasher) ⭐ 2,373 \| 🐛 2 \| 🌐 Python \| 📅 2026-11-29 |
| **EDL**                | Qualcomm Sahara/Firehose research and recovery tooling                                                                              | Python; compatible loader/device required           | [GitHub](https://github.com/bkerler/edl) ⭐ 2,744 \| 🐛 294 \| 🌐 Python \| 📅 2026-11-26             |

> \[!WARNING]
> Desktop GUIs do not remove flashing risks. EDL and MTK tools are not universal unbrick utilities: authentication, loaders, chipset support and firmware must match. Never erase calibration/security partitions or flash another device's EFS/persist backup.

### Firmware sources

| Brand            | Official Source                                                                                                             | Alternative                                                                                                                                                                    | Notes                                  |
| :--------------- | :-------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------- |
| **Google Pixel** | [Factory Images](https://developers.google.com/android/images)                                                              | [OTA Images](https://developers.google.com/android/ota)                                                                                                                        | Direct from Google                     |
| **Samsung**      | Samsung update servers via [samloader](https://github.com/topjohnwu/samloader-rs) ⭐ 465 \| 🐛 5 \| 🌐 Rust \| 📅 2026-11-26 | [Bifrost](https://github.com/zacharee/Bifrost) ⭐ 1,697 \| 🐛 9 \| 🌐 Kotlin \| 📅 2026-12-01, [Frija](https://github.com/SlackingVeteran/frija) ⭐ 771 \| 🐛 0 \| 📅 2026-05-22 | Match model and CSC/region             |
| **Xiaomi**       | [MIUI/HyperOS ROM](https://c.mi.com/global/miuidownload/index)                                                              | [XM Firmware Updater](https://xmfirmwareupdater.com/)                                                                                                                          | Fastboot & Recovery                    |
| **OnePlus**      | [OnePlus Support](https://service.oneplus.com/)                                                                             | [OS Updater](https://github.com/oxygen-updater/os-updater) ⭐ 775 \| 🐛 6 \| 🌐 Kotlin \| 📅 2026-10-27 (formerly Oxygen Updater)                                               | payload.bin format                     |
| **Nothing**      | [Nothing Support](https://nothing.tech/support)                                                                             | [Nothing Archive](https://github.com/spike0en/nothing_archive) ⭐ 1,315 \| 🐛 0 \| 🌐 TypeScript \| 📅 2026-12-02                                                               | Match model and exact Nothing OS build |
| **Motorola**     | [Software Fix](https://en-us.support.motorola.com/app/softwarefix)                                                          | [Lolinet Mirrors](https://mirrors.lolinet.com/firmware/lenomola/)                                                                                                              | Verify region                          |

### Module & App Repositories

| Repository                  | Type                            | Content                                                            | Link                                                                                                                |
| :-------------------------- | :------------------------------ | :----------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| **MMRL**                    | Multi-repository module manager | Supports Magisk, KernelSU and APatch; inspect each module's source | [GitHub](https://github.com/MMRLApp/MMRL) ⭐ 2,287 \| 🐛 11 \| 🌐 Kotlin \| 📅 2026-11-12                            |
| **Magisk Modules Alt Repo** | Magisk module repository        | Community-submitted modules, browsable with MMRL                   | [GitHub](https://github.com/Magisk-Modules-Alt-Repo)                                                                |
| **LSPosed Modules**         | Xposed & `libxposed` modules    | App and system modifications                                       | [modules.lsposed.org](https://modules.lsposed.org/) · [GitHub](https://github.com/Xposed-Modules-Repo)              |
| **Apps & Modules Index**    | Curated collection              | 800+ apps and modules                                              | [Collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md) |
| **IzzyOnDroid**             | F-Droid repo                    | FOSS apps                                                          | [IzzyOnDroid](https://apt.izzysoft.de/fdroid/)                                                                      |
| **KernelSU Module Repo**    | KernelSU modules                | Official module repository                                         | [modules.kernelsu.org](https://modules.kernelsu.org/)                                                               |

### Extraction and utility tools

| Tool                                            | Purpose                                                                                                                                | Source                                                                                                                                               |
| :---------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| **payload-dumper-go**                           | Extract payload.bin from OTA packages                                                                                                  | [GitHub](https://github.com/ssut/payload-dumper-go) ⭐ 3,654 \| 🐛 1 \| 🌐 Go \| 📅 2026-09-23                                                        |
| **Payload-Dumper-Android**                      | Extract partitions from OTA.zip or payload.bin on Android without a PC                                                                 | [GitHub](https://github.com/rajmani7584/Payload-Dumper-Android) ⭐ 459 \| 🐛 7 \| 🌐 Kotlin \| 📅 2026-11-24                                          |
| **AnyKernel3**                                  | Kernel packaging/flashing framework                                                                                                    | [GitHub](https://github.com/osm0sis/AnyKernel3) ⭐ 1,489 \| 🐛 0 \| 🌐 Shell \| 📅 2026-10-27                                                         |
| **magiskboot**                                  | Magisk's tool for unpacking, patching and repacking boot images                                                                        | [Docs](https://topjohnwu.github.io/Magisk/tools.html)                                                                                                |
| **Android\_boot\_image\_editor**                | Unpack and repack boot, init\_boot, vendor\_boot, recovery and vbmeta images on a PC; not a substitute for framework-specific patching | [GitHub](https://github.com/cfig/Android_boot_image_editor) ⭐ 1,335 \| 🐛 26 \| 🌐 Java \| 📅 2026-08-06                                             |
| **Universal Android Debloater Next Generation** | ADB-based package management with community package descriptions; no root needed                                                       | [GitHub](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) ⭐ 10,476 \| 🐛 294 \| 🌐 Rust \| 📅 2026-12-01 |
| **Neo Backup**                                  | Root-based app and app-data backup/restore; test restores and copy backups off-device                                                  | [GitHub](https://github.com/NeoApplications/Neo-Backup) ⭐ 3,961 \| 🐛 234 \| 🌐 Kotlin \| 📅 2026-11-27                                              |
| **SD Maid SE**                                  | Storage analysis and cleanup with optional root/ADB access                                                                             | [GitHub](https://github.com/d4rken-org/sdmaid-se) ⭐ 8,349 \| 🐛 25 \| 🌐 Kotlin \| 📅 2026-12-01                                                     |
| **scrcpy**                                      | Display/control Android over USB or TCP/IP for diagnosis                                                                               | [GitHub](https://github.com/Genymobile/scrcpy) ⭐ 156,367 \| 🐛 2,965 \| 🌐 C \| 📅 2026-12-01                                                        |

Prefer full OTA payloads when extracting standalone images; incremental updates may require the original partition data. Back up before debloating, keep a record of package changes, and do not disable core system components in bulk.

### GKI kernel builds with root support

Community kernels are not manufacturer firmware. Verify Android kernel branch, KMI, security patch and device support; a matching major kernel number alone is insufficient. Keep the original boot image and a tested recovery path.

| Project               | Features                                                                                                                                                   | Source                                                                                        |
| :-------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- |
| **WildKernels**       | Community GKI kernel builds with KernelSU and SUSFS for Pixel, OnePlus, Samsung and generic GKI devices; check each release's KMI and manager requirements | [GitHub](https://github.com/WildKernels/GKI_KernelSU_SUSFS) ⭐ 1,791 \| 🐛 10 \| 📅 2026-12-01 |
| **SUSFS (susfs4ksu)** | Upstream SUSFS kernel patches and userspace module; current code lives in the per-kernel branches                                                          | [GitLab](https://gitlab.com/simonpunk/susfs4ksu)                                              |

### Play Integrity and Attestation

| Tool                 | Purpose                                                        | Compatibility            | Source                                                                                                  |
| :------------------- | :------------------------------------------------------------- | :----------------------- | :------------------------------------------------------------------------------------------------------ |
| **TrickyStore**      | Key attestation and Play Integrity handling for rooted devices | Magisk, KernelSU, APatch | [GitHub](https://github.com/5ec1cff/TrickyStore) ⭐ 6,527 \| 🐛 8 \| 📅 2025-11-30                       |
| **PlayIntegrityFix** | Play Integrity verdict handling for rooted devices             | Magisk, KernelSU, APatch | [GitHub](https://github.com/KOWX712/PlayIntegrityFix) ⭐ 4,276 \| 🐛 0 \| 🌐 TypeScript \| 📅 2026-11-28 |
| **TEESimulator**     | Trusted Execution Environment attestation simulation           | Magisk, KernelSU, APatch | [GitHub](https://github.com/JingMatrix/TEESimulator) ⭐ 2,863 \| 🐛 20 \| 🌐 C++ \| 📅 2026-12-01        |

> \[!NOTE]
> Integrity tools do not guarantee banking-app or DRM compatibility. Check the [Troubleshooting guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) and upstream READMEs for current requirements.

***

## Learning and Reference

### Comprehensive guides

| Guide Category                  | Description                                                     | Link                                                                                                                                                                     |
| :------------------------------ | :-------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Master Rooting Guide**        | Complete rooting workflow                                       | [Index](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)                                                             |
| **Device-Specific Guides**      | Brand-specific procedures                                       | [Device Guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)                                                     |
| **Method Comparisons**          | Choose the right root method                                    | [Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md)                                    |
| **SUSFS Root Hiding**           | Kernel-level hiding: requirements, installation, verification   | [SUSFS Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/susfs-guide.md)                                                 |
| **Debloating**                  | Remove unwanted apps safely                                     | [Debloat Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)                                   |
| **Ad Blocking**                 | System-wide ad removal                                          | [AdBlock Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md)                                        |
| **Custom Recovery Basics**      | Flashing and backup workflow                                    | [How to Install Custom Recovery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-install-custom-recovery.md)           |
| **Temporary Root (No Unlock)**  | DirtyFrag and GhostLock temporary root with a locked bootloader | [Root Without Unlocking the Bootloader](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md) |
| **Bootloader Mods & Temp Root** | Kaeru, Fenrir, and locked-bootloader approaches                 | [Temporary Root Solutions](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/temporary-root-solutions.md)                       |

### Upstream documentation

Project documentation is the reference for installation steps and requirements. Check it before following a third-party tutorial.

| Project                       | Covers                                                                      | Link                                                                |
| :---------------------------- | :-------------------------------------------------------------------------- | :------------------------------------------------------------------ |
| **Magisk**                    | Installation, OTA upgrades, FAQ, module developer guides and tool reference | [topjohnwu.github.io/Magisk](https://topjohnwu.github.io/Magisk/)   |
| **KernelSU**                  | Installation, App Profile, modules and metamodules, non-GKI integration     | [kernelsu.org](https://kernelsu.org/)                               |
| **KernelSU Next**             | Installation for GKI and non-GKI kernels                                    | [kernelsu-next.github.io](https://kernelsu-next.github.io/webpage/) |
| **APatch**                    | Installation, APM and KPM guides, FAQ                                       | [apatch.dev](https://apatch.dev/)                                   |
| **SukiSU Nova**               | Installation, App Profile and kernel integration                            | [sukisu.org](https://sukisu.org/)                                   |
| **libxposed API**             | Reference for the modern Xposed module API                                  | [libxposed.github.io/api](https://libxposed.github.io/api/)         |
| **KernelSU Developer Portal** | Publishing modules to the official KernelSU module repository               | [developers.kernelsu.org](https://developers.kernelsu.org/)         |

***

## Communities and Support

| Platform               | Focus                     | Best For                         | Link                                                                                                                                                                                                                                                                                                                            |
| :--------------------- | :------------------------ | :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **XDA Forums**         | Development hub           | ROMs, kernels, mods              | [Forum](https://xdaforums.com/)                                                                                                                                                                                                                                                                                                 |
| **r/androidroot**      | General rooting           | Support questions, methods, news | [Reddit](https://www.reddit.com/r/androidroot/)                                                                                                                                                                                                                                                                                 |
| **r/Magisk**           | Magisk specific           | Modules, troubleshooting         | [Reddit](https://reddit.com/r/Magisk)                                                                                                                                                                                                                                                                                           |
| **r/LineageOS**        | Custom ROMs               | ROM support                      | [Reddit](https://reddit.com/r/LineageOS)                                                                                                                                                                                                                                                                                        |
| **KernelSU Telegram**  | Official KernelSU channel | Announcements and discussion     | [Telegram](https://t.me/KernelSU)                                                                                                                                                                                                                                                                                               |
| **APatch Telegram**    | Official APatch channels  | Updates and discussion           | [Channel](https://t.me/APatchChannel), [Group](https://t.me/Apatch_discuss)                                                                                                                                                                                                                                                     |
| **ReZygisk Telegram**  | ReZygisk support          | Module updates & discussion      | [Telegram](https://t.me/rezygisk)                                                                                                                                                                                                                                                                                               |
| **Android Developers** | Official documentation    | Reference                        | [developer.android.com](https://developer.android.com/)                                                                                                                                                                                                                                                                         |
| **AOSP**               | Android Open Source       | Reference                        | [source.android.com](https://source.android.com/)                                                                                                                                                                                                                                                                               |
| **GitHub Discussions** | Framework development     | Q\&A and bug reports             | [KernelSU](https://github.com/tiann/KernelSU/discussions) ⭐ 21,308 \| 🐛 81 \| 🌐 Kotlin \| 📅 2026-12-02 · [APatch](https://github.com/bmax121/APatch/discussions) ⭐ 8,269 \| 🐛 64 \| 🌐 Kotlin \| 📅 2026-12-02 · [Vector](https://github.com/JingMatrix/Vector/discussions) ⭐ 13,420 \| 🐛 88 \| 🌐 Kotlin \| 📅 2026-11-30 |

***

## Firmware and Device Data

### Manufacturer unlock policies

Unlock eligibility depends on the exact model, carrier, region, account and firmware. The OEM unlocking toggle alone does not confirm eligibility. Unlocking normally wipes user data; relocking is not a general recovery step.

| Brand            | What to check                                                                                      | Guide                                                                                                                             |
| :--------------- | :------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| **Google Pixel** | Carrier restrictions, OEM unlocking availability, current factory-image warnings                   | [Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-pixel-phone.md)    |
| **OnePlus**      | Model/region, current unlock process and recovery-tool availability                                | [Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-oneplus-phone.md)  |
| **Xiaomi**       | HyperOS account/region eligibility, application limits and actual Mi Unlock wait message           | [Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-xiaomi-phone.md)   |
| **Samsung**      | Download Mode OEM Lock/KnoxGuard state; installing Magisk trips the irreversible Knox Warranty Bit | [Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-samsung-phone.md)  |
| **Nothing**      | Exact model, OEM unlock availability and matching firmware                                         | [Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-nothing-phone.md)  |
| **Motorola**     | Eligibility through the manufacturer's unlock portal; carrier variants differ                      | [Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-root-motorola-phone.md) |

For other brands, confirm the manufacturer's current policy for your model before buying tools or requesting codes. Do not assume an old ASUS/Realme/Huawei/OPPO tutorial still works. Warranty coverage and statutory consumer rights depend on local law and the cause of the fault, not just unlock status.

The community-maintained [Bootloader Unlock Wall of Shame](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame) ⭐ 5,780 | 🐛 8 | 📅 2026-11-21 tracks how each manufacturer handles unlocking. Check it before buying a device.

### Popular custom ROMs

| ROM                | Base      | Focus                                    | Root Support       | Website                                     |
| :----------------- | :-------- | :--------------------------------------- | :----------------- | :------------------------------------------ |
| **LineageOS**      | AOSP      | Stability, privacy, broad device support | Optional (add-on)  | [lineageos.org](https://lineageos.org/)     |
| **GrapheneOS**     | AOSP      | Hardened security                        | Discouraged        | [grapheneos.org](https://grapheneos.org/)   |
| **CalyxOS**        | AOSP      | Privacy with usability                   | Optional           | [calyxos.org](https://calyxos.org/)         |
| **/e/OS (Murena)** | LineageOS | De-Googled, microG built-in              | Optional           | [e.foundation](https://e.foundation/)       |
| **crDroid**        | LineageOS | Heavy customization                      | Check device build | [crdroid.net](https://crdroid.net/)         |
| **Evolution X**    | LineageOS | Pixel features + customization           | Check device build | [evolution-x.org](https://evolution-x.org/) |

> \[!NOTE]
> Root is separate from installing a custom ROM. Check the exact device build and maintainer instructions. Do not assume a ROM bundles root, integrity spoofing or attestation keys; third-party key material can be revoked and creates trust and privacy risks.

***

## Emergency and Recovery

### Common issues and solutions

| Issue                            | Symptoms      | Solution                             | Guide                                                                                                            |
| :------------------------------- | :------------ | :----------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| **Bootloop**                     | Stuck at logo | Disable the last module first        | [Fix Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)      |
| **Soft Brick**                   | System errors | Custom recovery restore              | [Recovery Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) |
| **Hard Brick**                   | No response   | EDL/Download mode                    | Device forums                                                                                                    |
| **IMEI Loss**                    | No network    | Backup restoration                   | See device forums                                                                                                |
| **Play Integrity/app rejection** | App detection | Diagnose app policy and device state | [Hiding Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)   |

### Upstream rescue guides

| Framework    | Covers                                                                 | Link                                                                         |
| :----------- | :--------------------------------------------------------------------- | :--------------------------------------------------------------------------- |
| **Magisk**   | Automatic bootloop protection, Safe Mode and `magisk --remove-modules` | [FAQ](https://topjohnwu.github.io/Magisk/faq.html)                           |
| **KernelSU** | Restoring the stock boot image, Safe Mode and `ksud` module management | [Rescue from bootloop](https://kernelsu.org/guide/rescue-from-bootloop.html) |
| **APatch**   | Built-in Safe Mode that disables all modules                           | [Rescue from bootloop](https://apatch.dev/rescue-bootloop.html)              |

### Emergency tools by chipset

See [Desktop and CLI flashers](#desktop-and-cli-flashers) for full tool details.

| Chipset            | Tool                        | Mode          | Purpose              |
| :----------------- | :-------------------------- | :------------ | :------------------- |
| **Qualcomm**       | QFIL, QDL or EDL            | EDL (9008)    | Deep flash recovery  |
| **MediaTek**       | SP Flash Tool               | Download Mode | Full flash recovery  |
| **Samsung Exynos** | Odin, Heimdall or samloader | Download Mode | Firmware restoration |
| **Kirin (Huawei)** | HiSuite                     | Fastboot      | Limited recovery     |

### Critical backups

Recovery backups may omit internal storage and may not decrypt modern Android data. Keep photos, authentication recovery codes and tested app backups off the phone; a factory reset is not an unroot procedure.

| Backup Type           | When                                                | Tool                              | Restore Method                            |
| :-------------------- | :-------------------------------------------------- | :-------------------------------- | :---------------------------------------- |
| **EFS/IMEI**          | Before partition modifications, where supported     | Device-specific documented method | Same device only; never share identifiers |
| **Boot Image**        | Before patching                                     | Stock firmware                    | Fastboot flash                            |
| **Full Nandroid**     | Before major mods                                   | TWRP                              | TWRP restore                              |
| **Persist Partition** | Before modifications, if a device guide requires it | Device-specific backup            | Never restore from another device         |

***

## Advanced Engineering

### Development and debugging

| Resource                       | Purpose                                                  | Link                                                                                              |
| :----------------------------- | :------------------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| **Android Debug Bridge**       | Command reference                                        | [ADB Docs](https://developer.android.com/studio/command-line/adb)                                 |
| **Fastboot Commands**          | Bootloader operations                                    | [Flash with Fastboot](https://source.android.com/docs/setup/test/running)                         |
| **Kernel Building**            | Custom kernel development                                | [Kernel Guide](https://source.android.com/docs/setup/build/building-kernels)                      |
| **SELinux Policies**           | Security configuration                                   | [SELinux Docs](https://source.android.com/docs/security/features/selinux)                         |
| **Android Verified Boot**      | Chain of trust explained                                 | [AVB Documentation](https://source.android.com/docs/security/features/verifiedboot)               |
| **Generic Kernel Image**       | GKI architecture                                         | [GKI Docs](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image)         |
| **Bootloader Lock and Unlock** | `fastboot flashing unlock`, lock state and OEM unlocking | [Bootloader Docs](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking) |

### Security and compliance references

| Topic                      | Coverage                                      | Link                                                                                       |
| :------------------------- | :-------------------------------------------- | :----------------------------------------------------------------------------------------- |
| **Play Integrity API**     | Official guidance on root detection           | [Developer Docs](https://developer.android.com/google/play/integrity)                      |
| **Project Treble**         | HAL abstraction layers                        | [Treble Docs](https://source.android.com/docs/core/architecture)                           |
| **Key and ID Attestation** | Hardware-backed key and device ID attestation | [Attestation Docs](https://source.android.com/docs/security/features/keystore/attestation) |

### Kernel sources

Vendor kernel source is needed to build KernelSU into a non-GKI kernel. Use the branch or package that matches the device and installed build.

| Vendor       | Content                                                                          | Source                                                                                              |
| :----------- | :------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **Google**   | Android Common Kernel, the base of GKI builds                                    | [AOSP](https://android.googlesource.com/kernel/common/)                                             |
| **Xiaomi**   | Kernel source with one branch per device and Android release                     | [GitHub](https://github.com/MiCode/Xiaomi_Kernel_OpenSource) ⭐ 10,004 \| 🐛 14,663 \| 📅 2026-12-01 |
| **OnePlus**  | Kernel, module and device-tree repositories per SoC platform                     | [GitHub](https://github.com/OnePlusOSS)                                                             |
| **Motorola** | Kernel for MSM-based Motorola devices                                            | [GitHub](https://github.com/MotorolaMobilityLLC/kernel-msm) ⭐ 697 \| 🐛 9 \| 🌐 C \| 📅 2026-11-30  |
| **Nothing**  | Kernel and module repositories per platform                                      | [GitHub](https://github.com/NothingOSS)                                                             |
| **Samsung**  | Source packages per model and firmware version, searchable in the Release Center | [Samsung Open Source](https://opensource.samsung.com/uploadList?menuItem=mobile)                    |

***

## Official Project Links

### Project resources

| Resource              | Description    | URL                                                                                                         |
| :-------------------- | :------------- | :---------------------------------------------------------------------------------------------------------- |
| **Official Website**  | Main hub       | [awesome-android-root.xyz](https://awesome-android-root.xyz)                                                |
| **GitHub Repository** | Source code    | [GitHub](https://github.com/awesome-android-root/awesome-android-root)                                      |
| **Issue Tracker**     | Bug reports    | [Issues](https://github.com/awesome-android-root/awesome-android-root/issues)                               |
| **Discussions**       | Community Q\&A | [Discussions](https://github.com/awesome-android-root/awesome-android-root/discussions)                     |
| **Contributing**      | How to help    | [Contributing](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/contributing.md) |
| **Twitter/X**         | Updates        | [@awsm\_and\_root](https://x.com/awsm_and_root)                                                             |

### Sister projects

Maintained by the same team as Awesome Android Root.

| Project                    | Description                                                                                 | Link                                                                                                                                                             |
| :------------------------- | :------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Awesome KernelSU**       | Curated KernelSU resources: variants, metamodules, tools and device kernels                 | [GitHub](https://github.com/fynks/awesome-kernelsu) ⭐ 129 \| 🐛 0 \| 📅 2026-11-23                                                                               |
| **Awesome Temporary Root** | Temporary root on a locked bootloader: DirtyFrag and GhostLock loaders, devices and modules | [Website](https://awesome-temporary-root.pages.dev/) · [GitHub](https://github.com/fynks/awesome-temporary-root) ⭐ 268 \| 🐛 0 \| 🌐 JavaScript \| 📅 2026-12-02 |

### Quick reference

| Need                 | Primary Resource                                                                                                        | Backup Resource                                                       |
| :------------------- | :---------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------- |
| **Emergency Help**   | [Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)       | [XDA Device Forums](https://xdaforums.com/)                           |
| **Root Apps**        | [App Collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md) | [F-Droid](https://f-droid.org/)                                       |
| **Module Discovery** | [MMRL](https://github.com/MMRLApp/MMRL) ⭐ 2,287 \| 🐛 11 \| 🌐 Kotlin \| 📅 2026-11-12                                  | [Magisk Modules Alt Repo](https://github.com/Magisk-Modules-Alt-Repo) |
| **Firmware**         | Manufacturer site                                                                                                       | [Firmware databases](#firmware-sources)                               |

***

## Legal & Safety Notice

> **Important:** Rooting your device:
>
> * May void your warranty
> * Could brick your device if done incorrectly
> * Might expose security vulnerabilities
> * Can trigger anti-tampering mechanisms
>
> **Always:**
>
> * Back up your data before rooting
> * Use official firmware sources
> * Follow guides carefully
> * Understand the risks involved

***

## Contributing

This is a community-driven project. Contributions are welcome!

* **Report Issues:** [Issue Tracker](https://github.com/awesome-android-root/awesome-android-root/issues)
* **Submit Updates:** [Pull Requests](https://github.com/awesome-android-root/awesome-android-root/pulls)
* **Join Discussion:** [Community Forum](https://github.com/awesome-android-root/awesome-android-root/discussions)
* **Guidelines:** [Contributing Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/contributing.md)

***

<div align="center">

**Maintained by:** [Awesome Android Root Community](https://github.com/awesome-android-root/awesome-android-root)

[Home](https://awesome-android-root.xyz) | [Root Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/index.md) | [Guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) | [FAQ](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md)

</div>

# AdAway guide

<div align="center">

**Block Ads System-Wide with Root Access**

*The complete guide to eliminating ads across your Android system using hosts-based solutions*

[![Root Required](https://img.shields.io/badge/Root-Required-red?style=for-the-badge)](#requirements)
[![AdAway Compatible](https://img.shields.io/badge/AdAway-Compatible-green?style=for-the-badge)](#method-1-adaway-recommended)
[![Systemless](https://img.shields.io/badge/Systemless-Supported-blue?style=for-the-badge)](#method-2-bindhosts-advanced)

</div>

> \[!NOTE]
> Not rooted? See the [non-root alternatives guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/non-root-alternatives.md) for Private DNS, RethinkDNS, browser-based blocking, and patched-app options.

***

## Table of Contents

* [Why Root-Based Ad Blocking?](#why-root-based-ad-blocking)
* [Requirements](#requirements)
* [Ad Blocking Methods Comparison](#ad-blocking-methods-comparison)
* [Method 1: AdAway (Recommended)](#method-1-adaway-recommended)
* [Method 2: Bindhosts (Advanced)](#method-2-bindhosts-advanced)
* [Configuration & Optimization](#configuration-optimization)
* [Troubleshooting](#troubleshooting)
* [Advanced Tips](#advanced-tips)
* [FAQ](#faq)

***

## Why Root-Based Ad Blocking?

Root access enables **system-level ad blocking** that surpasses traditional methods:

### ✅ **Advantages of Root Ad Blocking**

* **System-wide protection** - Blocks ads in all apps, browsers, and system components
* **No battery drain** - Unlike VPN-based blockers, hosts blocking adds no extra battery consumption
* **No network overhead** - Ads are blocked at the hosts file level before network requests
* **Works offline** - Continues working without internet connectivity
* **Fewer ad requests** - Pages and apps load without fetching ad content

### **How Root Ad Blocking Works**

Root ad blocking operates by modifying the **hosts file** (`/system/etc/hosts`), which acts as a local DNS resolver. When an app tries to connect to an ad server:

1. The system checks the hosts file first
2. Ad domains are redirected to `0.0.0.0` or `127.0.0.1` (localhost)
3. The connection fails instantly, blocking the ad
4. Content loads without waiting for ad network requests

**Honest limits:** apps that use hardcoded DNS or DNS-over-HTTPS can bypass hosts blocking, and some first-party ads are served from the same domains as content. Pair hosts blocking with a DNS filter for those cases.

***

## Requirements

### **Device Requirements**

* ✅ **Rooted Android device** ([complete rooting guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides))
* ✅ **Magisk**, **KernelSU**, or **APatch** installed ([compare methods](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md))
* ✅ **Working root access** (verify with a terminal: `su -c whoami` should print `root`)

### **Supported Root Managers**

| Root Manager | AdAway                                           | Bindhosts                               | Notes                                                                                                                                                                                                                                                       |
| ------------ | ------------------------------------------------ | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Magisk**   | ✅ Enable **Systemless Hosts** in Magisk Settings | ✅ Magic mount (action button + CLI)     | Built-in `Systemless Hosts` module required for AdAway root mode                                                                                                                                                                                            |
| **KernelSU** | ⚠️ Needs metamodule + hosts helper               | ✅ OverlayFS / metamodule or SUSFS modes | Use [systemless hosts module](https://github.com/symbuzzer/systemless-hosts-KernelSU-module) ⭐ 652 \| 🐛 9 \| 🌐 Shell \| 📅 2025-09-26 or [AdAway Helper](https://github.com/DEMONNICA/AdAway-Helper) ⭐ 18 \| 🐛 0 \| 🌐 Shell \| 📅 2026-10-23 for AdAway |
| **APatch**   | ⚠️ Needs hosts helper module                     | ✅ `hosts_file_redirect` / OverlayFS     | Kernel redirect KPM available                                                                                                                                                                                                                               |

> \[!TIP]
> **Magisk:** Open **Magisk → Settings → Systemless Hosts** and reboot before enabling AdAway's root mode. **KernelSU / APatch:** Install a compatible [metamodule](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) (on KernelSU 3.0+) plus the [systemless hosts module](https://github.com/symbuzzer/systemless-hosts-KernelSU-module) ⭐ 652 | 🐛 9 | 🌐 Shell | 📅 2025-09-26 or [AdAway Helper](https://github.com/DEMONNICA/AdAway-Helper) ⭐ 18 | 🐛 0 | 🌐 Shell | 📅 2026-10-23, or use **Bindhosts** directly across all three managers.

### **Important Notes**

* Always know how to revert changes before proceeding
* Some banking and payment apps may require whitelisting
* Systemless hosts persist across OTAs only when root and your module directory (`/data/adb/modules`) are retained across the update

***

## Ad Blocking Methods Comparison

| Feature            | AdAway                | Bindhosts                         |
| ------------------ | --------------------- | --------------------------------- |
| **Ease of Use**    | Beginner-friendly     | Intermediate to advanced          |
| **User Interface** | Native Android app    | Web UI + action button + terminal |
| **Host Sources**   | Multiple built-in     | Extensive collection              |
| **Customization**  | Good                  | Excellent                         |
| **Root Hiding**    | Basic                 | Advanced (SuSFS, redirect modes)  |
| **Update Method**  | Built-in auto-updater | Self-updating                     |
| **Best For**       | Most users            | Power users, KernelSU/APatch      |

***

## Method 1: AdAway (Recommended)

**AdAway** is the most user-friendly root ad blocker for Android. It writes a merged hosts file systemlessly and also offers a local VPN mode for non-rooted devices. Also available in our [ad blocker collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking).

### **Installation**

* **GitHub:** [AdAway releases](https://github.com/AdAway/AdAway/releases) ⭐ 9,698 | 🐛 679 | 🌐 C | 📅 2026-11-11
* **F-Droid (recommended):** [AdAway on F-Droid](https://f-droid.org/packages/org.adaway)
* Or install the APK directly with `adb install adaway.apk`

### **Initial Setup**

1. **Launch AdAway** and grant root permissions when prompted
2. **Choose blocking method:**
   * **Root method** (recommended on rooted devices): writes the hosts file systemlessly
   * **VPN method**: local VPN that filters DNS requests, no root needed
3. **Configure hosts sources** (see below)
4. **Apply changes** - AdAway downloads and merges the lists

### **Hosts Sources Setup**

Navigate to **Hosts Sources**. AdAway ships with defaults (AdAway hosts, StevenBlack, Peter Lowe). Valid hosts-format sources you can add:

```text
• AdAway default: https://adaway.org/hosts.txt
• StevenBlack Unified: https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
• StevenBlack with social/fakenews/gambling/porn extensions:
  https://raw.githubusercontent.com/StevenBlack/hosts/master/alternates/fakenews-gambling-porn-social/hosts
• Peter Lowe ad servers:
  https://pgl.yoyo.org/adservers/serverlist.php?hostformat=hosts&showintro=0&mimetype=plaintext
• AdGuard DNS filter (hosts format):
  https://adguardteam.github.io/HostlistsRegistry/assets/filter_1.txt
```

> \[!WARNING]
> Only use hosts-format sources. Adblock-syntax lists such as EasyList and EasyPrivacy are for browser blockers and do not work in AdAway.

### **Optimal Configuration**

* **Enable automatic updates** in settings (daily or weekly)
* **Configure the whitelist** for apps that break when their domains are blocked
* **Check the blocked domain count** after applying to confirm lists loaded

***

## Method 2: Bindhosts (Advanced)

**Bindhosts** provides systemless hosts blocking with auto-updating, AdAway coexistence, and multiple redirect methods for stronger root hiding. Find it in our [ad blocking modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking).

### **Why Choose Bindhosts?**

* **Fully systemless** - no permanent system modifications
* **Self-updating** - maintains current hosts lists automatically
* **Advanced root hiding** - SuSFS bind mounts and in-kernel redirect methods
* **Web UI management** on KernelSU and APatch (Magisk uses the action button and terminal)
* **AdAway coexistence** - can run alongside AdAway

### **Installation**

1. Download the module zip from [GitHub releases](https://github.com/bindhosts/bindhosts/releases) ⭐ 1,578 | 🐛 16 | 🌐 JavaScript | 📅 2026-11-29
2. Flash it in your root manager (Magisk, KernelSU, or APatch)
3. Reboot, then open the module action button or Web UI

### **Operating Modes**

Bindhosts probes the best mode automatically. You can override it in the developer options:

| Mode          | Method                                 | Root Manager        | Notes                                              |
| ------------- | -------------------------------------- | ------------------- | -------------------------------------------------- |
| `0` (default) | Magic mount / OverlayFS + path\_umount | All                 | Automatic; AdAway compatible on Magisk and APatch  |
| `1`           | SuSFS assisted bind mount              | KernelSU            | Requires a SuSFS-patched kernel                    |
| `2`           | Plain bind mount                       | All                 | Highest compatibility; leaks a mount if unassisted |
| `3`           | hosts\_file\_redirect                  | APatch              | In-kernel redirect; requires the KPM               |
| `4`           | ZN-hostsredirect                       | All with ZygiskNext | No mount; recommended by the author                |

Higher SuSFS modes (overlay, bind + spoof, source mod) exist for KernelSU. See the [official modes documentation](https://github.com/bindhosts/bindhosts/blob/master/Documentation/modes.md) ⭐ 1,578 | 🐛 16 | 🌐 JavaScript | 📅 2026-11-29 for the full table.

### **Web UI and Terminal**

The Web UI (KernelSU and APatch) manages custom rules, sources, whitelists, and blacklists. From a root shell or Termux:

```bash
su
bindhosts                  # interactive menu
bindhosts --action         # toggle apply/reset
bindhosts --force-update   # update lists now
bindhosts --query doubleclick.net   # check a domain
bindhosts --tcpdump        # sniff active IPs (no DNS filter running)
bindhosts --custom-cron    # set update hour
bindhosts --enable-cron    # enable scheduled updates
bindhosts --force-reset    # reset the hosts file
```

### **Custom Sources**

Add hosts-format sources in the Web UI, or append them to the module's sources file, then run `bindhosts --force-update`.

***

## Configuration & Optimization

### **Whitelist Management**

Apps that may need whitelisting when they break:

```text
• Banking and payment apps (PayPal, Google Pay, Samsung Pay, regional banks)
• Social media (Facebook, Instagram) if feeds misbehave
• Google services (Gmail, Drive) if sync fails
• YouTube if in-app features break
```

**AdAway custom rules:** Your Lists → Allowed/Blocked Hosts.
**Bindhosts custom rules:** add them in the Web UI.

### **App-Specific Configuration**

**Chrome or WebView still showing ads on KernelSU:** open KernelSU Manager → Superuser → Chrome (and Android System WebView) and disable **Umount modules**, so the browser sees the modified hosts file.

***

## Troubleshooting

### **Common Issues & Solutions**

#### Issue: Ads Still Appearing

1. **Hardcoded DNS apps:** apps using DoH or fixed DNS servers bypass hosts blocking; use a DNS filter such as [RethinkDNS](https://github.com/celzero/rethink-app) ⭐ 6,024 | 🐛 668 | 🌐 Kotlin | 📅 2026-12-01 for those
2. **Confirm the blocker applied:** check the blocked domain count in AdAway or run `bindhosts --query doubleclick.net`
3. **Reboot the device** after applying
4. **Check the Chrome/WebView umount setting** on KernelSU (see above)

#### Issue: Apps Crashing or Not Working

1. **Whitelist the domains** the app needs in AdAway or Bindhosts
2. **Remove conflicting sources** that block content delivery networks

#### Issue: Banking Apps Fail

1. Whitelist the bank's domains
2. Configure root hiding (Zygisk denylist, Shamiko, ZygiskNext, or SuSFS)
3. Some apps still refuse to run on rooted devices; this is not fixable by whitelisting

#### Issue: Slow Browsing

1. **Reduce sources:** fewer, focused lists beat many large ones
2. Remove duplicate sources that overlap heavily

### **Diagnostics**

```bash
# Verify root works
su -c whoami

# View the effective hosts file
su -c head /system/etc/hosts

# Check whether a domain is blocked (bindhosts)
bindhosts --query doubleclick.net
```

***

## Advanced Tips

### **Malware and Tracker Blocking**

Hosts lists focus on ads. For malware and phishing, pair your blocker with a DNS filter (RethinkDNS, AdGuard DNS, or NextDNS), or use StevenBlack's alternate lists that bundle the social tracking extension.

### **Backup and Restore**

* **AdAway:** use the built-in backup/export in settings
* **Bindhosts:** settings and sources live in the module folder under `/data/adb/modules/bindhosts/`

### **Complementary Root Tools**

* [AdGuard Home for Root](https://github.com/twoone-3/AdGuardHomeForRoot) ⭐ 1,628 | 🐛 11 | 🌐 JavaScript | 📅 2026-12-01 - runs a full DNS filter on the device
* [ForceDNS Cloudflare](https://github.com/LuferOS/forcedns_Magisk-kernelsu) ⭐ 14 | 🐛 2 | 🌐 Shell | 📅 2026-09-14 - forces all DNS traffic to Cloudflare via iptables

***

## FAQ

### **Frequently Asked Questions**

**Q: Will ad blocking affect app functionality?**
A: Most apps work normally. Whitelist domains for apps that rely on blocked networks.

**Q: Can I run AdAway and Bindhosts together?**
A: Bindhosts supports AdAway coexistence, but a single active hosts writer avoids conflicts. Do not run two hosts writers in competition.

**Q: Do I need to update hosts files manually?**
A: AdAway has a built-in auto-updater, and Bindhosts self-updates on a schedule. Manual updates are a fallback.

**Q: Will this work with a VPN?**
A: Yes. Hosts-based blocking operates below the VPN layer and works alongside VPN apps, unlike VPN-slot blockers.

**Q: How much storage do hosts files use?**
A: Typically 1-3 MB depending on the sources. Very large lists can slow DNS lookups slightly.

**Q: Does this work on mobile data?**
A: Yes, hosts blocking applies to Wi-Fi and mobile data alike.

**Q: Will OTA updates remove ad blocking?**
A: Systemless methods (AdAway root mode, Bindhosts) store rules under `/data/adb` and survive OTA updates as long as root itself is preserved across the OTA. Direct writes to `/system` do not.

**Q: What about non-root ad blocking?**
A: See the [non-root alternatives guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/non-root-alternatives.md) for Private DNS, RethinkDNS, browser extensions, and patched apps.

***

## Related Guides

* [Complete Android Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides) - Start your rooting journey
* [Magisk Installation Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) - Popular systemless root
* [KernelSU Setup Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) - Kernel-based root with advanced hiding
* [LSPosed Configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md) - Advanced app modifications
* [Android Debloating Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md) - Remove bloatware for better performance
* [Privacy & Security Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/privacy) - Additional privacy tools
* [More Ad Blocking Solutions](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking) - Alternative blockers

***

## Conclusion

Root-based ad blocking blocks ad domains across apps without occupying Android's VPN slot. **AdAway** suits most users with its native app and built-in updater, while **Bindhosts** suits users who want SUSFS integration, kernel/Zygisk redirect modes, and KernelSU or APatch WebUI controls.

Remember to:

* ✅ Keep your hosts sources updated
* ✅ Maintain a whitelist for essential apps
* ✅ Pair with a DNS filter for hardcoded-DNS apps
* ✅ Back up your configuration

# debloating guide

Android devices often ship with pre-installed apps (bloatware) that consume storage, run in the background, and duplicate basic utilities. This guide covers on-device debloating with **App Manager** and **Canta**, plus desktop ADB options such as **[Universal Android Debloater Next Generation (UAD-ng)](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) ⭐ 10,476 | 🐛 294 | 🌐 Rust | 📅 2026-12-01**.

## What is Bloatware?

Bloatware refers to pre-installed applications that:

* Come bundled with your device by the manufacturer
* Cannot be easily uninstalled through normal means
* Often include tracking, advertising, or unnecessary functionality
* Consume system resources even when not actively used
* May include Google apps, social media apps, carrier apps, and OEM utilities

## Important Safety Information

**WARNING**: Always create a backup before debloating and understand the risks:

* **Not truly deleted**: System apps remain in `/system` partition but are disabled for users
* **Factory reset restores**: All debloated apps return after factory reset
* **Dependency risks**: Some system functions may depend on these apps
* **Recovery possible**: Most changes can be reversed using the same tools

## Method 1: App Manager Debloater

App Manager includes a built-in debloater that uses the comprehensive [Android Debloat List](https://github.com/MuntashirAkon/android-debloat-list) ⭐ 504 | 🐛 47 | 🌐 PHP | 📅 2025-12-28 project for intelligent recommendations. Find it in our [app management collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/system).

### Requirements

* **App Manager v4.0.0+** installed
* **Root access** ([rooting guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides)) OR **ADB debugging** enabled ([setup guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md))
* Android 5.0+ (recommended Android 7.0+)

### Setup Instructions

#### For Root Users

1. Install App Manager from [F-Droid](https://f-droid.org/packages/io.github.muntashirakon.AppManager) or [GitHub](https://github.com/MuntashirAkon/AppManager/releases) ⭐ 9,785 | 🐛 199 | 🌐 Java | 📅 2026-11-03
2. Grant root permission when prompted
3. Open App Manager - it will automatically detect root access

#### For ADB or Shizuku Users (No Root)

1. **Recommended on Android 11+:** Enable **Developer Options → Wireless Debugging** and pair App Manager directly in its settings, or start **[Shizuku](https://github.com/RikkaApps/Shizuku/releases) ⭐ 35,353 | 🐛 561 | 🌐 Kotlin | 📅 2025-06-18** and set App Manager's mode to **ADB** / **Shizuku**.
2. **Android 10 and older (USB-started TCP ADB):** Connect to a PC, run `adb tcpip 5555`, and set App Manager's mode to **ADB over TCP**. Only use `adb tcpip 5555` on a trusted private network, because port 5555 is unauthenticated until reboot.

### Using App Manager Debloater

#### Step 1: Access Debloater

1. Open App Manager
2. Tap the **three-dots menu** in top-right corner
3. Select **Debloater**

#### Step 2: Review Bloatware Categories

App Manager categorizes apps based on safety levels:

* **Safe (Recommended)**: Can be removed without issues
* **Caution (Advanced)**: May break minor functionality
* **Expert**: May break important features
* **Unsafe**: High risk of system instability

#### Step 3: Select Apps for Removal

1. **Review descriptions**: Tap any app to see detailed information
2. **Check alternatives**: Many entries suggest replacement apps
3. **Start conservative**: Begin with "Safe" category only
4. **Use filters**: Sort by OEM, Google, or carrier apps

#### Step 4: Remove Bloatware

1. Select apps using checkboxes
2. Tap **Disable** (or **Freeze** on root) first when testing unfamiliar OEM services, or **Uninstall** once confirmed safe:
   * **Disable / Freeze (recommended first):** Keeps the package installed while stopping execution and background activity, making reversal immediate
   * **Uninstall:** In non-root ADB mode, removes the package for the current user (`--user 0`) while keeping the base APK in `/system`; in root mode, verify you are uninstalling for the user rather than modifying read-only system partitions

#### Step 5: Create Backup Profile (Optional)

1. Go to **Profiles** page
2. Create new profile with selected debloat apps
3. Save for easy restoration if needed

### Advanced Features

#### Batch Operations

* Remove multiple apps simultaneously
* Export/import debloating configurations
* Apply profiles across multiple devices

#### Component Blocking

For apps you can't fully remove:

1. Open app in **App Details**
2. Go to **Components** tabs
3. Block specific **trackers** or **services**
4. Apply rules to prevent background activity

## Method 2: Canta (Shizuku-Based)

Canta is a modern, user-friendly debloating tool that works without root using the Shizuku framework.

### Requirements

* **Android 9.0+** (API level 28+)
* **Shizuku** app installed and activated
* **Canta** app installed

### Setup Instructions

#### Step 1: Install Shizuku

1. Download Shizuku from [GitHub Releases](https://github.com/RikkaApps/Shizuku/releases) ⭐ 35,353 | 🐛 561 | 🌐 Kotlin | 📅 2025-06-18 (most current) or [Google Play](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api). On Android 16+, use a maintained [Shizuku fork](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/development.md) if the upstream build fails to pair.
2. **Android 11+:** Enable **Developer Options → Wireless Debugging**, pair Shizuku, and tap **Start** inside the app.
3. **Android 9-10:** Enable **USB Debugging**, connect to a PC, and run the `adb shell sh ...` start command shown inside the Shizuku app.

#### Step 2: Install Canta

Download from:

* [GitHub Releases](https://github.com/samolego/Canta/releases) ⭐ 8,016 | 🐛 42 | 🌐 Kotlin | 📅 2026-12-02
* [F-Droid](https://f-droid.org/en/packages/io.github.samolego.canta/)
* [Google Play Store](https://play.google.com/store/apps/details?id=io.github.samolego.canta) (testing)

### Using Canta

#### Step 1: Verify Shizuku Connection

1. Open Canta
2. Ensure Shizuku permission is granted
3. Check for green "Connected" status

#### Step 2: Browse and Filter Apps

1. **Search**: Use search bar for specific apps
2. **Filter**: Switch between All/System/User apps
3. **Categories**: View by app type or OEM

#### Step 3: Review App Information

Canta shows detailed info for each app:

* **Package name** and **description**
* **Safety rating** from Universal Debloat List
* **Alternative suggestions** when available
* **Dependencies** and **warnings**

#### Step 4: Remove Bloatware

1. **Long-press** app or use **checkbox selection**
2. Tap **trash/delete icon**
3. Confirm removal in dialog
4. Apps are uninstalled for current user

#### Step 5: Monitor Removed Apps

* **"See uninstalled"** tab shows removed apps
* **Restore** any app if issues occur
* **Auto-detection** finds previously removed apps

### Advanced Canta Features

#### Batch Selection

* **Select All** button for bulk operations
* **Filter then select** for targeted removal
* **Multi-select** with checkboxes

#### Safety Features

* **No bootloop risk** - system partition unchanged
* **Restore capability** - easily undo changes
* **Dependency warnings** - alerts about app relationships

## Best Practices for Safe Debloating

### Pre-Debloating Checklist

1. **✅ Research thoroughly**: Understand what each app does
2. **✅ Start small**: Remove only obvious bloatware initially
3. **✅ Create backups**: Note removed apps for restoration
4. **✅ Test functionality**: Verify core features work after removal
5. **✅ Keep tools available**: Maintain ADB/root access for fixes

### Recommended Removal Order

#### Phase 1: Obviously Safe Apps

* **Social media** (Facebook, Instagram, Twitter)
* **Games** and **entertainment** apps
* **Carrier bloatware** (carrier-specific apps)
* **OEM duplicates** (when Google equivalent exists)

#### Phase 2: Advanced Removals

* **Google apps** you don't use (Google Books, Movies, etc.)
* **Assistant/AI features** (Google Assistant, Bixby)
* **Cloud services** you don't need (Google Drive if using alternatives)

#### Phase 3: Expert Level

* **System UI elements** (certain themes, wallpapers)
* **Backup/sync services** (if using alternatives)
* **Accessibility services** (if unused)

### Apps to NEVER Remove

❌ **Critical System Components**:

* Android System/System UI
* Phone/Dialer apps
* Settings app
* Package installer
* Core Google Play Services (if using Play Store)

## Troubleshooting Common Issues

### App Still Appears After Removal

**Cause**: App disabled but not fully removed\
**Solution**:

* Try "Uninstall for all users" in App Manager
* Use ADB command: `adb shell pm uninstall --user 0 package.name`

### Feature Stopped Working

**Cause**: Removed dependency app\
**Solution**:

1. Check recently removed apps
2. Restore most recent removals one by one
3. Test functionality after each restoration

### Boot Loop (Rare)

**Cause**: Critical system dependency disabled or uninstalled
**Solution**:

1. If USB Debugging was authorized and ADB comes online during boot, restore the package before wiping data:
   ```bash
   adb wait-for-device shell cmd package install-existing <package.name>
   adb shell pm enable <package.name>
   ```
2. If ADB cannot connect and the device cannot boot into Safe Mode, boot into stock recovery and perform a **factory reset** (this wipes all user data and restores per-user uninstalled system apps).

### ADB Connection Issues

**Cause**: Network or permission problems\
**Solution**:

* Restart ADB daemon: `adb kill-server && adb start-server`
* Re-enable USB debugging
* Use different USB port/cable

## Alternative Apps and Replacements

Before disabling a default dialer, launcher, or keyboard, install and set a working replacement first so you do not lose input or home-screen access. Open-source options (explore more in our [apps collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)):

### Core Apps

* **File Manager**: [Material Files](https://github.com/zhanghai/MaterialFiles) ⭐ 9,605 | 🐛 632 | 🌐 Kotlin | 📅 2026-10-15 (see [file managers](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/file-management))
* **Gallery**: [Fossify Gallery](https://github.com/FossifyOrg/Gallery) ⭐ 3,973 | 🐛 344 | 🌐 Kotlin | 📅 2026-12-01
* **Launcher**: [Lawnchair](https://lawnchair.app/) (see [more launchers](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/customization))
* **Camera**: [Open Camera](https://opencamera.sourceforge.io/)

### Communication

* **Browser**: [Firefox](https://www.mozilla.org/en-US/firefox/mobile/), [Brave](https://github.com/brave/brave-browser) ⭐ 24,371 | 🐛 12,020 | 📅 2026-12-02
* **SMS**: [QUIK SMS](https://github.com/quik-sms/quik) ⭐ 2,950 | 🐛 317 | 🌐 Java | 📅 2026-11-30
* **Email**: [FairEmail](https://email.faircode.eu/), [Thunderbird / K-9 Mail](https://k9mail.app/)

### Productivity

* **Keyboard**: [HeliBoard](https://github.com/HeliBorg/HeliBoard) ⭐ 6,731 | 🐛 900 | 🌐 Kotlin | 📅 2026-11-15
* **Calendar**: [Fossify Calendar](https://github.com/FossifyOrg/Calendar) ⭐ 2,312 | 🐛 357 | 🌐 Kotlin | 📅 2026-12-02
* **Notes**: [Standard Notes](https://standardnotes.com/), [Joplin](https://joplinapp.org/)

## Monitoring and Maintenance

### Regular Maintenance Tasks

1. **Review new bloatware**: Check after system updates
2. **Monitor battery usage**: Ensure removed apps aren't running
3. **Update debloat lists**: Keep App Manager updated for latest recommendations
4. **Test core functions**: Periodically verify all essential features work

For performance tools unrelated to app removal, browse [performance optimization apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance).

## Command Line Debloating

For advanced users, use ADB commands:

```bash
# List all packages
adb shell pm list packages

# Uninstall specific package
adb shell pm uninstall --user 0 com.example.bloatware

# Disable package
adb shell pm disable-user --user 0 com.example.bloatware

# Restore package
adb shell cmd package install-existing com.example.bloatware
```

## Choosing a method

* Choose **App Manager** for root/ADB access, safety categories, component blocking, and profile support.
* Choose **Canta** for a Shizuku-based workflow without conventional root.

Use the restore steps above if an app or device feature stops working.

## Related Guides

* [How to Root Android Devices](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides) - Get root access for advanced debloating
* [ADB Setup Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Enable USB debugging
* [System-Wide Ad Blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md) - Block ads after debloating
* [App Management Tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/system) - More app control solutions
* [Performance Optimization Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance) - Further speed improvements
* [Backup Solutions](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/backup) - Protect your data before debloating

# LSPosed () or open-source Vector

LSPosed and Vector are Zygisk-based ART hooking frameworks that let Xposed and `libxposed` modules modify app and system behavior in memory without altering system partitions. Both are actively maintained with different licensing models: **LSPosed 2.x** is distributed by the original LSPosed team as closed-source releases via **[lsposed.zip](https://lsposed.zip/)**, while **Vector** is an open-source (GPL-3.0) continuation on GitHub. Installing either framework does not guarantee that a given module, vendor ROM, or banking app will work.

## Essential Resources

* **Historical Archive:** [Legacy open-source LSPosed (`v1.9.2`, Oct 2023)](https://github.com/LSPosed/LSPosed/releases) ⭐ 25,760 | 🐛 5 | 🌐 Java | 📅 2026-10-14 for Android 8.1 through 14
* **Vector (Open-Source Fork):** [Vector README](https://github.com/JingMatrix/Vector#readme) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30, [stable releases](https://github.com/JingMatrix/Vector/releases) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30, and [master CI builds](https://github.com/JingMatrix/Vector/actions/workflows/core.yml?query=branch%3Amaster) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30
* **Official LSPosed (Closed-Source 2.x):** [Official website (`lsposed.org`)](https://lsposed.org/), [latest release download (`lsposed.zip`)](https://lsposed.zip/), [changelog](https://lsposed.zip/changelog.md), and [official Telegram channel](https://t.me/LSPosed)
* **Module Directories:** [Official Xposed Module Repository](https://modules.lsposed.org/) and our [curated Xposed/LSPosed modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)
* **Root Prerequisites:** [Root preparation](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), [Magisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md), [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md), and [APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md)

<span id="background-the-lsposed-ecosystem"></span> <span id="what-is-lsposed"></span> <span id="what-is-vector"></span> <span id="key-features"></span>

## Choosing Your Version

After public source releases in `LSPosed/LSPosed` stopped at `v1.9.2` in October 2023, the original LSPosed team resumed active development in the **2.x** series as closed-source builds published at [lsposed.zip](https://lsposed.zip/) (linked from [lsposed.org](https://lsposed.org/)). Separately, JingMatrix and community contributors maintain **Vector** as an open-source GPL-3.0 fork.

| Aspect                 | Official LSPosed 2.x (`lsposed.zip`)                                               | Vector (`JingMatrix/Vector`)                                                                                     | Legacy LSPosed (`v1.9.2`)                                                                                   |
| ---------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Maintainer**         | Original LSPosed team                                                              | JingMatrix & open-source contributors                                                                            | Original LSPosed team (inactive public tree)                                                                |
| **Source & License**   | Closed-source (`Proprietary`)                                                      | Open-source (`GPL-3.0`)                                                                                          | Open-source (`GPL-3.0`)                                                                                     |
| **Distribution**       | [lsposed.zip](https://lsposed.zip/) & [@LSPosed](https://t.me/LSPosed)             | [GitHub Releases](https://github.com/JingMatrix/Vector/releases) ⭐ 13,420 \| 🐛 88 \| 🌐 Kotlin \| 📅 2026-11-30 | [GitHub Releases](https://github.com/LSPosed/LSPosed/releases) ⭐ 25,760 \| 🐛 5 \| 🌐 Java \| 📅 2026-10-14 |
| **Maintenance Status** | Actively maintained (`v2.2.2`, Nov 2026)                                           | Actively maintained (`v2.2` stable + canary CI)                                                                  | Unmaintained since October 2023                                                                             |
| **Android Versions**   | Android 8.1 through Android 17 QPR3                                                | Android 8.1 through Android 17 Beta                                                                              | Android 8.1 through Android 14                                                                              |
| **Supported APIs**     | Classic Xposed (`82`) + `libxposed` API 101 & 102                                  | Classic Xposed (`82`) + `libxposed` API 101 & 102                                                                | Classic Xposed (`82`) + experimental API 100                                                                |
| **Notable Extras**     | `lspctl` CLI, `dex2oat` wrapper injection, `action.sh` launcher, XZ-compressed ZIP | Hot reload for API 102 modules, public issue tracker & auditable code                                            | Riru and early Zygisk builds                                                                                |

### Which one should I use?

* **Choose Official LSPosed (`lsposed.zip`)** if you want the original team's actively maintained 2.x builds, Android 17 QPR3 fixes, and built-in `lspctl` CLI tooling, and you accept running closed-source binaries whose source code cannot be audited independently.
* **Choose Vector** if you require publicly auditable open-source (`GPL-3.0`) code, transparent GitHub issue tracking, and API 102 hot-reload support.
* **Avoid Legacy LSPosed `v1.9.2`** on Android 15 and newer; keep it only when an older Android 8.1-14 setup specifically requires an unmigrated API 100 module (or use Vector `v2.0` for API 100).

Download Official LSPosed only from [lsposed.zip](https://lsposed.zip/) (as listed on [lsposed.org](https://lsposed.org/)) or the official [@LSPosed](https://t.me/LSPosed) channel, and Vector only from [JingMatrix/Vector](https://github.com/JingMatrix/Vector/releases) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30. Never install both frameworks at the same time or mix managers across projects.

## Prerequisites

### Mandatory Requirements

1. Verify Android version support in the release changelog ([lsposed.zip/changelog.md](https://lsposed.zip/changelog.md) or [Vector releases](https://github.com/JingMatrix/Vector/releases) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30). Both LSPosed `v2.2.2` and Vector `v2.2` target **Android 8.1 through Android 17**, though individual vendor ROMs (such as One UI, HyperOS, or OriginOS/FuntouchOS) can still exhibit build-specific quirks.
2. Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) and keep a module-disable/recovery plan ready.
3. Use a current root manager with **one active Zygisk implementation**:
   * **Magisk:** Built-in Zygisk, or a standalone provider ([ZygiskNext, ReZygisk, or NeoZygisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/resources.md)) with built-in Zygisk disabled.
   * **KernelSU / APatch:** Install one compatible standalone Zygisk provider. Note that LSPosed `v2.2.1+` requires **KernelSU Manager `1.0.1+`**, and its XZ-compressed installer requires a root manager released after August 2024.
4. Check the target module's required API generation against the table below before flashing.

## Device Compatibility

<span id="rom-compatibility"></span>

Use upstream changelogs and issue reports for your exact ROM and Android build. Test the framework and Zygisk provider cleanly before enabling modules.

<span id="api-102-the-current-standard"></span> <span id="api-101-the-previous-standard"></span> <span id="api-100-legacy"></span>

### Module API Compatibility {#api-compatibility-check}

| Module API                    | Official LSPosed 2.x (`lsposed.zip`)        | Vector (`JingMatrix/Vector`)                                                                                                                         | Compatibility Notes                                                                                          |
| ----------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Classic Xposed API (`82`)** | Supported (`v2.x`)                          | Supported (`v2.x`)                                                                                                                                   | Legacy modules cannot call modern `libxposed` APIs in LSPosed `v2.0.3+`                                      |
| **libxposed API 100**         | Not supported in `2.x` (dropped)            | Supported in `v2.0` only; dropped in [v2.1+](https://github.com/JingMatrix/Vector/releases/tag/v2.1) ⭐ 13,420 \| 🐛 88 \| 🌐 Kotlin \| 📅 2026-11-30 | Experimental pre-release API; modules built only for API 100 will not load on LSPosed `2.x` or Vector `2.1+` |
| **libxposed API 101**         | Supported since `v2.0.1`                    | Supported since [v2.1](https://github.com/JingMatrix/Vector/releases/tag/v2.1) ⭐ 13,420 \| 🐛 88 \| 🌐 Kotlin \| 📅 2026-11-30                       | Breaking interface update over API 100; supported in current stable releases of both frameworks              |
| **libxposed API 102**         | Supported since `v2.1.0` (current `v2.2.2`) | Supported since [v2.2](https://github.com/JingMatrix/Vector/releases/tag/v2.2) ⭐ 13,420 \| 🐛 88 \| 🌐 Kotlin \| 📅 2026-11-30                       | Adds hot-reload lifecycle callbacks; modules targeting API 102+ cannot call legacy Xposed APIs               |

API status verified on **2026-11-30** against [lsposed.zip/changelog.md](https://lsposed.zip/changelog.md), [@LSPosed release notes](https://t.me/s/lsposed), and [Vector releases](https://github.com/JingMatrix/Vector/releases) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30.

## Installation Guide

<span id="step-1-enable-zygisk"></span> <span id="step-2-download-the-framework"></span> <span id="step-3-install-the-module"></span> <span id="step-4-open-the-manager"></span>

### Method 1: Magisk Installation {#method-1-magisk-manager-installation-recommended}

1. Enable a single Zygisk provider (either **Magisk > Settings > Zygisk**, or one standalone Zygisk module with built-in Zygisk turned off), reboot, and confirm Zygisk reports active.
2. Download **one** framework ZIP:
   * **Vector (Open-Source):** Download the system-module ZIP from [Vector stable releases](https://github.com/JingMatrix/Vector/releases) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30 (remove any standalone v2.1 manager APK first if upgrading to parasitic v2.2+).
   * **Official LSPosed (Closed-Source):** Download the latest release ZIP from [lsposed.zip](https://lsposed.zip/).
3. In Magisk, open **Modules > Install from storage** and select the downloaded ZIP. Do **not** flash LSPosed 2.x from custom recovery (TWRP/OrangeFox); the 2.x installer explicitly rejects recovery installation.
4. Reboot, then open the parasitic manager from its status-bar notification (or via the module's **Action** button in your root manager) and confirm the framework shows active before enabling modules.

### Method 2: KernelSU or APatch Installation {#method-2-kernelsu-installation}

1. Download either the **Official LSPosed** ZIP from [lsposed.zip](https://lsposed.zip/) or the **Vector** ZIP from [GitHub Releases](https://github.com/JingMatrix/Vector/releases) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30.
2. Confirm a working KernelSU (`v1.0.1+` manager for LSPosed `v2.2.1+`, plus a [metamodule](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) if required by your modules) or APatch setup.
3. Install **one** compatible Zygisk module ([ZygiskNext, ReZygisk, or NeoZygisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/resources.md)), reboot, and verify Zygisk is active.
4. Install the ZIP via **Modules > Install from storage** in KernelSU Manager or APatch, reboot, and launch the manager from its system notification or module **Action** button.

### Method 3: Legacy Open-Source LSPosed (`v1.9.2`, Android 8.1-14 Only)

Use [LSPosed v1.9.2 on GitHub](https://github.com/LSPosed/LSPosed/releases) ⭐ 25,760 | 🐛 5 | 🌐 Java | 📅 2026-10-14 (`LSPosed-v1.9.2-7024-zygisk-release.zip`) only on Android 8.1 through 14 when an older setup specifically requires it. Uninstall any existing LSPosed 2.x or Vector module and reboot before switching.

## Module Management

### How to Enable a Module

1. Check [API compatibility](#api-compatibility-check) and the [module safety checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md).
2. Install the module APK from [modules.lsposed.org](https://modules.lsposed.org/) or the module developer's upstream repository.
3. Open the LSPosed or Vector manager, select the module, and toggle it on.
4. Select only the recommended target apps in **Scope** (on Official LSPosed `v2.2.1+`, advanced users with developer mode enabled can also inspect or manage modules and scopes via the `lspctl` CLI). Include **System Framework** (`android`) only when the module explicitly requires it.
5. Force-stop the target app (or reboot if System Framework was selected; API 102 modules on supported builds can hot-reload) and test one module at a time.

## Troubleshooting

### "API Version Too New/Old"

Compare the module's declared requirements with the [single API table](#api-compatibility-check) and the release notes. Do not assume that upgrading or downgrading fixes an incompatible API. Ask the module author which maintained framework build is supported.

### Detection Issues (Banking Apps)

Neither framework guarantees invisibility or app compatibility. Remove the sensitive app from module scopes and test without the framework before adding more modifications. Use [Play Integrity troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) for the shared overview; no detection-hiding ranking is implied here.

<span id="manager-not-appearing-after-install"></span> <span id="manager-won-t-open"></span>

### Installation Issues

If activation or the manager is missing, verify the exact framework ZIP, matching manager and active Zygisk provider. Collect logs using the upstream debugging instructions; Vector requests the latest debug build for bug reports. Avoid clearing app data or deleting framework directories as a generic first step.

<span id="bootloop-after-enabling-module"></span>

### System Stability & Bootloops

Disable the last module using the root manager's documented rescue method: [Magisk module recovery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) or [KernelSU recovery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md). Recovery access, decryption and safe-mode behavior differ by device. Do not wipe user data or delete all of `/data/adb` to troubleshoot a module.

<span id="hyperos-xiaomi-specific-issues"></span> <span id="framework-shows-as-activated-but-modules-don-t-work"></span>

### HyperOS / Xiaomi-Specific Issues

Check issues for the exact framework, Zygisk provider, firmware and module. Activation alone does not establish that a hook supports the target app or ROM. Do not change the root framework or flash a different kernel based only on the manufacturer name.

<span id="complete-removal"></span> <span id="method-1-magisk-manager-recommended"></span> <span id="method-2-adb"></span>

## Uninstallation

Disable hooked modules first. Remove the framework through the same root manager that installed it, reboot and verify removal. If a separate manager app was installed, remove that app too. For a device that cannot boot, use the documented root-manager rescue procedure above rather than guessing module directory names.

<span id="expand-your-setup"></span> <span id="stay-updated"></span>

## Next Steps

* [Vector upstream support](https://github.com/JingMatrix/Vector#support-and-contribution) ⭐ 13,420 | 🐛 88 | 🌐 Kotlin | 📅 2026-11-30 - open-source debugging and issue-report requirements.
* [Module catalog](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules) and [modules.lsposed.org](https://modules.lsposed.org/) - browse modules compatible with your installed framework and Android build.
* [Official LSPosed (`lsposed.org`)](https://lsposed.org/) and [changelog (`lsposed.zip/changelog.md`)](https://lsposed.zip/changelog.md) - official closed-source release downloads, release notes, and bug-report address.
* [Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) - shared app compatibility and recovery guidance.

# Magisk

Magisk provides systemless root through a patched boot-related image. This guide covers image selection, installation, modules, Zygisk, DenyList, Play Integrity and recovery when an update or module goes wrong.

## Quick Navigation

* [What is Magisk](#understanding-magisk)
* [Prerequisites](#prerequisites)
* [Installation Methods](#installation-methods)
* [Post-Installation](#post-installation-setup)
* [Module Management](#managing-modules)
* [Root Hiding](#root-hiding-and-play-integrity)
* [Troubleshooting](#troubleshooting)

**Related Guides:**

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) - Complete rooting overview
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Required first step
* [Root Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) - Compare with KernelSU and APatch
* [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)
* [FAQ](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md) - Common questions

**Magisk topic map:** [installation](#installation-methods) · [boot image patching](#method-1-boot-image-patching-recommended) · [Magisk modules](#managing-modules) · [Zygisk and DenyList](#root-hiding-and-play-integrity) · [Play Integrity](#understanding-play-integrity) · [troubleshooting](#troubleshooting)

## Understanding Magisk

Magisk provides superuser access and can apply systemless modifications without directly changing read-only system partitions. Updates and recovery still depend on the device, firmware and installation method.

### Core Features

* **Magic Mount overlays**: Apply module files over read-only partitions.
* **Image patching**: Patch the appropriate `boot`, `init_boot`, `vendor_boot` or recovery image for the device.
* **Zygisk**: Run compatible module code in app processes.
* **MagiskSU**: Manage superuser access for selected apps and shell users.

Removing Magisk does not reverse a bootloader unlock or a tripped Samsung Knox warranty bit.

### Magisk vs Alternatives

Compare installation models, compatibility requirements and tradeoffs in the [framework comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md). This page covers Magisk installation and management rather than maintaining a second compatibility matrix.

## Prerequisites

<span id="hardware-requirements"></span> <span id="software-requirements"></span>

### Critical Requirements

Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), including [bootloader eligibility and unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md), backups, Platform Tools and the device-specific restore plan. For Magisk, also:

* Install the official [Magisk APK](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 on the device being patched.
* Use [image selection below](#step-1-download-required-files) as the source of truth for the matching firmware, image and partition. Keep the original images off-device.
* Check the [manufacturer guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) for exceptions, especially Samsung's AP/Download Mode workflow.

### Compatibility

The official release requires Android 7.0 or newer. Minimum requirements can change, so check the [official project](https://github.com/topjohnwu/Magisk) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 and [release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 before installing. An unlockable bootloader alone does not guarantee device compatibility.

Check the [upstream installation guide](https://topjohnwu.github.io/Magisk/install.html) and [device-specific guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) for partition layout and known restrictions.

## Installation Methods

The image-patching workflow below is for a supported, unlocked device. Samsung and Googlebook devices have separate upstream procedures. Read the [official installation guide](https://topjohnwu.github.io/Magisk/install.html) and your device's instructions before flashing.

### Method 1: Boot Image Patching (Recommended)

**Best for:** devices with a verified image-patching and fastboot workflow. Samsung uses a patched firmware tar and download mode, not these generic fastboot examples.

#### Step 1: Download Required Files

1. Get the official Magisk APK from [GitHub Releases](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 and install it on the device you intend to root.
2. Download stock firmware for the exact device variant and installed build. Keep an independent copy of the complete firmware and original images needed for recovery.
3. Identify the image and partition using the device's layout and [upstream instructions](https://topjohnwu.github.io/Magisk/install.html#getting-started):
   * If the device has a boot ramdisk, Magisk patches the image containing it: `boot.img`, `init_boot.img` or `vendor_boot.img`, depending on the device.
   * If there is no boot ramdisk, Magisk may need `recovery.img` and a special boot sequence. Read [Magisk in Recovery](https://topjohnwu.github.io/Magisk/install.html#magisk-in-recovery) first.
   * Some devices upgraded to Android 13 or later still use `boot`; **never choose the partition from the Android version alone**. Magisk's **Ramdisk** status is helpful but does not by itself identify the image to flash.
4. If you cannot verify the image, target partition and slot for this device, stop and consult its device-specific instructions.

For Pixel devices, official [factory images](https://developers.google.com/android/images) are one source. Other manufacturers may use fastboot firmware or OTA payloads. For Samsung, use the AP-tar workflow below; for Googlebooks, follow the separate [upstream instructions](https://topjohnwu.github.io/Magisk/install.html#googlebooks).

#### Step 2: Patch Boot Image

1. Open Magisk on the **same device** that will run the patched image. Never flash an image patched on another device or shared by someone else.
2. Tap **Install** in the Magisk card. Select **Recovery Mode** only when following the recovery-image installation path, not merely because a custom recovery is installed.
3. Choose **Patch firmware / image**. Select the verified raw image or supported official firmware package from storage, or provide a direct firmware URL if appropriate. The app can extract the target image from supported OTA or factory packages.
4. Start patching and note the output filename and location, normally in Download. Confirm that the selected output corresponds to the image and partition you intended to patch.

Keep the original image unchanged for recovery. For Samsung, select the firmware **AP tar** instead of extracting and flashing an individual image.

#### Step 3: Flash Patched Image

**For devices using fastboot:** transfer the patched image to the computer using ADB. Replace the example filename with the actual output name in the commands below.

```bash
adb pull /sdcard/Download/magisk_patched-EXAMPLE.img
adb reboot bootloader
fastboot devices
```

On standard A/B devices, unsuffixed `fastboot flash` commands for a slotted partition target the current active slot by default ([AOSP](https://source.android.com/docs/core/ota/ab/ab_implement#kernel-slot-arguments)); `fastboot getvar current-slot` reports the slot selected for the next boot. Use these examples only if that is the intended slot and the image matches its firmware. For a different slot, follow the exact-device procedure instead.

Use **only the one command** that matches the verified original image and target partition. The examples use `magisk_patched-EXAMPLE.img` as the local filename; replace it with yours.

If you patched the verified `boot.img`:

```bash
fastboot flash boot magisk_patched-EXAMPLE.img
```

If you patched the verified `init_boot.img`:

```bash
fastboot flash init_boot magisk_patched-EXAMPLE.img
```

If you patched the verified `vendor_boot.img`:

```bash
fastboot flash vendor_boot magisk_patched-EXAMPLE.img
```

If your device requires Magisk in recovery and you patched its verified `recovery.img`:

```bash
fastboot flash recovery magisk_patched-EXAMPLE.img
```

Then reboot with `fastboot reboot`. For a recovery-based installation, a normal boot does **not** enable Magisk: use the device's recovery key combination and the release/hold sequence described in [Magisk in Recovery](https://topjohnwu.github.io/Magisk/install.html#magisk-in-recovery).

**Samsung devices:** follow the complete [Samsung-specific upstream procedure](https://topjohnwu.github.io/Magisk/install.html#samsung-devices), not the fastboot commands above.

1. Check that the bootloader and KnoxGuard permit installation and back up your data. Magisk permanently trips the Knox warranty bit, and **first installation requires a full data wipe**, in addition to the bootloader-unlock wipe.
2. From the matching Samsung firmware package, copy its `AP` tar to the device. In Magisk, select **Patch firmware / image** and patch the AP tar on that same device. Select Recovery Mode if the device lacks a boot ramdisk.
3. Copy the resulting patched tar back to the computer with ADB, not MTP. In download mode, follow upstream's full firmware flashing sequence with patched `AP` and the matching `BL`, `CP` and **`CSC`**, not `HOME_CSC`, for the first install. Complete the factory reset if prompted.
4. If Magisk is installed in recovery, use the recovery boot sequence to enable it. Reinstall/open the app and complete its additional setup when prompted.

**Never restore individual stock `boot`, `init_boot`, `recovery` or `vbmeta` partitions on Samsung.** Upstream warns this can brick the device; use its full-firmware recovery procedure instead.

#### Step 4: Verify Installation

1. Allow the first boot to complete, then open the Magisk app and follow any additional setup prompt.
2. Check that the Magisk card reports an installed version rather than **N/A**. If installed in recovery, first use the required recovery key sequence.
3. Grant a trusted test app superuser access in the **Superuser** tab before testing. See [Initial Configuration](#initial-configuration).

An installed app alone does not prove that the patched image booted or that root access works.

### Method 2: Custom Recovery Installation (Legacy)

Magisk's [custom recovery method](https://topjohnwu.github.io/Magisk/install.html#custom-recovery) is deprecated and maintained with minimal effort. It is only possible on devices with a boot ramdisk; it **cannot** install or upgrade Magisk when Magisk must be installed in recovery.

If your exact device and recovery support this method, upstream describes renaming the official APK to `.zip`, installing it in recovery and then completing the app's direct reinstallation. For problems, use the verified image-patching method instead. A recovery may not be able to decrypt `/data` or access the right partitions.

### Method 3: Direct Installation (Advanced)

For an existing, working Magisk installation, upstream recommends opening Magisk and using **Install > Direct Install** to update it, then rebooting. Do not assume this is a safe shortcut for switching between root frameworks; remove the previous framework using its own device-specific instructions first.

Temporary boot is device-specific. Only try `fastboot boot` if the device supports it and you have a compatible, bootable `boot` image. An `init_boot` image is not a standalone bootable image. A successful temporary boot is not itself a permanent installation.

If stock firmware is unavailable, do not assume a dump of an already-patched partition is stock. Obtain the exact-build original and confirm the recovery path before proceeding.

## Post-Installation Setup

### Initial Configuration

**1. Grant and verify root access**

In the current Magisk app, open **Superuser**, use the add button and explicitly grant access to the trusted app before it calls `su`. Interactive superuser request prompts are no longer provided. Older releases may behave differently; see the [release notes](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24.

To test from ADB, grant the **ADB shell** entry access first, then run:

```bash
adb shell su -c id
```

An unrestricted root shell should report `uid=0(root)`. Revoke shell access afterward if it is not needed; granting it gives a connected, authorized computer root access.

**2. Review settings**

* Keep the encryption and AVB/dm-verity preservation defaults unless verified device-specific instructions explain a change and its risks. Changing them can cause data loss or boot failure.
* **Recovery Mode** is for patching a recovery image when the device needs Magisk in recovery, not a setting for every custom-recovery user.
* Enable **Zygisk** only if a trusted module needs it. When enforced, **DenyList** reverts Magisk modifications in selected processes; it does not guarantee root hiding or app compatibility.
* Review and revoke Superuser grants regularly. Use authentication and capability restrictions where appropriate, and avoid granting root to apps you do not trust.

## Managing Modules

### Installing Modules

**Installation Process:**

1. Download module ZIP file
2. Open Magisk app
3. Tap Modules tab
4. Tap "Install from storage"
5. Select module ZIP
6. Wait for installation
7. Reboot when prompted

::: warning MODULE SAFETY
Only install modules from trusted sources. Malicious modules can damage your system.
:::

**Where to research modules:**

* [MMRL](https://github.com/MMRLApp/MMRL) ⭐ 2,287 | 🐛 11 | 🌐 Kotlin | 📅 2026-11-12 and [our curated module collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)
* The module developer's official release page
* XDA Developers forums for device-specific reports

A listing or forum post is not a security guarantee. Check the developer, source and compatibility before installing.

### Managing Installed Modules

Use the **Modules** tab to enable, disable or remove modules, and reboot when required. Install one module at a time so a failure can be isolated.

If a module causes a bootloop, Magisk can automatically disable modules and Zygisk after two failed boots. You can also try Magisk Safe Mode by holding **Volume Down before the boot animation**, as described in the [upstream FAQ](https://topjohnwu.github.io/Magisk/faq.html). Timing matters; system Safe Mode and Magisk Safe Mode are not always the same.

If ADB is enabled, authorized and able to run Magisk's command during the failed boot, the following **removes all modules and automatically reboots**:

```bash
adb shell magisk --remove-modules
```

Recovery-based manual removal requires a compatible recovery that can mount and decrypt `/data`; it is not available on every device. If these methods fail, use the [device-specific stock recovery procedure](#backup-and-restore).

## Root Hiding and Play Integrity

<span id="configuring-root-hiding"></span> <span id="advanced-root-hiding"></span> <span id="testing-play-integrity"></span>

### Understanding Play Integrity

Magisk does not provide built-in root hiding: **MagiskHide was removed in Magisk v24** and replaced by **Zygisk** and **DenyList** ([upstream FAQ](https://topjohnwu.github.io/Magisk/faq.html)). Enforced DenyList reverts Magisk mounts and changes in selected processes, and **Settings → Hide the Magisk app** repackages the manager under a randomized package name and stub APK to avoid basic package-name lookups, but neither alters bootloader state or guarantees passing Play Integrity. Use the canonical [Play Integrity and banking-app guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) for diagnosis, limitations, and optional community tools.

## Updates and Maintenance

### Updating Magisk

**In-App Updates:**

<details><summary>Click to expand details</summary>

1. Magisk > Settings
2. Update channel: Stable (recommended)
3. When update available:
   * Tap Install button
   * Choose "Direct Install"
   * Reboot when complete

**Manual Updates:**

1. Download latest Magisk APK
2. Install over existing app
3. Open Magisk
4. Tap Install > Direct Install
5. Reboot

</details>

### OTA System Updates

<details><summary>Click to expand details</summary>

**A/B devices:** upstream's [OTA procedure](https://topjohnwu.github.io/Magisk/ota.html) was tested on Pixel; verify that it applies to your device and update. Disable automatic system updates, keep a recovery plan and avoid directly modifying read-only partitions.

1. When an OTA is available, use **Uninstall > Restore Images** if the update requires stock images and a matching backup is available. **Do not reboot** after restoring. Upstream notes that Pixel and Googlebook devices normally receive a full OTA when modified, so this restore step is not needed there.
2. Start the system OTA and wait for it to finish installing and optimizing. **Do not restart yet.**
3. In Magisk, choose **Install > Install to Inactive Slot (After OTA)** and wait for it to complete.
4. Return to the system update screen and press **Restart now** there. After rebooting into the updated slot, verify Magisk and your apps.

If the inactive-slot option is unavailable, a required restore backup is missing or a step fails, stop and follow the device's update instructions. Do not guess a slot or flash an old image to the updated firmware.

**Non-A/B devices:** upstream does not provide the above seamless OTA flow. Follow the device's stock update procedure, then patch and flash the appropriate image from the new build if supported.

**Samsung:** OTA upgrading is not supported by upstream's rooted Samsung workflow. Follow its [manual firmware upgrade instructions](https://topjohnwu.github.io/Magisk/install.html#upgrading-the-os), patching the new `AP` tar; `HOME_CSC` is for an upgrade, not the first installation.

</details>

### Backup and Restore

<details><summary>Click to expand details</summary>

Back up personal data, the exact-build stock firmware and every original image that may be changed, together with your module list and root settings. Keep the backup somewhere other than the device.

For a supported non-Samsung device, Magisk's **Uninstall > Complete Uninstall** is the usual removal method. **Restore Images** only restores backed-up images, normally as preparation for an OTA; it is not a full uninstall. If the app cannot restore the images, use the matching stock firmware and your device's recovery instructions for the affected partition and slot.

If you accidentally flashed the wrong partition, restoring `boot` alone will not repair that partition. Restore the correct stock image to **every affected partition and slot** using the device-specific method. For Samsung, do not restore individual stock `boot`, `init_boot`, `recovery` or `vbmeta` partitions; follow the [full firmware procedure](https://topjohnwu.github.io/Magisk/install.html#samsung-devices). A full firmware restore can wipe data and does not undo Knox or a bootloader unlock.

</details>

## Troubleshooting

### Installation Issues

**Magisk shows N/A after installation**

* Confirm the image, target partition and slot against the exact device and firmware; `boot`, `init_boot`, `vendor_boot` and recovery are not interchangeable.
* If Magisk was installed in recovery, use its required recovery key sequence to boot with Magisk enabled.
* If an incorrect partition was flashed, follow [Backup and Restore](#backup-and-restore) before trying again.

**Device bootloops after flashing**

Use the [recovery guidance](#backup-and-restore) to restore every changed or accidentally flashed partition and slot with matching firmware. On Samsung, use its full-firmware procedure instead of flashing stock partitions individually. See also [emergency recovery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md).

**Fastboot does not detect the device**

Check that the device is in fastboot mode, the cable carries data, Platform Tools are current and the correct USB drivers are installed. Samsung devices use download mode and a separate flashing workflow.

### Root Access Issues

**Apps do not get root**

1. Check that Magisk reports **Installed** and, if using Magisk in recovery, that you booted with its key sequence.
2. In **Superuser**, explicitly grant the trusted app access before it calls `su`. Grant the ADB shell only if needed for a shell test.
3. Check the app's logs and permission settings. An app update alone does not install the Magisk runtime.

**Root lost after an update**

A system update can replace the patched image. Follow the device's update procedure and, if needed, patch the correct image from the **new** firmware. Direct Install is for an existing working Magisk installation; it may not be available after root is lost.

### Module Problems

**Module causes a bootloop**

Use the [module recovery steps](#managing-installed-modules). The ADB `magisk --remove-modules` command removes **all** modules and reboots; recovery-based removal requires accessible, decrypted `/data`. A restore of the affected stock image or full firmware may be necessary if neither path works.

**Module not working**

Check its compatibility and instructions, enable Zygisk only if required, and inspect the module and Magisk logs. Disable or remove conflicting modules and test one at a time.

### Banking App Issues

DenyList does not guarantee that an app will ignore root, an unlocked bootloader or other device signals. Check the app's requirements and any module's documentation, then see [Play Integrity and Banking Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md). Clearing app data may remove local information or require re-registration; back it up before doing so. An unmodified supported device may be necessary for critical apps.

### Play Integrity Failures

Use a current Play Integrity checker and compare the exact verdict against [Google's definitions](https://developer.android.com/google/play/integrity/verdicts). A verdict alone does not prove that a banking app will work. Attestation requirements and server-side checks change, and no module can guarantee Basic, Device or Strong Integrity.

## Best Practices

<span id="module-management"></span>

### Security Recommendations

Follow the shared [post-root checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) and [module safety guidance](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md). Magisk-specific module controls and recovery are documented in [Managing Modules](#managing-modules).

## Next Steps

Browse the [root apps and modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules) and [starter kit](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules).
For optional app modifications, see the [LSPosed guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md); for ad blocking, see the [module list](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/ad-blocking)
and [tutorial](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md). The [performance modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/performance),
[debloating guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md), and [custom ROM guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/custom-rom-installation.md) cover other common tasks.

## Community Resources

**Official Resources:**

* [Magisk GitHub](https://github.com/topjohnwu/Magisk) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 - Source code and releases
* [Magisk Documentation](https://topjohnwu.github.io/Magisk/) - Official docs
* [XDA Magisk Forum](https://forum.xda-developers.com/f/magisk.5903/) - Community support

**Module Repositories:**

* [Magisk Modules Alt Repo](https://github.com/Magisk-Modules-Alt-Repo) - Community module collection
* [Magisk Modules Repo](https://github.com/Magisk-Modules-Repo) - Legacy module collection; check individual project maintenance

**Support Communities:**

* [Reddit r/Magisk](https://www.reddit.com/r/Magisk/) - Community discussions
* [Telegram Magisk](https://t.me/magiskapp) - Official chat
* [XDA Device Forums](https://xdaforums.com/) - Device-specific help

### Getting Help

**When asking for help, provide:**

* Device model and Android version
* Magisk version installed
* Installation method used
* Exact error messages or behavior
* Magisk log (Magisk > Save log)
* Steps already tried

# KernelSU

KernelSU implements `su` permission checks in the kernel and manages access through its Manager app. LKM mode keeps the existing kernel but normally patches a ramdisk image to load KernelSU; GKI mode replaces the kernel. Module mounting uses a **metamodule**. This guide covers compatibility, installation, modules, app profiles and recovery.

Compatibility is device-specific. Match your **KMI** (kernel module interface), firmware and security patch level rather than your Android version number.

## Quick Navigation

* [Understanding KernelSU](#understanding-kernelsu)
* [KernelSU Variants](#kernelsu-variants)
* [Installation Modes](#installation-modes)
* [Prerequisites & Compatibility](#prerequisites)
* [Installation Methods](#installation-methods)
* [Metamodules & Modules](#metamodules-and-modules)
* [App Profiles](#app-profile-system)
* [Root Hiding & Play Integrity](#root-hiding-and-play-integrity)
* [Troubleshooting & Recovery](#troubleshooting)

**Related Guides:**

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) - Complete rooting overview
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Required first step
* [Root Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) - Compare with Magisk and APatch
* [FAQ](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md) - Common questions

## Understanding KernelSU

KernelSU uses a kernel-side allowlist and app profiles to control root access. This changes the exposure surface compared with a userspace-based solution, but it does not make root or an unlocked bootloader undetectable.

### Core Features

* **Kernel-level `su` and allowlist** - grant access to selected apps or UIDs.
* **App Profiles** - configure UID, GID, groups, capabilities, SELinux domain and mount visibility.
* **Metamodules** - supply pluggable installation and mounting behavior for regular modules.
* **Modules** - support scripts, properties, SELinux rules, `initrc/` injection, WebUI and module configuration; system-file mounting requires a compatible metamodule.
* **`ksud` CLI** - provides image patching, module management and other commands such as `late-load` and `soft-reboot`.
* **Optional kernel features** - supported builds can offer ADB root and a kernel-side event log (`sulog`). Enable privileged features only when needed.

Use the [official releases](https://github.com/tiann/KernelSU/releases) ⭐ 21,308 | 🐛 81 | 🌐 Kotlin | 📅 2026-12-02 for the Manager and matching tools or LKM artifacts. Check the Manager's compatibility warnings and use a compatible Manager and kernel from the same variant.

### KernelSU vs Alternatives

Use the [framework comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) for installation models, requirements and tradeoffs.

## KernelSU Variants

| Variant                                                                                                   | Main reason to consider it                      | Compatibility                                                                                                                                                                                                      |
| --------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Official KernelSU](https://github.com/tiann/KernelSU) ⭐ 21,308 \| 🐛 81 \| 🌐 Kotlin \| 📅 2026-12-02    | Official upstream implementation                | Check official kernel/KMI requirements and Manager result                                                                                                                                                          |
| [KernelSU Next](https://github.com/KernelSU-Next/KernelSU-Next) ⭐ 5,051 \| 🐛 30 \| 🌐 C \| 📅 2026-12-02 | Additional fork-specific features               | Verify a matching kernel and manager in the fork's documentation                                                                                                                                                   |
| [SukiSU Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) ⭐ 7,608 \| 🐛 25 \| 🌐 Kotlin \| 📅 2026-11-17  | Alternative kernel integration and KPM features | Verify the exact supported kernel and required configuration                                                                                                                                                       |
| Other forks (for example BakaSU)                                                                          | Specialized or legacy use                       | Verify upstream status, kernel, manager and recovery instructions; do not flash archived projects (Wild KSU was archived in 2026, though the WildKernels kernel repos still publish KernelSU/KernelSU-Next builds) |

A fork is not a compatibility workaround by itself. Check its current README and release notes rather than assuming features or manager compatibility carry across forks. Use the [root-management catalog](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md) for project links; release-specific feature inventories belong upstream, not in this installation guide.

## Installation Modes

The [upstream guide](https://kernelsu.org/guide/installation.html) describes LKM and GKI modes. It recommends LKM for supported phones and GKI for environments such as emulators. Neither mode is universal; verify the exact kernel, firmware and device before flashing.

### LKM Mode (Loadable Kernel Module)

LKM mode loads KernelSU into the existing kernel. A standard persistent installation patches a ramdisk-containing image, not the kernel itself.

| Benefits                                        | Constraints                                                   |
| ----------------------------------------------- | ------------------------------------------------------------- |
| Retains the existing kernel                     | Requires a supported kernel and compatible KMI                |
| Manager can update an existing installation     | OTA and inactive-slot support depend on the device and update |
| Can be unloaded temporarily on supported setups | Boot image layout and module-loading restrictions vary        |

Upstream describes patching `boot.img` or `init_boot.img` depending on the device. Verify the ramdisk image and target partition for your exact firmware and variant; **never choose the partition from the Android version alone**. For example, a device upgraded to Android 13 or later may still use `boot`. Other layouts require device-specific and version-specific verification.

### GKI Mode (Generic Kernel Image)

GKI mode replaces the kernel rather than merely loading an LKM, and may lose device-specific kernel tuning. A matching KMI is necessary but not sufficient: kernel compression, device-specific requirements, security patch level and anti-rollback rules also matter. Keep the matching stock firmware ready.

The [official releases](https://github.com/tiann/KernelSU/releases) ⭐ 21,308 | 🐛 81 | 🌐 Kotlin | 📅 2026-12-02 provide the Manager, `ksud`/`ksuinit` and architecture/KMI-specific LKM assets. Check the assets actually offered for the release you choose; older installation pages may still describe GKI images that are no longer provided. Upstream's [GKI build guide](https://kernelsu.org/guide/how-to-build.html) is archived and says official GKI-image support was dropped; it recommends [DDK](https://github.com/Ylarod/ddk) ⭐ 186 | 🐛 0 | 🌐 Shell | 📅 2026-12-01 for LKM builds instead. For a KernelSU-enabled kernel, use a trusted device-compatible build.

Samsung's Knox protections can prevent LKM loading, but GKI mode is not a guaranteed workaround. A custom image still requires a compatible, unlockable device, can trip Knox permanently and has its own recovery procedure.

### Which Mode to Choose?

| Device or situation                 | Starting point                       | Verify first                                                                  |
| ----------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------- |
| Supported stock or near-stock phone | LKM                                  | Kernel support, ramdisk image and OTA procedure                               |
| Samsung with Knox protections       | Device-specific research             | Bootloader unlock, compatible kernel, permanent Knox effects and recovery     |
| Custom ROM or kernel                | LKM or an integrated kernel          | Whether the exact kernel already includes KernelSU and which Manager it needs |
| Emulator, WSA or Waydroid           | GKI or platform-specific integration | The environment's own installation method                                     |

Do not assume that a custom ROM includes KernelSU or that a kernel for another model will boot.

## Prerequisites

<span id="requirements"></span>

Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), including bootloader unlocking, off-device backups, tools and exact-build stock recovery images. Then verify the selected variant's [current kernel requirements](https://kernelsu.org/guide/installation.html) and use its matching Manager APK. Do not substitute a manager or kernel from another fork without explicit upstream support.

### Compatibility Check

1. Install the official Manager from [GitHub Releases](https://github.com/tiann/KernelSU/releases) ⭐ 21,308 | 🐛 81 | 🌐 Kotlin | 📅 2026-12-02, or the Manager specified by your chosen variant.
2. `Not installed` indicates that the Manager considers the kernel supported; it is not a guarantee that every image, firmware or flashing method will work.
3. `Unsupported` means the official project does not support the current kernel as-is. Research a compatible custom kernel or build one; a fork is not automatically compatible either. See the [unofficial device list](https://kernelsu.org/guide/unofficially-support-devices.html).

```bash
# Kernel release and KMI
adb shell uname -r
# Example: 6.6.30-android15-8-g1234abcd -> KMI is 6.6-android15-8
# LKM asset names can use the short form, for example android15-6.6

# Android version and system security patch level
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.security_patch
```

For GKI, upstream defines the KMI as `w.x-androidYY-Z`; the kernel sublevel is not part of it. A kernel's Android release label need not match the running Android version. The system security patch property is not necessarily the kernel image's patch level: check the image's metadata and the device's anti-rollback rules before installing a kernel. An older image may fail to boot or be rejected.

## Installation Methods

### Method 1: LKM via the Manager (recommended)

**Best for:** a supported device with a verified ramdisk-image installation path. See the [upstream LKM instructions](https://kernelsu.org/guide/installation.html#lkm-installation).

1. Back up personal data and obtain the exact-build stock firmware and original ramdisk image. Identify whether the device needs `boot`, `init_boot` or a separately documented layout, plus the correct slot and flashing method. Do not infer the target from Android version alone.
2. Install the appropriate Manager. Use its install icon and **Select a file** to patch the verified stock image or supported firmware. If offered **Backup as stock image**, select it only for a known stock input; keep an independent backup too.
3. Copy the resulting patched image to the computer. The following fastboot examples apply only to devices that support that flashing path. Enter fastboot mode and check the connection:

```bash
adb reboot bootloader
fastboot devices
```

On standard A/B devices, unsuffixed `fastboot flash` commands for a slotted partition target the current active slot by default ([AOSP](https://source.android.com/docs/core/ota/ab/ab_implement#kernel-slot-arguments)); `fastboot getvar current-slot` reports the slot selected for the next boot. Use these examples only if that is the intended slot and the image matches its firmware. For a different slot, follow the exact-device procedure instead.

Replace `kernelsu_patched.img` below with the actual output filename, and run **only the command** for the image and partition you verified.

If the verified image is `boot.img`:

```bash
fastboot flash boot kernelsu_patched.img
```

If the verified image is `init_boot.img`:

```bash
fastboot flash init_boot kernelsu_patched.img
```

4. Reboot, open the Manager and check that KernelSU is installed in LKM mode. Grant a trusted app root and verify it.

**Updates and OTAs:** On an already-rooted supported device, **Direct install** can update LKM. For a supported A/B OTA, restore the stock image first if the incremental update requires it and a matching backup is available, without rebooting. Finish installing the OTA without rebooting, then use **Install to inactive slot** before the system restart. The new kernel must still be compatible; root does not automatically survive every firmware update. If the option or a required stock backup is unavailable, follow the device's update instructions rather than guessing.

**Stock-image backup:** Direct install can back up the image only when the current slot was not already patched by KernelSU. On first installation, **Select a file** may offer to save the input as stock. **Uninstall > Restore stock image** requires a matching backup for the patched image; neither path replaces your own exact-build firmware backup. See [upstream's backup details](https://kernelsu.org/guide/installation.html#use-the-manager).

### Method 2: ksud from a PC

Download the `ksud` executable for your computer from [official releases](https://github.com/tiann/KernelSU/releases) ⭐ 21,308 | 🐛 81 | 🌐 Kotlin | 📅 2026-12-02 and check its options. On macOS or Linux, make the downloaded executable runnable; the examples below assume it has been named `ksud`. On Windows run the corresponding `.exe`.

```bash
./ksud boot-patch --help
```

For example, **only** if your verified stock image is `boot.img`, the target is arm64 and the short KMI matches `android13-5.10`:

```bash
./ksud boot-patch -b boot.img --kmi android13-5.10
```

Replace the example image and KMI with those for your device. Select the target device architecture if it differs from the tool's default. The PC tool writes a patched image; flash it only to the corresponding verified partition and slot. `--ota` and `--flash` are on-device Android options, not PC-side flashing flags. See the [upstream CLI instructions](https://kernelsu.org/guide/installation.html#use-the-command-line) and the downloaded tool's help for supported options.

### Method 3: Community or custom kernel

For an unsupported kernel or device, a compatible community kernel or a [self-built kernel](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html) may be an option. Check the exact device and ROM, kernel/KMI, compression, security patch level, anti-rollback rules and flashing method with that kernel's maintainer. Do not assume matching KMI alone makes an image safe.

Community kernels and variants are separate projects. Their Manager, SUSFS support, update and recovery instructions can differ from official KernelSU. Keep the exact-build stock firmware and a recovery plan before trying them.

## Metamodules and Modules

### What is a Metamodule?

A [metamodule](https://kernelsu.org/guide/metamodule.html) provides the mounting implementation for regular modules in current official KernelSU. Other variants may use a different model.

* Modules that only use scripts, `sepolicy.rule`, `system.prop` or WebUI can work without a metamodule.
* Modules that need systemless files mounted over `/system`, `/vendor`, `/product` or similar paths need a compatible metamodule.
* Only **one** metamodule can be installed at a time. Follow the upstream switching procedure and reinstall regular modules as directed.

> \[!WARNING]
> Metamodules and modules run with root. Use trusted project releases and verify compatibility before installing them; mounting behavior does not guarantee invisibility to apps.

### Available Metamodules

| Metamodule                                                                                                          | Approach                                                       | Notes                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[meta-overlayfs](https://kernelsu.org/guide/metamodule.html)**                                                    | OverlayFS + ext4 image                                         | The reference implementation named in the KernelSU docs. Its repository has moved between owners, so follow the link in the official docs rather than an old bookmark                                                                                   |
| **[Hybrid Mount](https://github.com/Hybrid-Mount/meta-hybrid_mount) ⭐ 1,904 \| 🐛 3 \| 🌐 Rust \| 📅 2026-12-01**   | OverlayFS + Magic Mount + VFS, per module and per path         | Listed as a metamodule in the official module repository, WebUI, config via `config.toml`                                                                                                                                                               |
| **[Magic Mount RS](https://github.com/Tools-cx-app/meta-magic_mount-rs) ⭐ 650 \| 🐛 6 \| 🌐 Rust \| 📅 2026-12-02** | Magic Mount semantics                                          | Check the project's manager and device requirements                                                                                                                                                                                                     |
| **[ZeroMount](https://github.com/Enginex0/zeromount) ⭐ 148 \| 🐛 3 \| 🌐 Rust \| 📅 2026-04-15**                    | VFS path redirection, with OverlayFS and Magic Mount fallbacks | Optional SUSFS integration; the project marks it beta                                                                                                                                                                                                   |
| **[NoMount](https://github.com/maxsteeel/nomount) ⭐ 782 \| 🐛 6 \| 🌐 C \| 📅 2026-12-02**                          | Mountless: VFS path redirection with per-app UID isolation     | Requires kernel integration; check whether a prebuilt module supports your exact kernel. The newer [NoMount Suite](https://github.com/Bouteillepleine/NoMount-Suite) ⭐ 34 \| 🐛 1 \| 🌐 Rust \| 📅 2026-11-27 uses its own kernel engine and is in beta |

> **Starting point:** consult the [official module repository](https://modules.kernelsu.org/) and the [upstream metamodule guide](https://kernelsu.org/guide/metamodule.html). Check each project's requirements and security implications before choosing one.

**Switching metamodules:** uninstall regular modules -> uninstall the metamodule -> reboot -> install the new metamodule -> reinstall modules -> reboot. Skipping the reinstall step is the usual cause of "modules install but do nothing".

### Installing Modules

1. If a module needs system-file mounts, install a compatible metamodule first and reboot.
2. In KernelSU Manager, open **Modules**, choose **Install from storage** and select the trusted module ZIP. Reboot if required, then check that its intended functionality works.

From an authorized on-device root shell, `ksud` can also manage modules. For example, replace `MODULE_ID` with the exact ID from `ksud module list`:

```bash
ksud module list
ksud module disable MODULE_ID
```

To uninstall instead of disabling, use `ksud module uninstall MODULE_ID`. Check `ksud module --help` for the commands supported by your version.

### Module Compatibility

| Module type                     | Requirement                                                                                                                                                                                                                                                                  |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Magisk-style systemless modules | A metamodule for anything mounted                                                                                                                                                                                                                                            |
| Zygisk modules                  | An external compatible implementation such as [ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext) ⭐ 11,260 \| 🐛 8 \| 🌐 C \| 📅 2026-11-08 or [ReZygisk](https://github.com/PerformanC/ReZygisk) ⭐ 4,195 \| 🐛 13 \| 🌐 C \| 📅 2026-12-02; check the module's requirements |
| KPM (kernel patch modules)      | A compatible KPM-capable setup, such as SukiSU Nova with `CONFIG_KPM=y` or [KPatch-Next](https://github.com/KernelSU-Next/KPatch-Next-Module) ⭐ 541 \| 🐛 9 \| 🌐 JavaScript \| 📅 2026-03-05; check each project's requirements                                             |
| WebUI modules                   | Manager with WebUI support; the module ships `webroot/index.html`                                                                                                                                                                                                            |
| Kernel modules (`.ko`)          | `ksud insmod` with kallsyms access, used by SUSFS LKM loaders                                                                                                                                                                                                                |

Browse modules at the [official module repository](https://modules.kernelsu.org/), but verify each project and its compatibility before installing. KernelSU's [FAQ](https://kernelsu.org/guide/faq.html#is-kernelsu-compatible-with-magisk) warns that its module system conflicts with Magisk's Magic Mount; do not assume the two module systems can be stacked safely.

### Module WebUI

Modules can expose a small web interface that the Manager renders in its embedded WebView. The module places its page at `webroot/index.html` and uses KernelSU's JavaScript APIs for module actions. Treat a WebUI page like executable code from the module author: it can perform privileged actions.

* Standalone hosts exist for modules with WebUI support outside the Manager: [MMRL](https://github.com/MMRLApp/MMRL) ⭐ 2,287 | 🐛 11 | 🌐 Kotlin | 📅 2026-11-12, its portable [WebUI X](https://github.com/MMRLApp/WebUI-X-Portable) ⭐ 722 | 🐛 3 | 🌐 Kotlin | 📅 2026-11-29 runtime, and the archived [KsuWebUIStandalone](https://github.com/5ec1cff/KsuWebUIStandalone) ⚠️ Archived project.
* Open it from the module card in the Manager, not from an arbitrary URL.
* Check the module's own documentation for the Manager or host version it expects.

## App Profile System

App Profile is KernelSU's fine-grained permission model. Instead of only granting or denying `su`, you describe what an app can see and do.

* Root: grant, deny, or grant with a profile
* UID, GID and supplementary groups
* Linux capabilities and SELinux domain for root processes
* Filesystem and mount visibility (including "should this app see module mounts")
* Non-root behavior, including whether module mounts are unmounted for apps without root access

### Typical profiles

| Profile       | Root    | Mounts  | Use case                                  |
| ------------- | ------- | ------- | ----------------------------------------- |
| Sensitive app | Denied  | Hidden  | Banking, payments, anti-cheat             |
| Root tool     | Granted | Visible | Kernel managers, backup and debloat tools |
| Shell/ADB     | Granted | Visible | Debugging, `ksud` work                    |

Apply: KernelSU Manager -> Superuser -> choose app -> edit profile, then restart the app. Profiles can limit privileges or mount visibility, but they do not guarantee that an app will accept the device.

> \[!TIP]
> Grant ADB shell root only when needed. Upstream warns that a restricted root profile using the shell UID can regain full root if that UID is also allowed `su`; see [App Profile security](https://kernelsu.org/guide/app-profile.html).

## Root Hiding and Play Integrity

<span id="the-three-layers"></span> <span id="what-is-realistic"></span>

App Profiles control root privileges and exposure; they do not guarantee that banking or attestation checks pass. Use the shared [Play Integrity guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) for diagnosis and the [SUSFS guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/susfs-guide.md) only if the selected kernel/variant supports it.

## Troubleshooting

### Common Issues and Fixes

| Symptom                                      | What to check                                                                                   |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Manager shows `Unsupported`                  | Kernel and variant requirements; research a compatible custom kernel rather than forcing an LKM |
| Manager shows `Not installed` after flashing | Correct firmware, KMI, image, partition and active slot                                         |
| Manager warns of a mismatch                  | Use a compatible Manager and kernel from the same variant                                       |
| Module files do not mount                    | Install a compatible metamodule if system-file mounting is required                             |
| Bootloop after a module                      | Try the recovery steps below; `initrc` injection can survive safe mode                          |
| App cannot obtain root                       | Review its allowlist entry and App Profile                                                      |
| Banking or integrity checks fail             | Identify the exact failing signal; no root-hiding stack guarantees success                      |

### Recovery

**Safe mode:** after the first boot screen, rapidly press and release **Volume Down more than three times**, before the boot animation. KernelSU disables modules if it detects the presses in time. The system's own safe mode can also trigger this. A bad `initrc` injection can still run in safe mode, so this may not fix every bootloop. See [upstream rescue instructions](https://kernelsu.org/guide/rescue-from-bootloop.html).

**`ksud` via ADB:** if an authorized ADB connection and root shell are available, list modules, then disable the exact offending ID. Replace `MODULE_ID` with the value shown by the list:

```bash
adb shell
su
ksud module list
ksud module disable MODULE_ID
reboot
```

To remove it instead, use `ksud module uninstall MODULE_ID`. If Android cannot boot, `/data/adb/ksud` may be usable in a compatible recovery **only if** the required partitions are mounted, `/data` is decrypted and the binary can run there. Recovery access and module loading are not guaranteed; consult [manual rescue](https://kernelsu.org/guide/rescue-from-bootloop.html#manual-rescue), including its `initrc` cleanup steps if needed.

**Restore stock firmware:** use the exact-build stock image for each partition and slot actually changed, following the device's flashing instructions. Restoring `boot` alone will not repair an accidentally flashed `init_boot` or other partition. On Samsung, follow the device-specific firmware recovery procedure. If Magisk was installed, its upstream warns against restoring individual stock partitions and directs users to full firmware recovery. A full restore may wipe data and cannot undo Knox or a bootloader unlock.

> \[!WARNING]
> Never install modules from unknown sources. Modules run as root and can cause irreversible damage.

## Next Steps

1. Grant root only to trusted apps and configure **App Profiles** as needed.
2. Install a **metamodule** only if your modules need system-file mounts, then install trusted modules one at a time.
3. Consider [SUSFS](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/susfs-guide.md) or an external Zygisk implementation only if your device and chosen modules support them.
4. Explore [LSPosed](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md), [Custom ROMs](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/custom-rom-installation.md), [Root Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules), [Ad Blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md) and [Debloating](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md).

## Community Resources

| Resource                   | Link                                                                                                                               |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Official Website           | [kernelsu.org](https://kernelsu.org/)                                                                                              |
| Official GitHub            | [github.com/tiann/KernelSU](https://github.com/tiann/KernelSU) ⭐ 21,308 \| 🐛 81 \| 🌐 Kotlin \| 📅 2026-12-02                     |
| Official Module Repository | [modules.kernelsu.org](https://modules.kernelsu.org/)                                                                              |
| KernelSU-Next              | [github.com/KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) ⭐ 5,051 \| 🐛 30 \| 🌐 C \| 📅 2026-12-02 |
| Telegram (Official)        | [@KernelSU](https://t.me/KernelSU)                                                                                                 |
| Reddit                     | [r/KernelSU](https://www.reddit.com/r/KernelSU/) and [r/androidroot](https://www.reddit.com/r/androidroot/)                        |
| Awesome KernelSU Resources | [github.com/fynks/awesome-kernelsu](https://github.com/fynks/awesome-kernelsu) ⭐ 129 \| 🐛 0 \| 📅 2026-11-23                      |

**Getting help:** when asking, include device model, kernel release (`adb shell uname -r`), KMI, your variant and mode (LKM/GKI), how you installed it, metamodule in use, and the exact error text.

# APatch

APatch is a kernel-based root solution for modern Android devices. This guide covers compatibility checks, patching, installation and recovery.

> \[!CAUTION]
> APatch patches the kernel in **`boot.img`**. Do not patch or flash `init_boot` or another partition for an APatch installation, even if your device has a separate `init_boot`. See the [official installation instructions](https://github.com/AndroidPatch/APatchDocs/blob/main/docs/install.md#preparations) ⭐ 136 | 🐛 0 | 📅 2026-11-28. If you already flashed a different partition by mistake, see [Uninstallation](#uninstallation) for recovery guidance.

## Quick Navigation

* [What is APatch](#understanding-apatch)
* [Compatibility and Requirements](#compatibility-and-requirements)
* [Boot vs Init Boot](#boot-vs-init-boot-what-to-patch)
* [Installation Steps](#installation-steps)
* [Post-Install Security Setup](#post-installation-setup)
* [Modules](#managing-modules)
* [OTA Updates](#ota-handling)
* [Troubleshooting and Recovery](#troubleshooting)

**Related Guides:**

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) - Rooting overview and framework selection
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Required first step
* [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) - APatch vs Magisk vs KernelSU
* [General Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)
* [FAQs](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md)

## Understanding APatch

APatch patches the kernel in `boot.img` and provides kernel-level root access with systemless-style behavior.

### Core Characteristics

* **Kernel-space root model** - root control comes from kernel-side components
* **System partition remains untouched** - no `/system` remount required
* **Separate ramdisk support** - still patches `boot.img` when a device also has an `init_boot` partition
* **Module support** - APModule ecosystem plus partial cross-compatibility with some other module styles

### APatch vs Other Root Solutions

Use the [framework comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) to choose an installation model. Unlike mainline KernelSU (which targets GKI 2.0+ kernels starting at 5.10), APatch patches ARM64 kernels `3.18` through `6.12` directly when `CONFIG_KALLSYMS` is enabled, making it an option on older non-GKI kernels that lack a custom KernelSU kernel.

> \[!WARNING]
> Do **not** run APatch together with Magisk or KernelSU on the same active slot. Use one root stack at a time.

## Compatibility and Requirements

### Officially Relevant Compatibility Signals

Check the official [APatch README requirements](https://github.com/bmax121/APatch#supported-versions) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02 and [installation requirements](https://github.com/AndroidPatch/APatchDocs/blob/main/docs/install.md#install-requirements) ⭐ 136 | 🐛 0 | 📅 2026-11-28 for the release being installed. Architecture, supported kernel versions, `CONFIG_KALLSYMS` / `CONFIG_KALLSYMS_ALL` configuration and device security restrictions matter; Android version or manufacturer alone cannot establish compatibility.

<span id="tools-you-need"></span>

### Must-Have Prerequisites

Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), including an unlocked bootloader, off-device backup, Platform Tools and a device-specific restore plan. Obtain the official [APatch manager](https://github.com/bmax121/APatch/releases/latest) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02 and extraction tools for your firmware package. Keep the exact-build stock **kernel-containing `boot.img`** available for recovery; see the partition distinction below before patching.

## Boot vs Init Boot: What to Patch

Flashing the wrong target can prevent the device from booting.

### `boot.img`

* Contains the kernel that APatch patches, including on devices with a separate `init_boot` partition.
* Use the stock image from the exact firmware build and keep an unmodified backup outside the phone.

### `init_boot.img`

* On devices that use it, this partition contains the generic ramdisk, not the kernel APatch patches.
* Another root method may use it, but it is not an APatch patching or flashing target.

### How to Identify Correct Target

1. Identify the exact model, region and firmware build in your device settings. `adb shell getprop ro.build.fingerprint` can help identify the running build.
2. Obtain the stock `boot.img` from matching firmware. Do not use an image already patched by another root manager.
3. Check your device-specific instructions for the supported flashing method and, if applicable, the correct slot. The presence of `init_boot` does not change APatch's target.

::: tip SAFETY RULE
Patch a copy of the stock **`boot.img`** for the build you intend to boot, and keep the original available for recovery.
:::

## Installation Steps

## Step 1: Extract the Correct Stock Image

Extract the stock `boot.img` from your exact current firmware build and keep an unmodified copy for recovery.

### Pixel

1. Download factory image from [Google Factory Images](https://developers.google.com/android/images)
2. Extract outer archive
3. Extract inner `image-*.zip`
4. Extract `boot.img`

### OnePlus/OPPO/Realme (payload OTA)

1. Download full OTA package
2. Extract `payload.bin`
3. Use a payload dumper to extract `boot.img`

### Xiaomi/Redmi/POCO

1. Download full fastboot ROM
2. Extract archive
3. Extract `boot.img` from the `images/` directory

### Samsung

Samsung often uses Odin and compressed images (`*.lz4`), not the generic fastboot workflow below. APatch lists support for Samsung devices with security protection as planned; check current upstream and model-specific support before proceeding.

## Step 2: Patch the Image in APatch

```bash
adb push boot.img /sdcard/Download/
```

In APatch manager:

1. Open APatch and choose the option to patch a boot image
2. Select the matching stock `boot.img`
3. Set a strong SuperKey according to the manager's rules; keep it private
4. Wait for patch completion and note the exact output path shown by the manager

The patched output is saved to device storage. Preserve the original stock `boot.img` separately.

## Step 3: Test Boot First (When Supported)

Use this only if your device supports `fastboot boot` for its boot image. In this and the following examples, `apatch_patched.img` is a placeholder: replace it with the exact filename and path reported by APatch.

```bash
adb pull /sdcard/Download/apatch_patched.img ./
adb reboot bootloader
fastboot devices
fastboot boot apatch_patched.img
```

This boots the image temporarily without flashing it. Check APatch in the manager before deciding whether to flash. If the test fails, investigate rather than flashing it. If your device does not support test boot, check its documented installation and recovery options before deciding whether to proceed.

## Step 4: Flash Permanently

The example below is only for devices whose documented APatch installation uses fastboot. Confirm the device, build and bootloader state first. Transfer the patched output to the computer if you have not already, replacing the example path with the actual file. If Android is running, enter the bootloader:

```bash
adb pull /sdcard/Download/apatch_patched.img .
adb reboot bootloader
fastboot devices
```

### A/B Slot Awareness

On devices that support it, check the active slot **before flashing**:

```bash
fastboot getvar current-slot
```

On standard A/B devices, unsuffixed `fastboot flash` commands for a slotted partition target the current active slot by default ([AOSP](https://source.android.com/docs/core/ota/ab/ab_implement#kernel-slot-arguments)); `fastboot getvar current-slot` reports the slot selected for the next boot. Use these examples only if that is the intended slot and the image matches its firmware. For a different slot, follow the exact-device procedure instead.

Use the result alongside your device's instructions to identify the correct `boot` slot and matching image. If explicit `boot_a` or `boot_b` targeting is required, follow the documented procedure for that device. Do not flash both slots or switch slots blindly; Samsung and some other devices use different tools.

### Flash the verified image

Use the patched file made on this device, not an image made for another device or build. After confirming that the example applies to the intended slot:

```bash
fastboot flash boot apatch_patched.img
fastboot reboot
```

::: warning VERIFIED BOOT NOTE
Do not disable AVB as a default APatch setup step. APatch workflows are designed to operate without broadly disabling verification.
:::

## Step 5: Verify Root

1. Boot may take longer on first startup
2. Open APatch manager and confirm installed status
3. Validate shell root:

```bash
adb shell
su
id
```

Expected output includes `uid=0(root)`.

## Post-Installation Setup

<span id="root-permission-hygiene"></span> <span id="manager-hiding-and-sensitive-apps"></span>

### Recommended Security Baseline

Protect the APatch **SuperKey**: it has privileges beyond ordinary app root grants. Use a strong key according to upstream requirements and never include it in screenshots or logs. Review access in the manager and follow the shared [post-root checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md).

## Managing Modules

### Module Reality Check

* APatch module support changes quickly
* Not every Magisk or KernelSU module is compatible
* Start with well-maintained modules with recent updates

### Safe Module Workflow

Follow the canonical [module safety checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md). APModules and KPModules have different roles; kernel modules execute in kernel space, so use only those explicitly supported by the installed APatch/KernelPatch release and device.

### If a Module Causes Boot Problems

1. Try [APatch's module rescue procedure](https://github.com/AndroidPatch/APatchDocs/blob/main/docs/rescue-bootloop.md) ⭐ 136 | 🐛 0 | 📅 2026-11-28 to disable modules.
2. If that does not work, follow your device's recovery instructions to restore the matching stock `boot.img` to the affected slot. See [Uninstallation](#uninstallation) if a different partition was also flashed.
3. Once the device is working, use the documented recovery or manager procedure to remove the problematic module. Restoring stock boot also removes active APatch root, so the manager may not be able to remove it until root is restored safely.

## OTA Handling

An OTA may replace APatch's boot image. Follow your device's update instructions and keep matching stock images and a recovery plan. Some updates require the original stock `boot.img` to be restored before installation.

### A/B Devices

1. Back up your data and check the update and slot procedure for your device. Restore the current build's stock boot image first if the updater requires it.
2. Install the OTA using the device's documented process and boot the updated build.
3. Extract the updated build's stock `boot.img`, patch it with APatch, and use the documented method to flash the correct boot slot.
4. Reboot and verify root; keep the updated stock boot image for recovery.

APatch also documents an [inactive-slot post-OTA option](https://github.com/AndroidPatch/APatchDocs/blob/main/docs/update.md#ota-update-with-apatch-retention) ⭐ 136 | 🐛 0 | 📅 2026-11-28, but upstream warns that it can be unstable. Use it only when the device-specific procedure and recovery options are understood.

### Non-A/B Devices

1. Follow the device's update instructions, restoring the current stock boot image first if required.
2. After booting the updated build, extract its stock `boot.img`, patch it and flash the boot partition using the device's documented method.

::: tip OTA RULE
Patch the stock **`boot.img` for the build on the slot you intend to boot**, not an image from an older or different build. Never use `init_boot` as the APatch target.
:::

## Root Hiding and Play Integrity

Play Integrity behavior changes frequently server-side. There is no permanent bypass guarantee.

<span id="practical-expectations"></span> <span id="safer-strategy"></span>

Use the shared [Play Integrity/app compatibility guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md). Kernel-level root is not a guarantee of invisibility, and SuperKey protection does not make untrusted modules safe.

## Uninstallation

To remove a normal APatch installation, restore the unmodified `boot.img` matching the firmware on the affected boot slot. This removes the active APatch boot modification, but other files or settings may remain. If more than one slot was modified, each needs the stock image matching its own firmware and the device-specific recovery procedure. The following example applies only when your device's documented recovery method uses fastboot. On a standard A/B device, this unsuffixed command targets the current active slot. Use it only if that is the affected slot and the image matches its firmware; otherwise follow the exact-device recovery procedure. Replace `stock_boot.img` with the matching stock image:

```bash
adb reboot bootloader
fastboot flash boot stock_boot.img
fastboot reboot
```

If Android cannot boot, use your device's documented hardware-key or recovery procedure instead of `adb reboot bootloader`.

> \[!WARNING]
> If an APatch-patched image was previously flashed to `init_boot` or another partition by mistake, restoring `boot` alone will not repair that partition. Follow the manufacturer or device-specific recovery procedure to restore the correct **stock** image to every affected partition and slot, and seek help if unsure. Do not relock the bootloader until the complete firmware is restored and verified.

For a fully stock state, follow the manufacturer or device-specific instructions for restoring firmware. A working fastboot connection does not guarantee recovery.

## Device-Specific Notes

### Pixel

* For APatch, patch `boot.img` even on Pixel models with a separate `init_boot` partition.
* Use the factory image matching the exact device and installed build.

### OnePlus/OPPO/Realme

* Extract the matching `boot.img` from the appropriate firmware package; many OTAs use `payload.bin`.
* Unlocking and recovery procedures vary by model and region.

### Xiaomi/Redmi/POCO

* Respect anti-rollback constraints. Some updates require the stock boot image first; see [upstream's update notes](https://github.com/AndroidPatch/APatchDocs/blob/main/docs/update.md#ota-update-with-apatch-retention) ⭐ 136 | 🐛 0 | 📅 2026-11-28.
* Patch `boot.img` for APatch, even if the device also has `init_boot`.

### Samsung

* Many models use Odin rather than standard fastboot. Upstream lists support for Samsung devices with security protection as planned.
* Unlocking or flashing custom binaries can permanently trip Knox. Use only a verified model-specific method and recovery plan.

## Troubleshooting

<details><summary>Click to expand details</summary><br>

### Bootloop After Flash

Common causes:

* An image flashed to the wrong partition
* Image from the wrong firmware build
* Wrong slot on A/B devices
* An incompatible kernel or module

For a normal APatch installation, restore the exact-build stock `boot.img` to the affected boot slot using your device's documented method; see [Uninstallation](#uninstallation). If another partition was written by mistake, that partition also needs the appropriate stock image and device-specific recovery procedure. Do not relock the bootloader while modified or mismatched images remain.

### APatch Fails to Patch Image

* Update APatch manager to latest stable release
* Re-extract image from original firmware package
* Verify image is not corrupted/renamed incorrectly
* Ensure enough free storage on device

### `fastboot` Cannot Detect Device

* Update platform-tools
* Change cable/USB port
* Verify OEM unlock and bootloader mode
* Reinstall drivers on Windows

### Root Lost After OTA

* Extract stock `boot.img` from the installed OTA build
* Repatch it and flash the documented boot partition and slot

</details>

## Next Steps

Start with only essential modules, and keep the stock image plus your exact build and slot notes for recovery. Browse the [root apps and modules collection](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules), [ad-blocking guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md), and [debloating guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md) for common uses.

## Community Resources

**Official:**

* [APatch GitHub](https://github.com/bmax121/APatch) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02
* [Latest Releases](https://github.com/bmax121/APatch/releases/latest) ⭐ 8,269 | 🐛 64 | 🌐 Kotlin | 📅 2026-12-02
* [APatch Docs](https://apatch.dev/)
* [Official Telegram Channel](https://t.me/APatchChannel)

**Project Help:**

* [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)
* [FAQs](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md)

When requesting help, include:

* Device model and build number
* Android version
* APatch manager version
* Partition actually flashed (normally `boot`), including any accidental changes to other partitions
* Current slot (`a`/`b`) on A/B devices
* Exact error text and steps already tried

# Bootloader Modification & Temporary Root Solutions

This is a project directory, not an installation guide. For exact device/build checks, running a session, persistence, module limits and failure recovery, use the [temporary-root usage guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md). Bootloader research is listed separately below because it changes a different security layer and is not an equivalent rooting method.

> \[!CAUTION]
> These are device-specific research tools that operate below the OS. A bad bootloader flash or failed exploit run can brick a device. Read the project's current documentation and keep stock firmware and recovery options available before proceeding.

## DirtyFrag and GhostLock Temporary Root {#ghostlock-temporary-root}

| Project family    | Compatibility / status notes                                                            | Source                                                                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| DirtyFrag loaders | Vulnerable kernel plus loader-specific targets; some require a matching KernelSU module | [Project directory and upstream tables](https://github.com/fynks/awesome-temporary-root) ⭐ 268 \| 🐛 0 \| 🌐 JavaScript \| 📅 2026-12-02 |
| GhostLock loaders | Exact device/build or documented kernel profile; updates can invalidate support         | [Project directory and upstream tables](https://github.com/fynks/awesome-temporary-root) ⭐ 268 \| 🐛 0 \| 🌐 JavaScript \| 📅 2026-12-02 |

Use that directory to locate a loader, then verify its **own** target list and releases. A community report or matching Android version alone is not proof of support. Run instructions belong in the [usage guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md).

## Other Temporary-Root Tools

See the loader's current README for requirements, manager/transport and testing status. These differ by project.

* **[Shark](https://github.com/Yunnijian/Shark-Releases) ⭐ 73 | 🐛 10 | 📅 2026-12-02** - Uses Shizuku or Stellar and the distinct [CVE-2026-98260](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/98xxx/CVE-2026-98260.json) ⭐ 3,354 | 🐛 52 | 📅 2026-12-02 POSIX CPU-timer bug to late-load a KernelSU-compatible module for the chosen manager. Check its upstream README for exact supported device and kernel targets.

## Comparison

| Technique                                            | Compatibility basis                                            | Persistence / principal risk                                                                 |
| ---------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Temporary-root loaders (DirtyFrag, GhostLock, Shark) | Exploit-specific device/build/profile and manager requirements | Active root ends on full reboot; persistent data changes and exploit crashes remain possible |
| Bootloader/secure-boot modification (Kaeru, Fenrir)  | Exact boot-chain image and device support                      | Changes can persist across reboots; wrong bootloader changes may brick the device            |
| BootROM/preloader tooling (mtkclient, amonet)        | Exact chipset, device and exploit/transport support            | Flash/read-write operations, not equivalent session-root methods                             |
| LK image utilities (lkpatcher, liblk)                | Supported image format and documented policies                 | Offline parsing/patching support; a patched image is not automatically safe to flash         |
| Samsung KEY2 research                                | Exact target documented by the proof of concept                | Key fusing can be irreversible; not session-only root                                        |

For standard unlocked-bootloader installations, see the [framework comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md).

## Usage and safety reference {#faq}

<span id="does-ghostlock-survive-reboot-or-replace-permanent-root"></span> <span id="can-it-load-root-modules"></span> <span id="which-devices-are-supported"></span> <span id="is-temporary-root-safe"></span> <span id="safety-legal-notes"></span>

Session behavior, module compatibility, persistent changes and recovery are covered once in the [temporary-root guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md). A full reboot ends active root, **not necessarily files or settings changed while rooted**.

## Bootloader modification research (not temporary root)

### MediaTek bootloader / secure-boot modification {#mediatek-bootloader-modification-spoofing-tools}

These tools modify the MediaTek boot chain rather than the boot or init\_boot partition. Kaeru injects code into LK (Little Kernel) to add fastboot commands and change boot-mode key mappings. Fenrir patches `bl2_ext` so the Preloader skips verification on supported devices and can spoof the reported lock state.

* **[Fenrir](https://github.com/R0rt1z2/fenrir) ⚠️ Archived** - Archived proof-of-concept exploit for a secure-boot flaw on the Nothing Phone (2a), CMF Phone 1, and a small set of other MediaTek devices. It patches `bl2_ext` so the Preloader skips verification, breaking the chain of trust from EL3 onward, and can spoof the device's reported lock state. `FOSS` (AGPL-3.0)
* **[Kaeru](https://github.com/R0rt1z2/kaeru) ⭐ 367 | 🐛 28 | 🌐 C | 📅 2026-11-25** - ARMv7 payload that gets arbitrary code execution inside MediaTek LK bootloaders. It can register custom fastboot commands, remap key-combo boot modes, and remove the unlocked-bootloader boot warning. Bootloader-lock spoofing is opt-in, toggled from fastboot. `FOSS` (AGPL-3.0)

<span id="supporting-toolchain"></span>

### BootROM/preloader exploitation and flashing tools

* **[mtkclient](https://github.com/bkerler/mtkclient) ⭐ 1,645 | 🐛 84 | 🌐 Python | 📅 2026-11-25** - MediaTek reverse-engineering and flashing tool for BROM/preloader read-write, partition dumping, and seccfg unlock. Includes the `kamakiri` exploit chain used to get code execution during flashing. `FOSS`
* **[amonet](https://github.com/R0rt1z2/amonet) ⭐ 214 | 🐛 7 | 🌐 C | 📅 2026-09-11** - Older BootROM and LK exploit chain, mainly for Amazon-branded MediaTek devices with locked-down BROM stages that mtkclient alone cannot reach. `FOSS`

### LK image parsing, patching and supporting libraries

These support image analysis and modification; they are not standalone temporary-root loaders.

* **[lkpatcher](https://github.com/R0rt1z2/lkpatcher) ⭐ 425 | 🐛 23 | 🌐 Python | 📅 2026-11-03** - Patches known security policies in an LK image, with partition listing, policy analysis, and JSON-based custom patches. `FOSS`
* **[liblk](https://github.com/R0rt1z2/liblk) ⭐ 53 | 🐛 0 | 🌐 Python | 📅 2026-06-30** - Python library for parsing and rebuilding MediaTek LK images; used by lkpatcher and the Kaeru/Fenrir injectors. `FOSS`

### Samsung Exynos Bootloader Research

These are boot-chain research references, **not temporary-root tools**. Samsung's [November 2026 security bulletin](https://security.samsungmobile.com/securityUpdate.smsb) describes CVE-2026-21155 / SVE-2026-3546 as a bootloader out-of-bounds write requiring physical access and lists a fix in SMR Nov-2026 Release 1.

* **[SVE-2026-3546 S-LK proof of concept](https://github.com/Gabriel2392/SVE-2026-3546) ⭐ 244 | 🐛 9 | 🌐 Rust | 📅 2026-11-14** - Research code for the `s5e8825` platform that fuses Secure Boot KEY2 and flashes re-signed bootloader files; it is not a general Galaxy root method.
* **[CVE-2026-21155 / SVE-2026-3546 writeup](https://github.com/UnsignedChad/CVE-2026-21155-SVE-2026-3546) ⭐ 61 | 🐛 1 | 🌐 Shell | 📅 2026-11-18** - The researcher reports an unsigned partition flash and a boot-logo decoder issue on a Galaxy S25 FE `SM-S731U1`. The reported hardware test is specific to that model.

> \[!CAUTION]
> Fusing a custom Secure Boot key is [irreversible](https://github.com/henr1kas/Exynos#optional-key-fusing) ⭐ 17 | 🐛 0 | 🌐 Python | 📅 2026-11-01 and can leave the device dependent on custom-signed images. Rebooting does not undo it. Wrong images, lost keys or unsupported hardware can prevent recovery; do not downgrade security updates to pursue an exploit.

Verify the exact bootloader version, offsets and stock LK/preloader restore path before boot-chain research. These tools are not substitutes for a temporary-root loader. See [Legal & Safety](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/legal-disclaimer.md).

## Related Resources

* [Awesome Temporary Root](https://awesome-temporary-root.pages.dev/) ([GitHub](https://github.com/fynks/awesome-temporary-root) ⭐ 268 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-02) - maintained device/build sections and practical guidance
* [DirtyFrag and GhostLock temporary-root guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md)
* [Root framework comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md)
* [Bootloader unlocking guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md)
* [Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)

[↑ Back to top](#bootloader-mods-temporary-root)

# Pixel Root Guide

::: danger BEFORE FLASHING
Unlocking erases your data. Back up first and obtain stock firmware for the exact model and build. Verify the Magisk image, target partition, slot and recovery procedure before writing anything. Google publishes [model- and update-specific anti-rollback instructions](https://developers.google.com/android/images); follow them before flashing or switching slots.
:::

This page describes Magisk. Other root methods can require different images; see the [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) and [APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md) guides.

This guide covers bootloader unlocking, official factory images and Magisk on eligible Google Pixel devices.

::: tip QUICK START
**For experienced users:** See [Pixel Flasher](#method-0-pixel-flasher-gui-tool-easiest) for a GUI workflow, or use the manual steps below.
:::

## Quick Navigation

* [Prerequisites](#prerequisites)
* [Device Compatibility](#device-compatibility)
* [Bootloader Unlock](#unlock-bootloader)
* [Root Methods](#root-installation-methods)
  * [Pixel Flasher](#method-0-pixel-flasher-gui-tool-easiest)
  * [Manual Patching](#method-1-manual-boot-image-patching)
  * [Temporary Root](#method-2-temporary-root-test)
* [Post-Root Setup](#post-root-setup)
* [OTA Updates](#ota-updates-with-root)
* [Troubleshooting](#troubleshooting)

**Related Guides:**

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) - Universal rooting concepts
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Detailed unlock guide
* [Magisk Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) - Complete Magisk documentation
* [KernelSU Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) - Alternative root method

***

## Prerequisites

Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) for backups, battery, computer/cable and ADB/Fastboot setup. The requirements below cover this manufacturer's eligibility, firmware and tools.

::: danger DATA WIPE WARNING
Unlocking bootloader **erases everything** on your device. Backup all data first!
:::

### Quick Checklist

**Software Downloads:**

1. **[Magisk APK](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24** - Latest stable
   * **First-generation Pixel / Pixel XL:** a [reported issue](https://github.com/topjohnwu/Magisk/issues/9808) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 describes an oversized image on Pixel XL with v30.7; a commenter reports success with [v30.6](https://github.com/topjohnwu/Magisk/releases/tag/v30.6) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24. Check the discussion and patched image size for your device; do not assume later releases have fixed it.
2. **[Pixel Flasher](https://github.com/badabing2005/PixelFlasher) ⭐ 2,373 | 🐛 2 | 🌐 Python | 📅 2026-11-29** - GUI tool (optional)
3. **[Android Platform Tools](https://developer.android.com/studio/releases/platform-tools)** - ADB/Fastboot
4. **[Google USB Drivers](https://developer.android.com/studio/run/win-usb)** - Windows only

### Enable Developer Options

1. **Settings** → **About phone** → Tap **Build number** 7 times
2. **Settings** → **Developer options** → Enable:
   * ✅ **OEM unlocking** (critical)
   * ✅ **USB debugging**

### Test ADB Connection

```bash
# Connect device via USB, accept debugging prompt
adb devices
# Should show device serial number
```

***

## Device Compatibility

Many Pixel devices can be unlocked and rooted, but carrier policy and the exact variant matter. Confirm OEM unlocking and a recovery path for your device first.

### Incompatible Devices

::: warning CARRIER LOCKS
**Verizon and some carrier-locked models** may have OEM unlocking permanently disabled. Always verify "OEM unlocking" is available in Developer Options before purchasing a device for rooting.
:::

::: tip Rather not unlock at all?
**Root My Pixel** uses the GhostLock kernel bug (CVE-2026-43499) to give supported Pixel devices **temporary, session-only root without unlocking the bootloader** - staged on-device via Shizuku. A full reboot ends active root, though files or settings changed during the session may remain. See [Root Without Unlocking the Bootloader](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md).
:::

### Image Type Quick Reference

| Device                          | Magisk image examples                                                     |
| ------------------------------- | ------------------------------------------------------------------------- |
| Pixel 6, 6 Pro and 6a           | Commonly `boot.img`, including after an Android 13 upgrade.               |
| Pixel 7, 8, 9 and 10 series     | Commonly `init_boot.img`.                                                 |
| Other models or custom firmware | Verify the actual ramdisk image and target partition for the exact build. |

These are examples, not a substitute for checking the firmware and device instructions. Android 13 upgrades do not necessarily change the original partition layout ([AOSP](https://source.android.com/docs/core/architecture/partitions/generic-boot)); see also [PixelFlasher's image-selection notes](https://github.com/badabing2005/PixelFlasher#usage) ⭐ 2,373 | 🐛 2 | 🌐 Python | 📅 2026-11-29. Magisk's Ramdisk field or the mere presence of `init_boot.img` does not by itself identify the right target.

***

## Unlock Bootloader

### Step 1: Enter Fastboot

```bash
adb reboot bootloader
# OR manually: Power off → Hold Volume Down + Power
```

### Step 2: Unlock

::: danger DATA WIPE WARNING
Confirming `fastboot flashing unlock` **permanently erases all user data** via a mandatory factory reset. Back up everything off-device first, and do not run `fastboot flashing unlock_critical` unless a low-level repair procedure for your exact Pixel model explicitly requires it.
:::

```bash
fastboot flashing unlock
```

* Use Volume keys to select **"UNLOCK THE BOOTLOADER"**
* Press Power to confirm
* Device wipes and reboots automatically

::: tip UNLOCK TIME
Process takes 30-60 seconds. Device will show unlocked bootloader warning on every boot (normal).
:::

### Step 3: Re-enable USB Debugging

After setup, re-enable Developer Options and USB Debugging

***

## Root Installation Methods

### Know Your Image Type

Use the [quick reference](#image-type-quick-reference) as a starting point, then confirm the image, partition and slot for the exact model and installed build. See [Magisk's installation instructions](https://topjohnwu.github.io/Magisk/install.html#getting-started) for other layouts, including `vendor_boot` or recovery.

***

### Method 0: Pixel Flasher (GUI Tool) {#method-0-pixel-flasher-gui-tool-easiest}

[PixelFlasher](https://github.com/badabing2005/PixelFlasher) ⭐ 2,373 | 🐛 2 | 🌐 Python | 📅 2026-11-29 is a third-party GUI for processing factory images or full OTAs, patching images and flashing supported Pixels. Follow its [current workflow](https://github.com/badabing2005/PixelFlasher#usage) ⭐ 2,373 | 🐛 2 | 🌐 Python | 📅 2026-11-29:

1. Install Platform Tools and the tool, and connect the device with USB debugging authorized.
2. Select firmware for the exact Pixel model and intended build. Process the package and verify the selected stock image and the image patched on this device.
3. Review the flash mode, slot and all prompts before confirming. Factory-image modes can wipe data; an OTA is not the same operation as flashing one patched image. Root preservation is not guaranteed.
4. After booting, open Magisk and verify the installed status and superuser access.

Keep a separate backup and follow Google's model-specific anti-rollback instructions even when using a GUI.

***

### Method 1: Manual Boot Image Patching

#### Step 1: Get Factory Image

Download the [Google factory image](https://developers.google.com/android/images) for the exact Pixel variant and installed build. Retain the original firmware and a copy of the selected stock image for recovery. Read Google's model- and update-specific anti-rollback notes before continuing.

#### Step 2: Extract Boot Image

Extract the outer factory archive and its inner `image-*.zip`. Select the verified `boot.img` or `init_boot.img` for this device; do not infer the choice solely from Android version. If a newer package has a different layout, use the matching device instructions or the supported package-selection method in Magisk rather than guessing.

#### Step 3: Patch with Magisk

Follow [Magisk image selection and patching](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) using the stock image verified above. Patch on the **same device** that will use it, retain the original, and note the actual output filename for the flash step. Do not use a shared pre-patched image.

#### Step 4: Flash Patched Image

Replace `magisk_patched-EXAMPLE.img` below with the actual output filename. On an A/B device, check the current slot and follow the exact device's slot instructions. Do not flash both slots or switch slots blindly: Google's [factory-image notes](https://developers.google.com/android/images) describe anti-rollback hazards.

```bash
adb pull /sdcard/Download/magisk_patched-EXAMPLE.img .
adb reboot bootloader
fastboot devices
fastboot getvar current-slot
```

On standard A/B devices, unsuffixed `fastboot flash` commands for a slotted partition target the current active slot by default ([AOSP](https://source.android.com/docs/core/ota/ab/ab_implement#kernel-slot-arguments)); `fastboot getvar current-slot` reports the slot selected for the next boot. Note that `boot` and `init_boot` are flashed from the hardware **bootloader** (`adb reboot bootloader`), whereas logical partitions inside `super` use userspace **`fastbootd`** (`adb reboot fastboot`). Use these examples only if the active slot is the intended slot and the image matches its firmware. For a different slot, follow the exact-device procedure instead.

Run **only one** of the following commands, for the verified image and intended slot. If the target is not `boot` or `init_boot`, stop and use the [Magisk guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) and model-specific instructions instead.

If you patched the verified `boot.img`:

```bash
fastboot flash boot magisk_patched-EXAMPLE.img
```

If you patched the verified `init_boot.img`:

```bash
fastboot flash init_boot magisk_patched-EXAMPLE.img
```

```bash
fastboot reboot
```

Open Magisk and complete any requested setup after Android boots.

***

### Method 2: Temporary Root Test

`fastboot boot` requires an unlocked bootloader and support from the exact device. Only use it with a compatible, bootable `boot` image when the device-specific instructions explicitly support the method. An `init_boot` image is not a standalone bootable image. A temporary boot can still fail, and software run during the session can make persistent changes.

If the exact model supports booting the **patched `boot.img`**, use its instructions and actual filename. A successful temporary boot is not a permanent installation; Magisk's Direct Install is an additional write and must also be supported by that device.

This is different from [temporary root without unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md).

***

## Post-Root Setup

### Essential Magisk Configuration

Use the shared [post-root checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), [Magisk configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) and [module safety guidance](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md).

For the first-generation Pixel version exception noted above, consult that release's behavior: older Magisk builds may use interactive root prompts instead of the current explicit grants.

<span id="recommended-modules"></span>

***

## OTA Updates with Root

### Automatic Method (Pixel Flasher)

PixelFlasher supports full OTA and factory-image workflows. Follow its [documentation](https://github.com/badabing2005/PixelFlasher#usage) ⭐ 2,373 | 🐛 2 | 🌐 Python | 📅 2026-11-29, verify the package and flash mode, and review whether it will patch or flash an image. Do not assume root will be preserved or that every mode keeps data.

### Manual Method (Magisk)

For supported A/B Pixel updates, [Magisk's OTA guide](https://topjohnwu.github.io/Magisk/ota.html) describes this order:

1. If the update requires stock images, choose **Uninstall > Restore Images** in Magisk before starting the OTA. Do not reboot. Magisk says this restore is normally unnecessary on Pixel when Google serves a full OTA for modified partitions. If a required stock backup is unavailable, stop and follow an exact-build recovery plan.
2. Apply the system OTA and wait for installation and optimization to finish. **Do not restart yet.**
3. In Magisk, select **Install > Install to Inactive Slot (After OTA)** and wait for it to finish.
4. Return to the system update screen and choose **Restart now**. Verify Magisk after boot.

The OTA may fail if read-only partitions such as `system` or `vendor` were modified. If the method or option is not supported, follow the device's update instructions and patch the new build's image after updating. Root retention is not guaranteed.

***

## Troubleshooting

<details><summary>Common Issues & Fixes</summary>

### OEM Unlocking Greyed Out

Check the model and carrier policy. A reset or waiting period is not a guaranteed unlock; do not flash if the bootloader cannot be unlocked.

### Bootloop After Root

Return to the bootloader using the device's key combination. If the only change was the Magisk image, follow the device-specific recovery instructions to restore the matching stock image to **every affected partition and slot**. Restoring `boot` does not repair an accidental write to `init_boot` or another partition. If the affected slot or images are uncertain, or other partitions were changed, use Google's [factory-image recovery instructions](https://developers.google.com/android/images), including its anti-rollback notes. A full factory restore erases data.

### Play Integrity Fails

Follow the module stack and configuration order in
[Play Integrity and Banking Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md).

### Lost Root After OTA

Check the now-installed build and active slot, obtain the matching stock image, and follow the verified patching steps above. Do not reuse an image patched for the previous build.

</details>

***

## Unroot / Factory Reset

### Remove Root Only

If Android boots and Magisk has the needed backups, use **Uninstall > Complete Uninstall** in the app. **Restore Images** alone is an OTA preparation step, not a complete uninstall. If the app cannot restore the installation, use the exact-build, partition and slot recovery plan above. Removing root does not relock the bootloader or necessarily undo other changes.

### Complete Stock Restore

Google offers the [Android Flash Tool](https://flash.android.com/) and [factory images](https://developers.google.com/android/images). Follow Google's instructions for the exact model, build and anti-rollback state. The factory-image `flash-all` scripts normally erase data; back up first and do not assume that a full firmware flash preserves it. Google's [full OTA instructions](https://developers.google.com/android/ota) are another stock update option, but do not assume an OTA repairs every manually modified partition.

### Relock Bootloader

::: danger RELOCK WARNING
Relocking can erase data and can leave the device unbootable if any required partition, slot or verified-boot state is not compatible stock. Only consider it after a complete stock restore and successful boot, following Google's instructions for the exact device and build. Check Google's anti-rollback notes before changing slots.
:::

***

## Quick Reference

### Essential Links

**Official Google:**

* [Factory Images](https://developers.google.com/android/images)
* [OTA Images](https://developers.google.com/android/ota)
* [Web Flash Tool](https://flash.android.com/)
* [USB Drivers](https://developer.android.com/studio/run/win-usb)

**Tools:**

* [Magisk](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 - Root solution
* [Pixel Flasher](https://github.com/badabing2005/PixelFlasher) ⭐ 2,373 | 🐛 2 | 🌐 Python | 📅 2026-11-29 - GUI rooting tool
* [Platform Tools](https://developer.android.com/studio/releases/platform-tools) - ADB/Fastboot

**Community:**

* [XDA Pixel Forums](https://xdaforums.com/c/google.11976/)
* [r/GooglePixel](https://www.reddit.com/r/GooglePixel/)
* [GrapheneOS](https://grapheneos.org/) - Privacy ROM
* [CalyxOS](https://calyxos.org/) - Privacy ROM

### Command Cheat Sheet

```bash
adb devices                    # Verify an authorized connection
adb reboot bootloader          # Enter the bootloader
fastboot devices               # Verify the fastboot connection
fastboot getvar current-slot   # Check the active slot on an A/B device
```

For flashing, use the conditional commands in [Manual Boot Image Patching](#method-1-manual-boot-image-patching), not a command chosen by Android version alone.

***

## Next Steps

* **Root setup:** **[Post-root configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)**
* **Tools:** **[Apps and modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)**
* **Common tasks:** **[Debloating](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)** · **[Ad blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md)**
* **Optional extensions:** **[LSPosed](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)** · **[Custom ROM installation](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/custom-rom-installation.md)**

::: warning
First-generation Pixel owners should check the [patched-image size issue](https://github.com/topjohnwu/Magisk/issues/9808) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24 and its current status before flashing.
:::

# Samsung Root Guide

::: danger SAMSUNG SAFETY
Follow the [upstream Samsung instructions](https://topjohnwu.github.io/Magisk/install.html#samsung-devices) for the exact model, region and firmware. Unlocking wipes data; the first Magisk installation requires another full wipe and irreversibly trips Knox. Samsung uses Download Mode and a patched AP firmware tar, not the generic fastboot method.

Do not restore individual stock boot-chain partitions as a generic fix: upstream warns this can brick Samsung devices. Use full-firmware recovery instead.
:::

There is no single Samsung rooting procedure. Bootloader availability, chipset, CSC/region, Android version and One UI release determine whether a Galaxy device can be rooted. This guide explains the checks first, then covers Download Mode, Odin AP-file patching and Magisk for models that are actually eligible.

## Quick Navigation

* [Samsung-specific risks](#samsung-rooting-challenges)
* [Model and region compatibility](#device-compatibility)
* [Prerequisites](#prerequisites)
* [Bootloader Unlock](#unlock-bootloader)
* [Root Installation](#root-installation)
* [Troubleshooting](#troubleshooting)

**Related Guides:**

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) - Universal rooting concepts
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Model and region checks
* [Magisk Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) - Complete Magisk documentation
* [Samsung troubleshooting](#troubleshooting) - Odin, Download Mode and root failures

***

## Samsung Rooting Challenges

::: warning BOOTLOADER ELIGIBILITY CHANGES BY MODEL
Samsung does not offer one unlock policy for every Galaxy device. Some international models expose OEM unlocking, while many carrier-branded US/Canadian variants do not. Newer Galaxy generations and One UI releases can change what is available, so verify the exact model number, CSC/region and firmware before updating or attempting to root.

Do not treat a guide for one Galaxy model as proof that another model or region is unlockable.
:::

::: danger Samsung-Specific Risks

* **Knox permanently tripped (0x1)** - **Cannot be reversed**, affects Knox-dependent services such as Samsung Pay and Secure Folder
* **Warranty impact** - A tripped Knox bit is permanent; service and warranty terms depend on region and circumstances
* **Carrier restrictions** - US carrier models (Verizon, AT\&T) often **cannot unlock bootloader**
* **Banking & financial app detection** - Enhanced root detection via **Play Integrity** and **SafetyNet**
* **OTA updates** - After rooting, Magisk upstream directs Samsung users to update through a manually patched firmware package, not the generic OTA method
  :::

::: tip Want temporary root with a locked bootloader?
On specific vulnerable Galaxy builds, **DirtyFrag** or **GhostLock** may provide temporary root without unlocking. Support depends on the exact firmware; a full reboot ends active root but may leave changed files or settings. Knox fuse and service behavior are not guaranteed. See [Root Without Unlocking the Bootloader](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-without-unlocking-bootloader.md) for the current limitations.
:::

***

## Device Compatibility

Samsung rooting is complex and model-dependent. International Exynos devices and some international Snapdragon devices are more likely to expose an unlock path, but the model number and region are decisive.

| Device situation                                 | What to verify before doing anything                                                                     |
| :----------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| International or unlocked model                  | Whether **OEM unlocking** appears and whether the device accepts the Download Mode unlock confirmation.  |
| US or Canadian carrier model                     | Carrier bootloader policy; many variants do not expose an unlock path even when the hardware is similar. |
| New Galaxy generation or current One UI firmware | The exact model, CSC/region and firmware build; do not infer support from an older S or A series guide.  |
| Snapdragon versus Exynos variant                 | The chipset and regional firmware, because rooting instructions and unlock availability can differ.      |

### Incompatible / Restricted Devices

::: warning VERIFY, DO NOT ASSUME
Before unlocking, a missing or unavailable OEM Unlocking option is a stop sign, not a problem to work around with a random Odin file. If the exact model and region cannot be verified as unlockable, do not flash a patched AP file. After a successful unlock, upstream expects the option to exist and be greyed out.
:::

::: warning KNOX CONSEQUENCES (Permanent)

* Knox EFUSE physically burned - **cannot be reversed**
* Knox-backed services such as Samsung Pay and Secure Folder can stop working; restoring firmware does not reset the bit
* Warranty and service eligibility may be affected
* Some banking apps may refuse to run even with root hiding
  :::

**Before attempting:** Check your model's unlockability on [XDA Forums](https://forum.xda-developers.com/) for your specific variant.

***

## Prerequisites

Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) for backups, battery, computer/cable and ADB/Fastboot setup. The requirements below cover this manufacturer's eligibility, firmware and tools.

### Critical Requirements

::: danger BEFORE YOU START
**Knox Will Trip:** Permanently and irreversibly. Think carefully.

**Data Wipe:** Unlocking erases everything. Backup first.

**Warranty:** Unlocking and rooting can affect service and warranty eligibility; check the terms for your region.

**Banking Apps:** May not work even with root hiding.

**US Carrier Models:** Most cannot unlock bootloader at all.
:::

<span id="hardware-requirements"></span>

### Software Requirements

**On Computer:**

1. **Samsung USB Drivers**
   * Download: [Samsung Developers](https://developer.samsung.com/android-usb-driver)
   * Install before connecting device

2. **Odin Flash Tool** (Windows; upstream samloader also supports Linux/macOS)

* Download the stock Odin package from the [XDA Odin thread](https://xdaforums.com/t/patched-odin-3-13-1.3762572/); this guide's AP-patching steps do not require patched Odin.
* The thread warns that packages labeled Odin 3.14.4 are fake. Follow the exact-device instructions for the required version, and do not trust a filename alone.
* Compare the archive's SHA-256 with a hash from an independently trusted source, if available. Scan the archive with up-to-date security software, but do not treat a clean scan as proof of authenticity.
* Patched Odin builds modify behavior and can bypass checks; use one only when device-specific instructions explicitly require it. Extract the archive before running Odin.

3. **Stock Firmware**
   * Upstream recommends [samloader](https://github.com/topjohnwu/samloader-rs) ⭐ 465 | 🐛 5 | 🌐 Rust | 📅 2026-11-26, which downloads Samsung firmware and can also flash supported devices. Community downloaders include [Bifrost](https://github.com/zacharee/Bifrost) ⭐ 1,697 | 🐛 9 | 🌐 Kotlin | 📅 2026-12-01 and [Frija](https://github.com/SlackingVeteran/frija/releases) ⭐ 771 | 🐛 0 | 📅 2026-05-22.
   * Match the exact model, CSC/region and installed build. Keep the complete firmware package for recovery; do not substitute an incompatible or older build.
   * Typical packages contain AP, BL, CP and CSC files.

**On Device:**

1. **Magisk APK**
   * Download: [Magisk GitHub](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24
   * Latest stable version

2. **File Manager**
   * Samsung My Files (pre-installed)
   * Or any from Play Store

### Device Preparation

**Step 1: Verify Model and Build**

Settings > About phone:

* Model number (e.g., SM-G998B, SM-S918U)
* Android version
* Build number
* Service provider software version (which may show CSC codes)

**Step 2: Enable Developer Options**

1. Settings > About phone
2. Tap Software information
3. Tap Build number 7 times
4. Enter PIN/password
5. Developer options now available

**Step 3: Enable Required Settings**

Settings > Developer options:

* **OEM unlocking**: Enable (critical)
* **USB debugging**: Enable

**Step 4: Back up before unlocking**

Use the [universal backup checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md). Samsung's first Magisk install also requires a wipe; keep the matching complete firmware and account recovery details available.

***

## Unlock Bootloader

### Step 1: Verify OEM Unlock Available

Check **Settings > Developer options > OEM unlocking** before attempting to unlock. Availability depends on the model and carrier. A missing or unavailable option is not proof that a factory reset or waiting will fix it. Check the exact variant and [upstream's OEM Lock and KnoxGuard requirements](https://topjohnwu.github.io/Magisk/install.html#requirements) before proceeding.

### Step 2: Enter Download Mode

Use the Download Mode key combination for your exact model. Some devices can also enter it with `adb reboot download` while Android is running and USB debugging is authorized. The key sequence and prompts vary by device.

### Step 3: Unlock Bootloader

Follow [Magisk's Samsung unlock procedure](https://topjohnwu.github.io/Magisk/install.html#unlocking-the-bootloader): enable OEM unlocking, enter Download Mode, and follow the device's unlock confirmation. **Unlocking wipes data.** After the initial setup, connect to the internet, enable Developer options and confirm the OEM unlocking state as upstream describes. If OEM Lock or KnoxGuard does not permit flashing, stop rather than bypassing the restriction.

An FRP or "custom binary blocked" error is not a normal success message. Resolve the exact lock status with Samsung or a trusted model-specific guide before doing anything further.

***

## Root Installation

### Method 1: AP File Patching (Primary Method)

**Step 1: Download matching firmware**

Check the phone's exact model, installed build and CSC/region in its software information. Use [samloader](https://github.com/topjohnwu/samloader-rs) ⭐ 465 | 🐛 5 | 🌐 Rust | 📅 2026-11-26 or another trusted firmware source to obtain the matching package. The AP tar contains multiple firmware images; it is not simply a system image. Keep the original `AP`, `BL`, `CP` and `CSC` files. If a matching build is unavailable, stop rather than patching another build.

**Step 2: Patch AP on the phone**

1. Copy the original `AP_...tar.md5` to the phone and install the official [Magisk APK](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24.
2. In Magisk, select **Install > Patch firmware / image > Select from storage**, then choose the AP tar. If the device has no boot ramdisk, select **Recovery Mode** as described in the [upstream guide](https://topjohnwu.github.io/Magisk/install.html#samsung-devices).
3. Copy the resulting patched tar back with ADB, not MTP, which upstream warns can corrupt large files. Replace the example with the actual filename:

   ```bash
   adb pull /sdcard/Download/magisk_patched-EXAMPLE.tar .
   ```

Patch on the same Samsung device where the firmware will be installed. Do not use a patched file from another device.

**Step 3: Flash the complete set**

Enter Download Mode and follow the [upstream Samsung procedure](https://topjohnwu.github.io/Magisk/install.html#samsung-devices) using samloader, or verified Odin instructions for the exact model. Use the matching original `BL` and `CP`, the **patched `AP`**, and the original **`CSC`**, not `HOME_CSC`, for the first installation. Do not enable repartitioning or flash individual stock boot-chain images as a shortcut.

**Step 4: Mandatory factory reset**

The first Magisk installation requires a full data wipe **in addition to the unlock wipe**, regardless of One UI version. Upstream's first-install procedure uses `CSC` and says to agree to a factory reset if prompted. If manual recovery or specific Odin reboot settings are required for your model, follow its instructions rather than assuming a universal key sequence.

**Step 5: Complete setup and verify**

If Magisk is installed in recovery, use the device-specific [Magisk in Recovery](https://topjohnwu.github.io/Magisk/install.html#magisk-in-recovery) boot sequence to enable it. After Android boots, install/open the app and complete additional setup if prompted. Grant a trusted test app access in Magisk's **Superuser** tab before testing; grant **ADB shell** first if testing with `adb shell su -c id`.

***

### Step 6: Verify Knox Trip

Samsung's [Knox FAQ](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/faq/) describes how to check the warranty bit for different models. A tripped bit is permanent; installing stock firmware does not reset it.

### Method 2: TWRP Recovery (Legacy Devices)

Magisk's [custom recovery method](https://topjohnwu.github.io/Magisk/install.html#custom-recovery) is deprecated and only works when the device has a boot ramdisk. It cannot install or upgrade Magisk when Magisk itself must be installed in recovery. Use it only if a recovery maintainer confirms support for the exact model and build; recovery availability and data decryption vary. Upstream describes renaming the official APK to `.zip`, flashing it and completing the app's direct reinstallation. Otherwise use AP patching above.

***

## Post-Root Setup

### Configure Magisk

Use the shared [post-root checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), [Magisk configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) and [module safety guidance](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md).

### Samsung-Specific Root Hiding

A tripped Knox bit cannot be reset by hiding Magisk or installing a module. Samsung services that rely on Knox can stop working, and banking apps may still refuse access. See [Samsung's Knox FAQ](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/faq/) and the general [Play Integrity guidance](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md).

***

## OTA Handling

Magisk upstream says rooted Samsung devices need manual firmware upgrades rather than OTA updates.

### Samsung updates with Magisk {#unroot-for-ota}

Magisk's [Samsung instructions](https://topjohnwu.github.io/Magisk/install.html#upgrading-the-os) say to update manually after rooting, rather than using the generic A/B OTA workflow:

1. Back up data and obtain the new firmware package for the exact model and CSC/region. Check its compatibility and anti-rollback restrictions.
2. Patch the new package's `AP` tar in Magisk on the same phone and transfer the patched tar to the PC using ADB.
3. Flash the patched `AP` with the matching original `BL` and `CP`. For an **upgrade**, upstream specifies **`HOME_CSC` instead of `CSC`**. Back up first even when using `HOME_CSC`; data preservation is not guaranteed.
4. Follow the model-specific boot/recovery sequence and complete any Magisk setup. Verify root after boot.

### Alternative: Manual Firmware Flash

To return to unrooted stock instead of keeping Magisk, use the full-firmware recovery procedure in [Unroot and Restore](#unroot-and-restore). **Restore Images** is not a complete uninstall and should not be treated as a generic Samsung OTA workaround. Do not downgrade or flash a different regional build without a verified model-specific recovery plan.

***

## Troubleshooting

### Bootloader Issues

**OEM Unlocking Greyed Out**

Before unlocking, verify the model, carrier policy and [OEM Lock / KnoxGuard status](https://topjohnwu.github.io/Magisk/install.html#requirements). After a successful unlock, upstream expects OEM unlocking to exist and be greyed out. Do not assume a reset or waiting period unlocks a restricted device.

**Stuck in Download Mode**

Use the exit or restart key sequence for your exact model. If a flash is in progress, do not disconnect the device. If a flash failed, retain the log and consult model-specific recovery instructions.

### Odin Issues

**Odin Doesn't Detect Device**

Solutions:

1. Reinstall Samsung USB drivers
2. Try different USB port (USB 2.0)
3. Run Odin as Administrator
4. Try different USB cable
5. Reboot computer

**FAIL! Error in Odin**

Common causes:

* Wrong firmware for model
* Corrupted download
* Re-Partition checked (uncheck it)
* Low battery
* Cable disconnected

Solutions:

1. Verify firmware matches model exactly
2. Re-download firmware
3. Uncheck Re-Partition
4. Charge device
5. Use better cable

**Stuck at Samsung Logo**

Stop and check the firmware, unlock and KnoxGuard state. If necessary, follow a verified **full-firmware** recovery procedure for the exact model and CSC; it may wipe data. Do not blindly flash individual stock `boot`, `init_boot`, `recovery` or `vbmeta` images, or wipe cache/metadata as a generic module fix.

### Root Issues

**Magisk Shows N/A**

Verify the firmware and patched AP match the device. If Magisk was installed in recovery, use the required [recovery boot sequence](https://topjohnwu.github.io/Magisk/install.html#magisk-in-recovery). Check the Magisk installation log and the model-specific procedure before attempting another full firmware flash.

**Play Integrity Fails**

Follow the module stack and configuration order in
[Play Integrity and Banking Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md).

Note: Due to Knox trip, some apps may always fail.

**Samsung Apps Detect Root**

A tripped Knox bit is permanent. [Samsung's Knox FAQ](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/faq/) says Knox-dependent services such as Samsung Pay and Secure Folder stop working when it trips. Flashing stock firmware or changing DenyList settings does not reset that bit.

***

## Unroot and Restore

### Remove Root Only

On Samsung, do not use **Restore Images** as a complete uninstall or restore individual stock boot-chain partitions. Upstream warns that individual partition restores can brick the device. If full stock is required, use the complete firmware recovery path below.

### Flash Stock Firmware

Obtain a complete stock firmware package for the exact model, CSC/region and compatible build. Follow a verified full-firmware restore procedure for that device, or contact Samsung support if the correct procedure is unavailable. A full restore can require a factory reset and erase data. Do not assume a downgrade is allowed, and do not relock while any required partition or slot remains modified.

### Knox Status

::: danger KNOX CANNOT BE RESET
Once Knox trips to 0x1, it is permanent. Flashing stock firmware does NOT reset Knox counter. The efuse is physically blown.
:::

***

## Community Resources

**Samsung Firmware & Flashing Tools:**

* **[Frija](https://github.com/SlackingVeteran/frija) ⭐ 771 | 🐛 0 | 📅 2026-05-22** and **[SamFrew](https://samfrew.com/)** - Windows downloader and community firmware archive
* **[samloader-rs](https://github.com/topjohnwu/samloader-rs) ⭐ 465 | 🐛 5 | 🌐 Rust | 📅 2026-11-26** and **[Bifrost](https://github.com/zacharee/SamloaderKotlin) ⭐ 1,697 | 🐛 9 | 🌐 Kotlin | 📅 2026-12-01** - Open-source Samsung firmware downloaders
* **[Heimdall (Grimler fork)](https://git.sr.ht/~grimler/Heimdall)** - Maintained open-source Linux/macOS Samsung flashing utility
* **[Odin4 CLI & Patched Odin threads](https://xdaforums.com/t/patched-odin-3-13-1.3762572/)** - Community reference for Odin packages; choose the build verified for your model
* **[Samsung Developers](https://developer.samsung.com/)** and **[Samsung Smart Switch](https://www.samsung.com/us/support/owners/app/smart-switch)** - Official USB drivers and backup software

**Community Forums:**

* **[Samsung XDA Forums](https://xdaforums.com/c/samsung.11975/)** - Device-specific development
* **[One UI Mods Community](https://t.me/oneuimods)** - Samsung customization
* **[r/Samsung](https://www.reddit.com/r/samsung/)** - Device discussions

**Custom ROM Resources:**

* [LineageOS](https://lineageos.org/) - Official builds
* [XDA ROM Development](https://forum.xda-developers.com/) - Custom ROMs

### Getting Help

**When asking for help, provide:**

* Exact model number (SM-XXXXX)
* Region/CSC code
* Current firmware version
* One UI version
* Exact error messages
* Odin log if applicable
* Steps already attempted

***

## Next Steps

* **Root setup:** **[Post-root configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)**
* **Tools:** **[Apps and modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)**
* **Common tasks:** **[Debloating](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)** · **[Ad blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md)**
* **Optional extensions:** **[LSPosed](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)** · **[Custom ROM installation](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/custom-rom-installation.md)**

# Xiaomi Root Guide

::: danger BEFORE FLASHING
Unlocking wipes data. Back up first, obtain the exact model/region/build firmware and verify its anti-rollback restrictions. Identify the Magisk image, target partition, slot and recovery method from device-specific instructions; do not choose them from Android version alone. Never relock a modified device or use a relocking flash option as a recovery shortcut.
:::

These steps use Magisk. [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) and [APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md) have different requirements.

This page focuses on Xiaomi/Redmi/POCO specifics (Mi Unlock, ARB, HyperOS, payload extraction). For universal prep and Magisk steps, see: [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md), and [Magisk Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md).

## Essential Resources

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) - Universal rooting principles and safety
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - General bootloader concepts
* [Custom Recovery](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-install-custom-recovery.md) - TWRP installation guide
* [FAQ & Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md) - Solutions for common issues

## Xiaomi Rooting Complexity

Xiaomi is among the strictest OEMs for unlocking/root.

* Mi Account required and waiting period enforced
* Verification steps change by region/firmware and over time
* Xiaomi removed the bootloader-unlock application entry from Mi Community (reported December 2025); confirm the current application path for your region and model before relying on it
* HyperOS tightened unlock rules (especially CN models)
* MIUI/HyperOS employ strong AVB 2.0, dynamic partitions, and anti-rollback
* Play Integrity replaces SafetyNet; root-hiding needs extra steps

## Critical Warnings

::: danger Xiaomi-Specific Risks

* Mi Account/device restrictions are possible (account/device can be flagged)
* Warranty may be void in many regions after unlocking
* Xiaomi Wallet/Mi Pay and some regional services may be disabled
* OTA and system updates get trickier when rooted (though not impossible)
* Anti-rollback (ARB) protection: flashing images from lower ARB-index builds can brick
* Widevine may drop from L1 to L3 on some models after unlocking (affects HD streaming)
  :::

## Device Compatibility

Most Xiaomi/Redmi/POCO devices with unlockable bootloaders can be rooted. Check [XDA Forums](https://forum.xda-developers.com/) for your specific model's status.

### Incompatible / Restricted Devices

* **CN (China) variants:** Strictest rules; many models are not unlockable via official means
* **Carrier/Enterprise/Education SKUs:** Often locked down or not supported
* **India variants:** Extra verification checks; sometimes longer waiting timers
* **Newer HyperOS devices:** May require additional eligibility checks beyond the standard waiting period

## Prerequisites & Setup

Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) for backups, battery, computer/cable and ADB/Fastboot setup. The requirements below cover this manufacturer's eligibility, firmware and tools.

### Mi Account Preparation

1. [Create](https://global.account.xiaomi.com/fe/service/register?_locale=en&_uRegion=ZA)/prepare a dedicated Mi Account (avoid changing password mid-process).
2. Insert an active SIM (keep it inserted until unlocked).
3. Bind Mi Account on the phone and wait for the timer.
4. Verify your phone number via SMS, and enable Find Device in Mi Cloud.
5. Keep mobile data available on the phone for binding; Mi Unlock on PC must have internet.

Note on waiting time: Xiaomi’s timer is variable now. Users report 72h, 168h (7 days), and up to 360–720h on some regions/devices. The exact value is server-assigned.

### Required Tools

1. Magisk APK (latest stable): <https://github.com/topjohnwu/Magisk/releases> ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24
2. Mi Unlock Tool (Windows-only): <https://www.miui.com/unlock/index_en.html>
3. Stock Firmware for your exact model/build:
   * Xiaomi Firmware Updater: <https://xmfirmwareupdater.com/>
   * Official MIUI/HyperOS Downloads: <https://c.mi.com/global/miuidownload/index>
4. USB Drivers:
   * [Google USB Driver](https://developer.android.com/studio/run/win-usb) or Xiaomi USB drivers; avoid outdated Mi PC Suite (“Mi Assistant”) unless specifically needed.

Optional but recommended:

* Payload extraction tools:
  * payload-dumper-go: <https://github.com/ssut/payload-dumper-go> ⭐ 3,654 | 🐛 1 | 🌐 Go | 📅 2026-09-23
  * payload-dumper-ng: <https://github.com/vm03/payload_dumper> ⭐ 1,803 | 🐛 28 | 🌐 Python | 📅 2025-04-18

### Device Preparation

1. **Enable Developer Options:**
   * Settings → About phone → tap MIUI/HyperOS version 7 times
   * Developer Options: enable USB debugging; enable OEM unlocking (if available)
2. **Bind Mi Account:**
   * Settings → Mi Account: sign in
   * Developer options → Mi Unlock Status → Bind
   * Keep SIM inserted and mobile data available; don’t factory reset while waiting
3. **Back up data:**
   * Mi Cloud/local; copy files to PC as unlocking wipes data
   * Note IMEI/serial; consider EFS/persist backup once unlocked and rooted
4. **Charge to 70%+** and use a high-quality USB cable on a USB 2.0/3.0 port

### Connection Verification

```bash
adb devices
adb reboot bootloader
fastboot devices
fastboot getvar product
fastboot getvar current-slot
```

## Bootloader Unlocking Process

### Step 1: Account Bind + Waiting Period

* Bind Mi Account under Developer options → Mi Unlock Status.
* Wait the server-assigned duration (commonly 72–168h; sometimes longer).
* Keep SIM and the same Mi Account signed in. Avoid resets/logouts/password changes.

### Step 2: Mi Unlock Tool Setup

* Use Windows, run the tool as Administrator.
* Sign in with the same Mi Account bound on device.
* Ensure the PC has stable internet (some users succeed more reliably without VPN/proxy).

### Step 3: Enter Fastboot Mode

* adb reboot bootloader
* Or: power off → hold Volume Down + Power

### Step 4: Unlock with Mi Unlock Tool

::: danger DATA WIPE WARNING
Unlocking via Mi Unlock Tool **erases all user data** on the phone. Ensure your off-device backup is complete before clicking **Unlock**.
:::

1. Connect device in fastboot mode.
2. Click “Unlock” → confirm prompts.
3. If timer not finished, you’ll see the remaining time; otherwise it proceeds.
4. Unlocking wipes the device. After completion, the bootloader is unlocked.

Verify:

```bash
fastboot oem device-info
# Expect: (bootloader) Device unlocked: true
```

::: warning UNOFFICIAL UNLOCK METHODS
Community bypasses are not guaranteed to work and can carry account or device risks. See the [caveats below](#alternative-bypass-methods-community-use-at-your-own-risk); do not assume they override device eligibility.
:::

### Troubleshooting Unlock Issues

For Mi Unlock error codes (`10008`, `86006`, `86012`), unbound-account errors, USB 2.0 vs USB 3.0 Ryzen port issues, and driver checks, see [Mi Unlock Tool Issues](#mi-unlock-tool-issues) below.

## Root Installation Methods

Magisk patches the image containing the relevant ramdisk, which may be `boot.img`, `init_boot.img`, `vendor_boot.img`, or recovery depending on the device. A filename in a ROM, Android version, `fastboot getvar` output or Magisk's Ramdisk field alone does not establish the correct target. [Magisk upstream](https://topjohnwu.github.io/Magisk/install.html#getting-started) notes exceptions on some Xiaomi devices. Confirm the image and slot for the exact model and build before proceeding.

### Method A: Patch-and-Flash (Recommended)

#### Step 1: Get the correct image(s)

1. For a supported full payload, [payload-dumper-go](https://github.com/ssut/payload-dumper-go#usage) ⭐ 3,654 | 🐛 1 | 🌐 Go | 📅 2026-09-23 can extract images. An incremental OTA may require its exact base images and the extractor's `-old` option; it is not interchangeable with a full package.
2. Download stock firmware matching the exact model, region and installed build. A Fastboot ROM may include images directly; some recovery or OTA packages contain `payload.bin`.
3. Verify the image, partition and intended slot in a trusted guide for the exact device and firmware. Keep an independent copy of the unpatched image and full firmware. Check anti-rollback restrictions; do not downgrade just because a flash package exists.

#### Step 2: Patch with Magisk (see [Magisk Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md))

Follow [Magisk image selection and patching](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) using the stock image verified above. Patch on the **same device** that will use it, retain the original, and note the actual output filename for the flash step. Never flash a pre-patched image from another device. Pull the output, replacing the example with its actual name:

```bash
adb pull /sdcard/Download/magisk_patched-EXAMPLE.img .
```

#### Step 3: Flash the verified image {#step-3-safer-first-boot-then-permanent-install}

Reboot to the bootloader with `adb reboot bootloader`. On an A/B device, check the active slot with `fastboot getvar current-slot` and follow the verified device instructions for the intended slot. Do not assume both slots contain the same firmware or flash both blindly.

On standard A/B devices, unsuffixed `fastboot flash` commands for a slotted partition target the current active slot by default ([AOSP](https://source.android.com/docs/core/ota/ab/ab_implement#kernel-slot-arguments)); `fastboot getvar current-slot` reports the slot selected for the next boot. Use these examples only if that is the intended slot and the image matches its firmware. For a different slot, follow the exact-device procedure instead.

Run **only one** command matching the verified image and partition, replacing the example filename:

If you patched the verified `boot.img`:

```bash
fastboot flash boot magisk_patched-EXAMPLE.img
```

If you patched the verified `init_boot.img`:

```bash
fastboot flash init_boot magisk_patched-EXAMPLE.img
```

For `vendor_boot` or recovery, follow the [Magisk guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) and the exact-device instructions instead. A recovery-based installation requires its recovery boot sequence to enable Magisk. For the `boot` or `init_boot` examples above, reboot with `fastboot reboot` and complete any Magisk setup prompt.

A temporary `fastboot boot` followed by Direct Install is an option **only** when the exact device supports it and the image is a compatible bootable `boot.img`. It is not a universal safety test; `init_boot.img` is not a standalone bootable image. Direct Install writes to the device. Keep Magisk's verified-boot and encryption defaults unless a reliable device-specific procedure explains otherwise.

### Method B: Custom Recovery + Magisk

#### Step 1: Use a compatible recovery {#step-1-boot-a-recovery-image-don-t-flash-yet}

Recovery layouts and installation methods differ. Use a recovery maintainer's instructions for the exact model, firmware and slot; do not assume `fastboot boot recovery.img` or a dedicated recovery partition is supported. Recovery may be unable to decrypt `/data`, so maintain an independent backup.

#### Step 2: Install Magisk from recovery

Magisk's [recovery installation](https://topjohnwu.github.io/Magisk/install.html#custom-recovery) is deprecated and requires a boot ramdisk. It cannot install or update Magisk when Magisk itself must be installed in recovery. If the exact recovery supports the method, upstream describes renaming the official APK to `.zip`, flashing it, then completing the app's direct reinstallation. Otherwise use the verified image-patching method.

### Current Bootloader Restrictions

* Newer HyperOS devices (late-2023/2024+) can require additional “eligibility” checks. CN models are the most restricted.
* Waiting times vary; some users see 72h, others 168h, and some much longer.
* Community “bypass” scripts/apps may work temporarily and may be patched by Xiaomi later. Use at your own risk.

## Xiaomi-Specific Optimizations

### MIUI/HyperOS Debloating (Caution)

* Prefer disabling via ADB/app ops instead of uninstalling system apps:
  * Use adb shell pm disable-user --user 0 PACKAGE
* Commonly disabled (verify on your build): Mi Browser, Mi Video, Mi Music, Feedback, Analytics, Scanner (if unused), Mi Roaming, Mi Mover, Facebook stubs, Partner apps.
* **Don’t touch core packages:**
  * com.android.systemui
  * com.miui.home
  * com.miui.system
  * com.miui.securitycenter
  * Anything containing “telephony”, “ims”, “provision”, “overlay”, “updater” unless you know the impact.

## Troubleshooting Guide

### Mi Unlock Tool Issues

Check device state:

```bash
fastboot oem device-info
```

Common errors:

* “Device is locked” (unexpected):
  * Ensure final “Unlock” pass was completed (after waiting time).
  * Retry Mi Unlock; switch cable/USB port.
* “Couldn’t verify device” / error codes 10008/86006/86012:
  * Same Mi Account on device and PC; mobile data ON during binding
  * Enable Find Device; verify phone number in Mi Account
  * Different PC/time/network; some report success with VPN to SG/HK/DE
* “Current account is not bound to this device”:
  * Rebind in Developer options → Mi Unlock Status; remain signed in
* Driver/link issues:
  * Reinstall Google USB driver or Xiaomi driver
  * In Device Manager, ensure “Android Bootloader Interface” appears in fastboot

ADB issues:

```bash
adb kill-server
adb start-server
adb devices
```

### MIUI/HyperOS Specific Issues

**Bootloop or accidental system app removal:**

* Check exactly which partitions and slots were modified. Restore the correct stock image to every affected partition and slot using the model-specific procedure; restoring `boot` alone will not repair a different partition or an uninstalled system app.
* For broader changes, use a verified full-firmware recovery method for the exact model, region, build and anti-rollback state. A community [Xiaomi flashing guide](https://new.c.mi.com/global/post/110686) describes Mi Flash's **clean all** option for supported models, which wipes data. Do not select **clean all and lock** as a generic recovery step. Contact Xiaomi support if the correct package or method is unclear.
* To remove Magisk on a booting device, **Uninstall > Complete Uninstall** is distinct from **Restore Images**. Full stock restoration may still be necessary for other modifications.

**Battery/killing apps:**

* Disable MIUI battery optimization for root-dependent apps
* Allow autostart; set background activity to “No limits”
* Consider modules/apps that tame background killing (varies per build)

**Play Integrity (SafetyNet replacement):**

* A DenyList or module does not guarantee device integrity or app compatibility.
* See [Play Integrity and Banking Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) for current limitations.

## Success Verification

### Root Access Confirmation

* Open Magisk → should show “Installed” with current version
* Grant **ADB shell** in Magisk's Superuser tab first; then `adb shell su -c id` should report `uid=0(root)`. Revoke the shell grant when no longer needed.
* Optional: install a root checker app

## Staying Updated

### OTA Update Management (HyperOS/MIUI on unlocked and rooted)

OTA availability and root retention vary by model and build. [Magisk's A/B OTA workflow](https://topjohnwu.github.io/Magisk/ota.html) was tested on Pixel, so use it on Xiaomi only if your exact device and update method support it:

1. If the OTA requires stock images, select **Uninstall > Restore Images** in Magisk before applying the update. Do not reboot. If the required backup is unavailable, stop and use a verified exact-device update or recovery procedure.
2. Apply the system OTA and let installation finish. **Do not restart yet.** Modified read-only partitions can cause verification to fail.
3. Select **Install > Install to Inactive Slot (After OTA)** in Magisk and wait for it to finish.
4. Return to the system update screen and choose **Restart now**. Verify root after boot.

If the device is not A/B, the option is unavailable, or the OTA fails, do not assume a dirty flash will fix it. Follow the device-specific stock update or full-firmware recovery instructions, then patch an image from the new installed build if desired. Do not select a flash option that relocks the bootloader.

### Custom ROM Alternatives

* **Xiaomi.eu**, LineageOS, PixelOS, EvolutionX, and crDroid builds
* Read your device’s XDA thread for firmware prerequisites (modem/vendor), dynamic/super partition flash instructions, and AVB/vbmeta notes
* Use fastbootd only when the ROM maintainer's exact-device instructions require it; do not switch modes as a generic fix for a failed flash.

***

::: tip Xiaomi Root Success Tips

* Be patient with the unlock timer; don’t constantly rebind or reset
* Use mobile data for account binding; keep SIM inserted
* Always patch and flash images that match your exact build and ARB index
* Verify the actual ramdisk image, target partition and slot for the exact firmware
* Use temporary boot and Direct Install only when supported for that device and image
* Keep AVB/verity defaults unless a verified device-specific procedure explains a change and its risks
  :::

***

## Advanced Tips & Methods

### Alternative Bypass Methods (Community, use at your own risk)

::: warning SECURITY & ACCOUNT CAUTION
Xiaomi patches server-side binding checks regularly. Never install unverified modified `Settings.apk` binaries from third-party chat channels, as `Settings` runs with privileged system access. Using unofficial scripts can also violate Xiaomi's Terms of Service and flag your Xiaomi Account.
:::

* **Historical HyperOS binding scripts:** Projects such as [mrzzoxo/HyperOS-BootLoader-Bypass](https://github.com/mrzzoxo/HyperOS-BootLoader-Bypass) ⚠️ Archived (archived in January 2024) targeted early HyperOS 1.0 account-binding checks on non-CN devices and are patched on current HyperOS 2.x/3.x firmware.
* **Community status threads:** Check current model-specific reports on [XDA's HyperOS Bootloader Unlock discussion](https://xdaforums.com/t/how-to-unlock-bootloader-on-xiaomi-hyperos-all-devices-except-cn.4654009/) rather than running outdated scripts blindly.

### Troubleshooting Specific Devices

For an unsupported or restricted device, check the exact model and region with Xiaomi or a trusted device-specific source. Do not downgrade firmware or use an older unlock tool as a generic workaround; anti-rollback and eligibility restrictions can make that unsafe.

**CN ROM devices (Mainland China hardware):**

* Official bootloader unlocking outside mainland China is heavily restricted under Xiaomi's HyperOS policy (requiring verified mainland identity and high Xiaomi Community account level)
* Cross-flashing Global ROM onto locked CN hardware will fail verification and can brick the device
* Paid third-party EDL unlock services carry severe security, scam, and brick risks and are not recommended

***

## Additional Resources

### Official Links

* [Mi Unlock Tool](https://en.miui.com/unlock/)
* [Xiaomi Community](https://new.c.mi.com/global/)
* [HyperOS / MIUI Official ROM Downloads](https://c.mi.com/global/miuidownload/index)
* [Xiaomi Global Support](https://www.mi.com/global/support/)

### Community Resources

* [XDA Xiaomi Forums](https://xdaforums.com/c/xiaomi.12005/)
* [xiaomi.eu](https://xiaomi.eu/)
* [XM Firmware Updater](https://xmfirmwareupdater.com/)
* [r/Xiaomi](https://reddit.com/r/Xiaomi)
* [HyperOS / MIUI Updates Tracker (Telegram)](https://t.me/MIUIUpdatesTracker)

***

## Final Disclaimer

By following this guide, you acknowledge:

* Warranty may be void in your region after unlocking
* Banking/DRM apps may fail without additional Play Integrity mitigation
* Root increases attack surface; only grant su to trusted apps
* You may violate Xiaomi’s ToS; account/device restrictions are possible
* ARB and partition mistakes can brick the device
* Proceed entirely at your own risk; this is for educational purposes only

Need more help? See our [FAQ section](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs.md) or the [main rooting guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) for deeper troubleshooting and advanced techniques.

# OnePlus Root Guide

::: danger BEFORE FLASHING
Unlocking erases data. Back up and obtain stock firmware for the exact model, region and installed build. Verify the Magisk image, target partition, slot and recovery method before writing anything. Do not disable verified boot or relock a modified device as a generic fix.
:::

These steps use Magisk. See the [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) or [APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md) guide for their different requirements.

This guide covers Magisk on eligible OnePlus devices running OxygenOS or ColorOS. Unlocking and recovery vary by model, firmware and carrier.

## Quick Navigation

* [Device Compatibility](#device-compatibility)
* [Prerequisites](#prerequisites)
* [Bootloader Unlock](#unlock-bootloader)
* [Root Installation](#root-installation)
* [Troubleshooting](#troubleshooting)

**Related Guides:**

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) - Universal rooting concepts
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Detailed unlock guide
* [Magisk Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) - Complete Magisk documentation

***

## Prerequisites

Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) for backups, battery, computer/cable and ADB/Fastboot setup. The requirements below cover this manufacturer's eligibility, firmware and tools.

### Critical Requirements

::: danger BEFORE YOU START
**Data Wipe:** Unlocking bootloader erases everything including internal storage.

**Backup Everything:** Photos, contacts, messages, app data, authenticator codes.

**Carrier Variants:** Some require an unlock token or additional eligibility checks; verify the exact model.

**OEM Unlocking:** Must be available in Developer Options. Some T-Mobile models cannot unlock.
:::

### Device Compatibility

Most OnePlus devices with unlockable bootloaders can be rooted. Check [XDA Forums](https://forum.xda-developers.com/c/oneplus.11993/) for your specific model.

::: warning INCOMPATIBLE DEVICES

* **T-Mobile and some carrier-branded models** may have permanently locked bootloaders
* **Chinese-market models** running ColorOS may have additional restrictions
  :::

::: danger BUILD-SPECIFIC ANTI-ROLLBACK FUSE
Avoid ColorOS/OxygenOS builds whose version ends in `.500`, `.501` or `.503`: reports from January 2026 say installing custom images on these builds trips a hardware anti-rollback fuse that permanently blocks downgrades and most unbricking methods. Verify your exact build number in Settings before unlocking or flashing, and check your device forum for the current status of this restriction.
:::

::: tip Locked bootloader? Temporary root exists
On specific OnePlus, OPPO and realme builds, **ghostlock-oneplus** uses GhostLock (CVE-2026-43499) for session-only root without unlocking the bootloader. A full reboot clears active root, but files and settings changed during the session may remain. Other tools use different exploits and target lists; check the exact model and kernel in the loader's own documentation and the sister project's [OnePlus, OPPO and Realme section](https://awesome-temporary-root.pages.dev/guide/#oneplus-oppo-and-realme).
:::

<span id="hardware-requirements"></span>

### Software Requirements

**On Computer:**

1. **OnePlus USB Drivers** (Windows)
   * Usually auto-install with ADB
   * Or download from OnePlus site

2. **Stock Firmware** (for recovery)
   * [Oxygen Updater](https://github.com/oxygen-updater/os-updater) ⭐ 775 | 🐛 6 | 🌐 Kotlin | 📅 2026-10-27 is a third-party update downloader. Its offered package may not match the installed build; verify it before use.
   * Obtain the exact model, region and installed build, with a verified device-specific restore procedure.
   * Check [OnePlus Support](https://www.oneplus.com/support) or a trusted model-specific community source when the required package is unavailable.

**On Device:**

1. **Magisk APK**
   * Download: [Magisk GitHub](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24
   * Latest stable version

::: tip Alternative Root Methods
**KernelSU** is an alternative when the exact OnePlus model and kernel are supported. It offers per-app root authorization, but neither framework guarantees Play Integrity. See the [KernelSU Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md).
:::

2. **File Manager**
   * OxygenOS Files app
   * Or any from Play Store

### Device Preparation

**Step 1: Enable Developer Options**

1. Settings > About device
2. Tap "Build number" 7 times
3. Enter PIN/password
4. "Developer options unlocked" appears

**Step 2: Enable Required Settings**

Settings > System > Developer options:

* **OEM unlocking**: Enable (critical)
* **USB debugging**: Enable
* **Advanced reboot**: Enable (optional)

**Step 3: Verify ADB Connection**

```bash
adb devices
# Accept USB debugging prompt on device
# Should show device with "device" status
```

***

## Unlock Bootloader

Confirm the unlock procedure for your exact model and carrier before proceeding.

### Step 1: Enter Fastboot Mode

**Method 1: ADB Command**

```bash
adb reboot bootloader
```

**Method 2: Hardware Keys**

Use the bootloader key combination documented for your exact model. For example, LineageOS documents Volume Up + Power for the [OnePlus 3T](https://wiki.lineageos.org/devices/oneplus3/install/variant2/); other models can differ.

### Step 2: Verify Fastboot Connection

```bash
fastboot devices
# Should show device serial number
```

### Step 3: Unlock Bootloader

::: danger DATA WIPE WARNING
Unlocking the bootloader **erases all user data** on the phone. Back up everything off-device before running the unlock command.
:::

Use the command and any unlock-token procedure documented for your exact model and carrier. OnePlus's [carrier unlock instructions](https://service.oneplus.com/hk_en/search/search-detail?id=op588) show that `fastboot flashing unlock` (modern models) and `fastboot oem unlock` (legacy models) apply to different generations; do not try them interchangeably. Confirm the prompt on the device.

### Step 4: Verify Unlock Status

After automatic factory reset:

```bash
adb reboot bootloader
fastboot getvar unlocked
# Should return: yes
```

Or check on device boot:

* "The bootloader is unlocked" warning (normal)

***

## Root Installation

### Determine Correct Image

The target is not determined by OnePlus generation, the running Android version, the presence of an `init_boot.img` file or Magisk's Ramdisk field alone. Depending on the exact model and firmware, Magisk may patch `boot`, `init_boot`, `vendor_boot` or recovery. See [Magisk's image-selection guidance](https://topjohnwu.github.io/Magisk/install.html#getting-started) and verify the model-specific partition and slot before proceeding.

Keep Magisk's AVB/verity and encryption defaults unless a reliable exact-device procedure explains a change and its risks. Do not disable `vbmeta` verification as a generic rooting or recovery step.

***

### Method 1: Boot Image Patching (Recommended)

**Step 1: Obtain stock firmware**

Download firmware for the exact device, region and **installed build**. [Oxygen Updater](https://github.com/oxygen-updater/os-updater) ⭐ 775 | 🐛 6 | 🌐 Kotlin | 📅 2026-10-27 is a third-party source of update packages; check that its available package matches, rather than assuming an offered update is the current firmware. If the required build is unavailable, stop and seek a trusted model-specific source.

**Step 2: Extract and verify the image**

Some full update packages contain `payload.bin`. The [payload-dumper-go](https://github.com/ssut/payload-dumper-go#usage) ⭐ 3,654 | 🐛 1 | 🌐 Go | 📅 2026-09-23 utility can extract supported payloads:

```bash
payload-dumper-go -o extracted payload.bin
```

Incremental OTAs may require the exact base images and the extractor's `-old` option. Verify which extracted image contains the target ramdisk for the exact build, and keep the original firmware and stock image for recovery.

**Step 3: Patch on the device**

Follow [Magisk image selection and patching](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) using the stock image verified above. Patch on the **same device** that will use it, retain the original, and note the actual output filename for the flash step. Do not use a shared pre-patched image.

**Step 4: Flash the patched image**

Replace the example filename with the actual Magisk output. On A/B devices, check the current slot and follow the exact model's instructions for the intended slot. Do not flash both slots or switch slots blindly.

```bash
adb pull /sdcard/Download/magisk_patched-EXAMPLE.img .
adb reboot bootloader
fastboot devices
```

On standard A/B devices, unsuffixed `fastboot flash` commands for a slotted partition target the current active slot by default ([AOSP](https://source.android.com/docs/core/ota/ab/ab_implement#kernel-slot-arguments)); `fastboot getvar current-slot` reports the slot selected for the next boot. Use these examples only if that is the intended slot and the image matches its firmware. For a different slot, follow the exact-device procedure instead.

Run **only one** command matching the verified original image and target partition:

If you patched the verified `boot.img`:

```bash
fastboot flash boot magisk_patched-EXAMPLE.img
```

If you patched the verified `init_boot.img`:

```bash
fastboot flash init_boot magisk_patched-EXAMPLE.img
```

For `vendor_boot` or recovery, follow the [Magisk guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) and the exact-device instructions instead. A recovery-based installation requires its recovery boot sequence to enable Magisk. For the `boot` or `init_boot` examples above, reboot with `fastboot reboot` and complete any Magisk setup prompt.

**Step 5: Verify root**

Confirm the Magisk card reports an installed version. Grant a trusted app access in **Superuser** before testing; for `adb shell su -c id`, first grant **ADB shell** and revoke that grant afterward if not needed.

***

### Method 2: TWRP Recovery (Older Devices)

Magisk's [custom-recovery installation](https://topjohnwu.github.io/Magisk/install.html#custom-recovery) is deprecated and requires a boot ramdisk. It cannot install or upgrade Magisk when Magisk itself must be installed in recovery. Confirm that the [TWRP build](https://twrp.me/Devices/OnePlus/) and its installation method support the exact model and firmware; a recovery may not decrypt `/data`.

For a supported legacy device, upstream describes renaming the official Magisk APK to `.zip`, installing it in recovery and completing the app's direct reinstallation. Do not assume `fastboot boot twrp.img` or a separate recovery partition works across OnePlus models.

***

## Post-Root Setup

### Configure Magisk

Use the shared [post-root checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), [Magisk configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) and [module safety guidance](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md).

### OxygenOS/ColorOS Optimization

**Battery Optimization:**

1. Settings > Battery > Battery optimization
2. Find Magisk and root apps
3. Set to "Don't optimize"

**Autostart Permission:**

1. Settings > Apps > Manage apps
2. Magisk and root apps
3. Enable "Autostart"

**Background Restrictions:**

1. Settings > Apps > Manage apps
2. Magisk and root apps
3. Disable "Restrict background activity"

***

## OTA Handling

### For supported A/B devices {#for-a-b-devices-all-modern-oneplus}

[Magisk's A/B OTA instructions](https://topjohnwu.github.io/Magisk/ota.html) were tested on Pixel; OnePlus procedures vary. Use the following only when the exact device and update method support it:

1. If stock images are required, choose **Uninstall > Restore Images** in Magisk before applying the OTA. Do not reboot. If the necessary backup is unavailable, stop and use a verified exact-device update or recovery method.
2. Apply the OTA and wait for installation to finish. **Do not restart yet.** Modified read-only partitions may cause verification to fail.
3. In Magisk choose **Install > Install to Inactive Slot (After OTA)** and wait for completion.
4. Return to the system update screen and select **Restart now**. Verify root after boot.

If the option is unavailable or the update fails, follow the device-specific stock update instructions, then patch an image from the new build if desired. Root preservation is not guaranteed.

***

## Troubleshooting

<details><summary>Click to expand troubleshooting tips</summary>

### Bootloader Issues

**"OEM Unlocking" Greyed Out**

Check the exact model and carrier eligibility. Some carrier variants require a token or other authorization. A factory reset or waiting period is not a guaranteed fix; contact OnePlus or the carrier if eligibility is unclear.

**Fastboot Not Detecting**

Solutions:

* Update Platform Tools
* Try USB 2.0 port
* Different USB cable
* Reinstall drivers (Windows)
* Try different computer

### Installation Issues

**Magisk Shows "N/A"**

Verify the exact firmware, selected image, partition and slot against the device-specific instructions. If Magisk was installed in recovery, use its required boot sequence. Do not choose a different image solely from Android version or reflash blindly.

**Device Bootloop**

If only the Magisk image was changed, restore the matching stock image to every affected partition and slot using the exact-device recovery procedure. Restoring `boot` alone does not fix a mistaken write to `init_boot` or another partition. For wider changes or uncertain slot contents, use a verified full-firmware recovery method or contact [OnePlus Support](https://www.oneplus.com/support). It may wipe data. Do not change slots or downgrade blindly.

### Root Access Issues

**Apps Not Getting Root**

Check that Magisk reports installed, then explicitly grant the trusted app in **Superuser** before it requests `su`. If testing with ADB, grant **ADB shell** first. Revoke access when it is no longer needed. Check the install log and exact-device instructions before reinstalling.

**Play Integrity Fails**

Follow the module stack and configuration order in
[Play Integrity and Banking Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md).

***

</details>

## Unroot and Restore

### Remove Root Only

If Android boots and the necessary stock backups exist, use **Uninstall > Complete Uninstall** in Magisk. **Restore Images** is an OTA preparation step, not a complete uninstall. Other modifications or affected slots may still need stock recovery; the bootloader remains unlocked.

### Flash Stock Firmware

Use [OnePlus Support](https://www.oneplus.com/support) or a trusted guide for the exact model, region and firmware to obtain a compatible complete recovery package and procedure. Back up first; a full restore may wipe data. Do not assume a generic `flash-all` script or MSM/EDL tool exists, works without authorization, or is safe for every OnePlus model. If the supported recovery method is unclear, contact OnePlus instead of guessing.

### Relock Bootloader (Optional)

::: danger RELOCK WARNING
Relocking a modified or incompatible device can make it unbootable and may erase data. Only consider it after restoring compatible stock firmware and verified-boot state for all required partitions and slots, successfully booting, and confirming a manufacturer or exact-model procedure. There is no safe universal OnePlus lock command.
:::

***

## Best Practices

Use the shared [post-root checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) and [module safety guidance](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md). Keep the exact-build stock images and follow the manufacturer-specific OTA and restore procedures above.

***

## Community Resources

**Official OnePlus:**

* [OnePlus Forums](https://forums.oneplus.com/) - Official community
* [OnePlus Support](https://www.oneplus.com/support) - Official support

**Firmware Downloads:**

* [OS Updater (formerly Oxygen Updater)](https://github.com/oxygen-updater/os-updater) ⭐ 775 | 🐛 6 | 🌐 Kotlin | 📅 2026-10-27 - Open-source OxygenOS/ColorOS update downloader ([latest releases](https://github.com/oxygen-updater/os-updater/releases/latest) ⭐ 775 | 🐛 6 | 🌐 Kotlin | 📅 2026-10-27)

**Developer Community:**

* [XDA OnePlus Forums](https://xdaforums.com/c/oneplus.11993/) - Device discussions
* [Reddit r/OnePlus](https://www.reddit.com/r/oneplus/) - Community help

### Getting Help

**When asking for help, provide:**

* Exact OnePlus model
* OxygenOS/ColorOS version
* Android version
* Which image patched
* Exact error messages
* Steps attempted

***

## Next Steps

* **Root setup:** **[Post-root configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)**
* **Tools:** **[Apps and modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)**
* **Common tasks:** **[Debloating](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)** · **[Ad blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md)**
* **Optional extensions:** **[LSPosed](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)** · **[Custom ROM installation](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/custom-rom-installation.md)**

# Nothing Phone Root Guide

::: danger BEFORE FLASHING
Unlocking wipes data. Back up first, obtain stock firmware for the exact model, region and installed build, and verify the Magisk image, target partition, slot and recovery method. Do not disable verified boot or relock a modified device as a generic fix.
:::

These steps use Magisk. [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) and [APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md) have different image and compatibility requirements.

This guide covers Magisk on eligible Nothing and CMF phones. Verify the exact model and firmware before unlocking or flashing.

## Quick Navigation

* [Device Compatibility](#device-compatibility)
* [Prerequisites](#prerequisites)
* [Bootloader Unlock](#unlock-bootloader)
* [Root Installation](#root-installation)
* [Troubleshooting](#troubleshooting)

**Related Guides:**

* [Main Rooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) - Universal rooting concepts
* [Bootloader Unlocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/how-to-unlock-bootloader.md) - Detailed unlock guide
* [Magisk Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) - Complete Magisk documentation

***

## Device Compatibility

Unlock eligibility and flashing instructions depend on the exact model and firmware. Check OEM unlocking and a device-specific recovery path rather than assuming every variant is supported.

**Examples of codenames for firmware identification:**

* Phone (1): `Spacewar` · Phone (2): `Pong` · Phone (2a): `Pacman` · Phone (2a) Plus: `PacmanPro`
* Phone (3): `Metroid` · Phone (3a): `Asteroids` · Phone (3a) Pro: `AsteroidsPro`
* CMF Phone (1): `Tetris` · CMF Phone (2) Pro: `Galaga`

The community-maintained [Nothing Archive device index](https://github.com/spike0en/nothing_archive/blob/main/website/docs/devices.md) ⭐ 1,315 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-02 lists model numbers and firmware links; verify region and build as well as codename.

> \[!TIP]
> **Don't want to unlock?** [Root My Nothing](https://github.com/ang3lo-azevedo/root-my-nothing) ⭐ 24 | 🐛 0 | 🌐 C | 📅 2026-08-07 lists its Nothing Phone (1) GhostLock port as **in progress**, with an end-to-end exploit still unchecked. Do not assume the model is supported; check its upstream status and the sister project's [Nothing section](https://awesome-temporary-root.pages.dev/guide/#xiaomi-asus-nothing-and-honor).

***

## Prerequisites

Complete the [universal preparation checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) for backups, battery, computer/cable and ADB/Fastboot setup. The requirements below cover this manufacturer's eligibility, firmware and tools.

### Critical Requirements

::: danger BEFORE YOU START
**Data Wipe:** Unlocking bootloader erases everything including internal storage.

**Backup Everything:** Photos, contacts, messages, app data, authenticator codes.

**Warranty:** Unlocking may affect warranty and service eligibility; check the terms for your region.

**Glyph Interface:** May not work on some custom ROMs. Test before full switch.
:::

<span id="hardware-requirements"></span>

### Software Requirements

**On Computer:**

1. **USB Drivers** (Windows)
   * Usually auto-install
   * Or download generic Android drivers

2. **Stock Firmware** (for recovery)
   * The community-maintained [Nothing Archive](https://github.com/spike0en/nothing_archive) ⭐ 1,315 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-02 indexes firmware and OTA packages. Verify model, region and exact installed build before using a file.
   * [Nothing Support](https://support.nothing.tech/hc/en-us/articles/43114751704209-How-do-I-download-the-latest-firmware) describes the normal system-update path. An OTA package is not necessarily a complete factory recovery package.

**On Device:**

1. **Magisk APK**
   * Download: [Magisk GitHub](https://github.com/topjohnwu/Magisk/releases) ⭐ 64,477 | 🐛 63 | 🌐 Kotlin | 📅 2026-11-24

### Device Preparation

**Step 1: Enable Developer Options**

1. Settings > About phone
2. Tap "Build number" 7 times
3. Enter PIN/password

**Step 2: Enable Required Settings**

Settings > System > Developer options:

* **OEM unlocking**: Enable
* **USB debugging**: Enable

**Step 3: Verify ADB**

```bash
adb devices
# Accept debugging prompt
# Should show "device" status
```

***

## Unlock Bootloader

### Step 1: Enter Fastboot Mode

**Method 1: ADB**

```bash
adb reboot bootloader
```

**Method 2: Hardware Keys**

1. Power off
2. Hold Volume Down + Power
3. Release at fastboot screen

### Step 2: Unlock Bootloader

::: danger DATA WIPE WARNING
Confirming `fastboot flashing unlock` **permanently erases all user data** via a factory reset. Back up everything off-device first.
:::

Verify the command for the exact device. LineageOS documents `fastboot flashing unlock` for the Nothing Phone [(1)](https://wiki.lineageos.org/devices/Spacewar/install/) and [(2)](https://wiki.lineageos.org/devices/Pong/install/), and newer Nothing Phone / CMF models use the same standard fastboot command:

```bash
fastboot flashing unlock
```

Follow the on-device Volume/Power confirmation prompt. Do not try a different unlock command as a generic fallback if it fails; check the model's instructions and eligibility.

### Step 3: Complete Setup

After automatic factory reset:

1. Complete Android setup
2. Re-enable Developer options
3. Re-enable USB debugging

***

## Root Installation

### Determine Correct Image

The image and low-level tooling depend on the exact Nothing or CMF model and firmware, not the currently running Android version:

* **Phone (1) (`Spacewar`) and Phone (2) (`Pong`):** Qualcomm Snapdragon models where Magisk patches `boot.img` (including on Nothing OS updates based on Android 15+; see [Phone (1) notes](https://github.com/broisnees/phone) ⭐ 0 | 🐛 0 | 🌐 Kotlin | 📅 2026-10-31 and [Phone (2) A065 XDA thread](https://xdaforums.com/t/guide-unlock-bootloader-root-with-magisk-stock-and-patched-boot-images-model-a065-eea.4605979/page-32)).
* **Newer Nothing & CMF models:** `Phone (3)` and `(3a)` series use Qualcomm Snapdragon, while `Phone (2a)` / `(2a) Plus` and `CMF Phone (1)` / `(2) Pro` use MediaTek Dimensity. Many Android 13+ launch models separate the generic ramdisk into `init_boot.img` (for Magisk / KernelSU LKM) while keeping the kernel in `boot.img` (for APatch), and unbrick procedures differ between Qualcomm EDL and MediaTek BROM/Preloader.

Check the exact model, build, ramdisk image, partition, and slot with [Magisk upstream](https://topjohnwu.github.io/Magisk/install.html#getting-started) and a trusted device-specific source. Magisk's Ramdisk field or the presence of a file named `init_boot.img` alone does not determine the target.

### Method 1: Boot Image Patching

**Step 1: Obtain the stock image**

Get a full firmware or OTA package matching the exact model, region and installed build, for example through the community [Nothing Archive](https://github.com/spike0en/nothing_archive) ⭐ 1,315 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-02. Keep a separate copy of the original firmware and the verified image. Some packages contain `payload.bin`; [payload-dumper-go](https://github.com/ssut/payload-dumper-go#usage) ⭐ 3,654 | 🐛 1 | 🌐 Go | 📅 2026-09-23 can extract supported payloads:

```bash
payload-dumper-go -o extracted payload.bin
```

An incremental OTA may need the exact base images and the extractor's `-old` option. If the correct image or a supported recovery path is unavailable, stop instead of using another build.

**Step 2: Patch with Magisk**

Follow [Magisk image selection and patching](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) using the stock image verified above. Patch on the **same device** that will use it, retain the original, and note the actual output filename for the flash step. Never flash an image patched on another device.

**Step 3: Flash the patched image**

Replace the example filename below with the actual output. Check the active slot on A/B devices and follow the exact model's instructions for the intended slot. Do not flash both slots or change slots blindly.

```bash
adb pull /sdcard/Download/magisk_patched-EXAMPLE.img .
adb reboot bootloader
fastboot devices
```

On standard A/B devices, unsuffixed `fastboot flash` commands for a slotted partition target the current active slot by default ([AOSP](https://source.android.com/docs/core/ota/ab/ab_implement#kernel-slot-arguments)); `fastboot getvar current-slot` reports the slot selected for the next boot. Use these examples only if that is the intended slot and the image matches its firmware. For a different slot, follow the exact-device procedure instead.

Run **only one** command matching the verified original image and target partition:

If you patched the verified `boot.img`:

```bash
fastboot flash boot magisk_patched-EXAMPLE.img
```

If you patched the verified `init_boot.img`:

```bash
fastboot flash init_boot magisk_patched-EXAMPLE.img
```

For `vendor_boot` or recovery, follow the [Magisk guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) and the exact-device instructions instead. A recovery-based installation requires its recovery boot sequence to enable Magisk. For the `boot` or `init_boot` examples above, reboot with `fastboot reboot` and complete any Magisk setup prompt.

**Step 4: Verify root**

Check that Magisk reports installed. Grant a trusted app root in **Superuser** before testing, or grant **ADB shell** before running `adb shell su -c id`. Revoke the shell grant when it is not needed.

***

## Post-Root Setup

### Configure Magisk

Use the shared [post-root checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md), [Magisk configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md) and [module safety guidance](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md). KernelSU is an alternative only if the exact device and kernel are supported - see the [KernelSU guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) before switching; do not install it over Magisk.

### Nothing OS Optimization

**Battery Optimization:**

1. Settings > Battery
2. Find Magisk and root apps
3. Set to "Unrestricted"

**Background Activity:**

1. Settings > Apps
2. Magisk and root apps
3. Allow background activity

<span id="recommended-modules"></span>

Use the shared [module safety checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) before installing add-ons. Test Glyph-related modules carefully - most have limited or no Glyph support.

***

## OTA Handling

### For supported A/B devices {#for-a-b-devices-all-nothing-phones}

[Magisk's A/B OTA workflow](https://topjohnwu.github.io/Magisk/ota.html) was tested on Pixel and other devices can differ. Use this order only if the exact Nothing/CMF device and update method support it:

1. If the OTA requires stock images, choose **Uninstall > Restore Images** in Magisk before applying it. Do not reboot. If a required backup is unavailable, stop and use a verified exact-device update or recovery plan.
2. Apply the system OTA and wait for installation to finish. **Do not restart yet.** Modified read-only partitions can cause verification to fail.
3. In Magisk choose **Install > Install to Inactive Slot (After OTA)** and wait for completion.
4. Return to the system update screen and select **Restart now**. Verify root after boot.

If the option is unavailable or the update fails, follow the device-specific stock update instructions and patch an image from the new build if desired. Root preservation is not guaranteed.

***

## Troubleshooting

<details><summary> Tap to expand common issues and fixes</summary>

### Bootloader Issues

**OEM Unlocking Greyed Out**

Check the exact model and unlock eligibility. A factory reset or waiting period is not a guaranteed fix; do not flash if unlocking is unavailable.

**Fastboot Not Detecting**

Solutions:

* Update Platform Tools
* Try USB 2.0 port
* Different cable
* Reinstall drivers

### Installation Issues

**Magisk Shows N/A**

Verify the exact firmware, selected image, target partition and slot against the device-specific instructions. If the device needs Magisk in recovery, use its required boot sequence. Do not select an image solely from Android version or reflash blindly.

**Bootloop After Root**

If only the Magisk image was changed, restore the matching stock image to every affected partition and slot using the exact-device recovery procedure. Restoring `boot` alone does not fix a mistaken write to `init_boot` or another partition. If other partitions were changed or the slot/build is uncertain, use a verified full-firmware recovery method for that model or contact [Nothing Support](https://nothing.tech/support). Recovery can erase data; do not change slots blindly.

### Glyph Interface Issues

**Glyph Not Working After Root**

Check Glyph-related modules and the ROM maintainer's support for the exact model. If a stock restore is necessary, use the [device-specific recovery guidance](#flash-stock-firmware); a full restore may erase data.

</details>

***

## Unroot and Restore

### Remove Root

If Android boots and the required stock backups exist, use **Uninstall > Complete Uninstall** in Magisk. **Restore Images** is an OTA preparation step, not a complete uninstall. Other modifications or affected slots may still need stock recovery; the bootloader remains unlocked.

### Flash Stock Firmware

Obtain the complete compatible firmware and recovery procedure for the exact model, region and build. The community [Nothing Archive](https://github.com/spike0en/nothing_archive) ⭐ 1,315 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-02 indexes device-specific packages and guides; an OTA or a pair of `boot` images is not necessarily a complete stock restore. A full restore may wipe data. If the correct method is unclear, contact [Nothing Support](https://nothing.tech/support) rather than flashing every image blindly.

### Relock Bootloader

::: danger RELOCK WARNING
Relocking a modified or incompatible device can make it unbootable and may erase data. Only consider it after restoring compatible stock firmware and verified-boot state for every required partition and slot, successfully booting, and confirming a manufacturer or exact-model procedure. Do not assume the same lock command applies to every model.
:::

***

## Custom ROMs

### Available ROMs

**LineageOS:**

* Official builds for Nothing Phone (1) and (2)
* Available for Phone (3a) series (unofficial)

**crDroid:**

* Available for Phone (3a) series
* Based on LineageOS 23

**/e/OS:**

* Privacy-focused option
* Available for Phone (2)

**OrangeFox Recovery:**

* Available for Phone (2), (3), and (3a) series
* Alternative to TWRP

**Note:** Glyph Interface support varies by ROM! Most custom ROMs have limited or no Glyph support.

***

## Device-Specific Notes

### Nothing Phone (3) Series

**Nothing Phone (3):**

* Released July 2025
* Snapdragon 8s Gen 4
* Android 15/16
* Monochrome LED display (489 LEDs)
* IP68 water resistance
* 5 major Android upgrades promised

**Nothing Phone (3a/3a Pro):**

* Released March 2025
* Snapdragon 7s Gen 3
* Android 15/16
* 3 major Android upgrades promised
* IP64 water resistance
* Device codenames: `Asteroids` and `AsteroidsPro` (the firmware archive groups them under `Asteroids`)

### CMF Phone (2) Pro

* Released April 2025
* Dimensity 7300 Pro chipset
* No Glyph Interface (CMF brand)

***

## Best Practices

Use the shared [post-root checklist](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md) and [module safety guidance](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md). Keep the exact-build stock images and follow the manufacturer-specific OTA and restore procedures above.

***

## Community Resources

**Official Nothing:**

* [Nothing Support](https://nothing.tech/support) - Official site
* [Nothing Community](https://nothing.community/) - Forums

**Developer Community:**

* [XDA Nothing Forums](https://xdaforums.com/c/nothing.12583/) - Development
* [Reddit r/NothingTech](https://www.reddit.com/r/NothingTech/) - Community

**Awesome Android Root Resources:**

* [FAQs](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/faqs)
* [Troubleshooting Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting)

### Getting Help

**Provide:**

* Exact Nothing Phone model
* Nothing OS version
* Android version
* Error messages
* Steps attempted

***

## Next Steps

* **Root setup:** **[Post-root configuration](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/index.md)**
* **Tools:** **[Apps and modules](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules)**
* **Common tasks:** **[Debloating](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-apps-debloating.md)** · **[Ad blocking](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/general-guides/android-adblocking.md)**
* **Optional extensions:** **[LSPosed](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/lsposed-guide.md)** · **[Custom ROM installation](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/custom-rom-installation.md)**

> Before switching to a custom ROM, verify Glyph support for your exact device and ROM.

# Stop Auto-Updates

Unchecking **Enable auto update** on an app's Play Store page stops background updates for that app, but Google Play still lists it under **Pending downloads** and overwrites modified builds (such as root-mounted ReVanced or downgraded APKs) when you tap **Update all**. **Zygisk Detach** hooks the Play Store database via Zygisk so selected packages disappear from Play Store update lists while Zygisk remains active.

## What is App Detaching?

App detaching removes the ownership link between an installed package and Google Play Store's local library database. While the module is active, detached apps do not appear in Play Store update queues. If you prefer an Xposed/LSPosed hook instead of a Zygisk module, see update-blocking modules such as **UpdateLocker** in [App Modifications](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/app-modifications.md).

## Prerequisites

**Need root first?** Start with the [rooting guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides) and follow the instructions for your device.

**Required:**

* ✅ **Rooted Android device** ([Magisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/magisk-guide.md), [KernelSU](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md), or [APatch](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/apatch-guide.md))
* ✅ **One active Zygisk implementation** (Magisk's built-in Zygisk, or a standalone provider such as [ZygiskNext, ReZygisk, or NeoZygisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/resources.md) on KernelSU/APatch). Ensure Google Play Store (`com.android.vending`) is **not** unmounted or placed on an enforced DenyList that strips Zygisk hooks before Zygisk Detach runs.

## Method 1: Using GUI App (Easiest)

### Step 1: Install Zygisk Detach Module

1. **Download** [Zygisk Detach Module](https://github.com/j-hc/zygisk-detach/releases) ⭐ 2,230 | 🐛 2 | 🌐 Rust | 📅 2026-09-20 (latest `.zip` file)
2. **Flash in Magisk/KernelSU:**
   * Open your root manager → Modules → Install from storage
   * Select the downloaded zip file
3. **Reboot** your device

### Step 2: Install Detach App

1. **Download** [Zygisk Detach App](https://github.com/j-hc/zygisk-detach-app/releases) ⭐ 698 | 🐛 3 | 🌐 Kotlin | 📅 2026-08-06 (latest `.apk` file)
2. **Install** the APK on your device
3. **Open** the app and grant root permissions
4. **Select apps** you want to detach
5. **Apply changes** - done!

## Method 2: Using Terminal (Advanced)

### Step 1: Install Module (Same as above)

Follow Step 1 from Method 1.

### Step 2: Use Terminal Commands

1. **Open terminal** (Termux or similar)
2. **Run detach command:**
   ```bash
   su
   detach
   ```
3. **Select apps** from the list to detach
4. Changes apply immediately

*If command fails, try:*

```bash
su -c /data/adb/modules/zygisk-detach/detach
```

## Enable Zygisk (If Not Enabled)

**Magisk users:**

1. Open Magisk → Settings → Enable "Zygisk" → Reboot

**KernelSU and APatch users:**

1. Install one compatible Zygisk module ([ZygiskNext, ReZygisk, or NeoZygisk](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/resources.md)) if your setup does not already include built-in Zygisk → Reboot

## Verify Detachment

1. Force-stop and reopen Google Play Store
2. Search for the detached app or check **Manage apps & device**
3. Detached apps no longer appear in your **Updates available** queue
4. ✅ App successfully detached!

## How to Re-attach Apps

**Using GUI App:** Open the detach app → Select detached apps → Re-attach

**Using Terminal:** Run `su` then `detach` → Select apps to re-attach

## Troubleshooting

**Module not working?**

* Ensure device is properly rooted and Zygisk shows active in your root manager
* Check that Google Play Store is not blocked from Zygisk injection by DenyList or KernelSU App Profile umount settings
* Reboot after installing the module

**Command not found?**

* Try full path: `su -c /data/adb/modules/zygisk-detach/detach`
* Verify module is installed and active

**Apps still updating?**

* Re-apply detachment in Zygisk Detach and force-stop Google Play Store
* Only clear Google Play Store data (**Settings → Apps → Google Play Store → Storage → Clear storage**) as a last resort, as clearing storage resets Play Store preferences and account selection; re-detach immediately afterward
* Note that booting into Safe Mode or losing root disables Zygisk, allowing Play Store to re-sync app ownership until Zygisk Detach runs again

## Important Notes

**Security Warning:** Detached apps won't receive security updates. Only detach apps you specifically don't want updated.

✅ **Best Practices:**

* Keep banking/security apps attached
* Manually check for important updates
* Backup data before detaching critical apps

## Related Guides

* [Zygisk modules and tools](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management)
* [Rooting guides](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides)
* [Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md)

# SUSFS

SUSFS is a kernel-level hiding extension for KernelSU and its variants. Where a userspace module can only lie to apps it manages to hook, SUSFS changes what the kernel itself reports: hidden paths, hidden mounts, spoofed `stat` results, spoofed kernel version strings and cleaned-up AVC audit logs. This page covers what it does, how the two halves fit together, how to get it on your device, and how to verify it actually loaded.

Requires an unlocked bootloader and root. Read the [KernelSU Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) first if you have not rooted yet.

## Quick Navigation

* [What SUSFS Does](#what-susfs-does)
* [How It Works](#how-it-works)
* [Requirements](#requirements)
* [Getting SUSFS](#getting-susfs)
* [Configuring It](#configuring-it)
* [Verifying It Works](#verifying-it-works)
* [Troubleshooting](#troubleshooting)
* [Links](#links)

**Related Guides:**

* [KernelSU Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md) - Installation, metamodules (including mountless options) and app profiles
* [Root Hiding & Play Integrity](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md) - Module list and community tools
* [Play Integrity and Banking Apps](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) - Attestation setup
* [Root Framework Comparison](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/root-framework-comparison.md) - KernelSU vs Magisk vs APatch

***

## What SUSFS Does

SUSFS, short for a systemless filesystem hiding layer, is an addon for KernelSU that the upstream project describes as experimental. It does not grant root and it does not mount modules: it hides the traces root leaves behind. The behaviours it provides, as reported by its own feature list:

| Behaviour                | What it hides or spoofs                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Path hiding              | Files and directories disappear from directory listings and lookups                                                 |
| Mount hiding             | Modules' mounts are hidden from non-root processes, and root's own mount view can be hidden entirely                |
| kstat spoofing           | `stat`, `statx` and `statfs` results for a path report the timestamps, inode and size of the original               |
| Map hiding               | Injected libraries and their `maps` entries are removed from a process's memory map view                            |
| Kernel identity spoofing | `uname` release and build strings, plus `cmdline` / `bootconfig` contents                                           |
| Open redirection         | Opening one path silently returns the contents of another file                                                      |
| AVC log spoofing         | KernelSU-related SELinux contexts are rewritten in the audit log                                                    |
| Symbol and module hiding | KernelSU and SUSFS symbols are hidden from `kallsyms`, and named kernel modules can be dropped from `/proc/modules` |
| Logging switch           | Kernel-side SUSFS logging can be toggled on and off at runtime                                                      |

**What it does not do:** it does not fix Play Integrity by itself, it does not hide your app list, and it does not make a rooted device indistinguishable from a stock one. Treat it as one layer. App Profiles, a Zygisk implementation and an attestation layer still matter, as described in the [KernelSU Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md).

***

## How It Works

SUSFS has two halves and both are required.

### Kernel side

The kernel patches add hooks around filesystem and process paths in the kernel and in KernelSU itself. Since the 2.0 line these are inline hooks rather than kprobes, so SUSFS no longer depends on `KPROBES`, `KRETPROBES` or `HAVE_SYSCALL_TRACEPOINTS` being available, and the old `sus_su` mechanism was dropped. A set of `CONFIG_KSU_SUSFS_*` options controls which behaviours are compiled in, so a kernel can ship a subset: a device with only path hiding compiled in will silently ignore mount-hiding commands.

### Userspace side

A small tool called `ksu_susfs` lives in `/data/adb/ksu/bin/`. It talks to the kernel over KernelSU's supercall and is what you or a module actually run:

```bash
ksu_susfs show version           # SUSFS version
ksu_susfs show enabled_features  # which CONFIG_KSU_SUSFS_* options are compiled in
ksu_susfs show variant           # patched kernel or loadable module

ksu_susfs add_sus_path /data/local/tmp
ksu_susfs add_sus_kstat_statically /system/etc/hosts
ksu_susfs add_open_redirect /system/etc/hosts /data/adb/hosts
ksu_susfs set_uname 6.1.75-android14-11-g16c5f6cd5e9b-ab12268515
ksu_susfs enable_avc_log_spoofing 1
ksu_susfs hide_sus_mnts_for_non_su_procs 1
```

Run `ksu_susfs` with no arguments in a root shell for the full command list. Most users never type these: a module wraps them into boot scripts and a WebUI.

### The userspace modules

Two community modules ship the tool plus curated rule sets, so you get sensible defaults instead of an empty rule table:

* **[SUSFS for KernelSU](https://github.com/sidex15/susfs4ksu-module) ⭐ 2,823 | 🐛 4 | 🌐 HTML | 📅 2026-11-22** - the well established option. Ships `ksu_susfs`, a config file and a WebUI, hides the usual suspects (root app folders, recovery folders, `/data/local/tmp` entries, `Android/data`, `Android/media`, `Android/obb`), and includes optional kernel string spoofing.
* **[BRENE](https://github.com/rrr333nnn333/BRENE) ⭐ 458 | 🐛 6 | 🌐 Shell | 📅 2026-12-02** - a hardening-focused alternative. Beyond hiding it also hides traces left by custom kernels, font and Zygisk modules' map entries, and spoofs selected system properties, with settings surfaced in the Manager.

> \[!WARNING]
> Both modules apply aggressive hiding by default. Hiding a path also hides it from your own file managers and backup apps, which is the most common source of "my storage looks empty" reports. Start with the defaults, then add rules one at a time.

***

## Requirements

| Requirement                              | Detail                                                                           |
| ---------------------------------------- | -------------------------------------------------------------------------------- |
| Root                                     | KernelSU, KernelSU-Next, SukiSU Nova or BakaSU. Magisk cannot use SUSFS          |
| SUSFS-capable kernel                     | Either compiled into the kernel, or loaded as a kernel module (see below)        |
| Matching KMI                             | Only for prebuilt kernels and prebuilt SUSFS modules                             |
| Userspace module                         | Provides `ksu_susfs` and the rules; kernel alone does nothing by itself          |
| A metamodule, if you use mounted modules | KernelSU-Next, official KernelSU and BakaSU still need one for `/system` modules |
| Backup and recovery plan                 | Root + kernel changes carry bootloop risk. Keep the stock image                  |

Check what your current setup already reports. `KE` in the output means the feature is compiled in:

```bash
su -c 'ksu_susfs show version; ksu_susfs show enabled_features'
# KernelSU-Next also has a built-in check:
su -c 'ksud susfs support; ksud susfs features'
```

***

## Getting SUSFS

You need a kernel that carries the patches. There are three practical routes.

### Option 1: Prebuilt community kernel

Fastest route. Community kernel projects build KernelSU or KernelSU-Next with SUSFS already patched in, for example the WildKernels GKI builds. Match the **KMI** and the kernel's security patch level to your device, flash it, then install the userspace module. See [Root Hiding & Play Integrity](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md) and the kernel build sources in [Resources](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/resources.md) for current projects.

### Option 2: Patch and build your own kernel

For control, or when no prebuilt kernel covers your device. Upstream keeps per kernel-version branches rather than one master branch, and the patch set changes between kernel lines:

1. Clone official KernelSU at a release tag, and the matching SUSFS branch at a tag.
2. Apply `10_enable_susfs_for_ksu.patch` inside the KernelSU directory and `50_add_susfs_in_kernel-<version>.patch` at the kernel root, then copy the patch set's `fs/susfs.c` and `include/linux/susfs.h` into place.
3. Enable `CONFIG_KSU_SUSFS=y` and choose the `CONFIG_KSU_SUSFS_*` features you want in `defconfig` or the KernelSU Kconfig.
4. Build using the target kernel's documented workflow (Google GKI artifacts or the appropriate DDK workflow for LKM builds). Verify the boot image's security patch level and the device's anti-rollback requirements before flashing.
5. Flash, boot, install the userspace module.

Upstream's README has the exact copy and patch commands, plus notes for `-dirty` version strings and spoofing `/proc/config.gz` with your stock config.

::: warning CONDITIONAL GKI BUILD TROUBLESHOOTING
The [community SUSFS build instructions](https://github.com/ENGRahsepar/susfs4ksu#readme) ⭐ 1 | 🐛 0 | 🌐 C | 📅 2026-10-20 describe removing `common/android/abi_gki_protected_exports_aarch64` and `common/android/abi_gki_protected_exports_x86_64` for an **Android 14+ GKI build made from Google artifacts**, to address vendor modules such as Wi-Fi failing to work in that workflow. This is not a universal SUSFS installation step or an instruction for every Android 14+ phone, custom kernel or LKM build.

These files participate in GKI ABI/export protection. Before modifying them, verify the target kernel's build instructions, the applicable SUSFS branch and the actual module-loading failure. Changing ABI protection can affect kernel/vendor-module compatibility; do not delete files simply because they exist. If the kernel maintainer does not document the workaround for your build, seek maintainer guidance first.
:::

### Option 3: SUSFS as a loadable kernel module

The newest route, and the reason SUSFS no longer forces a kernel rebuild on GKI devices. A loadable SUSFS module, commonly named `susfs_guard_lkm`, is loaded into a stock or lightly modified GKI kernel through `ksud insmod`, with the loader filling in symbol addresses from `kallsyms` at load time.

* **Other variants** The kernel modules themselves are published by [susfs4ksu-for-lkm](https://github.com/inforcqb/susfs4ksu-for-lkm) ⭐ 478 | 🐛 7 | 🌐 C | 📅 2026-12-02.
* **KernelSU-Next** ships prebuilt SUSFS kernel modules for each KMI and manages them itself:
  ```bash
  ksud susfs load            # load for the detected KMI
  ksud susfs unload
  ksud susfs autoload enable # load automatically at post-fs-data
  ksud susfs autoload status
  ```
  This is arm64 only. Set the fallback KMI if boot-time detection is unreliable.

You still need the userspace module from the previous section: the loadable kernel module provides the kernel half, not the rules.

> \[!NOTE]
> Loading a kernel module into a kernel it was not built for can panic the device. Match the KMI exactly, and prefer the prebuilt set that ships with your root manager.

***

## Configuring It

Install the userspace module through your manager's module installer and reboot. Then:

* **Open the module's WebUI** (KernelSU Manager, module card) and work through the toggles: path hiding groups, mount hiding for non-root processes, kernel string spoofing, AVC log spoofing, logging.
* **Settings live in files too.** SUSFS modules keep configuration and rule lists under `/data/adb`, so they can be backed up and diffed. Persistent rules belong there, because rules added by hand with `ksu_susfs` are lost on reboot.
* **Add rules sparingly.** Hiding a path means hiding it from everything that does not have root, including your own tools and the apps you use daily.
* **Keep logging on while tuning.** It makes the difference between "SUSFS is hiding this" and "SUSFS is not loaded" visible; turn it off once the setup is stable if you prefer a quieter log.

***

## Verifying It Works

Do these in order. If step 2 fails, nothing later matters.

1. **Is the kernel side present?**
   ```bash
   su -c 'ksu_susfs show version; ksu_susfs show variant'
   su -c 'dmesg | grep -i susfs | tail -20'
   ```
   A missing binary means the userspace module is not installed; an error from the command means the kernel half is not patched or not loaded.
2. **Which features are actually compiled in?**
   ```bash
   su -c 'ksu_susfs show enabled_features'
   ```
   Compare against what the kernel project advertised. A missing `CONFIG_...` is a kernel build question, not a configuration one.
3. **Do the rules take effect?** List a hidden directory from a root shell and from a non-root context; the two should differ. The module description in your Manager usually shows the detected status too.
4. **Do detectors agree?** Run a root detection app before and after, and test the app you actually care about rather than a demo checker. Hiding is app-specific: a bank may check for far more than paths and mounts.

> \[!TIP]
> Detector results are a snapshot, not a verdict. Tools such as Duck Detector, Native Root Detector and Applist Detector are listed under [Root Detection & Testing](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/apps-and-modules/root-management.md) if you want to see what leaks, and [Troubleshooting](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/troubleshooting.md) covers the attestation side.

***

## Troubleshooting

| Symptom                                 | Likely cause                              | Fix                                                                                 |
| --------------------------------------- | ----------------------------------------- | ----------------------------------------------------------------------------------- |
| `ksu_susfs: not found`                  | Userspace module missing or removed       | Install the module, reboot                                                          |
| Commands return an error, no version    | Kernel is not SUSFS patched               | Use a patched kernel or load the SUSFS kernel module                                |
| Feature "supported" but nothing changes | Component not compiled into the kernel    | Rebuild with the needed `CONFIG_KSU_SUSFS_*` options, or use a kernel that has them |
| `ksud susfs` unusable                   | Non-arm64 device or wrong manager variant | Use a loader module instead, or a device-specific kernel                            |
| Bootloop after installing               | Kernel or rule set mismatch               | Boot to safe mode, disable modules, reflash the stock or previous kernel            |
| Storage looks empty in file managers    | Path hiding is hiding `/sdcard` entries   | Allow root for the file manager, or reduce the hidden path set                      |
| A module stopped mounting               | Metamodule removal or uninstall           | Reinstall a metamodule, then reinstall the module                                   |
| Banking app still refuses               | Detection beyond kernel signals           | Add app profiles, a hiding module and attestation; test the real app                |

Recovery basics live in the [KernelSU Guide](https://github.com/awesome-android-root/awesome-android-root/blob/HEAD/docs/rooting-guides/kernelsu-guide.md): safe mode with three volume-down presses right after the first boot screen, `ksud module disable` over ADB or recovery, and flashing the stock image as the last resort.

***

## Links

| Resource                                       | Link                                                                                                                               |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| SUSFS patches and tool (upstream)              | [gitlab.com/simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)                                                           |
| SUSFS for KernelSU (module)                    | [github.com/sidex15/susfs4ksu-module](https://github.com/sidex15/susfs4ksu-module) ⭐ 2,823 \| 🐛 4 \| 🌐 HTML \| 📅 2026-11-22     |
| BRENE                                          | [github.com/rrr333nnn333/BRENE](https://github.com/rrr333nnn333/BRENE) ⭐ 458 \| 🐛 6 \| 🌐 Shell \| 📅 2026-12-02                  |
| SUSFS LKM source                               | [github.com/inforcqb/susfs4ksu-for-lkm](https://github.com/inforcqb/susfs4ksu-for-lkm) ⭐ 478 \| 🐛 7 \| 🌐 C \| 📅 2026-12-02      |
| KernelSU-Next (SUSFS kernel module management) | [github.com/KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) ⭐ 5,051 \| 🐛 30 \| 🌐 C \| 📅 2026-12-02 |
| Build a KernelSU kernel                        | [kernelsu.org/guide/how-to-build.html](https://kernelsu.org/guide/how-to-build.html)                                               |

**Getting help:** include your device model, kernel release (`adb shell uname -r`), root variant, the output of `ksu_susfs show version` and `show enabled_features`, the userspace module you installed, and whether SUSFS came from the kernel or a loadable module.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
