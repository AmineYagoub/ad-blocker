# Product requirements

A simple application that blocks many unwanted advertisements and online trackers across a person's device, rather than only in one web browser. The main screen has one ON/OFF control and a clear protection status. No sign-up or subscription is required for the demo.

## User experience

1. Open the app and read a short explanation of what it blocks and what it cannot block.
2. Turn protection ON and approve the device's permission or setup request.
3. See protection status: On, Off, Needs setup or Attention required.
4. Continue browsing and using other apps while protection runs in the background.
5. Turn protection OFF to return to the previous connection settings.


## Features and delivery

| Feature | Cross-platform MVP | Future commercial |
|---|:---:|:---:|
| Simple ON/OFF control and status | ✓ | ✓ |
| Block known ad and tracker services | ✓ | ✓ |
| Background protection where supported | ✓ | ✓ |
| Safe stop, connection recovery and clear errors | ✓ | ✓ |
| No account or in-app tracking | ✓ | ✓ |
| Curated blocking rules | Automatic updates where supported | Custom rules |
| Install on all five device types | ✓ | ✓ |
| Additional browser cleanup | — | Optional |
| Website and app exceptions | — | where supported |
| Private protection statistics and temporary pause | — | ✓ |
| Preference sync, family protection and subscriptions | — | Optional |


## How protection works on each device

In every case, requests to known ad and tracking services can be stopped while ordinary requests continue. Ads delivered from the same service as wanted content (common in videos and social apps) often cannot be separated this way. Some apps use their own connection settings and may bypass protection.

### Android

![Android protection: apps use on-phone filtering; known ad service requests stop and ordinary requests continue.](docs/diagrams/android.png)

Works across many browsers and apps.

### iPhone and iPad

![iOS protection: the system uses a selected filtering service; known ad requests stop and ordinary requests continue.](docs/diagrams/ios.png)

The user enables protection in Settings, a trusted external service checks web-address lookups. It receives those lookups, not the actual page or video content from the filtering feature. Apps that bypass the device setting may not be covered.

### Windows

![Windows protection: the computer sends address lookups to an on-device filter; unwanted services stop and ordinary requests continue.](docs/diagrams/windows.png)

Many browsers and desktop apps can be protected. One-time administrator approval is required.

### macOS

![macOS protection: a user-approved system add-on provides on-device filtering to apps and browsers.](docs/diagrams/macos.png)

After system approval, supported apps use the on-device protection.

### Linux

![Linux protection: compatible network settings direct address lookups to an on-device filter.](docs/diagrams/linux.png)

The first release supports a tested Ubuntu desktop setup. More Linux versions can be added after compatibility is confirmed.

## Delivery and success

**MVP:** The MVP is a small functional product, not a production-ready global launch.

**Commercial:** offer the basic protection free (proposed), then test whether users will pay for advanced rules, richer protection controls, family plans and syncing.
