# Apple N1 Bluetooth over Airship

## Result

**Verified on Mac17,3, macOS 27.2.1 (26B131).** The Bluetooth PCIe function `centauri-beta@0,2` (Apple 106b:1903) is served by `com.apple.driver.AppleCentauriBeta`. The IORegistry subtree of `AirshipDriverDKBeta` showed **seven** `AirshipCentauriHelperInterfaceUserClient` instances and one separate `AirshipCentauriHelperTimesyncUserClient`. All eight had `bluetoothd` as `IOUserClientCreator`. The seven interface instances match the daemon's seven static opens below. The registry instances themselves carry no channel name that identifies which is which. The count supersedes the snapshot in GitHub issues #1 and #2.

**Verified from the repository and the installed driver configuration.** The BCM4388 bridge finds protocol nodes with Skywalk nexus UUIDs and uses `os_channel_*`. The N1 daemon uses the Centauri helper and DriverKit clients. The Beta configuration calls its firmware-side protocol `acipc`. That name describes a different layer from the BCM4388 bridge's user-space Skywalk API.

## Channels and rings

**Verified from configuration and static disassembly.** The registry selects `t2026-CentauriBeta`. Its matching AirshipDK plist lists the resources and firmware-facing transfer rings. The arm64e `bluetoothd` startup code at `0x1000ee1f8` through `0x1000ee264` opens the seven names in the first seven rows. Its lookup helper at `0x1000ee9ec` indexes the table at `0x100b36af8`. These are unslid virtual addresses for the arm64e slice.

Ring cells give configured entry count / transfer-footer bytes, in host-relative directions. RX completion-footer bytes equal the RX transfer-footer bytes in this plist. The configured values do not establish usable slots, maximum packet payloads, or the actual byte sizes returned to the daemon at runtime.

| Resource | Daemon enum | TX | RX | Role and evidence |
| --- | --- | --- | --- | --- |
| `hci` | `0x40` | 5 / 260 | 17 / 260 | Verified. TX dispatch selects it for HCI command type 1. RX is tagged HCI event type 4. |
| `acl` | `0x41` | 9 / 2592 | 9 / 2592 | Verified. One HCI ACL data path, with RX type 2. |
| `sco` | `0x42` | 9 / 724 | 9 / 724 | Verified. Synchronous Bluetooth data, with RX type 3. The route's usable voice configuration remains open. |
| `le` | `0x43` | 17 / 256 | 17 / 256 | Verified. Another ACL data path, with RX type 2. The exact TX link classification remains open. |
| `lea` | `0x44` | 9 / 260 | 9 / 268 | Verified. Carries ISO and selected ACL traffic. The TX dispatch at `0x1000ee424` selects it for ISO type 5 and prepends the packet type. Its RX record uses tag `0xff` to take the type from the first received byte. There is no separate `iso` resource in this config. |
| `lla` | `0x45` | 5 / 1024 | — | Verified TX-only ring. The payload and producer remain unknown. |
| `lmp` | `0x47` | — | 17 / 260 | Verified RX-only ring and special daemon receive type 7. Link Manager Protocol reporting is inferred from the name. Payload and activation conditions remain open. |
| `tsi` | — | 9 / 1304 | 9 / 1304 | Verified configured resource outside the seven interface opens. Role remains open. |
| `debug` | — | — | 128 / 1024 | Verified configured and published under Beta's `TransportResources`. Diagnostic use is inferred from the name. |
| `timesync` | Separate API | — | — | Verified separate client and helper path. The daemon calls the timesync create/open functions at `0x1000ee124` and `0x1000ee194`. No transfer ring appears for this resource in the plist. |

## User-space path

**Verified statically from the daemon's call sites and framework exports.** `bluetoothd` weak-links `AirshipCentauriHelper.framework`. The helper imports IOKit service-open and connection-call symbols and uses support symbols from `Airship.framework`. The Airship interface lifecycle in the daemon starts at `0x1000ee85c`. It calls `airship_ch_interface_create`, sets a dispatch queue and a read handler, calls `airship_ch_interface_open` at `0x1000ee8c8` with the interface enum and timeout argument 5000, then queries `airship_ch_interface_get_ring_sizes` at `0x1000ee918` and allocates buffers using the returned TX and RX byte lengths.

