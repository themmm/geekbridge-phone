# How bluetoothd boots and owns the N1, and what a transport override does to it

Research for issue #3 of the map "Mac voice mode on the Apple N1 (Mac17,3)" (#1). Mac17,3, macOS 27.2.1 (26B131). Everything here was read from this Mac without changing it: static reading of Apple binaries, the IORegistry, launchd plists and the unified log. No daemon was restarted and no user client or channel was opened.

Each claim is marked **verified** (with how) or **inferred** (with why). Addresses are virtual addresses in the arm64e slice of `/usr/sbin/bluetoothd` from 26B131. They will move with every macOS update.

## Short answer

- **Who boots the chip:** `centaurid` (`/usr/libexec/centaurid`), not `bluetoothd`. It is launched by IOKit matching on the Centauri manager, and it boots the whole N1 (one personalised firmware image with Wi-Fi, Bluetooth and the controller CPU) through `CentauriBooter.framework`. `bluetoothd` loads no firmware for the N1.
- **How bluetoothd picks its transport:** it reads `BT_HCI_TRANSPORT` first, with no internal-build or chip check in front of it. If the variable is unset it reads the device tree property `transport-encoding` on the `bluetooth` node (here `9`), which a `bt-transport-override=` boot-arg can replace. Value 9 selects the transport named `APPLEPCIE`, which logs "using airship" and talks to the chip through Airship and `CentauriController.framework`. The log line "BT_HCI_TRANSPORT not set - Attempting to read from plist." is stale wording: no plist is read, the device tree and the boot-args are.
- **What the override does on the N1:** with `BT_HCI_TRANSPORT=H4:POSIX:<pty>,115200`, `bluetoothd` opens the pty and never creates a `CentauriController` handle or an Airship channel. The chip-reset step it runs at every start calls a reset hook that the H4 transport does not have. So the N1 is **not reset** by the new daemon. The daemon still logs "Function Level Reset (FLR) of Bluetooth PCIe transport -- Completed", but that line is printed whenever the hook returns 0, including when there is no hook.
- **What the old daemon's exit does:** `bluetoothd`'s own teardown of the `APPLEPCIE` transport destroys its seven Airship interfaces and its timesync channel and frees its controller handle. It calls no reset and no power function. The firmware is `centaurid`'s, so the chip should stay booted with its Bluetooth rings closed and free. That last part is inferred and wants one live look.
- **What bluetoothd sends first on the serial path:** nothing at open. The `POSIX` driver only opens the device, takes it exclusively and sets raw mode and the speed. The first bytes are the generic stack's HCI init. By the step names that begins with HCI Reset (`01 03 0C 00` in H4 framing), then the usual reads. With the chip unidentified (chipset 0) there is no firmware download and no Apple vendor command. A pass-through only has to forward that traffic, as on the BCM4388.
- **The way back resets the Bluetooth function:** a normal start (no variable) resets the N1's Bluetooth function through `CentauriControllerReset` before it opens the transport. The Beta driver counts these resets against an FLR limit. Past the limit it escalates to a full chip reset, which also takes Wi-Fi down. The limit and its time window are not known yet.

## Who boots the N1

**Verified (launchd plist):** `/System/Library/LaunchDaemons/com.apple.centaurid.plist` starts `/usr/libexec/centaurid` on IOKit matching events: a device tree node named `centauri` with the property `ManagerStartResult`, the provider class `AppleCentauriManager`, and an `IOUserService` named `CentauriControl` with `RequireClient = true`. It vends the Mach service `com.apple.centaurid.xpc`. `KeepAlive` is on crash only.

**Verified (otool -L, strings):** `centaurid` links `CentauriBooter`, `CentauriController` and `AirshipCentauriHelper`. Its strings cover booting ("failed to boot chip", "retrying boot", boot-retry counts), chip power ("power on failed", "power off failure ... reason: boot failures"), recovery ("reset failed, falling back to power cycle"), low-power mode, power tables, and the Bluetooth firmware crash-log sections (`BTMAIN`, `BT_CRASH_INFO`).

