# How call voice reaches the host on the Apple N1

Research for issue #4 of the map "Mac voice mode on the Apple N1 (Mac17,3)" (#1). Read-only work on one Mac17,3 with macOS 27.2.1 (26B131), 2026-11-27. Nothing was opened, restarted or toggled; the sources are `ioreg`, `plutil`, `system_profiler`, `log show`, string dumps and `otool` disassembly of Apple binaries. Every claim is marked **verified** (with how) or **inferred**.

## Short answer

1. **Voice travels as HCI synchronous data over an Airship channel named `sco`.** It is the same model as the BCM4388's ACIPC `sco` channel: H4 packet type 3 on its own pair of rings (`sco-tx`, `sco-rx`). macOS's own headset calls on this Mac use that path ("Sco data source selected for HCI"). There is no hardware audio path (I2S or PCM) from the N1 into the SoC on this Mac.
2. **No switch is needed.** HCI is already the default, and it is the only route this Mac's hardware offers. The switches that exist are a CoreAudio plug-in property that picks the data source, an Apple vendor command `0xFE10` ("Write Voice Config"), and the standard per-link `Input_Data_Path`/`Output_Data_Path` in Enhanced Setup/Accept Synchronous Connection. The pass-through already asks for data path 0x00 (HCI) when it accepts the phone's link.
3. **Two voice links at once: `bluetoothd` does not forbid it, and the firmware question is open.** `bluetoothd`'s stack defaults allow up to three SCO/eSCO links. Whether the N1 firmware carries two host-routed links (the phone's and a headset microphone's) has not been observed. The BCM4388 result ("two host voice streams crash the firmware") is about a different chip and does not carry over.

## 1. The Airship channels on the N1

**Verified (plutil):** the DriverKit Airship configuration for this function is `/System/DriverKit/System/Library/PrivateFrameworks/AirshipDK.framework/t2026-CentauriBeta.plist`. Its name matches the driver's `AirshipDriverConfigName` = `t2026-CentauriBeta` in `ioreg`. It declares `protocol = acipc` (main IPC version 768) and these resources and transfer rings:

| Resource | Host to chip ring (id) | Chip to host ring (id) | Transfer footer bytes |
| --- | --- | --- | --- |
| `hci` | `hci-tx` (1) | `hci-rx` (7) | 260 |
| `acl` | `acl-tx` (2) | `acl-rx` (8) | 2592 |
| **`sco`** | **`sco-tx` (3)** | **`sco-rx` (9)** | **724** |
| `le` | `le-tx` (4) | `le-rx` (10) | 256 |
| `lea` | `lea-tx` (5) | `lea-rx` (11) | 260 / 268 |
| `lla` | `lla-tx` (6) | none | 1024 |
| `lmp` | none | `lmp-rx` (13) | 260 |
| `tsi` | `tsi-tx` (14) | `tsi-rx` (15) | 1304 |
| `debug` | none | `debug-rx` (12) | 1024 |
| `timesync` | (no ring) | | |

The resource list has no `audio`, `pcm`, `i2s` or other voice resource.

Compared with the BCM4388, where the ACIPC channels were `hci`/`acl`/`sco`/`tsi`/`iso`:

- `hci`, `acl` and `sco` keep their roles.
- Classic and LE data are split (`acl` and `le`).
- `iso` becomes `lea` (LE Audio, inferred from the name and from the mapping below).
- `lla` and `lmp` are new.
- The N1 equivalent of the BCM4388 `sco` channel is the Airship resource **`sco`**.

**Verified (strings and otool, `/usr/sbin/bluetoothd` arm64e):** the `APPLEPCIE` transport logs "using airship". It then opens seven channels in this order, each with its own "… init failed" message: `hci`, `acl`, `sco`, `le`, `lea`, `lla`, `lmp`. That is seven `AirshipCentauriHelperInterfaceUserClient`s, which matches `ioreg` today: seven interface clients plus one Timesync client, all created by `bluetoothd` (pid 620). The map's note of six was from an earlier count. `tsi` and `debug` are not opened by `bluetoothd`; the dext's `CentauriDebug` service uses `debug`.