**Verified statically.** The TX path checks length before calling `airship_ch_interface_write` at `0x1000ee5ec`. The RX handler at `0x1000eeaa0` uses `airship_ch_interface_wait_for_read` and `airship_ch_interface_peek_read`, copies and dispatches the packet, then calls `airship_ch_interface_consume_read` at `0x1000eec94`. The helper also exports copy-read and prepare/commit-write functions, plus close and destroy. In the installed arm64e helper, `open`, `get_ring_sizes`, `peek_read` and `consume_read` have image-relative export offsets `0x6cdc`, `0x6b04`, `0x851c` and `0x85e4`. The buffer layout below this API and any exclusivity policy remain unverified.

## Access and broker

**Verified from signatures and public XNU source.** The local `bluetoothd` signature lists `com.apple.driver.AppleCentauriBeta` in `com.apple.developer.driverkit.userclient-access`. The Beta dext signature lacks `com.apple.developer.driverkit.allow-any-userclient-access`. In Apple's published XNU, `IOUserServer::serviceNewUserClient` applies the macOS DriverKit entitlement check in the kernel. The ordinary client path checks for the driver's bundle ID in the caller's signed entitlement when the driver has no allow-any entitlement. The kernel may also check requirements on the returned user client, and the driver can reject creation. [Apple DriverKit entitlement documentation](https://developer.apple.com/documentation/driverkit/communicating-between-a-driverkit-extension-and-a-client-app) · [Apple XNU source](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/Kernel/IOUserServer.cpp#L4435)

**Inferred for this build.** An ordinary app without approved access to the Apple Beta dext should expect the DriverKit open to be denied, including after `bluetoothd` releases its channels. The published XNU source is evidence for the standard policy. No denied open was observed on 26B131, and any additional Beta-specific checks remain unverified.

**Verified statically.** `com.apple.centaurid.plist` registers `com.apple.centaurid.xpc` for `/usr/libexec/centaurid`. In arm64e `-[XPCServer listener:shouldAcceptNewConnection:]` at `0x100030294`, the listener checks that the incoming connection has a true `com.apple.centaurid.xpc` entitlement before exporting `CENXPCServerProtocol`. The exported protocol covers management and diagnostics, including `getPowerStats:reply:`, `collectLogs:fatal:reply:` and `rawCommand:gid:oid:reply:`. Its metadata exposes no Airship ring or HCI packet-stream operation. The daemon's signed DriverKit client list names `AppleCentauriControl` only.

**Inferred.** The inspected `centaurid` endpoint offers no usable broker for an ordinary third-party app. No supported third-party route to the seven raw channels was identified. This finding leaves open what Apple might authorize through a supported API or provisioning arrangement.

## Remaining questions

- Does Apple provide an approved way for a third-party app to obtain access to this built-in dext or to the needed controller functions through a supported API?
- What do `lla` and `lmp` carry in normal operation, and which links does the daemon route across `acl`, `le` and `lea`?
- If an approved opener exists, what are the effective TX/RX buffer lengths and ownership rules, and can SCO carry call voice under the required coexistence conditions? Live confirmation belongs to ticket #6.

## Sources and methods

- `sw_vers` and `ioreg` identified the build, model, PCIe function, service hierarchy, selected configuration and existing client creators. `plutil` read the Beta dext's `Info.plist` and `/System/DriverKit/System/Library/PrivateFrameworks/AirshipDK.framework/t2026-CentauriBeta.plist`.
- `codesign -d --entitlements -` inspected the local signatures of `/usr/sbin/bluetoothd`, `AppleCentauriBeta.dext` and `/usr/libexec/centaurid`. `otool`, `nm`, `strings`, `llvm-objdump` and `dyld_info` supplied Mach-O linkage, strings, exports, Objective-C metadata and static call sites. `plutil` read `/System/Library/LaunchDaemons/com.apple.centaurid.plist`.
- [GitHub map #1](https://github.com/themmm/geekbridge-phone/issues/1), [ticket #2](https://github.com/themmm/geekbridge-phone/issues/2), the working-tree `GLOSSARY.md`, [BCM4388 pass-through notes](../MACOS-COEXIST.md) and [head-unit route](../MACOS-HEADUNIT-ROUTE.md) supplied project context.
- The investigation used existing registry state and installed files. It opened no user client or channel and made no Bluetooth state changes.