**Verified (strings of `CentauriBooter`, extracted from the dyld shared cache with Apple's `dsc_extractor.bundle`):** the booter sends a ROM image and a second-stage image, opens the "CCHI" stage, processes a personalised `ftab` firmware (it inserts calibration and low-power-mode data, and holds alpha and beta parts), and resets the chip before it boots. **Inferred:** "beta" is the Bluetooth function, matching `centauri-beta@0,2` in the IORegistry, so the Bluetooth firmware comes from that same booter run and not from `bluetoothd`.

**Verified (IORegistry):** `IODeviceTree:/centauri` has `ManagerStartResult = Yes`, `WiFiHardwareHealthy = Yes` and `BTHardwareHealthy = Yes`. `CentauriBeta` (the Bluetooth function's dext service) shows `BootComplete = Yes`. `IOSystemStateNotification` carries `com.apple.centauri.reset.bluetooth = {InReset=No}`, and the same for `ccpu` and `wifi`.

**Verified (disassembly):** `bluetoothd` skips its own calibration upload when the device tree transport is 9 (`FindTransportType` results compared with 9 at `0x10059460c` and `0x1005948b0`). Its Broadcom firmware files in `/usr/share/firmware/bluetooth` (`*.hex`, `*.dfu`) belong to other Macs' chips.

**Verified (entitlements):** `bluetoothd` holds `com.apple.centaurid.xpc`. Its only `centaurid` call found by string is the low-power-mode reboot (`LPMManager::CENRebootIntoLowPowerMode`). **Inferred:** that is the Find My low-power path at shutdown, not part of normal start-up.

**Not seen in the log:** this Mac has been up since 14 November and the boot-time messages of `centaurid` and `bluetoothd` have aged out. The order above comes from code, not from a boot log.

## How bluetoothd picks its transport

All verified by disassembly of the function at `0x1001ffa28` (transport selection) and its callers.

1. It calls `getenv("BT_HCI_TRANSPORT")` as its first real step. If the variable is set, it copies at most 255 characters and splits them on `:`. The first token is looked up by name in the transport table at `0x100b3a4c0`, the second in the driver table at `0x100b3a528`. The rest (`path,baud`) is stored as the driver's parameter. No chipset is set on this path, so the chipset stays 0. That is the "Invalid chipset 0" seen on the BCM4388.
2. Only if the variable is unset does it log "BT_HCI_TRANSPORT not set - Attempting to read from plist." and call `FindTransportType` (`0x10016e124`, a `dispatch_once` wrapper around `0x10016e15c`). That reads the 4-byte `transport-encoding` from the device tree node `marconi-bt` or `bluetooth`. Then it scans `kern.bootargs` for `bt-transport-override=<n>` (n below 13 replaces the value) and `bt_pcie_srs=1|2` (forces 8, PCIe SRS). No plist is read anywhere on this path.
3. A jump table maps the value to a transport. On this Mac the device tree value is **9** (verified: `"transport-encoding" = <09000000>` on the `bluetooth` node, `kern.bootargs` empty). Value 9 sets the chipset to 3000 ("External Bluetooth dongle not found -- setting chipset to default Apple PCIe") and selects the transport and driver named `APPLEPCIE`. For comparison, 7 is "PCIE Skywalk" (the ACIPC/Skywalk path of the BCM4388 Macs), 8 is PCIe SRS, 1 is H4, 2 H4DS, 3 H4BC, 4 H5, 0 USB, 10 virtual, 11 USB SRS.
4. The third-party-dongle logic (`bluetoothHostControllerSwitchBehavior` in NVRAM, `bluetoothExternalDongleFailed`, `bluetoothInternalControllerInfo`) runs only on the unset-variable path.

Transport names in the table: `USB`, `H4`, `H4DS`, `H4BC`, `H5`, `APPLEBT`, `VIRT`, `PCIE`, `PCIESW`, `PCIESUN`, `APPLEPCIE`. Driver names: `USB`, `POSIX`, `APPLEBT`, `VIRT`, `PCIE`, `PCIESW`, `PCIESUN`, `APPLEPCIE`. `USBSRS` is a log string, not a table name.

**Is the override still honoured in this build?** Verified statically: yes. The `getenv` is unconditional, and the three start-up callers (`0x10016d368`, `0x10016d3a8`, `0x10016d48c`) call the selection function without any check of `os_variant`, AppleInternal or chip type first. Whether launchd still passes a `launchctl setenv` variable to `bluetoothd` on 27.2.1 is not checked here. It did on 27.2 (26B123), and nothing in the plist (`EnvironmentVariables` holds only `OS_ACTIVITY_ENABLE_DYNAMIC`) suggests a change.

## The normal path on the N1: APPLEPCIE over Airship

Verified by disassembly of the `APPLEPCIE` transport (descriptor at `0x100ba5a88`) and driver (`0x100ba59f0`):

- Open (`0x1000ee0ac`): logs "using airship". Checks that the weak-linked Airship and `CentauriController` symbols are present ("failed to load airship framework", "failed to load controller framework"). Creates a timesync channel (`airship_ch_timesync_*`), then seven Airship interfaces through the helper at `0x1000ee73c` (`airship_ch_interface_create`, `set_queue`, `set_read_handler`, `open`, `get_ring_sizes`). Then it creates a controller handle with `CentauriControllerCreateWithParameters(2, …)` and registers an error handler. The failure strings name the seven interfaces: hci, acl, sco, le, lea, lla, lmp. **Verified (IORegistry):** under `AirshipDriverDKBeta` there are exactly seven `AirshipCentauriHelperInterfaceUserClient` and one `AirshipCentauriHelperTimesyncUserClient`, all created by `pid 620, bluetoothd`. The map's "six" should read seven.
- Reset hook (slot `+0x70`, `0x1000ee650`): logs "Apple PCIe FLR". If no controller handle exists yet, it logs "APPLE PCIe reset before transport init" and creates one. Then it calls `CentauriControllerReset(handle, 70000 ms)`. The second argument is a millisecond timeout: the C++ symbol in `CentauriController` is `CentauriController::reset(std::chrono::milliseconds, unsigned long long)`. **Inferred:** the first argument of `CentauriControllerCreateWithParameters` (2) selects the Beta (Bluetooth) function, the PCIe function number of `centauri-beta@0,2`.
- Teardown (`0x1000edcd8`): destroys the seven interfaces, closes and destroys timesync, cancels notifications, and calls `CentauriControllerFree`. There is no reset, power or `centaurid` call in it.

All of `bluetoothd`'s `CentauriController*` and `airship_*` imports are called only from the module at `0x1000ed000`–`0x1000eed00` (verified: every call site of those stubs is in that range).

## The chip-boot step that runs at every start

Verified by disassembly of the function around `0x1003c6a90`–`0x1003c77b0` (it logs "Booting chipset simple and fast" and records `BTChipBootupTimeStart`):

1. It runs transport selection (with the dongle check). If that fails it returns at once.
2. If the **device tree** transport is 9 (not the chosen one: `FindTransportType` ignores the variable), it reads `BTHardwareHealthy` from `IODeviceTree:/centauri`. If that is false, it sleeps 10 seconds and returns error `0x18`. Here it is `Yes`.
3. It then calls the chosen transport's reset hook through `0x10016d518`. That helper loads slot `+0x70` of the current transport descriptor and returns 0 if the slot is empty.
4. If the result is 0 it logs " %s of Bluetooth PCIe transport -- Completed", with "Function Level Reset (FLR)" or "PowerCycle" filled in.

With `APPLEPCIE` the hook is `0x1000ee650`, a real reset of the Bluetooth function. With `H4` (descriptor at `0x100ba5538`) slot `+0x70` is empty (verified by reading the descriptor's chained-fixup pointers), so **nothing is reset** and the "Completed" line is printed anyway.

The same holds for the BCM4388 path (device tree value 7). There the step first checks a boolean on `AppleConvergedIPCOLYBTControl` to choose PowerCycle (slot `+0xa0`) or FLR (slot `+0x70`). H4 has neither, so both are no-ops. **Correction to `docs/MACOS-COEXIST.md` (inferred from this build; the Mac mini ran 26B123):** the "Function Level Reset (FLR) of Bluetooth PCIe transport -- Completed" line on the serial path did not reset the chip. The status -12 seen there after the restart must have another cause, for example the ACIPC driver reacting when the old daemon's channels closed. The race fix in stage 6a stays right in practice; only the explanation changes.

Two more start-up steps check the device tree value and so still run on the N1 under the override (verified, `StackManager::initTransport` around `0x10058d298`): registering the "APPLE PCIe" error handler (`0x1000ed274`) and the timesync handler (`0x1000ed684`). Both only store a block and return success when no controller or timesync handle exists, so under H4 they touch nothing. The log-collection path (`0x1000ed86c`), which can create a controller handle on its own and call `CentauriControllerCollectLogsWithOptions`, is reached only from fatal-error and watchdog paths gated on an Apple PCIe chipset (3000 to 3999). Under H4 the chipset is 0, so it is not reached.

## The serial path: what bluetoothd does and sends

Verified by disassembly:

- `POSIX` driver open (`0x1000d5c78`): splits the parameter on `,`, defaults to `/dev/cu.BLTH`, waits up to 15 seconds for the path to appear ("UART open(%s) took %d milliseconds…"), sets `TIOCEXCL`, `cfmakeraw`, `cfsetspeed`, `tcsetattr`, plus one more `ioctl`. It writes nothing.
- `H4` transport open (`0x1000d7594`): calls the driver open, then starts the reader. It writes nothing.
- The first bytes therefore come from the generic HCI init chain. **Inferred** from its step names in order (`initCmdReset`, `initCmdReadLocalVersion`, `initCmdReadSupportedCommands`, `initCmdReadBdAddr`, `initCmdReadLocalFeatures`, …, event masks, LE buffer sizes, host flow control): an HCI Reset first, then reads. That matches the BCM4388 run: 67 distinct commands, none vendor-specific, none of the Broadcom serial-boot commands, nothing answered locally.
- With chipset 0 no firmware is downloaded (the Broadcom mini-driver and patchram paths are keyed to chipsets) and no Apple vendor commands are sent. On the N1, as on the BCM4388, a helper only has to forward. Whether the N1 firmware accepts a host HCI Reset arriving through a second process's Airship channel is a question for #2, #5 and #6.

## Answers to the ticket's sub-questions

| Question | Answer | Basis |
| --- | --- | --- |
| Transport choice without the variable | Device tree `transport-encoding` = 9, replaceable by the boot-arg `bt-transport-override`. Gives `APPLEPCIE` ("using airship") and chipset 3000. No plist. | Verified, disassembly and IORegistry |
| Transport choice with the variable | Variable first, no gate. Name lookup in the transport and driver tables. Chipset stays 0. | Verified, disassembly |
| Who loads firmware | `centaurid` through `CentauriBooter` (personalised ftab with alpha and beta parts). Not `bluetoothd`, not the dext. | Verified (launchd plist, linkage, strings). That beta = Bluetooth is inferred |
| Is the chip reset when bluetoothd restarts with H4 | No. The H4 descriptor has no reset hook. The "FLR … Completed" log line is printed anyway. `com.apple.centauri.reset.bluetooth` should stay `InReset=No`. | Code verified. The IORegistry outcome is inferred |
| Does the chip stay booted and reachable over Airship for another process | Booted: yes, inferred. Nothing in `bluetoothd`'s teardown or H4 start resets or powers it, and the boot belongs to `centaurid`. Reachable: depends on the access gate (#2, #6). | Inferred |
| Does closing bluetoothd's Airship clients power it down | Not on `bluetoothd`'s side (no reset or power call in teardown). What the Airship driver does when the rings close ("informing userspace of stoppage", power states) is not read. | Partly verified |
| What bluetoothd sends first on the serial path | Nothing at open. Then HCI Reset and the standard reads. No vendor or boot commands while the chipset is 0. | Open path verified. Command order inferred, backed by the BCM4388 run |
| Is the override honoured in this build | Yes, statically: unconditional `getenv`. Delivery by launchd on 27.2.1 not checked. | Verified (code) |

## Open uncertainties

- **What the old daemon does on SIGTERM before the transport teardown.** It may send HCI commands (Reset, power off) to the chip. The N1 would then be in a reset-by-HCI state, which is harmless for a pass-through, but this is unread.
- **Whether the Airship/Beta dext reacts to all Bluetooth rings closing**, for example by putting the Bluetooth function into a low-power state that a newcomer must wake. The strings show power-state handling and "deferring due to low power", but the code was not read.
- **The FLR limit.** Every return to the normal path costs one Bluetooth-function FLR. The Beta driver has a limit ("FLR limit (%u) reached", "escalate FLR failure", boot-arg override) and `bluetoothd` knows the outcomes "FLR limit" and "full chip reset". A full chip reset also drops Wi-Fi. The value and its window are not known. That matters for test loops.
- **Delivery of `launchctl setenv` to `bluetoothd` on 27.2.1:** not tried here (forbidden in this ticket).

## Sources and methods

- `/usr/sbin/bluetoothd` (26B131): arm64e slice taken with `lipo`, disassembled with `otool -tV`, read around the string references named above. The transport and driver descriptors were decoded from `__DATA` by reading their chained-fixup pointers. REA could not be used for deep analysis: none of its decompiler providers (Ghidra, Hopper, IDA, Kuna) is installed on this Mac. Its inventory providers were available but not needed.
- `CentauriController`, `CentauriBooter`, `Airship`, `AirshipCentauriHelper`, `Centauri` (system dyld shared cache) and `CentauriBeta`, `AirshipCentauriHelperServices`, `AirshipDK` (DriverKit dyld shared cache): extracted into a scratch folder with `/usr/lib/dsc_extractor.bundle`, then read with `strings` and `nm`.
- `/usr/libexec/centaurid`: `otool -L`, `strings`.
- `/System/Library/DriverExtensions/AppleCentauriBeta.dext/Info.plist`: `plutil -p`. Its executable is a thin shim; the logic lives in the DriverKit `CentauriBeta` framework.
- `/System/Library/LaunchDaemons/com.apple.bluetoothd.plist` and `com.apple.centaurid.plist`: `plutil -p`.
- `codesign -d --entitlements -` on `bluetoothd`.
- `ioreg -l` (service plane and `IODeviceTree` plane), `sysctl kern.bootargs`, `sw_vers`, `sysctl hw.model`.
- `/usr/bin/log show` for `centaurid` and `bluetoothd`, 14 days back. The boot-time messages had aged out.
- Earlier live results on the BCM4388: `docs/MACOS-COEXIST.md`, stage 6a.