**Verified (otool and raw data):** each channel has a static descriptor in `__DATA` at 0x100ba5828 + 0x40·n. The descriptor holds a default H4 packet type:

| Channel | Default packet type |
| --- | --- |
| `hci` | 4 (event) |
| `acl` | 2 |
| `sco` | **3 (synchronous data)** |
| `le` | 2 |
| `lea` | 0xFF |
| `lla` | 0 |
| `lmp` | 7 |

`sco`, `lea` and `lla` are given the higher dispatch QoS class (0x21, user-interactive); the others get 0x19.

The transmit routine near 0x1000ee424 sends each packet type to a channel:

- Commands (type 1) go to `hci`.
- ACL (type 2) goes to `acl`, `le` or `lea`, chosen by the handle.
- **SCO (type 3, and an Apple variant 0xF3) goes to `sco`.**
- ISO (type 5) goes to `lea`.

Every packet is then written with `airship_ch_interface_write`. The ring sizes are read from Airship ("airship failed to get ring sizes %s"). Oversize packets are refused.

## 2. What macOS actually does with headset voice on the N1

**Verified (log show, this Mac, 2026-11-27 13:24 to 15:01, EarStudio headset, mSBC):** each time the headset went into voice mode, `bluetoothd` logged:

- `Sco data source selected for HCI` and `RegisterScoChannel codecID: mSBC`
- `ReadScoBuffer size:725, count:1, codec:mSBC`
- `Creating HF SendThread: HCI 120 length …`, then `HF Sendthread started` and `AudioSendThread starting`. The host itself paces voice packets onto HCI every 3.75 ms.
- `HFP Stream State: Start Advanced Transport: disabled`
- On teardown, `Stack.HCI … Releasing SCO connection 0x0101` and `SCO connection handle is no longer valid. Dropping SCO data.`

One of these sessions ran for 11 minutes (14:12 to 14:23).

**Inferred:** the 725 in `ReadScoBuffer` is the `sco` ring's 724-byte transfer size plus the one-byte H4 type. The standard HCI Read Buffer Size reply cannot express 725, because its synchronous length field is one byte. So on the N1, `bluetoothd` sizes host SCO packets from the Airship ring.

**Verified (system_profiler):** the controller reports `Chipset: Apple N1`, `Transport: PCIe`, vendor 0x004C, MAC FW 26.217.0.0, PHY FW 3.1.205.0, and services including `SCO` and `LEA`.

## 3. The data-source switch, and why it does not matter here

There are four SCO data sources. Each is identified by a four-character code, found in both the CoreAudio plug-in and `bluetoothd`:

| Code | Meaning (from log strings) | `bluetoothd` route value |
| --- | --- | --- |
| `shci` | HCI | 2 |
| `sbbs` | baseband to PCM ("Highland Park I2S to PCM route selected. Forcing CVSD.") | 1 |
| `saps` | AP I2S 8 kHz | 3 |
| `sapt` | AP I2S 16 kHz | 4 |

