# ad blocker

## 1. Decisions

- Cross-platform MVP
- React Native (TypeScript, native modules) for Android/iOS
- Tauri v2 + React/TypeScript for Windows/macOS/Linux
- Nx + pnpm workspace
- No backend, login, analytics, database, billing, admin UI, remote full-traffic VPN, TLS interception, CA installation, root requirement or device-wide packet inspection in the demo.

![Architecture: shared TypeScript packages, mobile/desktop shells, native networking adapters and local or external DNS filtering.](docs/diagrams/architecture.png)

## 2. Stack and delivery per platform

| Target | UI and control | Data plane / OS integration | Initial supported test environment and delivery |
|---|---|---|---|
| Android | React Native bare native build, Kotlin TurboModule | Android VpnService foreground service; DNS-only TUN adapter; local DNSLibs engine | Android 12+ proposed; real arm64 phone plus current emulator, 16 KB native compatibility; signed private APK |
| iOS / iPadOS | React Native, Swift native module | NEDNSSettingsManager + NEDNSOverHTTPSSettings; approved external filtering resolver; actual enabled-state check | iOS 17+ proposed; real iPhone, developer team/entitlements; development/TestFlight if eligible, no public approval promise |
| Windows | Tauri v2, React/Vite | Rust host + restricted elevated helper; local DNSLibs proxy, transactional per-adapter DNS changes | Windows 11 x64 first; test VM installer and cleanup; public signing later |
| macOS | Tauri v2, React/Vite | Swift NEDNSProxyProvider system extension backed by DNSLibs; native host integration | Apple Silicon on a supported macOS release first; signed/notarized distribution required for public release |
| Linux | Tauri v2, React/Vite | Restricted privileged DNS service; DNSLibs proxy; NetworkManager/systemd-resolved integration | Ubuntu 24.04 LTS x64 + NetworkManager first; private .deb; broaden only after testing |


## 3. Repository shape

```text
apps/
  mobile/                   # RN Android + iOS native projects
  desktop/                  # React/Vite + Tauri; add after demo gate
packages/
  protection-contracts/     # status, errors, command types, no native dependency
  design-tokens/            # colors, spacing, typography; no forced UI sharing
  protection-state/        # orchestration/reconciliation, mocks
native/
  android/                  # actual native module/service may live under apps/mobile/android
  desktop/                  # platform-specific helper/extension once needed
  THIRD_PARTY_NOTICES.md    # actual dependency and blocklist versions/licenses
docs/
  diagrams/
PRD.md
IMPLEMENTATION_PLAN.md
SOURCES.md
```


### Shared control contract

Commands: `getStatus()`, `start()`, `stop()`, `subscribeToStatus()`, `openSetup()` where required. The adapter returns explicit statuses `off | needsSetup | starting | on | stopping | degraded | error` and typed error codes (permissionDenied, conflictingProtection, unsupportedEnvironment, networkUnavailable, setupRequired, engineStartFailed).

Start/stop are serialized/idempotent. The OS-native service is the source of truth; the UI reconciles on launch, resume, and state change. Only display On once permissions, actual OS state and an engine health check (where available) agree. On iOS, use saved configuration state plus a controlled connectivity test; do not infer that every app is covered.

## 4. Local DNS design

### Shared engine boundary

Use domain-only filter data, including exact/suffix semantics as defined by the chosen engine; a conservative preset, an essential-domain allowlist and reproducible test rules. Browser cosmetic rules and full URL filtering are out of scope. DNS cannot distinguish individual paths on the same hostname

### Android VpnService

1. Request standard user consent with `VpnService.prepare()`; check for active/managed VPN conflicts. Do not silently disconnect someone else's VPN.
2. Configure synthetic DNS addresses and narrowly scoped routes to those addresses (not a default-route full VPN); explicitly handle IPv4 and IPv6 so unrelated traffic is not unintentionally blocked. `VpnService.Builder` has address family behavior that needs testing [S5–S6].
3. DNS-only adapter receives packets for the virtual resolver, validates and converts them to DNS messages, invokes the DNS engine and returns correct DNS replies. Evaluate reuse of protocol/TUN components; UDP, TCP/53 fallback, truncation, checksums, malformed packets and IPv6 behavior are explicit test cases. If a complete TCP path is not feasible in the demo, document the uncovered case and do not label it production-ready.
4. Protect upstream sockets from routing loops using the platform mechanism, bind to the appropriate underlying network where needed, and verify Wi-Fi/cellular transitions, Private DNS and captive portals.
5. Run as a foreground VPN service with the appropriate notification, stop/revoke handling, and lifecycle. Verify current foreground service declarations for selected target SDK. On stop, close TUN/engine/sockets and clear native state. Android normally has one active VPN per user/profile; do not promise simultaneous VPNs [S5].
6. Validate all native dependencies on 16 KB devices/builds [S7]. The MVP includes no always-on enforcement or lockdown. On unrecoverable errors stop cleanly and report protection Off/degraded rather than leave a dead route.

### Windows

Use a local IPv4/IPv6 loopback DNS proxy handling UDP and TCP where supported. Start it, test health, snapshot each eligible adapter's DNS settings (automatic/static and prior addresses), then apply via documented Windows DNS configuration APIs/commands [S12]. Never rewrite unrelated network settings. Decline when policy-managed adapters, conflicting VPNs or existing local listeners make safe operation impossible. Use elevated restricted helpers, not an elevated UI or broad shell execution exposed over IPC.

### macOS

Implement Swift NEDNSProxyProvider as a properly entitled system extension; run the local library through its documented adapter. User/system approval and Developer ID signing/notarization are gates, not assumptions. Tauri shell calls restricted native bridge for activation, deactivation and health; network extension handles queries independently. Confirm privileges/profile and actual compatibility on target macOS [S9, S13]. Do not substitute Apple's unsupported packet tunnel content filter path.

### Linux

Use a dedicated restricted service and local loopback proxy, not a root UI. Detect active resolver and occupied ports; start/health-check the proxy first. Manage supported NetworkManager profiles and systemd-resolved per-link settings via documented interfaces [S14]. Preserve DHCP/static state, search domains and other profile settings; do not overwrite /etc/resolv.conf. Initially decline unsupported network managers, active corporate split DNS and unknown resolver layouts. Restore only our changes on stop, crash recovery or uninstall.

### Desktop recovery invariant

Before applying any change, persist a minimal recovery journal (prior DNS configuration, adapter identity, ownership marker, transaction stage; no queries). Apply only after proxy health checks. On proxy failure, stop/revert; if the UI exits, independently running helper keeps protection healthy or restores the previous configuration. On boot and relaunch, detect incomplete transactions; restore only settings still owned by us, never overwrite a user's later changes. Verify recovery after process termination, restart, failed elevation, interface changes and uninstall. These safety controls are mandatory for any desktop MVP, even without a production backend.


