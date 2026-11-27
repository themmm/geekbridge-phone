# N1 vendor HCI commands the pass-through depends on

Research for issue #5 (map: #1, Mac voice mode on the Apple N1). Date: 2026-11-27. Machine: Mac17,3, macOS 27.2.1 (26B131), Bluetooth chip "Apple N1".

## Question

On the BCM4388, the pass-through depends on three Broadcom-specific things: the vendor command 0xFC57 ("high priority connection"), the Broadcom serial-boot commands in `SERIAL_BOOT_COMMANDS` (0xFC18, 0xFC2E, 0xFC45, 0xFC4C, 0xFC4E), and the fact that `bluetoothd` does not recognise the chip on the serial path ("Invalid chipset 0"). What are the N1 equivalents? A later request added one more: does `bluetoothd` send the Apple voice-routing command 0xFE10, when, with which routing byte, and is it skipped when the chip is not recognised?

## Short answer

1. **How the chip is identified.** `bluetoothd` does not identify the chip from the controller at all. It sets a chipset number from the transport it picks at start-up. The PCIe ("APPLEPCIE") path calls `setChipset(3000)`. 3000 is `PROXIMA`, whose marketing name in the binary is "Apple N1". The H4 (serial) path never calls `setChipset`, so the value stays 0 (`THIRD_PARTY_DONGLE`). `BT_VSC_Init` then finds no vendor table for 0, logs "Invalid chipset 0", and every vendor command after that fails inside `bluetoothd` before it reaches the wire. No environment variable or parameter was found that sets the chipset on the H4 path.
2. **The 0xFC57 equivalent.** On the N1, `bluetoothd` uses the Apple ("ACI") vendor table. For classic audio links it takes a newer "unified priority" path: vendor command **0xFE23** (`_ACI_SetUnifiedPriority`). The legacy one-to-one counterpart of 0xFC57 also exists in the ACI table: **0xFE29** (`_ACI_WriteHiPrioConn`), with the same 3-byte payload `[handle lo, handle hi, enable]`. On this Mac, the live log shows the unified path being used at A2DP start and stop. 0xFE29 is wired up and marked supported for this chipset range, but its acceptance by N1 firmware is unproven.
3. **Serial boot.** `bluetoothd` contains no sender for 0xFC18, 0xFC2E, 0xFC45, 0xFC4C or 0xFC4E, on any chip. N1 firmware is loaded by the Centauri driver stack before `bluetoothd` runs. Nothing N1-specific needs answering. The existing list can stay as a guard.
4. **0xFE10 (Write Voice Config).** It is sent per voice link, not at start-up. It goes out when a voice link is set up and the voice data path changes. For the "HCI" data source it is `0xFE10 01 00 FF FF FF FF`; the first byte is 1 only for routing value 1. It goes through the same vendor table, so with "Invalid chipset 0" it is never sent.

## Method and sources

- Static analysis of `/usr/sbin/bluetoothd`, arm64e slice. Its SHA-256 is `4b60c500…82a4`. The universal binary is dated 2026-11-06. Disassembly with `otool -tV`, which annotates string references. Function tables were read from `__DATA_CONST` with a small script; the low 32 bits of each chained-fixup pointer give the target. REA had no deep provider configured (no Ghidra, Hopper, IDA or Kuna), so pseudocode was not available. All addresses below are virtual addresses in the arm64e slice.
- `bluetoothd` keeps Apple's source paths and `__PRETTY_FUNCTION__` strings in its assertion messages. Function names below come from those strings. Examples: `Stack/vsc/vsc.c`, `Stack/vsc/aci/aci_vsc.c`, `Stack/vsc/bcm/bcm_vsc.c`, `OI_STATUS _ACI_WriteHiPrioConn(OI_BD_ADDR *, uint8_t, uint32_t, BT_VSC_COMPLETE_CB)`.
- `system_profiler SPBluetoothDataType`, `ioreg -p IODeviceTree`, and `log show` for `bluetoothd`, all read-only.
- Earlier results in this repo: `docs/MACOS-COEXIST.md`, Stage 6a and the 0xFC57 section.
- Not examined in depth: `AppleCentauriBeta.dext`. Its binary is a thin DriverKit shell that links `/System/DriverKit/.../CentauriBeta.framework`, which lives in the DriverKit shared cache. `CentauriBetaPatchBay.framework` ships no binary outside the shared cache. Neither was extracted.