- **Verified (otool, `BTAudioHALPlugin.driver`):** the plug-in's hands-free device constructor sets its SCO data source to `shci` (0x3d608 to 0x3d610). A property setter can change it: selector four-character code 0x73636963, 4-byte value, at 0x44030 to 0x44050. The plug-in sends the choice to `bluetoothd` as `BTAudioMsgIdSelectScoDataSource` ("XPC Send Sco Data Source"). Its data-source names list "Baseband I2S", "API2S" and "API2S16kHz".
- **Verified (otool, `bluetoothd`):** the handler that logs "Sco data source selected for …" (around 0x1005ee2cc) maps the four codes to route values 1 to 4. It then calls a per-route method (0x1003e3234) that dispatches through a vendor-command object.
- **Verified (strings):** `bluetoothd` has two vendor-command families. Broadcom (`_BCM_*`, 277 wrappers) includes `_BCM_WriteVoiceConfig`, which sends opcode 0xFC1C (verified in otool), plus `_BCM_WritePCMConfig`, `_BCM_WriteI2sPcmConfig` and `_BCM_WriteDynRouteChange`. Apple's own (`_ACI_*`, 223 wrappers) includes `_ACI_WriteVoiceConfig(VSCVoiceRouting)`, `_ACI_WriteWBSEnable` and `_ACI_SCOBufferSizeControl`. **There is no ACI I2S or PCM configuration command.**
- **Verified (otool, 0x100125b9c):** `_ACI_WriteVoiceConfig` sends vendor opcode **0xFE10** with six bytes: one byte that is 1 when the routing argument equals 1 and 0 otherwise, then `00 FF FF FF FF`. **Not determined:** which routing value `bluetoothd` passes on the N1, or when. The call goes through function-pointer tables that were not resolved.
- **Verified (ioreg, IODeviceTree):** none of the SoC's I2S devices belongs to Bluetooth. They are `audio-hp-mic`, `audio-mca-loopback`, `audio-leap-internal-loopback`, `audio-speaker`, `audio-speaker-tap`, `audio-codec-output`, `audio-codec-input` and `lp-mic-injection-device`. The device-tree `bluetooth` node holds only `transport-encoding = 9` and the address. **Inferred:** this Mac has no wired I2S or PCM voice path between the N1 and the SoC. The `sbbs`, `saps` and `sapt` routes are for other Apple platforms; "Highland Park" and "AP I2S" are iPhone-era names.
- **Spec (Bluetooth Core, Vol 4 Part E, HCI Enhanced Setup and Enhanced Accept Synchronous Connection):** each link carries `Input_Data_Path` and `Output_Data_Path`, and 0x00 means HCI. Values 0x01 to 0xFE select vendor-specific logical channels (from the spec, not checked here). **Verified (repo):** the pass-through's `accept_voice` (`crates/phone-macos/src/passthrough/policy.rs`, `ESCO_S4` and `SCO_D1`) sends both data paths as 0x00, so it asks the controller for HCI on the phone's link explicitly. Write Voice Setting (Core Vol 4 Part E 7.3.28) only sets the air coding for legacy setup and does not choose a path.

The answer to "can it be switched to HCI": it already is HCI. If firmware ever defaulted elsewhere, the per-link data path and ACI 0xFE10 are the levers. Only the first is a standard command.

## 4. Two voice links at once

- **Verified (otool and raw data, `bluetoothd`):** the incoming SCO handler (around 0x10018e5ac) refuses with "already reached max SCO connections (%d)" once the open count reaches byte 1 of stack configuration entry 0x28. That entry is filled at start-up from a static default table at 0x100b3ae50. The default struct for entry 0x28, at 0x10095ba58, starts `07 03 …`. **Inferred:** max ACL connections 7, **max SCO connections 3**.
  - The table can be overridden at run time (`OI_ConfigTable_SetConfig`); whether it is on a Mac is not known.
  - The handler also refuses while another incoming or outgoing SCO setup is in progress, so two links must be set up one after the other.
  - In the pass-through, the phone's link is hidden from `bluetoothd`, so `bluetoothd` would count only its own headset link anyway.
- **Verified (log show):** on this Mac the phone's (Galaxy A56) voice requests are declined by `bluetoothd` exactly as on the BCM4388 ("SCO/eSCO reject (HOST_REJ_RESOURCES) … SCO connect-accept declined", eight times between 15:32 and 15:48). They never overlapped a headset voice link in the 30-day log. No log line shows two SCO connections at once (no "Number of SCO Connections: 2").
- **Verified (log):** the controller grants **one** SCO buffer (`ReadScoBuffer … count:1`), the same as the BCM4388 (254 × 1). One buffer is shared flow control, not a link limit; it only means the host must pace both links through one credit.
- **Not determined:** the N1 firmware's own limit and its behaviour with two host-routed eSCO links. The N1 firmware image was not found among the readable files (`/usr/share/firmware/bluetooth` holds only Broadcom images), so it could not be inspected. Apple's own Mac use cases need only one voice link (Mac as audio gateway to one headset), so no shipped behaviour demonstrates two.

