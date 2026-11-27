# Supported third-party access to the N1 Bluetooth controller

Research for issue #9 of the map "Mac voice mode on the Apple N1 (Mac17,3)" (#1), 2026-11-27. Public sources only: Apple developer documentation, the macOS 27.2 and DriverKit 27.2 SDK headers that ship with Xcode, Apple's published XNU source, Apple Developer Forums answers by Apple DTS engineers, and a few first-hand third-party reports. No Apple binary was analysed for this note and nothing on the Mac was changed. Every claim is marked **verified** (with a quoted or read source) or **inferred**.

The question: is there any path Apple actually grants to a third-party developer for what Mac voice mode needs, which is to carry an Android phone's hands-free call voice over the Mac's built-in Bluetooth? Four candidates were checked:

1. a DriverKit entitlement that lets our app open Apple's `com.apple.driver.AppleCentauriBeta` dext;
2. a public Bluetooth API on macOS that acts as the hands-free (HF) side of HFP and carries SCO audio;
3. any other public route (CoreBluetooth, AVAudioSession or Core Audio routes, a DriverKit Bluetooth family, raw HCI);
4. a documented entitlement request process that covers this case.

## Short answer

- **No supported path exists today.** No public source describes a way for a third-party app to reach the built-in controller's HCI, ACL or SCO data, or to get call voice from a phone through `bluetoothd`.
- **The DriverKit gate is real and per-dext.** On macOS the kernel lets an app open a dext's user client only if the dext has `allow-any-userclient-access` or the app's signed `userclient-access` list names that dext's bundle ID (verified, XNU source and DTS). Apple's Beta dext has no allow-any entitlement (#2). So we would need `userclient-access` naming `com.apple.driver.AppleCentauriBeta`.
- **Apple documents no way to get that for someone else's dext.** The request process is described for your own hardware and your own drivers. "Allow other developers to use your system extensions" is something the dext's owner requests (verified). No public source shows Apple granting `userclient-access` for an Apple dext, and for the closest Apple-private gate (`com.apple.private.driverkit.driver-access`, used for Apple's Wi-Fi dext) DTS says "There's no way for a third-party developer to get a profile that authorises an Apple private entitlement" (verified). Even with the entitlement, the dext itself can refuse the client (verified, DTS). Getting this grant is inferred to be practically impossible.
- **The one public HF-role API does not carry audio on current Macs.** `IOBluetoothHandsFreeDevice` is still in the macOS 27.2 SDK, not deprecated, and documents `transferAudioToComputer()` ("Moves the audio for current and future calls to a Mac") and `connectSCO` (verified). But the SCO part fails on Apple Silicon with `kIOReturnUnsupported`, both in this project's own tests and in independent public reports, and `bluetoothd` declines the phone's SCO request (verified as reports, not as an Apple statement). Apple has said nothing public about it.
- **Nothing else fits.** CoreBluetooth has no HFP or SCO API and its classic connection events are not on macOS; AVAudioSession is not a macOS API; DriverKit has no Bluetooth family; IOBluetooth has no public raw HCI and its SCO audio-device functions are deprecated since 10.9 (all verified). Apple's kernel extension page says of its Bluetooth KPIs: "Bluetooth 'Classic' is no longer supported" (verified).
- **The only open door is asking.** A Feedback report or a DTS incident asking Apple to fix the HF-role audio in `IOBluetoothHandsFreeDevice`, or to grant `userclient-access` to the Beta dext, costs little. Nothing in public sources suggests either will succeed (inferred).

## 1. DriverKit user-client access to Apple's dext

### How the kernel decides

**Verified (Apple XNU source).** `IOUserServer::serviceNewUserClient` in [iokit/Kernel/IOUserServer.cpp](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/Kernel/IOUserServer.cpp) (tag `xnu-12377.1.9`, imported 2025-10-16) runs these checks on macOS, in this order:

1. If the client has `com.apple.private.driverkit.driver-access` and its required entitlements match the driver's, the client passes.
2. If the dext has `com.apple.developer.driverkit.allow-any-userclient-access`, the client passes.
3. Otherwise the client passes only if its `com.apple.developer.driverkit.userclient-access` array contains the service's bundle ID. Failure is logged as "UC failed userclient-access check, needed bundle ID …".
4. After that, the user client's own `IOServiceDEXTEntitlements` property is checked against the client's entitlements. So the dext can demand further entitlements per user client.

Before any of this, the dext's own `NewUserClient` runs and receives the client's entitlements, so it can refuse. The key strings are defined in [iokit/IOKit/IOKitKeys.h](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/IOKit/IOKitKeys.h).

**Verified (DTS, Kevin Elliott, Feb 2025, accepted answer, [thread 774297](https://developer.apple.com/forums/thread/774297)):** "DEXT have TOTAL control over who connects to them. The entitlement's here control who is allowed to 'ask' to connect but the DEXT itself can accept or reject whatever it wants." And: "On macOS, the 'com.apple.developer.driverkit.userclient-access' entitlement defines exactly which DEXT a process can connect to. The value of that entitlement is an array of strings, where each entry in the array is the bundle ID of the DEXT that process can connect to." In March 2025 he added that `allow-any-userclient-access` "requires approval from Apple, just like 'com.apple.developer.driverkit.userclient-access.'" In October 2026, in the same thread, he pointed to `IOUserServer::serviceNewUserClient` as the code that does the check.

**Verified (Apple documentation).** [`com.apple.developer.driverkit.userclient-access`](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.driverkit.userclient-access): "Add this entitlement to your app that opens the IOUserClient. Set its value to an array of bundle IDs of driver extensions that you want to use with DriverKit." [`com.apple.developer.driverkit.allow-any-userclient-access`](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.driverkit.allow-any-userclient-access): "Add this entitlement to your dext that contains an IOUserClient implementation. This entitlement allows any application to connect to the dext without having to specify bundle IDs."

**Verified ([DTS, thread 688141](https://developer.apple.com/forums/thread/688141), Aug 2021):** the entitlement "will need to be added to your provisioning profile with content identical to what is in your entitlements file. That includes the specific bundle ID of the dext you are attempting to connect to." **Verified ([DTS, Kevin Elliott, thread 767152](https://developer.apple.com/forums/thread/767152), Nov 2024):** "the user client entitlement IS tied to a specific bundle ID."

**Verified (from #2, signatures on this Mac).** `bluetoothd` holds `userclient-access = [com.apple.driver.AppleCentauriBeta]`; the Beta dext has no `allow-any-userclient-access`. So the path for us is check 3: our app would need a provisioning profile that authorises `userclient-access` with `com.apple.driver.AppleCentauriBeta` in it.

Note that `userclient-access` is a `com.apple.developer.*` key, not a `com.apple.private.*` key. It is the same entitlement third-party apps use to reach their own dexts. Nothing in the kernel check treats an Apple dext's bundle ID differently (verified, source). The barrier is whether Apple will put that bundle ID into a third-party profile.

### How the entitlement is requested

**Verified ([Requesting Entitlements for DriverKit Development](https://developer.apple.com/documentation/driverkit/requesting-entitlements-for-driverkit-development)).** Before requesting, Apple asks the developer to gather "The transport mechanism for your hardware. DriverKit supports USB, PCI, HID, networking, and serial devices", "Your company's hardware vendor ID for the type of devices", "Brief descriptions of the devices" and "A brief description of the app you'll use to install the driver." The steps are: "Apply for the DriverKit entitlement and specify the entitlements you need" and "Provide a description of the apps you'll use to support your hardware." "Apple ties any requested entitlements to your development team's profile."

**Verified ([System Extensions and DriverKit](https://developer.apple.com/system-extensions/)):** "If you plan to deploy drivers built with DriverKit, allow other developers to use your system extensions, or use the EndpointSecurity API, you'll need to request an entitlement from Apple." The form is at `https://developer.apple.com/contact/request/system-extension/`.

**Verified ([Capability requests](https://developer.apple.com/help/account/capabilities/capability-requests), [Provisioning with managed capabilities](https://developer.apple.com/help/account/reference/provisioning-with-managed-capabilities)).** Managed capabilities "require approval from Apple to use", are requested by the Account Holder from an App ID's Capability Requests tab, and the reviewer applies "the criteria used to validate each request". Neither page names a DriverKit user-client capability or any Bluetooth capability, and the [macOS supported capabilities](https://developer.apple.com/help/account/reference/supported-capabilities-macos) page lists no Bluetooth capability.

**Inferred.** The whole process is framed around your own hardware (your vendor ID, your devices) and your own dexts. Opening another developer's dext is framed as that developer's request ("allow other developers to use your system extensions"). Apple is the owner of `AppleCentauriBeta` and has not opened it. No public source, forum answer or report was found in which Apple granted `userclient-access` for one of its own dexts to a third party.

### The closest precedent: Apple's own Wi-Fi dext

**Verified ([DTS, Quinn, thread 756747](https://developer.apple.com/forums/thread/756747), Jun 2024).** A developer's app, using the private Apple80211 framework, failed for lack of `com.apple.private.driverkit.driver-access` (the gate to Apple's Wi-Fi dext). Quinn: "this is a restricted entitlement and thus must be authorised a profile. There's no way for a third-party developer to get a profile that authorises an Apple private entitlement." He sent the developer to the public Core WLAN framework instead.

**Inferred.** This is the same pattern as our case: an Apple dext behind a private client framework, with a public framework as the supported route. For Bluetooth the public framework is IOBluetooth (section 2), which does not offer what we need. The Beta dext happens to use the `developer` key instead of the `private` key, but that does not make a grant likely.

### Other DriverKit options

**Verified (DriverKit 27.2 SDK).** The SDK's frameworks are AudioDriverKit, BlockStorageDeviceDriverKit, HIDDriverKit, MIDIDriverKit, NetworkingDriverKit, PCIDriverKit, SCSIControllerDriverKit, SCSIPeripheralsDriverKit, SerialDriverKit, USBDriverKit, USBSerialDriverKit and VideoDriverKit. There is no Bluetooth family; "Bluetooth" appears only as a transport-type constant in AudioDriverKit and VideoDriverKit and as an error subsystem.

**Verified ([`com.apple.developer.driverkit.transport.pci`](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.driverkit.transport.pci)):** "An array of PCI device descriptors that your custom driver supports." The request page asks for "Your company's hardware vendor ID".

**Inferred.** A PCI dext that matches the N1's Bluetooth function (Apple vendor ID `0x106b`) would need Apple to grant a PCI match on its own vendor ID to a third party, and it would displace Apple's driver, which turns system Bluetooth off. That is the lesser "system Bluetooth off" route of the map and is not a supported route either.

**Verified ([DTS, Quinn, thread 720700](https://developer.apple.com/forums/thread/720700), Nov 2022):** on macOS, "some entitlements must be authorised by Apple even for development work." Apple's [System Extensions page](https://developer.apple.com/system-extensions/) adds: "While your request is in review, you can test system extensions on your Mac by temporarily turning off System Integrity Protection." That is ruled out for us.

## 2. IOBluetooth as the hands-free side of HFP

**Verified (Apple documentation and the macOS 27.2 SDK).** IOBluetooth has a public HF-role class:

- [`IOBluetoothHandsFreeDevice`](https://developer.apple.com/documentation/iobluetooth/iobluetoothhandsfreedevice): "An object you use to manage phone calls on a connected Bluetooth hands-free phone or headset." Its header says `initWithDevice:delegate:` creates "a new IOBluetoothHandsFreeDevice to act as a hands free device". It offers dial, accept, end, hold, DTMF, SMS and AT commands.
- [`transferAudioToComputer()`](https://developer.apple.com/documentation/iobluetooth/iobluetoothhandsfreedevice/transferaudiotocomputer()): "Moves the audio for current and future calls to a Mac."
- The superclass [`IOBluetoothHandsFree`](https://developer.apple.com/documentation/iobluetooth/iobluetoothhandsfree) has `connectSCO`, `disconnectSCO`, `isSCOConnected` and the delegate callbacks `scoConnectionOpened:` and `scoConnectionClosed:`.
- In the 27.2 SDK header (`IOBluetoothHandsFreeDevice.h`, "Copyright (c) 2010, 2023") the class is `API_AVAILABLE(macos(10.7))` with no deprecation. Only two driver-ID helpers in `IOBluetoothHandsFree.h` are deprecated (10.8).

So on paper this is exactly the supported API Mac voice mode needs. The app already uses it for the call-control link (`crates/phone-macos/native/iobt.m`).

**Verified (this project, [docs/MACOS-DRIVER-SPIKE.md](../MACOS-DRIVER-SPIKE.md) and [docs/MACOS-COEXIST.md](../MACOS-COEXIST.md)).** On Apple Silicon, `connectSCO` fails with `0xE00002C7` (`kIOReturnUnsupported`); when the phone opens the voice link, `bluetoothd` rejects it with "SCO/eSCO reject (HOST_REJ_RESOURCES) ... SCO connect-accept declined", and no Core Audio device appears.

**Verified (independent public reports, not Apple statements):**

- [icoainc/phonebt#3](https://github.com/icoainc/phonebt/issues/3) (2026-11-08): "macOS logs `Failed to open SCO connection` with `-536870201` (`kIOReturnUnsupported`)" and asks "Is SCO audio supported on Apple Silicon, or is another approach required?" No answer.
- [icoainc/phonebt#1](https://github.com/icoainc/phonebt/issues/1) (2026-09-24, MacBook Air M5, macOS 27.0, Samsung phone): the HFP control link works, but `bluetoothd` logs "SCO/eSCO reject (HOST_REJ_RESOURCES) … SCO connect-accept declined" about once a second, and no Bluetooth audio device for the phone appears.
- [hari157/PhoneBridge](https://github.com/hari157/PhoneBridge) README: "macOS refuses the Bluetooth voice link (SCO) for third-party apps".
- [Apple Developer Forums thread 786421](https://developer.apple.com/forums/thread/786421) (Jun 2025): a developer could not get `IOBluetoothHandsFreeDevice` to connect at all. No replies.

**Inferred.** The control half of the HF role still works; the audio half is broken or switched off in the current Bluetooth stack, at least on Apple Silicon. Apple has not documented this, deprecated the class, or offered a replacement. The supported way to pursue it is a Feedback report (and optionally a DTS incident) asking Apple to make `transferAudioToComputer` / `connectSCO` work. Whether the N1 Macs behave differently from the BCM4388 Macs here was not found in public sources. The reports above are from Apple Silicon Macs (one an M5) without naming the Bluetooth chip; #2 and #4 suggest the same `bluetoothd` SCO-accept logic sits on top of both controllers.

**Verified (`IOBluetoothUserLib.h` and `objc/IOBluetoothHostController.h`, macOS 27.2 SDK).** The older C route, `IOBluetoothAddSCOAudioDevice` and `IOBluetoothRemoveSCOAudioDevice`, is `DEPRECATED_IN_MAC_OS_X_VERSION_10_9_AND_LATER`. The public headers have no function that sends raw HCI commands or opens a synchronous connection. `IOBluetoothHostController` exposes power state, class of device, address, name, RSSI and link quality only.

## 3. Other public routes

- **CoreBluetooth. Verified.** [Core Bluetooth](https://developer.apple.com/documentation/corebluetooth) says it can "Communicate with Bluetooth low energy and BR/EDR ('Classic') Devices", but its classic-side hook, [`registerForConnectionEvents(options:)`](https://developer.apple.com/documentation/corebluetooth/cbcentralmanager/registerforconnectionevents(options:)), lists iOS, iPadOS, Mac Catalyst, tvOS, visionOS and watchOS, not macOS. **Inferred** from the framework's topics: it has no HFP, SCO or audio API on any platform; it only reports connections.
- **AVAudioSession. Verified.** [`AVAudioSession`](https://developer.apple.com/documentation/avfaudio/avaudiosession) is listed for iOS, iPadOS, Mac Catalyst, tvOS, visionOS and watchOS, not macOS. Its [`allowBluetoothHFP`](https://developer.apple.com/documentation/avfaudio/avaudiosession/categoryoptions-swift.struct/allowbluetoothhfp) option "makes Bluetooth Hands-Free Profile (HFP) devices available for audio input", meaning headsets, where the Apple device is the audio gateway. **Inferred:** that is the opposite role to ours.
- **Core Audio. Inferred** (from this project's logs and the reports above). macOS creates a Core Audio device for a Bluetooth headset because the Mac is the gateway. For a phone, where the Mac would be the hands-free unit, no device appears. There is no public Core Audio API that creates a Bluetooth route.
- **Kernel extensions. Verified ([Deprecated Kernel Extensions](https://developer.apple.com/support/kernel-extensions/)).** "All KPIs in IOBluetoothHIDDriver are deprecated in macOS Monterey 12.3. Bluetooth LE clients should use CoreBluetooth instead. Bluetooth 'Classic' is no longer supported." The same page says kexts using deprecated KPIs do not load unless SIP is off or the kext is approved through MDM. **Inferred:** no supported kernel route either, and it would not reach the N1's DriverKit transport anyway.
- **DTS can advise, not grant. Verified ([thread 720700](https://developer.apple.com/forums/thread/720700)):** Quinn suggests opening "a DTS tech support incident" and talking "to DTS's DriverKit specialist" when stuck. Entitlements go through the request forms above.

## 4. What this means for the map

- **Inferred.** For a product shipped to ordinary users with SIP on, every route to the N1's voice data goes through either `bluetoothd` (which refuses the phone's SCO link and has no public API for it) or the Beta dext (which only Apple-entitled clients may open). Neither has a documented third-party door. A "one-time admin approval" (for example a system extension the user approves) does not change this, because the approval only installs our own code; it does not grant entitlements for Apple's dext.
- **Inferred.** Two requests to Apple are cheap and could be filed in parallel with any other route: (a) a Feedback report that `IOBluetoothHandsFreeDevice` `connectSCO`/`transferAudioToComputer` fail with `kIOReturnUnsupported` on Apple Silicon, and (b) a DriverKit entitlement request for `userclient-access` to `com.apple.driver.AppleCentauriBeta`, stating the use case. Neither should be planned on.

## Open uncertainties

- Whether Apple has ever granted `userclient-access` for an Apple-owned dext to a third party. No public evidence either way; absence of evidence is not proof.
- Whether the Beta dext's own `NewUserClient`, or an `IOServiceDEXTEntitlements` property on its user clients, demands more than `userclient-access`. That needs static analysis (out of scope here; see #2).
- Whether `IOBluetoothHandsFreeDevice` audio fails on purpose (policy in `bluetoothd`) or by neglect, and whether it fails the same way on the N1 as on the BCM4388. No Apple statement found; a live test with the existing app on this Mac would settle the second part.
- Apple's developer forums give only month and year for most posts; the dates above are as the pages show them.

## Sources

Apple documentation:

- [com.apple.developer.driverkit.userclient-access](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.driverkit.userclient-access)
- [com.apple.developer.driverkit.allow-any-userclient-access](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.driverkit.allow-any-userclient-access)
- [com.apple.developer.driverkit.allow-third-party-userclients](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.driverkit.allow-third-party-userclients) (iOS and iPadOS only)
- [com.apple.developer.driverkit.transport.pci](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.driverkit.transport.pci)
- [Requesting Entitlements for DriverKit Development](https://developer.apple.com/documentation/driverkit/requesting-entitlements-for-driverkit-development)
- [System Extensions and DriverKit](https://developer.apple.com/system-extensions/)
- [Capability requests](https://developer.apple.com/help/account/capabilities/capability-requests), [Provisioning with managed capabilities](https://developer.apple.com/help/account/reference/provisioning-with-managed-capabilities), [Supported capabilities (macOS)](https://developer.apple.com/help/account/reference/supported-capabilities-macos)
- [IOBluetooth](https://developer.apple.com/documentation/iobluetooth), [IOBluetoothHandsFree](https://developer.apple.com/documentation/iobluetooth/iobluetoothhandsfree), [IOBluetoothHandsFreeDevice](https://developer.apple.com/documentation/iobluetooth/iobluetoothhandsfreedevice), [transferAudioToComputer()](https://developer.apple.com/documentation/iobluetooth/iobluetoothhandsfreedevice/transferaudiotocomputer())
- [Core Bluetooth](https://developer.apple.com/documentation/corebluetooth), [registerForConnectionEvents(options:)](https://developer.apple.com/documentation/corebluetooth/cbcentralmanager/registerforconnectionevents(options:))
- [AVAudioSession](https://developer.apple.com/documentation/avfaudio/avaudiosession), [allowBluetoothHFP](https://developer.apple.com/documentation/avfaudio/avaudiosession/categoryoptions-swift.struct/allowbluetoothhfp)
- [Deprecated Kernel Extensions and System Extension Alternatives](https://developer.apple.com/support/kernel-extensions/)
- SDK headers read locally: `MacOSX.sdk` 27.2 `IOBluetooth.framework/Headers` (`objc/IOBluetoothHandsFree.h`, `objc/IOBluetoothHandsFreeDevice.h`, `objc/IOBluetoothHostController.h`, `IOBluetoothUserLib.h`); `DriverKit.sdk` 27.2 framework list.

Apple source:

- [xnu iokit/Kernel/IOUserServer.cpp, `IOUserServer::serviceNewUserClient`](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/Kernel/IOUserServer.cpp) and [iokit/IOKit/IOKitKeys.h](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/IOKit/IOKitKeys.h), tag `xnu-12377.1.9`.

Apple Developer Forums (DTS answers):

- [Thread 774297, "Which IOUserClient entitlements are really required?"](https://developer.apple.com/forums/thread/774297) (Kevin Elliott, Feb 2025, Mar 2025, Oct 2026)
- [Thread 767152, "How to" for dext distribution](https://developer.apple.com/forums/thread/767152) (Kevin Elliott, Nov 2024, Sep 2026)
- [Thread 688141](https://developer.apple.com/forums/thread/688141) (Apple, Aug 2021)
- [Thread 720700](https://developer.apple.com/forums/thread/720700) (Quinn, Nov 2022, Mar 2023)
- [Thread 692982](https://developer.apple.com/forums/thread/692982) (Apple, Oct 2021: allow-any on the dext lets any app connect)
- [Thread 756747](https://developer.apple.com/forums/thread/756747) (Quinn, Jun 2024: Apple private entitlements cannot be authorised for third parties)
- [Thread 786421](https://developer.apple.com/forums/thread/786421) (IOBluetoothHandsFreeDevice question, Jun 2025, unanswered)

Third-party reports:

- [icoainc/phonebt#1](https://github.com/icoainc/phonebt/issues/1), [icoainc/phonebt#3](https://github.com/icoainc/phonebt/issues/3), [hari157/PhoneBridge README](https://github.com/hari157/PhoneBridge)

Project context: [map #1](https://github.com/themmm/geekbridge-phone/issues/1), [ticket #2 findings](https://github.com/themmm/geekbridge-phone/blob/research/n1-airship-channels/docs/research/n1-airship-channels.md), [docs/MACOS-DRIVER-SPIKE.md](../MACOS-DRIVER-SPIKE.md), [docs/MACOS-COEXIST.md](../MACOS-COEXIST.md).