Each claim is marked **verified** (with how) or **inferred**.

## 1. How bluetoothd identifies the chip

### The chipset number

The chipset is one integer, kept by `setChipset` at 0x1001835a8 and stored at 0x100be18b4. `BT_VSC_Init` (0x10021192c) copies it to the VSC layer's global at 0x100bb3ef0. Read from the enum-to-name function around 0x1003e0cc0 (**verified**, disassembly):

| Value | Name |
|---|---|
| 0 | `THIRD_PARTY_DONGLE` |
| 1 to 0x19 | Broadcom parts (`BCM_4350C2` … `BCM_4388`, `BCM_4388C2`, `BCM_4399`) |
| 2000, 2001, 2002 | `APPLE_M1`, `APPLE_M2`, `APPLE_M2_5` |
| 3000 | `PROXIMA` |
| 4000 | `SRS_7922` |
| 5000, 5001 | `SRS_7923`, `SRS_7932` |
| 6000 | `APPLE_VIRTUAL` |

A second name function, around 0x1003e0f6c, maps 3000 to the string "Apple N1" and 5001 to "MTK_7932" (**verified**). `system_profiler` on this Mac reports "Chipset: Apple N1", vendor 0x004C (Apple), product 0x4A46, transport PCIe, and firmware "MAC FW Version: 26.217.0.0, PHY FW Version: 3.1.205.0". So the N1 is `PROXIMA` = 3000 (**inferred**, from the matching name string together with the transport path below).

### Where the number comes from: the transport, not the controller

The transport chooser around 0x1001ffa60–0x100200240 reads `BT_HCI_TRANSPORT` with `getenv` and splits it on `:` into transport, driver and parameters. If the variable is unset, it reads the platform settings instead. Each transport case then calls `setChipset` or not (**verified**, disassembly):

- APPLEPCIE: logs "External Bluetooth dongle not found -- setting chipset to default Apple PCIe", then `setChipset(0xBB8)`, which is 3000.
- Virtual: `setChipset(6000)`. PCIE SRS: `setChipset(5001)`. A found external dongle: `setChipset(0)`. The NVRAM setting "never": `setChipset(1)`.
- **H4** ("HCI Transport is set to H4"), H4DS, H5 and PCIE Skywalk: log a line and return. They make **no `setChipset` call**. On our route the chipset therefore keeps its initial value 0. That matches the Stage 6a log: `THIRD_PARTY_DONGLE`, then "Invalid chipset 0".

The only other callers of `setChipset` refine the value after vendor commands have already run. One reads Broadcom's verbose config version (0x1001955e0), the other a Sunrise/MediaTek one (0x100195500). Neither runs when no vendor table is loaded. No caller sets the chipset from Read Local Version (manufacturer, LMP subversion) (**verified**: all ten `setChipset` call sites enumerated). So it does not matter what the N1 answers to Read Local Version. `bluetoothd` never uses that answer to recognise the chip.

`BT_HCI_TRANSPORT` takes only transport, driver and parameters. No chipset field was found in the parser (**verified**, bounded to that parser). One environment variable, `BT_CHIP` (value "ACI BT"), exists. It only selects the C++ chip-model object built at 0x100404720, not the VSC chipset (**verified**, the `getenv` call site). On this Mac the device tree already selects that model: the `bluetooth` node has `transport-encoding = 9`, read with `ioreg -p IODeviceTree` (**verified**). That 9 leads to the same constructor path (**inferred**). So no switch was found that would make `bluetoothd` load the Apple vendor table on the serial path.