## Consequences for the pass-through on the N1 (inferred)

- The voice model is unchanged. Policy that matches H4 type 3, accepts with HCI data path and swaps payloads carries over as it is. Only the transport changes: the Airship `sco` channel instead of the ACIPC `sco` nexus.
- Expect host SCO packets up to 724 bytes of payload. `bluetoothd` itself uses 120-byte mSBC packets every 3.75 ms and 60-byte CVSD ones. The pass-through answers the phone's packets with packets of the same size, as today.
- A headset-microphone voice link beside the phone's is a firmware question that only a live, owner-approved test can settle. The headset-microphone design must keep its fallback: Mac or webcam microphone, or the AirPods AAP microphone.

## Open questions (candidates for tickets)

1. Does the N1 firmware sustain two concurrent eSCO links, both on HCI data path 0x00: the phone (CVSD/mSBC) and a headset (mSBC)? Is there a hardware error, starvation or a disconnect? This needs one live gate.
2. Does `bluetoothd` send ACI 0xFE10 (Write Voice Config) at start-up or per link, and with which routing byte? It matters if the N1 route puts `bluetoothd` on a path where it does not recognise the chip and skips Apple's vendor setup, as the BCM4388 serial route did ("Invalid chipset 0").
3. What the `lla` (transmit only, default type 0) and `lmp` (receive only) Airship channels carry. They are probably not voice, but they are new compared with the BCM4388.
4. Whether the Airship channels have one owner each, like Skywalk on the BCM4388. That decides whether any pass-through can sit between `bluetoothd` and the N1. Ticket #2 or #3 of the map may already cover it.

## Sources

- `/System/DriverKit/System/Library/PrivateFrameworks/AirshipDK.framework/t2026-CentauriBeta.plist` (plutil).
- `/System/Library/DriverExtensions/AppleCentauriBeta.dext/Info.plist` and the binary's linked frameworks (`otool -L`): `CentauriBeta`, `AirshipCentauriHelperServices` and `CentauriDebug` in the DriverKit shared cache.
- `ioreg -l` for the IOService plane (`centauri-beta@0,2`, `CentauriBeta`, `AirshipDriverDKBeta`, user clients) and the IODeviceTree plane (`bluetooth` node, `iop-audio-controller` I2S devices).
- `/usr/sbin/bluetoothd` arm64e slice, macOS 27.2.1 (26B131): strings and `otool -tV`, at the addresses cited above.
- `/System/Library/Audio/Plug-Ins/HAL/BTAudioHALPlugin.driver` arm64e slice: strings and `otool -tV`.
- `log show` of `bluetoothd` and `coreaudiod`, 2026-11-24 to 2026-11-27, on this Mac.
- `system_profiler SPBluetoothDataType`.
- Bluetooth Core Specification, Vol 4 Part E: HCI synchronous data packets (5.4.3), Write Voice Setting (7.3.28), Enhanced Setup and Enhanced Accept Synchronous Connection (7.1.45, 7.1.46). A discussion of the data-path fields with 0x00 = HCI: [linux-bluetooth, Intel offload patch](https://lore.kernel.org/linux-bluetooth/20210727084713.23038-8-kiran.k@intel.com/).
- Background on the N1 (Apple's own Wi-Fi 7, Bluetooth 6 and Thread chip, first shipped in the iPhone 17): [MacRumors](https://www.macrumors.com/2025/09/09/iphone-17-n1-chip/), [TechInsights floorplan](https://techinsights.com/ko/node/60557).
- Repository: `docs/MACOS-COEXIST.md`, `docs/MACOS-HEADUNIT-ROUTE.md`, `crates/phone-macos/src/passthrough/policy.rs`.
