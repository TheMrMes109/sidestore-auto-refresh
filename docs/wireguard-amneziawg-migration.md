# WireGuard and AmneziaWG transport migration

## Goal

Replace the mandatory LocalDevVPN dependency with a user-managed iOS VPN tunnel.
Support both:

- the official WireGuard iOS client;
- AmneziaVPN using the AmneziaWG protocol.

Only one VPN profile needs to be active for a refresh attempt. The app does not
import, create, edit, or activate profiles in either third-party VPN client.

## iOS integration boundary

Both clients use Apple's Network Extension VPN APIs and expose an OS-managed
tunnel interface (commonly `utun*`). A normal iOS app cannot inspect another
app's private configuration, read its private keys, or control its tunnel
lifecycle. Do not attempt to automate either VPN app through private APIs.

The supported model is:

1. The user imports and configures a WireGuard or AmneziaWG profile in its own
   client, including routes that reach the target device/service.
2. The user activates the profile in iOS before refreshing.
3. SideStore/minimuxer observes available interfaces and routes using public
   system APIs and probes the configured or discovered device endpoint.
4. Refresh is admitted only after the actual endpoint/service is reachable.
5. The refresh result is independently verified; tunnel activation or a
   successful TCP probe is not itself proof of signing success.

The tunnel must route the relevant device-side endpoint. A generic full-tunnel
profile, split-tunnel profile, DNS rule, or AllowedIPs list may behave
differently; the app must not silently rewrite those settings.

## Implementation status

The candidate implementation is now prepared on the owned component forks and pinned in the development build graph:

- **minimuxer** — [PR #2](https://github.com/TheMrMes109/minimuxer/pull/2), candidate commit `f046bda7c2a3280c1170fffd590ca58ba0b2b9e3`. Local VPN readiness now observes a vendor-neutral system network path rather than requiring a Wi-Fi-specific path. It still probes the actual paired-device service endpoint. Ambiguous multiple reachable VPN endpoints fail closed.
- **SideStore** — [PR #2](https://github.com/TheMrMes109/SideStore/pull/2), candidate commit `1926d7c595139e3a6d4dd059dc145c1229eaa01b`. The connection screen explains external WireGuard / AmneziaWG activation, automatic endpoint discovery, manual fallback, and the separate EMProxy relay settings. Its minimuxer submodule points to the owned minimuxer candidate above.
- **Build graph** — candidate commits and the SideStore-to-minimuxer submodule link are identified, but the release candidate graph is intentionally unchanged for now. It still points at the previously qualified upstream pins; switching it before component review and native qualification would make an unqualified candidate the default build input.

The component changes and integration workflow are now merged into `main`. The native IPA workflow runs on main pushes and can also be started manually: [Build and package SideStore + LiveContainer IPA](https://github.com/TheMrMes109/sidestore-auto-refresh/actions/workflows/native-build.yml). Its artifact is an experimental sideloading IPA, not an App Store-signed release. Physical-device qualification remains outstanding. The published v6.0.1 release still uses LocalDevVPN.

## Remaining qualification

Before release, run the macOS/Xcode build and test on physical iPhones with the official WireGuard app and AmneziaVPN/AmneziaWG separately. Verify connect/disconnect, route availability, Wi-Fi/cellular transitions, multiple active tunnels, reconnect during refresh, and an independently confirmed signing/refresh result.

## iOS integration boundary

The app sources are maintained in the pinned component repositories, not in
this build-orchestration repository. Implement and pin the following changes
in the owned component forks before changing the release graph:

- **minimuxer:** make local-tunnel discovery vendor-neutral; identify supported
  tunnel interfaces from live interface/route state rather than a
  LocalDevVPN-specific assumption. Preserve peer selection, endpoint refresh
  serialization, lifecycle invalidation, and existing Lockdown/CoreDevice/
  RemotePairing transport selection.
- **SideStore:** rename the user-facing LocalDevVPN setup to a generic
  WireGuard / AmneziaWG setup; explain that the user activates the external
  client. Remove instructions requiring LocalDevVPN-only Tunnel IP / Device IP
  allocation where route discovery can safely determine the endpoint. Keep a
  manual endpoint override only as an explicit fallback.
- **LiveContainer:** keep its existing refresh scheduler and result-verification
  behavior. It must not report success merely because a VPN became active.
- **Build graph:** point `ci/build/candidate-graph.json` at reviewed commits of
  the owned component forks, update source-integrity inventories and receipts,
  and regenerate the native qualification evidence from those exact commits.

## Compatibility and failure behavior

- No VPN active: show a clear "connect WireGuard or AmneziaWG" prerequisite.
- VPN active but no usable route to the device: report endpoint unreachable;
  do not guess an IP address or fall back silently to another transport.
- Multiple VPNs active: select only an endpoint proven reachable through the
  supported route; otherwise ask the user to leave one intended tunnel active.
- Wi-Fi and cellular: do not infer support from the interface name alone.
  Qualify the actual route and endpoint on both network types. If the pairing
  protocol or iOS release requires Wi-Fi, state that limitation explicitly.
- iOS privacy: never attempt to read another VPN app's profile, private key,
  provider configuration, or internal status database.

## Qualification required before release

1. Native unit tests for interface/route classification, including multiple
   `utun*` interfaces, no tunnel, stale routes, and interface changes.
2. Regression tests for endpoint override, auto-discovery, pairing modes,
   CoreDevice/Lockdown and RemotePairing transport selection.
3. iPhone tests with the official WireGuard client and AmneziaWG separately:
   connect, disconnect, switch Wi-Fi/cellular, change network, refresh host
   and guest apps, and verify installed profile expiration advanced.
4. Negative tests: wrong peer, missing AllowedIPs route, inactive tunnel,
   tunnel reconnect during refresh, and ambiguous multiple tunnels.
5. A fresh macOS/Xcode build and artifact review using the updated pinned graph.

The existing VPN qualification suite is synthetic source execution. It does
not prove real activation, account refresh, or physical-device behavior. Do not
publish an IPA or claim device support until the above device qualification is
recorded for the exact candidate graph.