### What "Invalid chipset 0" turns off

`BT_VSC_Init` at 0x10021192c chooses a vendor function table by chipset range and copies it (0xB68 bytes) into the live table at 0x100bb4000 (**verified**):

| Chipset range | Table source | Init function | Family |
|---|---|---|---|
| 1 to 1999 | 0x100b39278 | 0x1001c5710 | Broadcom (`bcm_vsc.c`) |
| 2000 to 3999, and exactly 6000 | 0x100b37388 | 0x100114aa8 | Apple ACI (`aci_vsc.c`), N1 included |
| 4000 to 5999 | 0x100b34878 (0x100b353e0 for exactly 4000) | 0x1000aec38 | Sunrise/MediaTek (`srs_vsc.c`) |
| anything else, including 0 | none | logs "Invalid chipset %d" | none |

Every `BT_VSC_*` wrapper loads its slot from the live table. If the slot is NULL, the wrapper returns status 0xE11 ("VSC failed") without building a packet (**verified** for the three wrappers that matter here: 0x1002169bc for `WRITE_HI_PRIO_CONN`, 0x10021f9d8 for `SET_UNIFIED_PRIORITY`, 0x100216ee0 for `WriteVoiceConfig`). A second gate sits above the C layer. The dispatcher 0x1003e2d28 checks a per-feature "supported" byte table at model object +0xA8 (checker 0x1003e1018, filled by 0x1003e1198 from chipset ranges) and logs "VSC %s, not supported" otherwise (**verified**).

So with chipset 0, *all* Apple and Broadcom vendor commands are suppressed (**verified** for the mechanism). Stage 6a's traffic count agrees: 67 distinct commands, none of them vendor commands. Features that depend on them and are visibly off on the serial route:

- Wideband speech (`WBS / mSBC for HFP disabled`) and AAC-ELD voice (`UWBS / AAC-ELD for HFP disabled`). Strings such as "UWBS supported, Mac, Chipset >= BCM_4364B3" show these are gated by chipset. The disabled state is from the Stage 6 log.
- ACL priority for audio links, in both the legacy and the unified form (section 2).
- Voice routing configuration (section 4).
- The enhanced filter accept list (`enhancedFilterAcceptListSupported? 0`, from the Stage 6a log), plus the Apple LE matching, scan and coexistence commands. Inferred; not needed by the pass-through.

## 2. The high-priority command on the N1

### Which builders send what

All vendor commands go through one sender, `OI_HCI_VendorCmd` at 0x100211b88. It ORs its first argument with 0xFC00, so builders pass either the OCF or the full opcode (**verified**). A scan of all 627 calls to this sender (opcode loaded into `w0`, builder name from the nearest assertion string) gives:

| Builder (from assertion string) | Opcode | Payload | Evidence |
|---|---|---|---|
| `_BCM_WriteHiPrioConn` | 0xFC57 | handle lo, handle hi, enable (the address is resolved to an ACL handle first) | verified, 0x1001d9e60 |
| `_BCM_SetPriorityLe` | 0xFC57 | handle lo, handle hi, priority | verified, 0x1001c0acc |
| `_ACI_WriteHiPrioConn` | **0xFE29** | handle lo, handle hi, enable: same shape as 0xFC57 | verified, 0x100125788 |
| `_ACI_SetUnifiedPriority` | **0xFE23** | sub-op/version byte, handle lo, handle hi, enable, kind, length, then length bytes of parameters | verified, 0x10013cf40 |
| `_SRS_WriteHiPrioConn`, `_SRS_SetPriorityLe` | 0xFDD0 | (not examined) | verified opcode |
| `_BCM_ChangeConnectionPriority` | 0xFDA8 | handle, 1 byte | verified; not the A2DP path |

The table slot that `WRITE_HI_PRIO_CONN` calls through is +0x328. It holds `_BCM_WriteHiPrioConn` in the Broadcom table, `_ACI_WriteHiPrioConn` in the ACI table (chipsets 2000–3999 and 6000), and an SRS function in the 4000–5999 table. It is NULL in the 4000-only table (**verified**, pointers read from `__DATA_CONST`). For chipsets 2000–3999 the support table marks features 3 and 4 (`BD_VSC_WRITE_HI_PRIO_CONN`) supported (**verified**: 0x1003e13a0 stores 0x0101 at +0xAB). One detail in the `WRITE_HI_PRIO_CONN` dispatcher (0x1002169bc): for chipsets 5000–5999 it passes a per-link level (a counter plus one) instead of 0/1. For the N1's range it passes 0/1 (**verified**).

**Opcode clash, important for shared code.** The OCF 0x229 means different things per vendor. 0xFE29 is `_BCM_OlympicLESetScanEnable` on Broadcom but `_ACI_WriteHiPrioConn` on ACI (**verified**). No ACI builder uses 0xFC57 or any of the five Broadcom boot opcodes (**verified**). So a Broadcom command must never be sent to the N1, and an ACI command must never be sent to a BCM4388. The pass-through has to pick its command set per controller.

### What bluetoothd actually does for A2DP on the N1

The function that logs "setPriority for classic BT audio" (0x1003a285c) first calls the chip model's virtual method at vtable +0x9B8. If that returns true and the requester ID is 1, 2 or 32, it calls the unified setter at vtable +0x9C0 with configMask 5, logs "setPriority for classic BT audio enable … configMask … type … requesterID", and returns. Only otherwise does it fall back to the legacy `BD_VSC_WRITE_HI_PRIO_CONN` (feature 4) → slot +0x328 path (**verified**, disassembly).

This Mac's own log, on the normal PCIe route, shows the unified branch (**verified**, `log show`):

- 2026-11-27 13:20:21: `setPriority for classic BT audio enable: 1, configMask: 5, type: 20, requesterID: 2`. A2DP playback to a "JBL 150" started 0.1 s later.
- 13:24:00: the same with `enable: 0` at playback stop. Two more pairs followed with `requesterID: 1`.

The unified setter's body, `setUnifiedPriority_Internal` (0x1003c33ac), sends `BD_VSC_SET_UNIFIED_PRIORITY` (feature 0x155) through the dispatcher. A block (0x1003c35e8) calls the wrapper 0x10021f9d8, which calls slot +0xAF8 = `_ACI_SetUnifiedPriority`, opcode 0xFE23 (**verified**: slot read from the ACI table, wrapper and block disassembled). The request has a "kind" byte with values 0, 1, 0x80, 0x81, 0xC0, 0xC1. Each kind takes 2, 13, 2, 3, 4 or 2 parameter bytes from fixed offsets of the request. Kind 0 updates the same per-link requester bitmask (link +0xF8) as the legacy high-priority path. Its failure log names "basicHighPriority" and "connectionEventsThreshold". So kind 0 is the counterpart of 0xFC57 (**inferred**).

Not resolved statically:

- The first payload byte. It comes from model field +0x6E6, which is set at model init from a virtual method at vtable +0xD90 (0x1003902f8). It looks like a version or sub-op number.
- The two kind-0 parameter bytes, and how "type 20 / configMask 5" map onto them.
- Whether the N1 firmware also accepts the legacy 0xFE29. `bluetoothd` has it wired up for this chipset range but does not use it here.

The "Sending: %s" lines that would name each VSC are logged at info level and were not in the stored log, so runtime confirmation of the exact bytes is missing.

## 3. Serial-boot commands

- No builder in the VSC layer sends OCF 0x18, 0x2E, 0x45, 0x4C or 0x4E. No instruction in `__text` loads the immediates 0xFC18, 0xFC2E, 0xFC45, 0xFC4C or 0xFC4E (**verified**: all VSC sends mapped, plus an immediate search). The repo's `SERIAL_BOOT_COMMANDS` list is the Broadcom patchram/baud set from Linux tooling, not something `bluetoothd` was seen to send. That is consistent with Stage 6a, where none appeared.
- In `bluetoothd`, firmware download exists only on the PCIe Sunrise path ("PCIe Download Firmware", "SRS: Send Image Start") and in iOS-style BlueTool scripts. On the N1, firmware is loaded by the Centauri stack (`AppleCentauriBeta`, Airship) before `bluetoothd` opens the controller (**inferred**; that stack was not disassembled).
- On H4:POSIX with chipset 0, `bluetoothd`'s start-up is standard HCI only. A reset callback (`initCmdResetCB`) branches on chipset ranges, and the vendor init steps (`initVSCmdCheckInitDoneCB`, `initVSCmdSetRandomSeedCB`, `initVSCmdReadChipConfigVersionInfoCB`, `initCmdWriteBdAddrCB`) belong to the vendor table. For reference, the ACI versions are `_ACI_InitDone` 0xFF0B, `_ACI_SetRandomSeed` 0xFFF8, and `_ACI_WriteBdAddr` 0xFC06; none can be sent with chipset 0 (**verified** opcodes; **inferred** that the whole init chain is skipped, backed by Stage 6a seeing no vendor commands).

So for the N1 there is nothing new to answer locally. Keeping the five-opcode guard is harmless.

## 4. 0xFE10, Write Voice Config

- **Builder:** `_ACI_WriteVoiceConfig(VSCVoiceRouting, cb)` at 0x100125b9c, opcode 0xFE10. Payload is 6 bytes: `[routing == 1 ? 0x01 : 0x00, 0x00, 0xFF, 0xFF, 0xFF, 0xFF]` (**verified**). The Broadcom counterpart `_BCM_WriteVoiceConfig` uses 0xFC1C. It sits in slot +0x358 of the ACI table. The wrapper at 0x100216ee0 returns 0xE11 if that slot is NULL (**verified**).
- **Callers:** three small model methods. 0x1003ab600 calls `WriteVoiceConfig(1)` under feature 1 (`BD_VSC_WRITE_PCM_PARAM`). 0x1003ab690 calls `WriteVoiceConfig(0)` together with feature 6 (`BD_VSC_SET_SCO_PATH`). 0x1003abb88 calls `WriteVoiceConfig(2)` together with features 7 and 9 (`BD_VSC_WRITE_I2SPCM_INTF`, `BD_VSC_DYN_VOICE_ROUTE_CHANGE`) (**verified**). The function at 0x1003e3234 picks among them by route mode. It does nothing if the mode equals the cached one at model +0xA4. Mode 2 goes to vtable +0x1430, which is 0x1003ab600. Mode 1 goes to +0x1438, which is 0x1003ab690. Modes 3 and 4 go to +0x1440 and +0x1448 (**verified** for the call shape; slot-to-function mapping **inferred** from the vtable layout at 0x100b42e08).
- **When:** its only caller is the voice-link setup code near 0x1005ee6a4. That code logs "Sco data source selected for HCI / AP I2S 8kHz / AP I2S 16kHz / baseband to PCM for device …" and passes mode 2 for HCI, mode 3 for I2S, and mode 1 for PCM (**verified**). So 0xFE10 is **per voice link, on a change of data path**, not at start-up. For voice over HCI, the command on the N1 would be opcode 0xFE10 with a 6-byte parameter block `01 00 FF FF FF FF`. As an H4 packet that is `01 10 FE 06 01 00 FF FF FF FF` (**inferred**: chain verified statically, not observed on the wire).
- **Chip not recognised:** with chipset 0 there is no table, so the wrapper returns 0xE11 and nothing is sent. The dispatcher's support check would also refuse (**verified** mechanism). On the serial route the N1 therefore keeps whatever voice routing its firmware defaults to. Stage 6 on the BCM4388 shows the daemon still logging "Sco data source selected for HCI" there, so it took this path and silently dropped the command.

## What this means for the pass-through on the N1

- High priority for the headset's audio link during a call: replace 0xFC57 with an N1 command. First candidate: **0xFE29 `[handle lo, handle hi, 01/00]`**. It is the same shape as today's 0xFC57, it is in Apple's ACI table, and it is marked supported for this chipset range. If the N1 rejects it, the fallback is **0xFE23** kind 0, which needs the unresolved bytes above. Hide the Command Complete from the daemon as today.
- Never send 0xFC57 to the N1 (it is not in the ACI set) or 0xFE29 to a BCM4388 (it is LE scan enable there). The high-priority opcode and payload belong to the controller-transport seam named in the map.
- If the phone's voice link must run over HCI and the N1's default routing is not HCI, the pass-through would send `0xFE10 01 00 FF FF FF FF` itself before accepting the phone's voice link. Whether that is needed is issue #4's question.
- Nothing new is needed for serial boot.

## Open questions

- Does N1 firmware accept 0xFE29? What does it answer for an unknown vendor opcode such as 0xFC57: status 0x01 (Unknown HCI Command), or something else? Only a live command answers this. The first N1 pass-through run with the pass-through's own command logged would settle it.
- The exact 0xFE23 bytes `bluetoothd` sends at A2DP start on the N1: the model byte from vtable +0xD90, and the kind-0 parameters for "type 20, configMask 5". This needs either deeper static work (a decompiler, or resolving the N1 model's vtable +0xD90 and +0x9C0 targets) or a capture of the PCIe-path traffic, which nothing here can tap read-only.
- What the N1 reports in Read Local Version (manufacturer, LMP subversion). `bluetoothd` does not use it to identify the chip, but the first pass-through run should log it.
- Does the N1 default to HCI voice routing without 0xFE10? (Issue #4.)
- The vtable used for slots +0x1430 to +0x1448 was found by layout. It was not tied to the N1 model class by RTTI, because the binary carries none.

## Evidence addresses (arm64e slice of `/usr/sbin/bluetoothd`, macOS 27.2.1)

| What | Address |
|---|---|
| `OI_HCI_VendorCmd` (ORs 0xFC00) | 0x100211b88 |
| `BT_VSC_Init` (chipset → table) | 0x10021192c |
| `setChipset` / `getChipset` | 0x1001835a8 / 0x10018359c |
| Transport chooser (`BT_HCI_TRANSPORT`, H4 branch) | 0x1001ffa60–0x100200240 |
| Chipset name functions | 0x1003e0cc0, 0x1003e0f6c |
| Vendor tables BCM / ACI / SRS | 0x100b39278 / 0x100b37388 / 0x100b34878 |
| `_ACI_WriteHiPrioConn` (0xFE29), slot +0x328 | 0x100125788 |
| `_ACI_SetUnifiedPriority` (0xFE23), slot +0xAF8 | 0x10013cf40 |
| `_ACI_WriteVoiceConfig` (0xFE10), slot +0x358 | 0x100125b9c |
| `_BCM_WriteHiPrioConn` / `_BCM_SetPriorityLe` (0xFC57) | 0x1001d9e60 / 0x1001c0acc |
| "setPriority for classic BT audio" | 0x1003a285c |
| `setUnifiedPriority_Internal` | 0x1003c33ac |
| VSC dispatcher / support check / support-table fill | 0x1003e2d28 / 0x1003e1018 / 0x1003e1198 |
| Voice route mode switch / SCO data source caller | 0x1003e3234 / 0x1005ee6a4 |
| Chip-model factory (`BT_CHIP`) | 0x100404720 |
