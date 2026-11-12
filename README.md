# Unofficial documentation of unofficial fixes and tweaks to comma and unofficial openpilot hardware

The [comma.ai Discord][cdiscord] isn't really a good place to store _answers_ or guidance to questions about repairing and maintaining the hardware.
Discord's search is terrible, and the content inside of it isn't accessible to search engines.
This is an attempt to document some of the common issues and fixes that were discussed in the Discord onto the public internet so that they can be found by search engines.

> [!TIP]
> This document is very long, clocking in at **50+** pages if printed out. You are absolutely not expected to read it all with full attention in one sitting. **Use 🤖 AI assistants to help you find the relevant sections faster.**
>
> We recommend [DeepWiki](https://deepwiki.com/ophwug/docs) as it is a good choice for querying with citations and references.
>
> * DeepWiki may lag behind the latest copy of the document by a week.
> * Consult the original sections of the document as DeepWiki may not be able to see or show images.
>
> To use DeepWiki, just go to the link below and enter your question in the chat interface:
>
> https://deepwiki.com/ophwug/docs
>
> [![demo animation of deepwiki](https://github.com/user-attachments/assets/f14e8dda-f7ca-457c-a358-3a2fc1a666ae)](https://deepwiki.com/ophwug/docs)
>
> [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/ophwug/docs) about openpilot hardware!
>
> You are encouraged to share DeepWiki conversations links in Discord if you aren't sure it is interpreting this document correctly.
>
> Of course, other 🤖 AI assistants such as [ChatGPT](https://chat.openai.com/chat), [Claude](https://claude.ai/), or [Gemini](https://gemini.google.com) can also be used once you pass them the URL of this repository: https://github.com/ophwug/docs

> [!WARNING]
> **Always verify with original sources**: When using DeepWiki or any AI assistant, remember to check the original cited text and images in this document. AI assistants may not be able to properly interpret images or diagrams, and their understanding of visual content may be incomplete or inaccurate. They may also have biases that are incorrect within the openpilot community. Always cross-reference important information with the original source material. This is a warning that applies to all AI assistants, not just DeepWiki and not specific to this document.
>

[This document may also include links to other non-comma.ai Discords as well.](#discords-and-discussions-of-note)

The format of this document is organized by cases. Please feel free to add your own cases, pull requests, and solutions.

This is not an official document and is not endorsed by comma.ai. However, it is supported by users and readers like you so please do feel free to make suggestions and submit pull requests!

Also, please do report back if the remedies work or don't work. Discord, GitHub issues, etc. **This is a living document!**

Be aware Amazon links are Amazon Affiliate links. If you buy something through them, I may get a small commission at no extra cost to you. This helps support purchasing some of the supplies, services, and tools to document these cases.

## Table of Contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

  - [Discords and Discussions of Note](#discords-and-discussions-of-note)
  - [General Notes](#general-notes)
  - [Preventative and Recommended Measures](#preventative-and-recommended-measures)
  - [Hardware Documentation](#hardware-documentation)
    - [Official Hardware Documentation](#official-hardware-documentation)
    - [Reverse Engineered Community Clones and Alternative Hardware Documentation](#reverse-engineered-community-clones-and-alternative-hardware-documentation)
    - [Taxonomy](#taxonomy)
      - [Panda](#panda)
      - [comma.ai Harness](#commaai-harness)
  - [Common to all comma devices](#common-to-all-comma-devices)
    - [The Bad OBD-C Cable Case](#the-bad-obd-c-cable-case)
    - [The Not Fully Inserted OBD-C Cable Into Harness Box Case](#the-not-fully-inserted-obd-c-cable-into-harness-box-case)
    - [The Bad OBD-C Port Case](#the-bad-obd-c-port-case)
    - [The Bad Car Harness Case](#the-bad-car-harness-case)
    - [The Bad comma Power Case](#the-bad-comma-power-case)
    - [The Bad IR Blaster Case](#the-bad-ir-blaster-case)
    - [The Running Too Old Of An OS Case](#the-running-too-old-of-an-os-case)
    - [The Press Any Key To Shutdown Case](#the-press-any-key-to-shutdown-case)
  - [Common to all comma two family devices](#common-to-all-comma-two-family-devices)
    - [The Can't Proceed To Installation Because Wi-Fi Can't Connect To Internet Case On My comma two](#the-cant-proceed-to-installation-because-wi-fi-cant-connect-to-internet-case-on-my-comma-two)
  - [Common to all comma three family devices](#common-to-all-comma-three-family-devices)
    - [The Build Error On Boot Case](#the-build-error-on-boot-case)
    - [The OS is Messed Up Case](#the-os-is-messed-up-case)
    - [The Can't Enter EDL Case](#the-cant-enter-edl-case)
    - [The Fastboot-Only Flashing Case](#the-fastboot-only-flashing-case)
    - [The Blown Fuse Case](#the-blown-fuse-case)
    - [The Bad Supercapacitor Case](#the-bad-supercapacitor-case)
    - [The Screen Doesn't Work or is Dying Case](#the-screen-doesnt-work-or-is-dying-case)
    - [The Fan Death Case](#the-fan-death-case)
    - [The Uncleaned Fan Flux Case](#the-uncleaned-fan-flux-case)
    - [The Poor GPS Signal Case](#the-poor-gps-signal-case)
    - [The Bad or Dead SOM Case](#the-bad-or-dead-som-case)
    - [The Damaged Ribbon Cable Case](#the-damaged-ribbon-cable-case)
    - [The SIM Card Is Stuck Case](#the-sim-card-is-stuck-case)
    - [The Stuck On Registration Case](#the-stuck-on-registration-case)
    - [The Bad Screen Connector EMI Filters Case](#the-bad-screen-connector-emi-filters-case)
  - [comma three (C3)](#comma-three-c3)
    - [The Swampy No Panda Case](#the-swampy-no-panda-case)
    - [The Screen Colors Are Really Off Case](#the-screen-colors-are-really-off-case)
    - [The Burned MOSFET Case](#the-burned-mosfet-case)
    - [The Camera Malfunction Case (C3)](#the-camera-malfunction-case-c3)
    - [The NVMe drive not mounted Case](#the-nvme-drive-not-mounted-case)
  - [comma threex (C3X)](#comma-threex-c3x)
    - [The Bad Sounding C3X Speaker Case](#the-bad-sounding-c3x-speaker-case)
    - [The No Panda on C3X Case (Software)](#the-no-panda-on-c3x-case-software)
    - [The No Panda on C3X Case (Hardware)](#the-no-panda-on-c3x-case-hardware)
    - [The Fried Panda Case (C3X)](#the-fried-panda-case-c3x)
    - [The Wide Camera Malfunction Case (C3X)](#the-wide-camera-malfunction-case-c3x)
    - [The Driver Monitoring Camera Malfunction Case (C3X)](#the-driver-monitoring-camera-malfunction-case-c3x)
    - [The Bad Step Down DC/DC Regulator Case](#the-bad-step-down-dcdc-regulator-case)
    - [The Bad Power IC (MP1701) Case](#the-bad-power-ic-mp1701-case)
  - [comma four (C4)](#comma-four-c4)
    - [The Bad Screen Case (C4)](#the-bad-screen-case-c4)
    - [The Cable Not Plugged In All The Way Case (C4)](#the-cable-not-plugged-in-all-the-way-case-c4)
    - [The Can't Flash With comma's Cable Case (C4)](#the-cant-flash-with-commas-cable-case-c4)
  - [comma chestnut](#comma-chestnut)
    - [The Chestnut GPU Not Detected or USB Link Too Slow Case](#the-chestnut-gpu-not-detected-or-usb-link-too-slow-case)
    - [The Chestnut Power Loss During Engine Start Case](#the-chestnut-power-loss-during-engine-start-case)
    - [The GPS Signal Loss With Chestnut Case (C3X)](#the-gps-signal-loss-with-chestnut-case-c3x)
- [See Also](#see-also)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Discords and Discussions of Note

There will be links to Discord conversations.

You must join the server with an invite linked for links to channels to work.

* [comma.ai Discord (If unmarked and a link to Discord, it will be this)](https://discord.comma.ai/)
  * [#hw-three-3x](https://discord.com/channels/469524606043160576/871838269405556736)
  * [#chestnut](https://discord.com/channels/469524606043160576/1185723603191337001)
* [openpilot enthusiasts Discord (OPC), a degenerate community offshoot Discord](https://discord.gg/rRB7eDKccy)
* [StarPilot Discord](https://firestar.link/discord)
  * [#view-feedback-and-reports](https://discord.com/channels/1387432184121393333/1492670876146204722)

This document is generally discussed here and there in [#hw-three-3x](https://discord.com/channels/469524606043160576/871838269405556736). However, you're welcome to just make issues and discuss in the [GitHub issues](https://github.com/ophwug/docs/issues) of this repository too.

## General Notes

> [!CAUTION]
> **OBD-C outputs 12V without negotiation, NOT 5V!** The harness box outputs 12V over the OBD-C port immediately and is **NOT a valid or compliant USB-PD port**. It does not perform any power negotiation and **supplies 12V directly immediately upon connection**. Despite the physical similarity to USB-C connectors, **DO NOT connect standard USB-C devices** (phones, tablets, laptops, etc.) to the OBD-C port on the harness box. Doing so **WILL damage or destroy** the connected device. OBD-C is only compatible with comma devices and other devices specifically designed to accept 12V input over this port.

* **Always install stock or comma openpilot first to make sure the issue is not software related as a starting point.**
  * comma.ai support will not help you if you are not running stock or comma openpilot.
  * The comma Discord (outside of #custom-forks) will only support comma openpilot.
  * If you can't install stock or comma openpilot (like for vehicle support reasons), talk in #custom-forks or visit your fork's Discord and discuss the issue.
* If your device is under return or warranty period, [you should contact comma.ai support first.](https://comma.ai/support)
  * The warranty period for new comma devices is 1 year from the date of package arrival. ([Source](https://comma.ai/shop/comma-3x))
  * [⏱️ "for anyone worried about slipping out of warranty, you’re good if the ticket was opened before the return/warranty period." - adeeb, comma staff lead](https://www.reddit.com/r/Comma_ai/comments/1nhs5ho/comment/nedq5kl/?context=3)
  * If you select the option "happens while driving" (paraphrased) when submitting a support ticket, there will be a question about providing a "route" in order to proceed with the ticket. If you follow up to step 5 of this the quick usage guide for the op-replay-clipper tool (https://github.com/nelsonjchen/op-replay-clipper), you will end up with a URL. You may skip step 4 about uploading. You can provide that URL to comma support as the "route" they are requesting. Unfortunately, comma has not fixed a long standing issue about describing what a route is or how to get one, so that tool's instructions are the best available documentation for now.
    * If you don't see anything in comma connect or cannot generate a route, just select the negative about "happens while driving" and explain instead it actually does happen while driving.
* comma.ai no longer offers repairs for out-of-warranty C3X devices because it has run out of parts for those repairs. ([Source](https://discord.com/channels/469524606043160576/871838269405556736/1537515014976700516))
  * In-warranty C3X devices remain covered; [contact comma.ai support](https://comma.ai/support).
  * For an out-of-warranty device, check [comma.ai support](https://comma.ai/support) for eligible trade-ins.
  * If you purchased the device with a credit card that offers extended-warranty protection, check whether it may cover the failure. For example, search rifkers in this doc under [The Blown Fuse Case](#the-blown-fuse-case). YMMV.
* [They do not repair the C3 anymore. They only offer a trade-in program for C3 to get a new device for $250 off.](https://comma.ai/shop/comma-3x-trade-in)
* A lot of the information in this document is based on user experience and may not be accurate.
* Mobile Repair, Video Game hardware repair shops, PCB electronics repair places, and other similar operations may be able to help with hardware repairs. Your mileage may vary and to be honest, these devices aren't common but with specific instructions, they might be amenable to helping you out.
* Unplug and power down the device for 30 minutes before assessing if the issue is persistent.
* Even if you plan to contract out the repair, you should own a multimeter. They're so handy not just for this but also other home improvement and domestic projects.
  * You don't need a fancy one. A simple ~$30 one from Amazon or a big box store is sufficient. Example: https://amzn.to/3IBI4LF
* Make sure the issue is not with your vehicle. Disconnect and reconnect all vehicle connectors back to stock to make sure your vehicle is still operating properly.
* If you're disassembling something yourself, make sure to have a good clean workspace to keep track of all parts you take apart and to be able to put everything back together without missing pieces. This may mean screw mats and small containers.
* It is important to diagnose the issue properly before attempting any repairs. Attempting to repair the wrong component may lead to further damage.

## Preventative and Recommended Measures

You don't need to do all these things, but they may help extend the life of your device or preserve access.

The comma devices are not invincible. They follow the [bathtub curve of failure](https://en.wikipedia.org/wiki/Bathtub_curve), just like humans and everything else in life.

![Bathtub curve diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/7/78/Bathtub_curve.svg/960px-Bathtub_curve.svg.png)

On a long enough timeline, all devices will fail.

* Have a way to remove the device from the car when not in use or in high heat.
  * Stock comma hardware is not designed to be removed often as it is meant to be a permanent installation. Removing the device may cause wear to the OBD-C (USB-like) cable in particular.
  * If you need to remove an adhesive mount from the windshield, see [Removing the Mount Without Hating Yourself](https://community.sunnypilot.ai/t/removing-the-mount-without-hating-yourself/1363).
  * Use a magnetic or quick-remove mount if you want to remove the device often.
    * These will help preserve the integrity of the cables and connectors.
    * [Look to comma's #hw-unofficial channel for some suggestions.](https://discord.com/channels/469524606043160576/534139378772082749)
    * There is also a specific thread under the #hw-unofficial channel for [magnetic mounts](https://discord.com/channels/469524606043160576/1130905705784803510)
    * Use a silicone case to protect the device from bumps and scratches.
      * [Soft Silicone Case (Only for Openpilot Comma3X) – Janka's Workshop](https://janquick.com/products/soft-silicone-case-only-for-c3x)
* When removing the device, be careful with the OBD-C cable. In addition to being physically careful with it, hiding it, including the tip from the sun's damaging rays will also help prolong its life.
* When removing the device, be careful with the OBD-C port. It is a weak point in the design and can be damaged if you are not careful. This is far harder to fix than the OBD-C cable. Look into magnetic mounts to minimize the wear on the OBD-C port.
* SSH in and backup the contents of `/persist/comma/id_rsa` on a genuine comma device.
  * https://spektor56.github.io/OpenpilotToolkit/ is an easy tool to do this.
  * More manual steps can be found at https://github.com/commaai/openpilot/wiki/SSH but the UI seems to shift around a lot. The broad strokes are the same.
  * In case you ever need to replace the System-On-Module (SOM) — the main processing unit containing the CPU, memory, and other essential components — you can use this file to restore access to comma's servers. It is otherwise impossible to get access to the servers again without this file. **It is your license to comma's servers and [comma connect](https://connect.comma.ai). comma will never replace the license file for you if it is lost.**
  * [Newer versions of comma openpilot require this file for activation to be present in order to activate the self-driving features.](https://github.com/commaai/openpilot/commit/f4b017a75b0ba59bb1540347b101293c3db7364d) Forks can choose to not require this file though.
* Do not use magnetic cable adapters. Use purpose-built magnetic or quick release mounts as OBD-C is far more sensitive to pins connecting to the wrong thing than USB-C.
* **NEVER connect standard USB-C devices to the OBD-C port on the harness box** - the harness box outputs 12V, not 5V, and will damage or destroy devices expecting 5V (phones, tablets, laptops, etc.).

## Hardware Documentation

### Official Hardware Documentation

comma.ai keeps public documentation of some of their hardware at https://github.com/commaai/hardware/ .

A non-exhaustive list of stuff there:

* Pinouts for harnesses
* 3D STLs for mounts
  * 3X: https://github.com/commaai/hardware/tree/master/comma_3X/mount
* [The schematic for harness box v3.](https://github.com/commaai/hardware/blob/master/harness/v3/Harness_Box.pdf)
  * Solid State Relays

### Reverse Engineered Community Clones and Alternative Hardware Documentation

This is not official documentation but they may be close enough for reference.

* https://github.com/lukasloetkolben/OpenpilotHardware
  * [Harness Box v1](https://github.com/lukasloetkolben/OpenpilotHardware/tree/main/HarnessBox)
    *  Physical Relays
  * And more!

### Taxonomy

Just a small incomplete bit of small local documentation on the taxonomy of comma devices, clones, and hardware.

Please refer to their respective documentation for more details.

#### Panda

The panda is the CAN interface that a computer can use to talk to the car, while the harness is the vehicle interface. Sometimes people mistake the comma harness for the panda, but they are different things. On the comma two and newer devices, the panda is integrated into the device itself. The exception is the external [red panda](https://comma.ai/shop/panda), which is used with the comma three on CAN-FD vehicles.

It's called that because the [original panda dongle or adapter was black and white.](https://techcrunch.com/2017/07/07/comma-ai-launches-an-88-universal-car-interface-called-panda/)

* White Panda: CAN-only and connected to an OBD-II or OBD-II-like port from old comma setups
  * External in EON device setups
  * [_Was_ sold as external adapter](https://comma.ai/shop/panda)
  * Support dropped a long time ago.
* Black Panda: CAN only
  * Integrated in comma two devices
  * Integrated in comma three devices
  * [_Was_ sold as external adapter that takes OBD-C from a vehicle harness](https://comma.ai/shop/panda)
  * comma stopped and dropped software support from their [panda GitHub repository](https://github.com/commaai/panda) when C3 support was dropped (2025-08-26)
* Red Panda: CAN and CAN-FD capable
  * Integrated in comma threex devices
  * Integrated in comma four devices
  * [Sold as external adapter that takes OBD-C from a vehicle harness](https://comma.ai/shop/panda)

#### comma.ai Harness

> [!CAUTION]
> **The harness box outputs 12V over OBD-C, NOT 5V!** The OBD-C port is **NOT a valid or compliant USB-PD port**. It does not perform any power negotiation and **supplies 12V directly immediately upon connection**. Despite using a USB-C physical connector, **DO NOT plug standard USB-C devices** (phones, tablets, laptops, etc.) into the harness box's OBD-C port as they will be damaged or destroyed. Only connect comma devices or other devices specifically designed to accept 12V input.

The comma.ai harness connects your vehicle to the comma device through a relay box (also called a harness box). The relay box outputs power and data signals through an OBD-C port.

**Harness V3 with relay box, harness cable, and comma power (Shipping since ~June 2024)**:

![Image](https://github.com/user-attachments/assets/e7fc1e9f-071b-46f7-a5db-6964a0fb4522)

**Harness V1 with Box that has physical relays (you'll hear clicks under normal operation), the harness cable, and comma power**:

![Image](https://github.com/user-attachments/assets/83a7e287-c6bc-43ab-800d-5763098b1645)

![Image](https://github.com/user-attachments/assets/6e630048-13fb-453d-9401-bf75709209c2)

![Image](https://github.com/user-attachments/assets/eab842c7-edaf-4125-b9ab-b55c82579502)

Plus a flat CAT6 7ft cable. https://www.monoprice.com/product?p_id=43077

> [!CAUTION]
> **The RJ45 port on the harness box is NOT an Ethernet port!** Connecting this port to a router, switch, computer, or any other Ethernet device **WILL damage or destroy** the connected equipment. The port carries 12V power and CAN bus signals for the car harness, which are incompatible with standard networking equipment. **ABSOLUTELY DO NOT** plug an Ethernet cable from a network source into this port.

Visually and physically, the Harness V1 and V3 are very different. The Harness V3 relay box has a molded non-3D printed enclosure, the relay box itself is much smaller, the harness connector port connecting to the relay/harness box is smaller and thinner, and the comma power portion does not use a CAT6 or Ethernet cable to connect to OBD-2 port. V3 is generally smaller overall. V3 relay box is also solid state and does not have physical relays which helps resist [The Bad Car Harness Case](#the-bad-car-harness-case).

Harness V1 car harnesses are not compatible with Harness V3 and vice versa. They share the same OBD-C cable and port as an output though.

The comma two is only compatible with the Harness V1. Both Harness V1 and Harness V3 are compatible with the older comma three, comma threex, and comma four devices. Be aware that old versions of openpilot or openpilot-based forks on a comma three device may not work with the Harness V3 as they require Harness V1's comma power.

If you're switching vehicles or replacing parts of your car harness portion and if you're a Harness V1 user, you will need to replace the entire Harness V1 with a Harness V3 if you're buying from comma.ai's shop. This is because comma.ai does not sell Harness V1 hardware anymore. Unfortunately, they do not make this explicitly clear on their shop, so you will have to trust this document on this. If you have a more common brand, you may be able to find a Harness V1-compatible car harness from third-party vendors such as [Mr. One](https://oneclone.net/product/harness/) or [Konik.ai](https://konik.ai/shop/?v=0b3b97fa6688).

> [!WARNING]
> **Third-party harnesses may differ from stock comma.ai V1 harnesses in their wiring:**
>
> Some third-party harnesses from vendors like Mr. One and Konik.ai, particularly the Mazda variant, use the IGN line for 12V power instead of following the stock V1 wiring scheme. This causes the harness box to continuously send power to the LKAS camera regardless of the vehicle's ignition state, which can drain your car's battery when parked.
>
> If you're using a third-party harness and experience this issue, you'll need to rewire the harness to match the stock V1 wiring. While this is a relatively straightforward fix for those with electrical experience, it may not be immediately obvious to users unfamiliar with harness wiring differences.

Note that the vehicle harnesses part after the relay box may look very different for certain vehicles from the pretty shots above, particularly those that intercept at a location other than the camera. They are much longer or can even look like a comma power.

Please see https://github.com/commaai/hardware/ for more details on the harnesses.

## Common to all comma devices

### The Bad OBD-C Cable Case

OBD-C is a [comma.ai standard](https://github.com/commaai/hardware/blob/master/harness/OBD-C.sch.pdf) that uses a OBD-C cable between the comma harness box and the comma device. comma produces, ships, and sells a OBD-C cable but select and many USB-C cables are electrically and physically compatible and can be used in its place.

> [!CAUTION]
> **OBD-C outputs 12V, NOT 5V!** The harness box outputs 12V over the OBD-C port and is **NOT a valid or compliant USB-PD port**. It does not perform any power negotiation and **supplies 12V directly immediately upon connection**. Despite the physical similarity to USB-C connectors, **DO NOT connect standard USB-C devices** (phones, tablets, laptops, etc.) to the OBD-C port on the harness box. Doing so **WILL damage or destroy** the connected device as they expect 5V, not 12V. OBD-C is only compatible with comma devices and other devices specifically designed to accept 12V input over this port.

> [!CAUTION]
> **C3X Users: Bad Cables Can Kill Your Device!** On C3X units, a damaged or out-of-spec USB-C cable can short 12V to data lines, permanently frying the internal Panda. See [The Fried Panda Case (C3X)](#the-fried-panda-case-c3x) for more details.

**Preventative Measures**:

* Use a magnetic or quick-release mount to minimize the mechanical wear of the OBD-C cable.

**Symptoms**:

* The device does not go into "[on-road]" mode. It is stuck at the home screen.

   * According to the [standard](https://github.com/commaai/hardware/blob/master/harness/OBD-C.sch.pdf), the IGN line comes out as a combination of SBU1 and SBU2 and one or both isn't making its way through the OBD-C cable properly.
* You substituted a random USB-C cable from your cable collection that isn't USB 3.1 Gen 2 instead of using comma's cable (e.g., because the original cable was missing or broken) and the device shows "Vehicle Online" but never transitions to "[on-road]" mode.
* You get random errors in openpilot such as, but not limited to:
  * "Harness Relay Malfunction"
  * "Check Hardware"
  * "Car Unrecognized"
  * "CAN Bus Error"
  * "CAN Bus Disconnected"
* The cable has visible damage such as cracking.
* The cable has invisible damage such as missing wires or broken wires when viewed with a USB-C cable tester.
  * **You must test with a _simple_ USB-C cable tester for this. No exceptions.**
  * If you have access to Amazon, a simple USB-C cable tester will ship and arrive quicker than comma support will answer. Get it now if you don't have one. https://amzn.to/40hvt5D
* **Power issues are usually not a Bad OBD-C Cable Case**, as the cable has 4 redundant pairs of lines and wires for power and ground. While of course some pairs could be broken, that cable can probably still be considered relatively good and usable. If the device is not powering on though, it is likely a [Blown Fuse Case](#the-blown-fuse-case).
  * Blown Fuse Case may not be related or is coincidental from wear due to this (See [The Blown Fuse Case](#the-blown-fuse-case) for more details)
* Car fuse is blown. While it's great there are 4 redundant pairs of lines and wires for power and ground, there is a flip side in that there is also an increased chance for these to get shorted. You'll need to use a multimeter with the pads exposed by the tester to check for crossed wires.

Check the OBD-C cable for visible and invisible damage. In the image below, `TX2+` of USB-C is `CAN2_H` in OBD-C and is broken. The cable otherwise looks fine externally.

![PXL_20250625_151254911 MP](https://github.com/user-attachments/assets/362e359f-d6f4-4b57-9d16-7e08e475b7e5)

Here is a video demonstration of damage, courtesy of Nabeel and note that Nabeel's case only manifested itself when the cable is shifted a bit and in a vehicle, that is very common:

https://www.youtube.com/watch?v=2NPTUW2f6Os

This image below, from a cable donated by adenta, has a cable that is cracking in the exterior, but all necessary wires are connected. **For diagnosis, you must test with a _simple_ USB-C cable tester.**

![PXL_20250625_062251389](https://github.com/user-attachments/assets/116f6aa9-764d-403f-a573-61fd4d73540b)

OBD-C Cable Pinout: https://github.com/commaai/hardware/blob/master/harness/OBD-C.sch.pdf

Nearly all pins are expected to be connected. Sometimes people use a cable from their own collection but if it does not work, it is usually due to missing wires/pins. There is not much redundancy for data lines in the OBD-C cable, so if it is partially damaged or incomplete, the comma device will not work properly. The lines are also rather small and thin. USB-C is more tolerant and might even downgrade successfully, OBD-C is less tolerant and cannot.

Simple and cheap USB-C Cable Testers (no smarts, just pin testing, and heed the warnings on it to never plug it into a real device):

* https://amzn.to/40hvt5D
  * If you have access to Amazon, a simple USB-C cable tester will ship and arrive quicker than comma support will answer. Get it now if you don't have one.
* https://caberqu.com/home/20-42-c2c-caberqu-746052578813.html#/26-with_or_without_case-without_case - As seen in Nabeel's video above.

For the comma four, comma produced a new cable that is straight and thinner. Some people don't like the straight cable and prefer a angled cable to lower the stress so look below at "Erich's Recommendation" for a solution for that. Additionally, the new cable produced by comma got a little thinner as it does not have `D+` and `D-` lines, which are not used in the OBD-C standard. Since these lines do not exist, they cannot be shorted to 12V, preventing issues like [The Fried Panda Case (C3X)](#the-fried-panda-case-c3x).

When using a USB-C cable tester, the `D+` and `D-` lines are not expected to be connected for the comma four OBD-C cable:

![comma four cable in usb tester, showing no D+ and D- lines](https://github.com/user-attachments/assets/440de012-f9e0-4ab7-bdee-f520ad45fc24)

Above image from Erich's "Comma 4 unleashed" video: https://youtu.be/_dNvrqM1688?t=1905

**Resolution**:

* Before assuming the cable itself is damaged, check [The Not Fully Inserted OBD-C Cable Into Harness Box Case](#the-not-fully-inserted-obd-c-cable-into-harness-box-case). A good cable that is just not seated all the way into the harness box can look like a much worse problem.
* A quick and dirty solution is to flip the OBD-C cable. This might not be permanent, but it may help you get the device working again. Of course, depending on what is and how it is broken, this may not be sufficient.
* If the OBD-C cable is damaged, replace it with a new one. The OBD-C cable used for comma three devices is unique with a long angled neck so that the cable is able to plugged into the recessed port of the comma three devices. For best fit and to not obstruct the cameras, you should use a cable that is specifically designed for the comma three devices.
  * If you can't find a replacement OBD-C cable, but need one in a pinch very quickly you can use a USB 3.1 Gen 2 cable or higher (Thunderbolt 3 or 4) as a substitute. These can be found at big box stores or online. They do not have an angled neck so order one from comma or Mr. One in the meantime.
    * Best Buy: https://www.bestbuy.com/product/insignia-3-3-usb-c-to-usb-c-3-2-gen-2-superspeed-10gbps-cable-black/J2FPJKSZGR - Best Buy's store brand, Insignia, is a good option if you need to pick one up in-store immediately.
    * Wal-Mart: Unfortunately, they do not seem to stock compatible cables in-store.
  * It is possible to get use a set of angled adapters with existing cables: https://amzn.to/3TcV389
  * **For comma four (C4) users**:
    Since the stock C4 cable is straight-straight, you may want an angled connection. Erich confirmed that [this specific angled USB-C extension](https://amzn.to/4oYG6DS) works well when used with the stock cable.
* If your installation of the OBD-C cable is pinched, use a USB 3.1 Gen 2 extension cable so it can be routed in a way that is not pinched under the cover.
  * https://amzn.to/4n7BZ8V
    * This one has variants
  * https://amzn.to/3ZI82lR
    * This one has an on-off switch!
* If you are removing the device often, consider using a purpose-built magnetic or quick-release mount to minimize the mechanical wear of the OBD-C cabling. See #hw-unofficial on the [comma.ai Discord](https://discord.comma.ai)
* If the cable is good from testing with a USB-C cable tester, check out [The Bad Car Harness Case](#the-bad-car-harness-case) and [The Bad OBD-C Port Case](#the-bad-obd-c-port-case) as the issue may be with the car harness.
* comma four and comma four cable? Check [The Cable Not Plugged In All The Way Case (C4)](#the-cable-not-plugged-in-all-the-way-case-c4) too.

**Vendors**:

* comma.ai: https://comma.ai/shop/obd-c-cable
  * [Their long versions of the cables for brands such as Rivian, Ford, and Tesla also use TPU instead nowadays.](https://discord.com/channels/469524606043160576/954493346250887168/1390435764772409495)
* Mr. One: https://oneclone.net/product/obd-c-cable-for-c3/
* Konik.ai: https://konik.ai/shop/usb-c-cable/ - Konik.ai's cables are physically different from comma's and Mr. One's and are specific to their hardware clones which do not have a recessed port. However, they're nothing special underneath, so consider getting something compatible from Amazon or locally.

**Examples**:

* [Nabeel's C3](https://discord.com/channels/469524606043160576/871838269405556736/1383173273466179727)
  * https://www.youtube.com/watch?v=2NPTUW2f6Os
* [0pointjd's C3](https://discord.com/channels/469524606043160576/524592892627517450/1330161284049535036)
* [thinkpad4by3's C3](https://discord.com/channels/469524606043160576/871838269405556736/1419877307807699017)
  * Ground pin/wire was disconnected. Wiggling the cable would make it work temporarily. See related entry in [The Blown Fuse Case](#the-blown-fuse-case).
* [johntthesmith's C3](https://discord.com/channels/469524606043160576/871838269405556736/1433136778721628261)
  * Went all the way to replacing the harness but should have tested the cable first.
* [jimmyjam_50066's C4](https://discord.com/channels/469524606043160576/1436852432503046294/1465545774162251836)
  * Ran a tester, missing or weak CC2/CC1 (USB-speak equivalent), SBU1 or SBU2 (OBD-C), or pins next to the D+/D- lines
  * First known bad C4 cable
* [halfstop0_42115's C4](https://discord.com/channels/469524606043160576/524592892627517450/1512531753992982768)
  * comma four on a 2018 Lexus RX 350 AWD stayed in dashcam mode with "vehicle unrecognized" and later reported a "faulty diagnostic cable" message.
  * Swapping the original comma four OBD-C cable with a spare fixed vehicle recognition and normal operation.
  * Original cable was included with a new unit and suspected to have a manufacturing defect despite basic multimeter continuity checks.

### The Not Fully Inserted OBD-C Cable Into Harness Box Case

Sometimes the OBD-C cable itself is fine, but it is simply not fully seated into the harness box. This can happen even if it looks like the cable is plugged in enough to work and can mimic a [Bad OBD-C Cable Case](#the-bad-obd-c-cable-case), [Bad Car Harness Case](#the-bad-car-harness-case), or even [Bad OBD-C Port Case](#the-bad-obd-c-port-case).

**Symptoms**:

* The device does not go into "[on-road]" mode. It is stuck at the home screen.
* You get random errors in openpilot such as, but not limited to:
  * "Harness Relay Malfunction"
  * "Check Hardware"
  * "Car Unrecognized"
  * "CAN Bus Error"
  * "CAN Bus Disconnected"
* The cable only seems to seat about halfway into the harness box.
* The cable feels loose or insecure at the harness-box side.
* The behavior is intermittent and seems worse than the eventual fix.

**Resolution**:

* Firmly re-seat the OBD-C cable into the harness box and verify that it is actually fully inserted.
* Do not assume that "mostly in" is good enough. The cable may look connected while still not being seated far enough to make proper contact.
* If you are working on a comma four, also check [The Cable Not Plugged In All The Way Case (C4)](#the-cable-not-plugged-in-all-the-way-case-c4) as that documents a device-side fitment issue.
* If the cable is fully seated and the issue persists, continue on to [The Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) and test it with a simple USB-C cable tester before escalating to harness or port diagnosis.

<img width="648" height="800" alt="Image" src="https://github.com/user-attachments/assets/4e55e1fb-fc48-428a-aad6-e0a8476baa51" />

[Image is courtesy of subzeroalphaq on Discord.](https://discord.com/channels/469524606043160576/1436852432503046294/1484461433289838736)

**Examples**:

* [Saberion's C4](https://discord.com/channels/469524606043160576/1436852432503046294/1484518779374272512)
  * Asked whether the stock comma four cable only seating about halfway into the Bosch C harness was normal.
* [janxman.'s C4](https://discord.com/channels/469524606043160576/524592892627517450/1496206614313697380)
  * Confirmed the fix was pushing the cord into the harness all the way with a little more force.
  * Once fully seated, the device started showing the calibration percentage.
* [creikey's C4 ✅](https://discord.com/channels/469524606043160576/524592892627517450/1557845140998062091)
  * Upgrading from a C3X in a 2020 Corolla, the new comma four cable felt loose and would not stay securely seated in the harness.
  * Pushing the cable fully into the harness resolved the issue; creikey confirmed that it worked.

### The Bad OBD-C Port Case

This case is much worse than the above and an easy and/or reliable resolution is not really available. It's documented here for completeness. If you've got the skills and have ruled out [The Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) and/or [The Bad Car Harness Case](#the-bad-car-harness-case), you may want to look at this, but I don't blame you if you give up here.

**Preventative Measures**:

* Use a magnetic or quick-release mount to minimize the mechanical wear of the OBD-C port.
* C4: Since the stock C4 cable is straight-straight, you may want an angled connection. Erich confirmed that [this specific angled USB-C extension](https://amzn.to/4oYG6DS) works well when used with the stock cable. Some people install too close to the camera and put perpetual pressure on the cable and port.

**Symptoms**:

The symptoms are in general very similar to the [Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) but the issue is not with the cable but with the OBD-C port itself.

* The OBD-C port is physically damaged.
* You've ruled out the [Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) and [The Bad Car Harness Case](#the-bad-car-harness-case).
* The device does not go into "[on-road]" mode. It is stuck at the home screen.
* You get random errors in openpilot such as, but not limited to:
  * "Car Unrecognized"
  * "CAN Bus Error"
  * "CAN Bus Disconnected"

**Resolution**:

If you know how, you know how.

[Unfortunately, there seems to be an anecdote about how a reflow only buys a little bit of time.](https://discord.com/channels/469524606043160576/954493346250887168/1302002657937854556)

**Examples**:

Cases seem to be rare and follow ups haven't been said publiclly. If you have a case that you would like to add, please do so in a pull request or issue.

* C2
  * [defy's c2](https://discord.com/channels/469524606043160576/954493346250887168/1302031683284893840)
* C3
  * [minty's c3](https://discord.com/channels/469524606043160576/1121848816870641775/1124891817566023680)
* C4
  * [bigboy382938's C4 (hasn't failed... yet, but loose)](https://discord.com/channels/469524606043160576/1436852432503046294/1466453620458262528)

**Resources**:

* USB-C/OBD-C port repair teardown part 1: https://www.youtube.com/live/TE757kH3EMM
* USB-C/OBD-C port repair teardown part 2: https://www.youtube.com/live/gTw_Qq8scqo

### The Bad Car Harness Case

Your comma device connects to your vehicle via a [comma.ai harness](#commaai-harness) via the OBD-C cable.

Unfortunately, the harness may go bad, especially on V1 harnesses which use physical relays in the relay box.

Please see [the local taxonomy section on the comma.ai harness](#commaai-harness) for identifying the harness you have.

**Symptoms**:

* The device does not power on.
* The OBD-C cable is known to be good and/or has been recently replaced. In other words, [The Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) and [The Not Fully Inserted OBD-C Cable Into Harness Box Case](#the-not-fully-inserted-obd-c-cable-into-harness-box-case) have been ruled out. Please do this first.
* You get random errors in openpilot such as, but not limited to:
  * "Car Unrecognized"
  * "CAN Bus Error"
  * "CAN Bus Disconnected"
  * "Harness Relay Malfunction"
  * "Check Hardware"
* You hear unusual noises from the relay box or harness area. Of course, what is "unusual" can vary. Working V1 harnesses will click when the device is powered on and off, but if you hear a constant clicking or buzzing, that is not normal.

**Resolution**:

* _The below steps are a bit on the economical in hardware side, and you are welcome to just skip forward and just simply get a [complete car harness](https://comma.ai/shop/car-harness) from comma and swap it out for testing if time is of the essence. At worst, you're out the cost of shipping back the hardware (~$10 in US) if it is not the issue._
* Rule out the [Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) and [The Not Fully Inserted OBD-C Cable Into Harness Box Case](#the-not-fully-inserted-obd-c-cable-into-harness-box-case). They are easy and cheap to check first.
* Check the car's own fuses. A blown fuse in the car can prevent the comma device from powering up.
* Identify what harness revision you have: V1 or V3.
* Using a multimeter's continuity test, check your vehicle-specific harness connector's pinout with https://github.com/commaai/hardware/tree/master/harness
  * If this is bad, repair or replace the [vehicle specific harness connector](https://comma.ai/shop/harness-connector).
* Harness V1:  After testing that the vehicle specific harness connector is good, the only current real way to test it is to purchase a [complete car harness](https://comma.ai/shop/car-harness) from comma and swap it out. You can [return](https://shop.comma.ai/a/returns) the new hardware if this is not the issue.
  * Unfortunately, comma does not sell V1 harness hardware anymore, so you will have to try/buy a complete Harness V3 car harness for this resolution.
* Harness V3: After testing that the vehicle specific harness connector is good, the only current real way to test it is to purchase a [new harness relay box](https://comma.ai/shop/harness-box) from comma and swap it out. You can [return](https://shop.comma.ai/a/returns) the new hardware if it is not the issue.
  * In some cases, like rattail98's, the issue may be a failed resistor inside the harness box itself, which can be replaced by those with electronics repair skills. See [the schematic for harness box v3](https://github.com/commaai/hardware/blob/master/harness/v3/Harness_Box.pdf) for more details.
* Test the new harness with your vehicle.

Hopefully that _is_ the issue and it is resolved.

**Examples**:

- [wakywayne's C3](https://discord.com/channels/469524606043160576/871838269405556736/1397560030256955533)
  - Replaced the OBD-C cable too, but the issue persisted until the complete harness was replaced from V1 to V3.
- [Yan's C3](https://github.com/commaai/openpilot/issues/32179#issuecomment-2053766029)
  - Met up in person to replace and swap hardware. It took a lot of convincing for comma support to replace his relay box under warranty. This was a V1 harness to V1 harness replacement.
- [rattail98's C3X](https://discord.com/channels/469524606043160576/524592892627517450/1399544048879927418)
  - Thoroughly debugged and narrowed it down to just the V3 relay box.
  - [Initially replaced the V3 relay box, harness, and OBD-C cable from support](https://discord.com/channels/469524606043160576/524592892627517450/1403142981489528993), but [the issue persisted](https://discord.com/channels/469524606043160576/524592892627517450/1403416357004906701).
  - [After further debugging and replacing the OBD-C cable and Subaru A harness](https://discord.com/channels/469524606043160576/524592892627517450/1415049990870405140), the issue was narrowed down to the harness box.
  - Upon inspection of the harness box, resistor R4 was found to have failed and was not showing continuity.
  - The failed 1k ohm resistor was replaced with a 2.2k ohm resistor to prevent future failures. This resolved the issue.
  - It is suspected that voltage spikes on the IGN line may have caused the resistor to fail, possibly due to prior front-end damage and repair on the vehicle.
  - The harness box is secured by a single screw hidden under the adhesive.

### The Bad comma Power Case

[comma power](https://github.com/commaai/hardware/blob/master/harness/README.md#comma-power) connects the harness to the vehicle's OBD-II port. It supplies power and OBD CAN connectivity. A working comma power allows the comma device to remain powered while the car is off; without it, the device may only receive power while the car is on.

This is separate from [The Blown Fuse Case](#the-blown-fuse-case), which covers a fuse inside the comma device itself. In this case, the failure is in the comma power assembly between OBD-II pin 16 and the red power wire, possibly including a fuse inside the OBD-II connector.

**Symptoms**:

* The comma device loses power immediately when the car is turned off, but works while the car is on.
* The device does not power from the car at all, but works from a suitable USB power source.
* Swapping in a known-good comma device does not fix the problem; the failure follows the car, harness, or comma power.
* The vehicle's OBD-II port and fuses test good.
* Resistance between OBD-II pin 16 and the comma power's red wire is more than a few ohms. A failed example measured about `109 Ω`.

**Diagnosis**:

> [!WARNING]
> Disconnect comma power from the vehicle and all other hardware before measuring resistance. Never use a multimeter's resistance or continuity mode on a powered circuit.

1. Rule out the vehicle's fuse and verify that OBD-II pin 16 supplies power.
2. Disconnect comma power from the vehicle and harness.
3. Measure and note the multimeter's lead resistance by touching the probes together.
4. Measure the resistance between OBD-II pin 16 and the red wire at the other end of comma power.
5. A good power path should measure close to the lead resistance. More than a few ohms indicates a bad cable, connection, or internal fuse. In amiman99's failed example, the meter showed `108.9 Ω`.

<img width="800" height="450" alt="Multimeter showing 108.9 ohms between OBD-II pin 16 and the red comma power wire" src="images/bad-comma-power.webp" />

[Image is courtesy of amiman99 on Discord.](https://discord.com/channels/469524606043160576/871838269405556736/1538766608489779292)

**Resolution**:

* The simplest and safest fix is to replace [comma power](https://comma.ai/shop/comma-power).
* On newer harness revisions, the cable is integrated into comma power, so replacement may require rerouting the cable.
* An experienced automotive-electronics repairer may rebuild the assembly. amiman99 reused the original cable with a replacement OBD-II connector and an inline `3 A` ATM fuse and reported that it worked.
  * This is a community repair, not an official comma.ai procedure. Do not bypass the fuse or substitute a higher-current fuse based on this single example.
* If comma power tests good, continue with [The Bad Car Harness Case](#the-bad-car-harness-case) and [The Bad OBD-C Cable Case](#the-bad-obd-c-cable-case).

**Examples**:

* [DorkSaber's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1538604649576140932)
  * Lost power immediately when the car was shut off.
  * The problem followed the car after swapping comma devices, and the vehicle's OBD-II port tested good.
* [amiman99's comma power](https://discord.com/channels/469524606043160576/871838269405556736/1538623838747631776)
  * Had two failed comma power assemblies.
  * A Mazda that required comma power would not power the comma device, while the device worked from a USB charger.
  * Recommended measuring between OBD-II pin 16 and the red wire; [one failed assembly measured about `109 Ω`](https://discord.com/channels/469524606043160576/871838269405556736/1538766608489779292).
  * Reused the cable with a replacement OBD-II connector and an inline `3 A` ATM fuse and reported that it worked.
* [Jai's comma power](https://discord.com/channels/469524606043160576/871838269405556736/1538634173122875462)
  * A second comma power assembly failed in less than six months.
* [KennyG's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1541645955978235975)
  * Comma power had worked since installation, then stopped working even though the C3X itself still worked with an older C2 comma power. The OBD-C cable showed continuity on a multimeter.
  * The connector-side fuse in the comma power assembly was found to be dead.
  * KennyG removed the failed connector and rewired a replacement connector through an inline `3 A` automotive fuse holder, then reported that the system was back in business.
  * When opening the connector, lift the plastic cover carefully with a screwdriver. A thin wire is soldered to the green pin, and the other wires are soldered to the board.
  * A `3 A` fuse tap was suggested as another possible repair, but it was not tested in this case. Keep an appropriate fuse in the circuit; do not bypass it or install a higher-current fuse.

### The Bad IR Blaster Case

**Symptoms**:

* The device yells at you to pay attention after dusk.
* An under or unfiltered phone camera shows the IR blasters are not working.

**Resolution**:

This is a workaround, not a fix. A proper fix would be to repair the IR LEDs which is a _TODO_ with regards to details for this section. If you have a more proper fix, please let me know.

INSTRUCTIONS ARE WORKAROUNDS:

* Buy a security camera IR blaster and mount it on your steering column.
 * Example: https://amzn.to/3WomsWm
* Power it with a 12-volt adapter plugged into your car's 12-volt system.

**Examples**:

* [Ry's C3X](https://discord.com/channels/469524606043160576/905950538816978974/1431553007555711101)
  * Workaround.

### The Running Too Old Of An OS Case

comma.ai will only support the latest "release-*", "nightly", and specific WIP branches of comma openpilot on their hardware. And those branches will cause a recent or newest OS to be installed on the device. Forks might install other OS versions.

From time to in time, comma.ai will "evolve" the hardware for reliability, supply chain, cost reduction, and other reasons. This means that the hardware may not be compatible with older versions of openpilot and the OS. In advance of this, they will update their OS and their openpilot branches to support the new hardware. See the "Evolutions" sections under [comma three (C3)](#comma-three-c3) and [comma threex (C3X)](#comma-threex-c3x) for more details on hardware changes that may require a newer OS.

By their nature, forks, old branches, and even YouTube instructions for installing openpilot or its various forks may lag behind the latest OS and openpilot version for their base.

Unfortunately, comma does not provide a way for installation to detect and block installation of an incompatible OS or openpilot version. Their view is that you are an advanced user and should know what you are doing if you stray away from their release and nightly branches. Also unfortunate is the amount of documentation and instructions that are out there that are not up to date, or can't be up to date, or how accessible YouTube videos are but are still out of date. Oh well, the world is not perfect.

**Symptoms**:

These can be very varied since by its nature, it's very undefined and this is incomplete.

* You just received a replacement device from comma.ai. It may be a newly constructed device with a newer OS.
* Run a few minutes, and then the screen will freeze and then the device will reset.
  * e.g. Wi-Fi driver out of date
* The screen is completely visible and a good brightness and other times the brightness is super dark and the screen is barely visible.
  * e.g. Sensor driver out of date
* The device overheats.
  * e.g. Fan control driver out of date
* Most distributions of openpilot or openpilot forks usually auto-update. That said, old openpilot with an old OS on older hardware revisions that are the result of auto-update not working somehow or disabled usually do not falter but you may still want to update for a fix.

**Resolution**:

You must run an openpilot codebase that installs a compatible OS.

* Uninstall by tapping the screen madly on boot and selecting "Uninstall".
* If you can't do that, go through [The OS is Messed Up Case](#the-os-is-messed-up-case).
* Install the latest comma openpilot.
* If you must use a fork, see the tip below.

> [!TIP]
>
> **Current Known Status of Some Popular Forks**:
>
> Last Update: July 2025
>
> This is a living document, please check in with their communities for the latest status and if you can, help update this section.
>
> * sunnypilot - Do not install `release-c3`, install `staging-c3-new`.
> * frogpilot - Should be fine. They've backported OS changes to their fork's OS.

* Be mindful of YouTube videos and instructions that are not up to date. It is impossible to update YouTube videos.
  * If you ended up here from a YouTube video, contact the author of the video and ask them to pin a comment to the top of the video with the latest instructions.
  * Videos with this issue:
    * [Comma 3X OpenPilot & SunnyPilot Install - 2024 Kia EV6 GT
](https://www.youtube.com/watch?v=YhYEYcfNL5o)
* Last but not least, for fork users, you need to consult your fork's _written_ documentation. YouTube videos or alternative instructions may not be up to date and may not work with the latest OS or openpilot version. They may still be a great supplement to the written documentation though.

**Examples**:

* [Magnetar's C3X](https://discord.com/channels/469524606043160576/524592892627517450/1398669054809608345)
   * "I've already tried to factory reset and reinstalling and everything. It'll work fine for sometimes a few seconds up to about 5 minutes. Then the screen will freeze for a few seconds and I'll get the reboot with the comma symbol "
 * [/u/Unable-Grape2361's C3X](https://www.reddit.com/r/Comma_ai/comments/1m93ddx/comma_3x_recovery_mechanism_after_overheating/)
   * "Unfortunately, the replacement unit has been plagued by overheating problems that never occurred with the original."

### The Press Any Key To Shutdown Case

This is the case where a device appears to flash successfully with https://flash.comma.ai/ but then boots to a console-style `press any key to shutdown` message instead of the normal setup flow.

<img alt="comma four screen showing press any key to shutdown after flashing" src="https://github.com/user-attachments/assets/d6e7a361-62ea-4437-8cf8-9f77bc8a24c0" />

This has been seen on comma four devices, but the root pattern is probably not C4-specific: the OS image or boot slot did not land cleanly even though the flash process looked like it reached the end. In the known C4 cases, the device was not permanently dead. It was a bad flash, an underpowered device during flashing, a marginal USB-C cable, or some combination of those.

On comma three family devices, a similar `press any key to shutdown` symptom can also be caused by power hardware trouble, especially [The Blown Fuse Case](#the-blown-fuse-case). If this screen happens outside of a fresh flash attempt, or keeps happening after ruling out the charger, data cable, computer, and flashing browser, check the fuse section before assuming it is only a software or flash issue.

**Symptoms**:

* After flashing with https://flash.comma.ai/, the browser says the flash completed successfully, but the comma device immediately boots to `press any key to shutdown` or similar.
* Reflashing with the same setup gives the same message again.
* The device does not reach the normal setup screen after the flash.
* On a comma four, this may happen when both USB-C ports are powered from the same computer, especially a laptop port that cannot supply enough power for the device to survive the reboot after flashing.

**Resolution**:

* Make sure the device has enough power during the entire flash and reboot process.
  * On a comma four, plug the top USB-C port into a wall charger or other sufficient USB-C power source, and plug the side USB-C port into the computer for data.
  * The car can also provide the required 12V: plug the top port into the installed car harness with the OBD-C cable, and connect the side port to the computer for data. Make sure the car continues supplying power throughout the flash and reboot process.
  * In the reported C4 cases, using a higher-wattage USB-C charger for the top port fixed the issue after reflashing. 30W worked in at least one reported case, so use a known-good 30W or higher USB-C charger if you have one.
  * If you need to rule out USB charger or power-source weirdness, this [12V USB-C power adapter](https://amzn.to/4f1rbGc) may be useful for this specific comma recovery/testing use case.
    * ⚠️ This is **not** a USB-PD adapter. It outputs 12V without negotiation, unlike a normal USB-PD charger, and is not useful as a normal USB-C charger. It can damage or destroy other USB-C devices, so do not plug it into phones, tablets, laptops, or anything else that is not specifically meant to accept 12V over USB-C.
    * Put tape or another obvious marker on the cable used with this 12V adapter so it is not accidentally mistaken for a normal USB-C cable later.
* Reflash the device again with https://flash.comma.ai/.
* Use a known-good USB-C data cable between the computer and the device. If the problem repeats, change the data cable even if it looks fine.
* Avoid hubs, docks, questionable adapters, and low-power laptop-only setups while recovering from this. Keep the flashing setup boring and direct.
* If this is a comma three family device and the same screen persists after the flashing setup is ruled out, see [The Blown Fuse Case](#the-blown-fuse-case), especially the voltage-drop-under-load notes in dazoe's example.
* If the device still does not recover after changing both power and data cabling, try flashing from another computer/browser combination and report the case to https://github.com/commaai/flash/issues with the cable, charger, browser, computer, and device details.

**Examples**:

* [Trey's C4](https://github.com/commaai/flash/issues/185)
  * Flashed an EPHOT `mici` and ended up with `press any key to shutdown`.
  * Changed the cable, flashed again, and it was fine.
* [Apolloyaya's C4](https://discord.com/channels/469524606043160576/1436852432503046294/1454163202882670615)
  * Also documented in [commaai/flash#185](https://github.com/commaai/flash/issues/185).
  * Flashed a known-good comma four and immediately ended up with `press any key to shutdown`.
  * Reflashed two more times with the same version and kept getting the same result.
  * A debug dump showed the slot marked as `unbootable`.
  * Fixed it after changing cables, using a 30W charger for power, and reflashing.
* [/u/hokrux_'s C4](https://www.reddit.com/r/Comma_ai/comments/1tf6wmr/c4_bricked_after_flashing_through_official/)
  * Used https://flash.comma.ai/ after getting stuck uninstalling `nightly-dev`.
  * Reflashed three times and kept landing on the same `press any key to shutdown` screen immediately on power-up.
* [/u/KhaosVFX's C4](https://www.reddit.com/r/Comma_ai/comments/1tf6wmr/c4_bricked_after_flashing_through_official/om7fist/)
  * Hit the issue when both C4 USB-C ports were plugged into a MacBook.
  * Fixed it by plugging the top port into the highest-wattage wall charger available and the side port into the computer for data, then flashing again.
  * Later identified the charger as a [Best Buy Insignia 30W USB-C wall charger](https://www.bestbuy.com/product/insignia-30w-usb-c-wall-charger-for-iphone-15-14-13-12-series-samsung-smartphones-ipad-macbook-air-tablets-and-more-white/J2FPJKSQ8C) in [a follow-up comment](https://www.reddit.com/r/Comma_ai/comments/1tf6wmr/comment/om8qz8e/).
  * Described it as a soft brick with a corrupted image.
* [/u/spaceynyc's C4](https://www.reddit.com/r/Comma_ai/comments/1tf6wmr/c4_bricked_after_flashing_through_official/om7zjwq/)
  * Reported the same issue when the top port was plugged directly into a Mac.
  * Fixed it immediately by plugging the top port into an external power brick.

## Common to all comma two family devices

The comma two family is the second generation of comma's hardware, and it is based upon a modified Leeco Le Pro 3 with the battery removed, thermal solution filled in, front camera replaced with IR-filter-less variants and an integrated comma panda PCB providing supporting CAN communication, fan support, and providing supporting hardware/software hacks to trick the phone hardware such as battery emulation and bootkick.

> [!NOTE]
> If you're starting out in this community, you should get a comma threex or similar device as the communities around openpilot have moved on to the comma threex family of devices for ongoing support and current development.

> [!NOTE]
> Unfortunately, this section needs to be written. If you have any cases that you would like to add, please do so in a pull request or issue. For now, you'll have to search the #hw-two-eon channel on [comma's Discord](https://discord.comma.ai)

### The Can't Proceed To Installation Because Wi-Fi Can't Connect To Internet Case On My comma two

![Image](https://github.com/user-attachments/assets/8f1e1e07-e359-421f-b399-5c0a46b61538)

**Symptoms**:

* After setting up Wi-Fi on the comma two device, it fails to connect to the internet and its blocked from proceeding.

**Resolution**:

* Use https://github.com/ophwug/c2-neos-alt-fix-install with your computer.
* If the above does not work, follow the instructions at https://github.com/jyoung8607/neos-manual-install.

## Common to all comma three family devices

The comma three family is the third generation of comma's hardware, and it is the first generation to be designed from the ground up by comma.ai.

### The Build Error On Boot Case

**Symptoms**:

* You get some sort of build error on boot.

![Image](https://github.com/user-attachments/assets/6bd09b68-c379-4451-802b-05ad57fcf9bb)

**Resolution**:

This can happen on comma's branches or forks. Try resetting by tapping the screen madly on boot and selecting "Reset". Reinstall openpilot.

### The OS is Messed Up Case

**Symptoms**:

* The device does not seem to boot or gets stuck for whatever reason.
* Tapping the screen madly on boot and selecting "Reset" does not get the device back to factory state.

**Resolution**:

Reflash with https://flash.comma.ai/.

If your C3X will not enter EDL, see [The Can't Enter EDL Case](#the-cant-enter-edl-case).

https://flash.comma.ai may not work sometimes. In that case, try using this Windows-specific and Qualcomm software alternative from Mr. One, a C3 clone maker:

https://mr-one.cn/?post=24

Archive: https://web.archive.org/web/20250520040523/https://mr-one.cn/?post=24

### The Can't Enter EDL Case

A comma threex may boot normally, or show `failed to boot`, instead of entering Qualcomm Emergency Download Mode (EDL) for flashing. A button-equipped Qualcomm 9008 / EDL / deep-flash cable has helped a C3X enter EDL when ordinary USB data cables did not.

> [!NOTE]
> These recovery instructions are for C3X and do not apply to C4. C4 users should first ensure they are using a USB data cable for the computer connection, rather than comma's included OBD-C cable; see [The Can't Flash With comma's Cable Case (C4)](#the-cant-flash-with-commas-cable-case-c4) and try the known-good cable recommended there. [Teal suggested that a Qualcomm EDL cable might also work on C4](https://discord.com/channels/469524606043160576/524592892627517450/1552772794356600835), but this remains unconfirmed in the reports linked here.

**Symptoms**:

* The browser's USB device chooser shows `No compatible devices found`.
* Connecting data and power makes the device boot instead of entering EDL.
* The issue persists after following the flashing instructions with known-good data cables and adequate power.
* The device may show `failed to boot` or `press any key to reboot`.

**Resolution**:

First try the instructions at [flash.comma.ai](https://flash.comma.ai/). If a C3X still cannot enter EDL, a button-equipped Qualcomm EDL cable may help. Teal recommended [this cable (affiliate link)](https://link.amazon/B0i953sAc), which Gilbert subsequently used successfully.

Use the EDL cable for the computer connection, with a separate power supply connected to the device's upper USB-C port.

> [!CAUTION]
> Reflashing erases installed software and userdata.

The following sequence was tested by Gilbert on a C3X using Chrome, an Intel Mac with a USB-A port, a separate 12V 2A power adapter, and the [community EDL flasher](https://comma-flash.mindflakes.com/):

1. Unplug both cables from the comma and wait until the blue light on its back stops blinking.
2. Connect the EDL cable's USB-A end to the computer. Open the community flasher, select C3X, and advance to the USB device chooser while leaving the comma disconnected.
3. Hold the cable's button, connect its USB-C end to the comma's lower USB-C port, and continue holding the button for 10 seconds.
4. While still holding the button, connect power to the upper USB-C port. **Release the button 2 seconds after connecting power, and leave it released while selecting the device and flashing.**
5. The comma's screen should remain black, and a device named `QUSB_BULK...` should appear in the chooser. Select it and click Connect. If the comma boots instead, unplug both cables, wait for the blue light to stop blinking, and repeat.
6. Leave data and power connected until the flasher reports success. [Gilbert's flash](https://discord.com/channels/469524606043160576/524592892627517450/1555491236868001812) took approximately 20 minutes. After completion, disconnect the EDL cable and finish the initial setup.

**Examples**:

* [Teal (C3X)](https://discord.com/channels/469524606043160576/871838269405556736/1549656917545066597): Recovered EDL access using a manually modified cable, custom Panda firmware, and manual recovery. His original recovery did not test the subsequently recommended commercial cable. His EDL-entry problem may have stemmed from USB port damage: [he suspected damaged data pins](https://discord.com/channels/469524606043160576/871838269405556736/1549657134709350411) and reported that USB 3 no longer worked while USB 2 still did. The underlying cause was not confirmed.
* [Gilbert (C3X)](https://discord.com/channels/469524606043160576/524592892627517450/1555491236868001812) ✅: Successfully flashed with the linked commercial cable. Following Nelson's questions and request to retest, Gilbert confirmed the button timing above on October 2, 2026.

**References**:

* [Teal's commercial cable recommendation](https://discord.com/channels/469524606043160576/871838269405556736/1549658078096531476).
* [Nelson's recommendation in installation-help](https://discord.com/channels/469524606043160576/524592892627517450/1552768604586377330).
* [Nelson's follow-up, cc'ing Teal](https://discord.com/channels/469524606043160576/524592892627517450/1555331819640193085).

### The Fastboot-Only Flashing Case

This is a last-resort recovery path for a comma three or comma threex that can enter **fastboot**, but cannot enter **EDL** and therefore cannot use the current https://flash.comma.ai/ flasher. It is not a general alternative to the official flasher and does not apply to the comma four.

Older C3/C3X recovery flows and older versions of https://flash.comma.ai/ used fastboot. The current official flasher uses EDL instead. These are different recovery modes: a device being visible in fastboot does not mean that an EDL-based flasher can communicate with it.

**Symptoms**:

* The C3/C3X visibly displays the fastboot screen.
* A connected computer detects an Android or fastboot USB device.
* The device does not boot openpilot and may remain stuck at the comma logo.
* Attempts to enter EDL or flash with https://flash.comma.ai/ do not work.

**Resolution**:

> [!CAUTION]
> The flasher below is an unofficial, community-maintained restoration of an old fastboot flasher. Use it only when a C3/C3X is actually in fastboot, cannot be placed in EDL, and the current official flasher cannot recover it. The process erases userdata and installs the historical AGNOS 11.4 release.

1. Try the current official https://flash.comma.ai/ recovery process first. See the [official C3/C3X flashing addendum](https://github.com/commaai/openpilot/wiki/Addendums-to-C3-C3X-Flashing) for additional troubleshooting. For a C3X that will not enter EDL, also try [The Can't Enter EDL Case](#the-cant-enter-edl-case) before using this legacy fastboot flasher.
2. Use an up-to-date version of Chrome or Edge on a computer. The restored flasher requires WebUSB and will not work in browsers such as Safari or Firefox.
3. Use stable power and a known-good USB data cable. For the historical fastboot connection sequence:
   1. Unplug both cables from the comma device.
   2. Wait until the rear light is completely off.
   3. Connect power to port 1.
   4. Connect port 2 to the computer with the data cable after port 1 is powered.
4. Open https://comma-fastboot-flash.mindflakes.com/, press the green button, and select the Android/fastboot device when the browser asks which USB device to connect.
5. Leave the device, computer, browser, network connection, power, and USB cables undisturbed while the images are downloaded, unpacked, flashed, and userdata is erased. **Do not disconnect the device until the flasher reports that it is done.**
6. Follow the instructions shown by the device after it reboots. Install stock comma openpilot first to verify the recovery before attempting to install another fork.

The restored flasher is preserved in the [legacy fastboot flasher source branch](https://github.com/nelsonjchen/comma-flash/tree/codex/legacy-fastboot-flasher). The exact AGNOS 11.4 image archives and their checksums are also preserved in a [GitHub release](https://github.com/nelsonjchen/comma-flash/releases/tag/legacy-fastboot-agnos-11.4). The hosted flasher currently reads the immutable historical manifest and its original image URLs; the GitHub release is a preservation copy rather than the hosted flasher's active download source.

**Examples**:

* [Chris/spacesuitdiver's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1544874909745029281) ✅
  * Became stuck after an attempted transition from FrogPilot to sunnypilot and would hang at the comma logo instead of booting openpilot.
  * The device still entered fastboot and appeared to the computer as an Android USB device, but it could not be placed in EDL and could not use the current official flasher.
  * An initial restoration of the old fastboot flasher failed because it was reading a modern, incompatible AGNOS manifest. The flasher was then pinned to the contemporary AGNOS 11.4 manifest and images.
  * The pinned historical fastboot flash completed successfully, and Chris confirmed that the C3X worked afterward.
  * It remains unknown why this device could not enter EDL. The fork transition happened immediately before the failure, but there is not enough evidence to identify it as the cause.

### The Blown Fuse Case

_Blown Fuse Case may be a bit of a misnomer as the fuse should be self-resetting, but it may fail to reset properly or behaves unexpectedly. The name is kept this for historical, linking, and archival reasons._

**Symptoms**:

> [!IMPORTANT]
> Before assuming a blown fuse, it is crucial to check for other **signs of life**. A device with a dead screen can often be mistaken for a device that won't power on. See [The Screen Doesn't Work or is Dying Case](#the-screen-doesnt-work-or-is-dying-case) for symptoms to check for, such as fan noise, blinking lights, or the device engaging.

* Device does not power on when connected
* Device does not stay on
* Device powers on but turns off/black screens when loading.
* The failure may be intermittent: after sitting unplugged for a while (such as overnight), the device may boot, reboot, and work normally for a few minutes before the screen goes black again.
* The self-resetting fuse's resistance is stuck high. (e.g. 0.3-43 ohms, when it should be about 0.02 ohms at most from the datasheet(s)). Note that 0.3 ohms is just a value seen in some problematic devices; technically, anything above 0.02 ohms is out of spec.
* With a heat gun applied to the fuses, the resistance gets elevated to bad levels.
* (V1 harness) relay box sounds like a maraca when shaken on failed boot.
* There is a large voltage drop across the fuse when powered on. (See dazoe's case below for more details.)
* Blue light in the back may still blink.
* Flashing with https://flash.comma.ai sometimes fails with connection lost screen.

**Causes**:

* We're not exactly sure why this happens, but the hardware generally has components that aren't exactly within spec for automotive use cases.
* We do know that the hardware in environments like a car, can run at temperatures much higher than the specified operating temperature of the fuse from the datasheet(s). 85C vs 125C in a vehicle exposed to the sun directly. This may cause the fuse to degrade over time and eventually fail.
* We also know that vehicles typically run at 14+ volts on their 12-volt systems, which is higher than the 12V max rating of the fuse from the datasheet(s). This may also cause the fuse to degrade over time and eventually fail.
  * [conversation with Le_Potato, someone who is involved with OEM automotive electronics design. (OPC)](https://discord.com/channels/771493367246094347/771493367779295304/1425279455609360487)
* In the resolution section below, we specify the OEM fuses to replace blown fuses. It is an unknown mystery if you can use automotive-grade fuses instead of the OEM ones. A solder blob does not count 😂. If you do try this, please report back your findings to the community.

**Diagnosis**:

The component we're looking at should be able to self-reset but for whatever reason, it doesn't.

It is located near the OBD-C port and under the SOM (System-On-Module) board — the main processing unit of the device. It may not be immediately visible until you remove the heatsink which you will need to do.

In the image below, it is circled in green. There are other colored circled components nearby which may be other fuses which may or may not be present in the revision of the hardware you have.

C3:

![Blown Fuse circled in green near OBD-C port and SOM, underneath the heatsink that is to be removed. (C3)](https://github.com/user-attachments/assets/af59106f-57d4-4c3f-b993-2731b1ee6e0d)

[Image is courtesy of posterduck on Discord.](https://discord.com/channels/469524606043160576/871838269405556736/1408484686044598505)

C3X:

![Blown Fuse circled in green near OBD-C port and SOM, underneath the heatsink that is to be removed. (C3X)](https://github.com/user-attachments/assets/20ae0654-c34f-4268-a953-cf72975209f4)

[Image is courtesy of zum114 on Discord.](https://discord.com/channels/469524606043160576/871838269405556736/1426460252383215658)

Known variants of the fuse to exist:

* [S12: MF-NSML350/12](https://bourns.com/docs/product-datasheets/mf-nsml-x.pdf?sfvrsn=31b87ef6_12)
* [V12: MF-NSML380/12](https://bourns.com/docs/product-datasheets/mf-nsml-x.pdf?sfvrsn=31b87ef6_12)
* [CT: 1206L350/12SL](https://www.littelfuse.com/products/fuses-overcurrent-protection/polyswitch-resettable-pptc-devices/surface-mount-polyswitch-resettable-pptc-devices/low-rho-smd/1206l350-12sl)

There may also be other fuses like this nearby, not just that circled green one such as the blue and red ones. You can replace those too if you'll like but that really only the green one probably needs to be replaced. The rest should probably left as-is though one is welcome to measure those too.

If the fuses test good, but you have a short and a C3X, see [The Bad Step Down DC/DC Regulator Case](#the-bad-step-down-dcdc-regulator-case).


> [!WARNING]
> A visual inspection of the fuse is not sufficient for diagnosis. You must use a multimeter to measure the resistance of the fuse to determine if it is blown.

> [!TIP]
> **Measuring Fuse Resistance with a Multimeter**
>
> **You do NOT need to desolder the fuse for testing.** This diagnosis can be performed by anyone with basic multimeter skills. You do need to open up and disassemble the device to access the fuse, though.
>
> For those new to using a multimeter, here's how to check a fuse:
>
> 1.  **Set your multimeter:** Turn the dial to the resistance setting (often marked with the Omega symbol: Ω). **It is critical to select the lowest possible resistance range (e.g., 200 Ω) to measure the small decimal values of a good fuse.** If your multimeter is not auto-ranging and the range is set too high, you may see a reading of "0" even on a good fuse.
> 2.  **Measure lead resistance:** Before testing the fuse, touch the tips of your multimeter probes firmly together. The multimeter should display a very low resistance value (e.g., 0.1-0.5 Ω). This is the internal resistance of your multimeter and leads. Note this value down.  Most multimeters will beep when you do this.
> 3.  **Warm up the device first:** Before testing, plug the device in and let it run for a minute or two to "warm up" the fuse. **This is important because some fuses can read as "normal" when cold but will show their true faulty state after warming up.** After warming up, proceed to the next step.
> 4.  **Power off the device:** Ensure that the device is completely powered off and disconnected to avoid inaccurate readings or damage.
> 5.  **Measure the fuse:** Touch one probe to each end of the fuse while it is still mounted on the board (in-circuit measurement).
> 6.  **Interpret the reading:**
>     *   **Good Fuse:** The multimeter will show a very low resistance, ideally very close to the lead resistance you measured in step 2. If your multimeter beeped in step 2, it should also beep now.
>     *   **Blown Fuse:** The multimeter will show a high resistance (e.g., 0.3-43 Ω) or an open circuit (OL or ∞), indicating the fuse is blown.
> 7.  **Measure the new fuse:** Before disassembling the device and replacing the fuse, measure the new one to make sure it works.
>
> Remember to subtract the lead resistance (from step 2) from the fuse reading for the most accurate measurement of the fuse itself.
>
> **Advanced Diagnosis Notes:** These instructions may not cover all fuse issues, such as those that might fail only if temperature is elevated or under load. Please look at dazoe's case in the Examples section below for some details. Diagnosing dazoe's C3 was a bit more involved than just measuring the fuse resistance and required more advanced and more dangerous techniques. While this diagnosis can be performed by anyone with basic multimeter skills, actual fuse replacement may require professional help, but can be done in a couple hours DIY with some electronics experience and the correct tools (see below).

**Resolution**:

To fix this issue, you will need to replace the blown self-resetting fuse with a new one. You can contact a repair service or attempt a DIY repair if you have the necessary skills and tools.

**Repair Services**:

* Drago
  * Services:
    * $99 for fuse replacement
    * $30 diagnostic fee + shipping, if unsure if fuse is blown
  * * Contact via Direct message link on Discord (Preferred): https://discord.com/channels/@me/1412275471479209984
  * Contact via Discord DM: `awuf`
* Martin (`martinbogo`) — secondary option to Drago
  * Service area: US
  * Contact via Discord DM: `martinbogo`
  * [Repair-service discussion](https://discord.com/channels/469524606043160576/871838269405556736/1458545474842923009)
* Mr. One
  * Service area: Mainland China, Taiwan, and Korea only.
  * Service:
    * 100 RMB (~$13) for fuse replacement
  * Contact via Discord DM: `mr.one.`
  * Discord server: https://discord.gg/dZWc9pESW6
* Somebody local who can do board level repair can follow the instructions in **DIY Repair** below. YMMV on cost.

**DIY Repair**:

If you're comfortable with soldering, you can replace the fuse yourself.

Look for replacement fuses at trustworthy electronic vendors such as Mouser, Digi-Key, or Newark. Buy a bunch of them as shipping is the real cost.

*   S12: Bourns `MF-NSML350/12-2` - **Mouser:** https://www.mouser.com/ProductDetail/Bourns/MF-NSML350-12-2?qs=u16ybLDytRaRX65cJT5NUA%3D%3D
*   S12: Bourns `MF-NSML350/12-2` - **Digi-Key:** https://www.digikey.com/en/products/detail/bourns-inc/MF-NSML350-12-2/9859203
*   S12: Bourns `MF-NSML350/12-2` - **Newark:** https://www.newark.com/bourns/mf-nsml350-12-2/ptc-resettable-fuse-12v-1206/dp/72AC9028
*   V12: Bourns `MF-NSML380/12-2` - **Mouser:** https://www.mouser.com/ProductDetail/Bourns/MF-NSML380-12-2?qs=u16ybLDytRZuQwI5f126Qg%3D%3D
*   V12: Bourns `MF-NSML380/12-2` - **Digi-Key:** https://www.digikey.com/en/products/detail/bourns-inc/MF-NSML380-12-2/9859204
*   V12: Bourns `MF-NSML380/12-2` - **Newark:** https://www.newark.com/bourns/mf-nsml380-12-2/pptc-resettable-fuse-3-8a-12v/dp/95AC1557
*   CT: Littelfuse `1206L350/12SLWR` - **Mouser:** https://www.mouser.com/ProductDetail/Littelfuse/1206L350-12SLWR?qs=7MVldsJ5UawvCRT8CTYI7Q%3D%3D
*   CT: Littelfuse `1206L350/12SLWR` - **Digi-Key:** https://www.digikey.com/en/products/detail/littelfuse-inc/1206L350-12SLWR/12807048


**Required Tools:**
- Multimeter to read resistance
- 1.3mm and 1.5mm allen bits/keys
- Soldering iron (with very fine tip) + leaded solder
- Desoldering wick (with flux)
- Fine-point tweezers
- Possibly small cutters if the old fuse doesn't come off easily
- At least two replacement fuses (for when you destroy the first). See the Vendors section below.

**Step 1: Disassembly**

> [!TIP]
> **Take photos at every step!** Before disconnecting anything, take clear photos of how connectors are positioned, where wires are routed, and the overall layout. These reference photos will be invaluable during reassembly to ensure everything goes back exactly where it belongs.

1. **Remove connectors for easier access:** Unplug the GPS antenna U.FL connector, GPS JST connector, fan plug, and the other U.FL connector under the heat sink to completely remove the heat sink. This makes everything much easier to access. They should all re-connect pretty easily.

2. **Handle screws carefully:** Be careful with the 1.3mm hex screws for the GPS mount. Use a bit of pressure to properly seat the screwdriver bit before unscrewing to avoid stripping. Apply firm downward pressure while turning.

3. **Remove heat sink:** Once all connectors are unplugged, the heat sink can be fully removed for better access to the fuse area.

**Step 2: Fuse Replacement**

> [!WARNING]
> **Handle replacement fuses carefully:** If using tweezers to seat the fuse, don't push too hard - they crush pretty easily.

1. **Prepare for desoldering:** **Desoldering wick with flux is a must-have tool.** Add a small bit of fresh solder to each side of the old fuse first, then wick it off. This helps with heat transfer and removal.

2. **Remove old fuse:** Even with proper preparation, the old fuse may not come off very easily. In some cases, the top half comes off first, requiring you to carefully scrape the bottom part off with small snips or cutters.

3. **Clean the pads:** Make sure to add a small amount of solder to the pads once the old fuse is completely removed (just enough to tin them, not a blob), and ensure all remnants of the old fuse are gone. This makes soldering the new fuse much easier.

4. **Install new fuse:** Carefully position the new fuse and solder in place. If pressing down on the fuse to hold it in place, be very gentle to avoid crushing it.

**Step 3: Reassembly**

> [!WARNING]
> **Critical reassembly steps:** Missing any of these steps will cause mounting issues or overheating.

1. **Don't forget the plastic plate:** There's a plastic plate that goes between the chips and the heat sink. If you forget this, the heat sink will not mount correctly and you'll need to disassemble everything again.

2. **Apply thermal paste:**
   - Clean old thermal paste off with a microfiber cloth (**not paper towel!**) and rubbing alcohol
   - Apply new thermal paste - it's better to use slightly more rather than too little since this device needs all the cooling help it can get

3. **Handle the RF shield carefully:** The RF shield (little metal box connected with foil tape) underneath the GPS mount can be finicky. Be gentle and patient when clipping it back in place. Some clips may need to be slightly re-bent if they've deformed.

4. **Route the U.FL wire correctly:** When reassembling, make sure to run the other U.FL wire (that goes to the PCB mounted to the heat sink) *around* the heat sink, not underneath it. There's a small notch in the plastic plate where it should be routed. If run underneath, the heat sink won't mount properly.

5. **Connect the middle U.FL connector:** This "other U.FL wire" connects to the middle U.FL connector on the board under the heat sink. Look for an arrow marking on the board indicating the correct connector.

**Additional Photos**:

<img src="https://github.com/user-attachments/assets/ac314868-e601-4ce9-85e6-1e1000711b7f" width="500"/>
<img src="https://github.com/user-attachments/assets/86a5fea5-8cfe-4c71-87e2-1edee90d0fc8" width="500"/>
<img src="https://github.com/user-attachments/assets/96b5149a-a7b9-4eed-a89b-f5d98e95c76e" width="500"/>
<img src="https://github.com/user-attachments/assets/c0726345-812c-4585-89b4-aac84f3a9d93" width="500"/>
<img src="https://github.com/user-attachments/assets/c1daa5ed-2a0c-436c-98f7-3b52971bc947" width="500"/>

**Resources**:

* USB-C/OBD-C port repair teardown part 1: https://www.youtube.com/live/TE757kH3EMM
* USB-C/OBD-C port repair teardown part 2: https://www.youtube.com/live/gTw_Qq8scqo

**Examples**:

* [katsu's C3 (OPC) ✅](https://discord.com/channels/771493367246094347/771493367779295304/1368055272488308797)
* [idnot's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1372254806449848412)
* [Le Potatos's C3 (OPC) ✅](https://discord.com/channels/771493367246094347/771493367779295304/1374310506088628235) - Alternatively shunted it. Note that this C3 might also have other issues such as a broken fan, necessitating shunting the fuse.
* [Nabeel's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1382502275460890755) - Also possibly caused by a broken OBD-C cable.
  * See [The Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) for more details.
* [wferr's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1383249237739049080)
* [dazoe's C3 ⚠️](https://discord.com/channels/469524606043160576/871838269405556736/1382566915465150464)
  * NOTE: C3's fuse read normally when powered off but otherwise showed a huge resistance when powered on. It only showed voltage drop when powered on.
  * ⚠️ Diagnosing dazoe's C3 was a bit more involved than just measuring the fuse resistance and required more advanced techniques. Seek more knowledgeable help if you are not comfortable with the following.
  * ["My C3 was acting un-stable, when checking the fuse (just above the OBD USB-C in your picture) it wasn't until after I let the fuse "warm up" that i got a reading of 0.8-1 ohm. I also carefully measured the voltage drop across the fuse while the board was running. It wouldn't fully boot up but just idle on a screen that said "press any key to shutdown". The voltage drop was all over, ranging from 0.5-up to 2.5v which means the resistance of the fuse was changing."](https://discord.com/channels/469524606043160576/871838269405556736/1383803066536431768)
  * ["Having it powered up with out heat sink alone risks over heating. the higher risk is with power going to it one slip and you could do serious damage. It's a tight place to get probes in and with it being right next to the usb port's shield you risk shorting out the power supply. If you did add it I would put a big bold warning on it. The basic concept is to have multi meter in voltage mode, probes on each side of the fuse, when powered the voltage should stay close to 0."](https://discord.com/channels/469524606043160576/871838269405556736/1383848416626479165)
* [dimdom69's C3X (OPC) ✅](https://discord.com/channels/771493367246094347/834826173795139584/1388357047522689045)
  * "I measured 2.0 ohms on the bad one, with the new one measuring 0.0 ohms."
  * [Also possibly caused by a broken OBD-C cable?](#the-bad-obd-c-cable-case)
* [wabash's C3, though the diagnosis and resolution was pretty unclean ❓](https://discord.com/channels/469524606043160576/871838269405556736/1395147642581024789)
  * Err'd in removing the fuse for measuring, not knowing it is not necessary, and before measuring and instead accidentally melting the fuse.
  * Not sure if the fuse was actually blown or not.
  * Still has radar issues, so it is not clear if the fuse was the only issue.
  * Also has GPS Issues
* [chaheeto's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1400252232544551085)
  * Measured 1 ohms on the fuse, replaced it with a new one, and now it works.
* [/u/AlekWishes's C3X ✅](https://www.reddit.com/r/Comma_ai/comments/1m93ddx/comment/n56u9tn/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
  * "I purchased a konik AI replacement SOM, and I used the supplied blue paste and grey paste. The original paste was applied to the side, not giving proper coverage, in particular the wifi RF cage had almost no paste on it. I have a 3X. I wouldn't be surprised if more people are seeing similar overheating issues due to poor QC on the thermal paste application. Like you said, the thermals are good, just needs proper thermal paste application. In my initial repair attempt I did find a PMIC cap had gone short, replacing it resulted in no current draw, tried replacing the PMIC no change, so I gave up and replaced the whole SOM. Shortly after I found my 12v resettable fuse for the USB port was failing due to the previous excessive current draw, replaced it and now everything has been working great for a few months."
  * Related to [The Bad Or Dead SOM Case](#the-bad-or-dead-som-case)
* [/u/Crabs2336's C3X ✅](https://www.reddit.com/r/Comma_ai/comments/1mg0miu/comment/n7bqfrk/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
  * Went for shunting the fuse instead of replacing it.
* [Catloaf's C3 ❌](https://discord.com/channels/469524606043160576/871838269405556736/1403834860828622909)
  * Replaced 3 blown fuses and device worked fine with wall 5V power
  * When plugged into car, device started booting but then emitted smoke and blew 3 different car fuses
  * Car became unable to start after the incident
  * [Car was repaired by replacing fuses](https://discord.com/channels/469524606043160576/525718620517564446/1403833844762677360)
  * No longer using the C3.
  * **Warning**: This repair isn't for the faint of heart - even experienced users can encounter serious issues
* [silverwing's C3 🛑 (OPC)](https://discord.com/channels/771493367246094347/771501905507123200/1405664424693600346)
  * Had a huge amount of trouble locating the fuses.
  * Not much electrical knowledge.
  * Measured "`0`" resistance on the fuses. Kinda low amount of decimal places TBH.
  * Gave up and will be sending it to comma for "repair".
* [balsa's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1407407484980953321)
  * [Thought it was the capacitor](https://discord.com/channels/469524606043160576/871838269405556736/1402027821215387668)
  * [0.2 ohm, 0.8 ohm](https://discord.com/channels/469524606043160576/871838269405556736/1405600027644002407)
  * [Had some issues flashing](https://discord.com/channels/469524606043160576/871838269405556736/1405659939602432170)
  * [Shunted with a solder blob](https://discord.com/channels/469524606043160576/871838269405556736/1405600064029720707)
  * "Mine with the part removed and a bridge put in, its working pretty well now"
  * Same C3 in [Fan Death Case](#the-fan-death-case)
* [sidthebear's C3 🛑](https://discord.com/channels/469524606043160576/871838269405556736/1407510430305357946)
  * "So after about 3 years, my c3 has started boot looping. When it's very hot, it will boot get to the traffic screen, then immediately reboot. And this will go on for about 10  to 30 minutes before it will stay turned on."
  * Measured 18.2 ohms
  * Could not put back together.
  * [Tossed it on `#for-sale` for $100](https://discord.com/channels/469524606043160576/1407749221242900604/1407750793049800864)
  * Replaced with a new C3X
  * ["Doing a private for sale rather than a trade-in? Just easier. I didn't feel like dealing with the hassle of trying to put it back together again, trying to reload the software to base op, or anything else. Especially not for whatever paltry discount would be offered for it as a trade-in device."](https://discord.com/channels/469524606043160576/1407749221242900604/1407750473544499231)
* [rifker's C3 (unknown if really was case) ❓](https://discord.com/channels/469524606043160576/871838269405556736/1408153264641413245)
  * Left in drawer for a year, did not boot again.
  * Went with comma's repair service, Chase Sapphire Preferred's Extended Warranty approved doing a warranty on the repair.
  * Was going to measure fuse, but two screws already stripped.
* [bscholer's C3 (detailed instructions above) ✅](https://discord.com/channels/469524606043160576/871838269405556736/1408908722193039521)
  * Left mounted to windshield in a hot car for a week, and no longer booted after.
    * *Note: The device showed the boot logo briefly one time after this, for about a half-second. It still did not function though.*
  * Measured 30 ohms for the fuse.
  * After replacing fuse, the C3 works perfectly!
  * Bought extra fuses, DM if you need a couple in the US, happy to mail them for free.
  * ["Yep, just that one fuse. Didn't test the others, so glad it fixed the problem 😅"](https://discord.com/channels/469524606043160576/871838269405556736/1410054918894784583)
  * Contributed much of the repair guide above!
* [posterduck's C3 ❌](https://discord.com/channels/469524606043160576/871838269405556736/1410462125846958110)
  * Went through bscholer's guide.
  * "It lives!"
  * [Unfortunately, it seems to have fried the fuse again overnight.](https://discord.com/channels/469524606043160576/871838269405556736/1410972090341003274)
  * ["It appears my C3 is officially dead. All fuses are showing fine, but the C3 shows no signs of life when plugged in 🙁"](https://discord.com/channels/469524606043160576/871838269405556736/1413005716146622617)
* [thinkpad4by3's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1411598315656839169)
  * "Ive just replaced all 4 of the PTC fuses with brand new ones and the fault still exists. c3 gives up total control, screen black, alarm on, ACC disengages, etc. the odd part to if I unplug it and replug it back in, the relay automatically opens but the c3 does NOT boot. It won't boot for a while after."
  * [Mr One: "It seems that there is a problem with your CPU
"](https://discord.com/channels/469524606043160576/871838269405556736/1411625935547007016)
  * [The Bad Or Dead SOM Case](#the-bad-or-dead-som-case)
  * Asked if the resistances are still the same post-repair on the fuses.
  * [Continued to use it afterwards with Always On Lateral from frogpilot still at ~60F ambient temperature, but no usage of ACC.](https://discord.com/channels/469524606043160576/871838269405556736/1412187801650331670)
  * ["i think it ended up being a combo of both, but after swapping out all my fuses and replacing my OBD-C cable, i have had 0 failures in the last like 4-5 weeks"](https://discord.com/channels/469524606043160576/871838269405556736/1418306528108089475)
  * See also: [The Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) as a contributor to this case.
* [xyrx's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1413628340681703455)
  * "I got it working with a burnt thumb and 2 hours of really bad soldering"
* [nisparks's device ❌](https://discord.com/channels/469524606043160576/871838269405556736/1425561727746969730)
  * Measured ~2.6+ ohms on the top fuse (other fuses measured 0.6-1.0 ohms)
  * Ordered 10 V12 (Bourns MF-NSML380/12-2) fuses from Digikey for ~$15.50 shipped
  * [Working much more than before post-repair](https://discord.com/channels/469524606043160576/871838269405556736/1430332221696380968)
  * ["Now the device works with random freezes, a very audible alarm, then reboots and all is well for sometimes 40 mins, sometimes longer. "](https://discord.com/channels/469524606043160576/871838269405556736/1434652515730849883)
* [FrogsGoMoo's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1434992550153814096)
  * Repaired by Drago, with high praise for the quick and effective fix after other shops were unable to help.
* [kyle's C3X ✅](https://discord.com/channels/469524606043160576/871838269405556736/1440864351061020733)
  * Repaired by Drago.
  * "Was getting black screen/turn off loading into the traffic screen."
  * Fuse was replaced and now it works again.
* [stwij's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1471948641920094218)
  * Replaced fuse and reflowed SOM (by Drago), which temporarily brought it back to life.
  * After a few drives, started crashing/rebooting again.
  * Sending to comma for official repair.
  * See also [The Bad or Dead SOM Case](#the-bad-or-dead-som-case).
* [/u/Avetyandav's C3X ❓](https://www.reddit.com/r/Comma_ai/comments/1ubfne0/comment/osze91r/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
  * Initially rebooted every time the car started, then eventually only showed the comma logo, rebooted, made a clicking noise, and blinked red and green.
  * The original post has a good video showing the rear LEDs cycling colors.
  * First measured the fuse at `0.4 Ω` and thought it was good.
  * After the device worked for a couple hours and then had the same issue, rechecked the fuse and measured `5 Ω`, concluding the fuse was blown and needed replacement.
  * Mentioned the issue started after traveling to Florida in excessive heat.
* [ThomasNC's C3X ✅](https://discord.com/channels/469524606043160576/871838269405556736/1530647097714409542)
  * `3.5 Ω`
* [Mica Husky's device ⚠️](https://discord.com/channels/469524606043160576/871838269405556736/1532069123687714837)
  * Never measured more than `0.02 Ω` across the fuse on the bench.
  * Temporarily shunting the fuse pads with solder nevertheless restored reliable operation for the rest of the day.
  * Mica did not recommend leaving the fuse shunted and planned to install a proper replacement fuse when it arrived.
* [cybertronicify's C3 ✅](https://discord.com/channels/469524606043160576/871838269405556736/1532459056269103285)
  * Failed after being parked in the Southern California sun for two days.
  * The bad fuse measured `10.3 Ω`.
  * Replaced all four fuses. The new fuses measured as a dead short, while the other old fuses measured only slightly higher than a dead short.
  * Also replaced the thermal putty on the SOM and reported temperatures dropping by about `2 °C`.
  * Used MX-4 thermal paste on the EMI shields and cautioned against getting thermal paste on the GPS connectors or inside the board-to-board high-speed interconnects.
  * The repaired device works well.
* [hodler1765's C3X ✅](https://discord.com/channels/469524606043160576/871838269405556736/1533332299440193646)
  * Showed the comma logo followed by `press any key to shutdown` after flashing.
  * Measured `2.7–3 Ω` across the fuse.
  * Melted the fuse during a DIY desoldering attempt, then took the opened device and a replacement fuse to a phone repair shop.
  * The technician completed the replacement in about 10 minutes and charged $40. The repaired device works again.
  * Bought 14 replacement fuses online for about $20 shipped and spent about another $30 replacing the thermal paste.
* [Jeff (jeff9399)'s C3 ❌](https://discord.com/channels/469524606043160576/871838269405556736/1546282199874146474)
  * Replaced the fuse, but plugging the C3 into the car immediately produced smoke; he disconnected it right away.
  * Later considered a Labor Day trade-in deal, but reported that the discount had changed from the original $250 to $150 and decided to wait.
* [whoisdomi ('23 Ioniq 6 SEL)'s 2023 C3X ✅](repairs/whoisdomi-c3x-fuse-repair.md)
  * Shared this photographed repair walkthrough via Discord DM on September 24, 2026. The linked Markdown version preserves all seven photos from his original PDF.
  * After being left on the windshield during a reported `104°F` day, the device shut down shortly after driving resumed. It later failed to boot, sometimes briefly showing the comma logo or flashing blue/red rear LEDs.
  * Measured `3.2–4.6 Ω` across the original fuse and ordered the already-listed Bourns `MF-NSML350-12-2` replacement.
  * His C3X teardown used four Phillips case screws and four Phillips heatsink screws, disconnecting the fan and carefully peeling back foil tape at three locations. The walkthrough illustrates these points and the thermal paste and putty.
  * Could not remove the fuse with a soldering iron, so a local phone repair shop replaced it the same day for $20. An amplifier shop had quoted $10 but lacked a microscope.
  * Suggests sending prospective repair shops a close-up of the fuse with a size reference before visiting.
  * Measured `0.2 Ω` after replacement. These are his reported meter readings; probe-resistance compensation was not documented. Follow the measurement guidance above.

### The Bad Supercapacitor Case

**Symptoms**:

* Device does not power on when connected
* Device does not stay on
* Similar symptoms to [The Blown Fuse Case](#the-blown-fuse-case), but the fuse tests good
* The device may show signs of a short circuit or power issues

**Diagnosis**:

While [The Blown Fuse Case](#the-blown-fuse-case) is much more common, there are rare instances where a supercapacitor failure occurs on comma three family devices. Both the comma 3 and comma 3X use supercapacitors as part of their power architecture. The comma 3X specifically uses them with a boost regulator for voltage stability.

> [!WARNING]
> Before suspecting a bad supercapacitor, **always check the fuse first** following the instructions in [The Blown Fuse Case](#the-blown-fuse-case). The fuse is much more commonly the culprit and is easier to diagnose and replace.

> [!IMPORTANT]
> Diagnosing and replacing supercapacitors requires electronics repair skills and equipment, including:
> - Ability to identify and measure larger capacitor components
> - Soldering iron with appropriate tips
> - Multimeter with capacitance measurement capability
> - Knowledge of power circuit analysis
>
> **Unlike fuses, supercapacitors typically need to be removed from the board for accurate testing.** This makes diagnosis more complex than fuse testing, which can be done in-circuit.
>
> If you are not experienced with component repair, consider:
> - Seeking help from a professional electronics repair service
> - Checking [comma support](https://comma.ai/support) for trade-in eligibility

**Resolution**:

If the fuse has been verified to be good and you have ruled out other causes, a failed supercapacitor may be the issue. This typically requires:

1. **Identification**: Locate the failed supercapacitor through visual inspection (bulging, discoloration, leakage) or electrical testing (short circuit, out-of-spec capacitance).
2. **Replacement**: Remove the failed supercapacitor and replace it with an appropriate replacement part.
   * Original: [Tecate Group, 2.7V, 1.5F , blue exterior](https://www.tecategroup.com/products/data_sheet.php?i=TPLH-2R7/1.5WR6X15)
   * Alternative (with higher temperature rating): Knowles DGH155M2R7 (1.5F 2.7V), see ereish64's example below for details.
3. **Verification**: Test the board to ensure the short or power issue is resolved.

Supercapacitors are larger components compared to typical surface-mount capacitors and may be more accessible for diagnosis and replacement.

**Examples**:

* [ereish64's C3X](https://github.com/ophwug/docs/issues/25) ✅
  * Reported symptoms consistent with power issues
  * Investigation indicated supercapacitor involvement (1.5F capacitors)
  * Successfully replaced supercapacitors and device is working
  * Alternative Replacement part: Knowles DGH155M2R7 (1.5F 2.7V) from [Mouser](https://www.mouser.com/ProductDetail/Knowles-Illinois-Capacitor/DGH155M2R7?qs=iLbezkQI%252BshcZvBCu9GXdg%3D%3D)
    * Note: Replacement parts don't quite fit the original footprint but can work with careful installation
    * Replacement part has higher temperature rating (85C vs original 65C) "The capacitors I used as a replacement have a max temperature of +85C. The original capacitor appears to have a max of +65C..."
  * See [issue](https://github.com/ophwug/docs/issues/25) for detailed discussion and photos

**Vendors**:

* comma OEM: TPLH-2R7/1.5WR6X15
  * Datasheet: https://www.tecategroup.com/products/data_sheet.php?i=TPLH-2R7/1.5WR6X15
  * Digikey: https://www.digikey.com/en/products/detail/tecate-group/TPLH-2R7-1-5WR6X15/9930255
* ereish64 higher temperature rating alternative: DGH155M2R7
  * https://www.mouser.com/ProductDetail/Knowles-Illinois-Capacitor/DGH155M2R7?qs=iLbezkQI%252BshcZvBCu9GXdg%3D%3D
  * Please consult his image in the [issue](https://github.com/ophwug/docs/issues/25)

### The Screen Doesn't Work or is Dying Case

**Symptoms**:

* `openpilot` still engages
* You still hear sounds from the speaker
* Fans are moving/audible
* LEDs on the device are blinking (e.g., red then blue on boot)
* The screen does not turn on
* purple splotches on the screen
* Screen burn-in
* Device still appears on home network
* Any other sign that the Linux OS AGNOS has booted and working.
* If it is not a power issue (see [The Blown Fuse Case](#the-blown-fuse-case))

**Non-Symptoms**:

* Screen tearing - [This was/is a software issue that affects openpilot and openpilot forks for a certain period.](https://github.com/commaai/openpilot/issues?q=is%3Aissue%20state%3Aopen%20tearing) . Please update to the latest comma openpilot or openpilot fork.

![Image](https://github.com/user-attachments/assets/91e0bcc8-f625-4640-8aeb-2a227f18d523)

**Resolution**:

First, make sure to try to reseat the connection for the screen. If that does not work, you will need to replace the screen.

> [!WARNING]
> **Be careful reattaching the screen ribbon.** The two ICs next to it are very fragile and if the connector slips when trying to insert it, it can catch and chip one of those ICs and you end up with a pixelated mess on your screen, or zero picture at all.
>
> A black screen can usually mean a [Blown Fuse Case](#the-blown-fuse-case) or a [Bad or Dead SOM Case](#the-bad-or-dead-som-case), but if you were to take off the back, plug in the device, and the fan starts to spin and the panda light flashes, your fuses and SOM might be okay. That's when you should take a close up picture of the IC's next to the screen connector and make sure they don't have any chunks taken out of them. They chip like glass. This could indicate a [Bad EMI Filters Case](#the-bad-emi-filters-case) or a [Bad Screen EMI Case](#the-bad-screen-emi-case).

Inspect the MOSFETs around for any signs of failure. See [The Burned MOSFET Case](#the-burned-mosfet-case).

Konik.ai has a screen replacement guide for their devices which should be similar for the C3X: https://www.youtube.com/watch?v=ieyz4pxaHxU

The high level instruction is still the same for any device, not even just the C3/C3X. You unscrew everything and try to make sure you don't damage the cables.

* If replacing with an official comma.ai screen, make sure you take and archive the picture of the QR code sticker as it has color calibration data on it.
* Comma.ai does not sell replacement screens _with case_ for the C3. Buy a bare screen from them or a third party and have a mobile repair shop replace the existing screen.
* The replacement options with the "front case" options don't need mobile repair shop help or similar experience as it is a glue-less repair experience.
* Without "front case", "can be placed with B7000 glue onto the frame" (quote from Konik.ai).
* You may want to check out [The Screen Colors Are Really Off Case](#the-screen-colors-are-really-off-case) as well.

**Vendors**:

* comma.ai: https://comma.ai/shop/comma-device-screen
  * They sell with a front case for the C3X. C3 with front case has long been out of stock.
* Mr. One: https://oneclone.net/product/kidney-beans-organic/
* Konik.ai: https://konik.ai/shop/a1-amoled-screen/
* Amazon: https://amzn.to/3KvnDRe
* Find/use any panel that is for the "Huawei Mate 10 Pro". Quality will vary. Not all screens will work. AMOLED version are the ones that are known to work. TFT and cheap models may not.
  * You can fill in the unused camera cutout with nail polish 💅.

**Examples**:

* [radko's C3](https://discord.com/channels/469524606043160576/871838269405556736/1407751155680804914)
  * "The screen replacement was a breeze. Good job to the HW team who made the sticky tape easily removable and the mark where to bend the ribbon cable was a nice touch 🥰"
  * "c3 bought November 2022. Screen died due to user error (slid down the dashboard and hit the car's infotainment screen). After a few days the screen completely died. Worked flawlessly prior to being smacked."
  * ["DIY. Heated it with a hair dryer slowly for 2minutes and the  glue let the original screen go quite easily. Re-used the original glue as it was still tacky. Upon inspecting the broken screen I haven't found any cracks, guess it hit the *right* spot and released the organic matter in the OLED behind it. Interestingly the touch panel also had ghost touches but not as frequently to cause reset on boot (running OBD disconnected to save the 12V), in the picture above I managed to reset calibration upon repositioning it."](https://discord.com/channels/469524606043160576/871838269405556736/1407944207108145245)
* [chichum's C3](https://discord.com/channels/469524606043160576/871838269405556736/1438958679968972851)
  * Device was unplugged for about five days and would not turn back on.
  * When plugged in, the unit blinked red quickly and then blinked blue. The screen never turned on, but the fans were moving.
  * After trying different cables and plugs, the user suspected a blown fuse and ordered replacements.
  * The issue was ultimately a bad screen. The user determined this because the device was plugged into the car, and the car started driving itself when openpilot was enabled with the steering wheel, indicating the device was fully functional except for the display.
  * This case highlights the importance of checking for signs of life (blinking lights, fan noise, and openpilot engagement) before assuming a power issue like a blown fuse.
  * Their screen was cracked from the first day due to a drop, which may have contributed to the failure years later.
  * They are not replacing the screen and will likely trade in the device for a comma four.
* [Drago's customer's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1458989097472495768)
  * Good screen but...
  * Note: This case had a bad SOM that caused dead touch issues on a known good screen.
  * See [The Bad or Dead SOM Case](#the-bad-or-dead-som-case) for more details.

### The Fan Death Case

**Symptoms**:

* The device overheats
* The fan makes horrible noises
* The fan does not spin

Not the Korean kind of fan death!

**Resolution**:

Comma unfortunately does not sell replacement fans by themselves. Users have been replacing them with various fans to differing success. [comma says OEM part may be from ADDA, not sure if off the shelf](https://discord.com/channels/469524606043160576/871838269405556736/1374440250486554644). Mr. One sells a replacement fan with heatsink for the C3.

See also: [The Uncleaned Fan Flux Case](#the-uncleaned-fan-flux-case)

**Examples**:

* [redmapleleaf's C3, Noctua](https://discord.com/channels/469524606043160576/871838269405556736/1328667993047040010)
* [Pandus's C3, Scavenged ZOTAC fan](https://discord.com/channels/469524606043160576/871838269405556736/1364305247723589734)
* [Balsa's C3, Mr. One's C3 Fan Replacement Heatsink](https://discord.com/channels/469524606043160576/871838269405556736/1415378929899798569)
  * Note that it has pictures of the replacement fan but it seems a standalone non-square shroud version can't be found
  * [He has also run the fan testing script](https://discord.com/channels/469524606043160576/871838269405556736/1415385666597945517)
  * Same Balsa as in [The Blown Fuse Case](#the-blown-fuse-case)

**Vendors**:

* Mr. One: https://oneclone.net/product/c3-heatsink-replacement-parts/
  * Replacement fan with heatsink for the C3
  * While Mr. One does have a C3XL that is a "clone" of a C3X, it is physically similar to a C3 still and is not compatible for a comma C3X.

**Reference**:

* Fan Test: https://www.youtube.com/watch?v=4BmkMEpBcLY
* https://discord.com/channels/469524606043160576/871838269405556736/1350189845758218417
* comma: https://discord.com/channels/469524606043160576/871838269405556736/1374440250486554644

### The Uncleaned Fan Flux Case

**Symptoms**:

* The fan has inconsistent speed, even when set to a fixed level.
* The fan's RPM reading is 0 in panda scripts.
* Disconnecting the fan's blue speed control wire does not cause it to run at maximum speed; it continues to oscillate.

> "flux not cleaned on fan pins of comma three rev I - 08/31/21"

<img width="640" height="360" alt="flux" src="https://github.com/user-attachments/assets/578d4338-2139-426d-b793-740d4f451051" />

**Resolution**:

After cleaning the flux from the fan pins, the fan should operate correctly.

See also: [The Fan Death Case](#the-fan-death-case)

**Examples**:

* [alesatobrazilsp's friend's C3](https://discord.com/channels/469524606043160576/871838269405556736/1408258565726015590 )
  * [original issue post](https://discord.com/channels/469524606043160576/871838269405556736/1397284881054306364)

### The Poor GPS Signal Case

**Symptoms**:

* The device has an alert about poor GPS signal
* The device seems to not be able to locate itself well on [comma connect]
* Environmental Conditions:
  * A magnetic mount is used.

   * The car's windshield is heated.

**Resolution**:

There are multiple solutions to this problem.

* Newer openpilot does not care about GPS being an alertable requirement. https://github.com/commaai/openpilot/pull/35585
  * Update to a codebase that has this change.
  * This will still result in wonky map behavior recorded in [comma connect] but it will not cause an ongoing alert.
* Hardware issues:
  * Check the GPS antenna connections internally.
  * Make sure the GPS module has power connections.
* Heated windshields can cause issues with GPS reception.
  * It has not been explored, but there are GPS repeaters that can be used to help with this. Please report if you have success with this.
* If GPS reception worsens when chestnut is connected to a C3X, see [The GPS Signal Loss With Chestnut Case (C3X)](#the-gps-signal-loss-with-chestnut-case-c3x) for community cable and ferrite-choke reports.

**Examples**:

* [Nabeel's C3](https://discord.com/channels/469524606043160576/871838269405556736/1383159801365790932)
  * "I discovered why GPS wasn't working in my C3 after my repair… This… was sitting on my desk... That's the cable that connects the GPS module to the main board."

### The Bad or Dead SOM Case

The System-On-Module (SOM) is the main processing unit of your comma device, containing the CPU, memory, and other essential computing components. If the SOM fails or becomes corrupted, the device will not function.

> [!WARNING]
> This section is a WIP and in construction

**Symptoms**:

* The device does not boot.
* The device does not power on.
* The fuses are good. (See [The Blown Fuse Case](#the-blown-fuse-case) for more details.)
* Over serial, the device TODO: fill in with examples of bad boot messages
* Touch screen issues (dead touch).
  * This can be confirmed if swapping the SOM with a known good one fixes it.
* Replacing the SOM with a known good one (borrowed, likely) fixes the issue.

**Resolution**:

> [!NOTE]
> Fill in with instructions on how to extract keys from the old SOM. https://discord.com/channels/469524606043160576/1346999805624320084/1355086750724128929

* **Reflow the SOM**: This may fix the issue temporarily or permanently, especially for touch issues. This is very hard to do and you should seek expert help or favor outright replacing the SOM. Check Vendor section.
* **Replace the SOM**: Replace the System-On-Module (SOM) with a new one. Then flash it.

**Examples**:

* [/u/AlekWishes](https://www.reddit.com/r/Comma_ai/comments/1m93ddx/comment/n56u9tn/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
  * "I purchased a konik AI replacement SOM, and I used the supplied blue paste and grey paste. The original paste was applied to the side, not giving proper coverage, in particular the wifi RF cage had almost no paste on it. I have a 3X. I wouldn't be surprised if more people are seeing similar overheating issues due to poor QC on the thermal paste application. Like you said, the thermals are good, just needs proper thermal paste application. In my initial repair attempt I did find a PMIC cap had gone short, replacing it resulted in no current draw, tried replacing the PMIC no change, so I gave up and replaced the whole SOM. Shortly after I found my 12v resettable fuse for the USB port was failing due to the previous excessive current draw, replaced it and now everything has been working great for a few months."
  * Related to [The Blown Fuse Case](#the-blown-fuse-case)
* [Drago's customer's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1458989097472495768)
  * "failing SOM cause touch issues before?"
  * Confirmed by swapping SOMs.
  * "Touch is working again after a reflow"
  * LightningHard SOM (C3X).
* [Fortissimo/ez2hero's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1469584236620021803)
  * "WIP"
  * [Reflowed theirs.](https://discord.com/channels/469524606043160576/871838269405556736/1470737484370415636)
* [stwij's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1471948641920094218)
  * Replaced fuse and reflowed SOM (by Drago), acting as a temporary fix.
  * Problems returned (freezing on 5V, rebooting on 12V).
  * Sending to comma for official repair/replacement.
  * See also [The Blown Fuse Case](#the-blown-fuse-case).

**Vendor**:

Reflowing the SOM:

* [awuf/Drago on Discord - might be interested in doing this.](https://discord.com/channels/469524606043160576/871838269405556736/1459001876744765633)

Replacement SOMs:

* comma.ai: They do not sell their SOMs.
* Mr. One: https://oneclone.net/product/thundercomm-d845-som-4gb64/
* konik.ai: https://konik.ai/shop/thundercomm-d845-som-4gb64/
  * There is an option for an 8GB version but it is not necessary for openpilot.

### The Damaged Ribbon Cable Case

**Symptoms**:

* "long story short my small brain used way to long a screw to put the ssd in and I heard a crunching sound and this is what I saw"
* small brain

![IMG_1289](https://github.com/user-attachments/assets/ad788299-3c63-427d-b260-f4b5126e6e23)

**Resolution**:

Replace the damaged ribbon cable.

**Vendors**:

* [DigiKey](https://www.digikey.com/)

**Examples**:

* [xyrx's C3](https://discord.com/channels/469524606043160576/954493346250887168/1406453677891387454)
  * [Followup in finding the correct or very similar ribbon on DigiKey.](https://discord.com/channels/469524606043160576/871838269405556736/1409000268837683282 )
  * "I just had to count the pins and measure the length"
  * Found https://www.digikey.com/en/products/detail/molex/0151660271/3281152
  * A straight cable like this was probably easy to find.

### The SIM Card Is Stuck Case

Maybe it's a bit of a design flaw on comma's part but the plastic on the comma three family device doesn't always have the best or precise opening needed for the tiny SIM card to be removed easily after pushing in on it.

**Symptoms**:

* The SIM card is stuck in the device after pushing on it.

**Resolution**:

* Use a plier to get the card out.
* In more serious cases, take apart the device with a screwdriver to get more access.

**Examples**:

* [Vrabetz's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1416214544304443473)
* [h3lix213412's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1416073425675358279)
  * "the sim slot was stuck, so I had to unscrew two screws to get to the point to remove the sim with a little force"
* [cookiemonster's C3X](https://discord.com/channels/469524606043160576/524592892627517450/1414868691643924512)
  * "disassembled it and noticed my sim card tray gets quite tight with more resistance as it gets closer to fully seat. when it is fully seated, the spring is barely strong enough to push it out. I hope i dont need to change my sim card any time soon 🫠"

### The Stuck On Registration Case

It is suspected that comma's endpoint for C3 registration might be a bit unreliable. On newer C3s and C3Xs, the devices are preloaded with a dongle id, but older and earlier C3s may not have this. Some devices may also be missing the dongle id in /persist for other reasons.

**Symptoms**:

* Registration is stuck spinning

**Resolution**:

If you're using a C3X, try updating to the latest comma openpilot or openpilot fork. Newer versions have fixed some registration issues.

If not, there is a more surgical, but [non-recommended from comma solution.](https://discord.com/channels/469524606043160576/819046761287909446/1335013586027942065)

Find your dongle id in https://connect.comma.ai or https://useradmin.comma.ai .

Replace your dongle id below and run this script:

```bash
DONGLE_ID="REPLACE_THIS_WITH_YOUR_DONGLE_ID"
sudo mount -o remount,rw /persist
echo "$DONGLE_ID" > /persist/comma/dongle_id
sudo mount -o remount,ro /persist
sudo reboot
```

### The Bad Screen Connector EMI Filters Case

![EMI Filter](https://github.com/user-attachments/assets/a6f31f61-0725-4b43-a9ea-613c55c6a797)

**Symptoms**:

* Screen does not turn on, but the device otherwise boots (fans spin, LEDs light up, openpilot engages, etc.).
* A known-good replacement screen does not fix the issue.
* The screen connector EMI filter (part `PCMF3USB3S`) is bad.
* The EMI filters/chips next to the screen ribbon connector look burnt, chipped, or otherwise damaged.

> [!NOTE]
> This can be a symptom of a damaged screen connector area, sometimes caused by a slip when re-attaching the screen ribbon cable. See the warning in [The Screen Doesn't Work or is Dying Case](#the-screen-doesnt-work-or-is-dying-case) for more details on diagnosis.

**Resolution**:

This is an extremely difficult repair that requires advanced micro-soldering skills and equipment.

* **Required Tools**: Hot air rework station, solder wick, flux, a microscope or high-magnification lens, very steady hands, and a lot of patience.

The resolution is to replace the damaged EMI filter (`PCMF3USB3S`) next to the screen connector.

**Vendors**:

* You can find the `PCMF3USB3S` filter on most major electronics component websites (e.g., Digi-Key, Mouser, etc.).

**Examples**:

* [Drago's customer's C3](https://discord.com/channels/469524606043160576/871838269405556736/1439435620304031764)
  * [Example of the difficult replacement process](https://discord.com/channels/469524606043160576/871838269405556736/1439063062744404110)
  * [Another example from Drago](https://discord.com/channels/469524606043160576/871838269405556736/1439080929548177490)
  * Drago is a community member who may be available for repair services; reach out to him for an attempt if you are not comfortable performing the repair yourself.

## comma three (C3)

Released: 2021-07-31

Discontinued: 2023-10-12

Codename: tici

comma openpilot development/support dropped: 2025-08-26, [Discord Announcement](https://discord.com/channels/469524606043160576/954493346250887168/1410079554529398947), [Some Community Reddit Discussion](https://www.reddit.com/r/Comma_ai/comments/1n14uv8/the_c3_will_become_unsupported_starting_with_the/), Development/Support dropped in `master` wholly immediately and in upcoming `0.10.1` release

https://blog.comma.ai/comma-three-press-release/

The comma three is comma's first device designed from the ground up that isn't based upon a hacked-up cell phone.
It was relatively expensive. It was the first with three cameras.

Variants of the comma three may include no SSD but 32GB of onboard eMMC System on Module storage, 256GB of NVME SSD storage, or 1TB of NVME SSD storage.

The only OEM SSD supported is the [Samsung 980 Non-Pro SSD](https://www.amazon.com/Technology-Intelligent-Turbowrite-MZ-V8V1T0B-AM/dp/B08V83JZH4?th=1). Other SSDs may not work or have other weird unsupported issues; embedded devices are much more picky about SSDs than a desktop or laptop.

**Evolutions**:

* Early C3 had dedicated u-blox GPS module
* 32GB of onboard eMMC storage with no SSDs were introduced later
* [Panda] was changed from an internal USB connection to a SPI connection
* Cameras were changed from AR0231 to OS04C10 near the end of the C3's life cycle.


The dates and times of these changes are not well documented, but they are known to exist.

**Resources**:

* https://enjoi.dev/posts/2021-12-20-comma-3-teardown/ - Good general teardown of the comma three in written form.
* https://www.youtube.com/watch?v=Y3Z4j466CsE - Installing a SSD
* USB-C/OBD-C port repair teardown part 1: https://www.youtube.com/live/TE757kH3EMM
* USB-C/OBD-C port repair teardown part 2: https://www.youtube.com/live/gTw_Qq8scqo

### The Swampy No Panda Case

**Symptoms**:

* No [Panda]

Device was in extremely humid conditions and corrosion formed on the Panda's MCU.

![Image](https://github.com/user-attachments/assets/41717469-bcf0-4eec-88c1-a0da962cc76f)

**Resolution**:

Clean the board and remove corrosion.

**Examples**:

* [sparra215's C3](https://discord.com/channels/469524606043160576/871838269405556736/1359585271041233077)

### The Screen Colors Are Really Off Case

**Symptoms**:

* The screen has been replaced from factory.
* The colors are off. Too blue.

**Resolution**:

Take a look at this thread: https://discord.com/channels/469524606043160576/1354453342000255199

There are numerous `color_cal` files you can install onto your C3 to fix the colors. You may also have success just trying a few different ones if you don't have an official comma.ai screen replacement.

### The Burned MOSFET Case

**Symptoms**:

* The screen does not power on after being replaced.
* A burned MOSFET is visible on the board.

<img width="403" alt="Image" src="https://github.com/user-attachments/assets/d2b22aaa-6be4-45a0-900d-fe59ba6cb919" />

**Resolution**:

Replace burned MOSFET with a new one.

**Examples**:

* [A Brazilian acquaintance of Ale Sato's C3.](https://discord.com/channels/469524606043160576/871838269405556736/1359678982207045672)

### The Camera Malfunction Case (C3)

**Symptoms**:

* Camera Malfunction Message with specific camera noted.

**Resolution**:

Replace the malfunctioning camera with a new one. Make sure it matches the other cameras's type e.g. OS04C10 or AR0231. You may be able to find a broken C3 to salvage the camera from. If you can't find a specific type, you may need to replace all cameras with the same type.

Some vendors sell replacement cameras for the C3. Make sure to get the right type of camera for your C3. They may only have one type of camera available, so you may need to replace all cameras with the same type.

Note: Replacing the road cameras on a C3X is much harder because they are soldered onto the main board. The C3X driver-monitoring camera is on a removable board with a ribbon connection; see [The Driver Monitoring Camera Malfunction Case (C3X)](#the-driver-monitoring-camera-malfunction-case-c3x).

**Examples**:

* [sparra's C3](https://discord.com/channels/469524606043160576/871838269405556736/1359555578606780608)

**Vendors**:

* Mr. One: https://oneclone.net/product/c3-cameras/
* Konik.ai: https://konik.ai/shop/c3-cameras/

Note that both vendors only sell the OX03C10 variant.

### The NVMe drive not mounted Case

**Symptoms**:

* Red error message saying the NVMe drive is not mounted.

![Image](https://github.com/user-attachments/assets/17e62a61-4591-499c-9084-87fe75720980)

**Resolution**:

Reseat the NVMe drive and clean the connectors with appropriate electronic contact cleaning solution.

**Examples**:

* [mikejake's C3](https://discord.com/channels/469524606043160576/871838269405556736/1194379197712441364)

**Resources**:

* https://www.youtube.com/watch?v=Y3Z4j466CsE - Installing a SSD


## comma threex (C3X)

Released: 2023-10-12

Discontinued: 2025-11-08, though it started to go out of stock about a month before that.

Codename: tizi

https://blog.comma.ai/comma3X/

The comma 3X is comma's first major hardware revision of the comma three. It has gone through a major cost reduction and is now cheaper to manufacture.

* Road cameras are no longer on separate boards but are now soldered onto the main board. The driver-monitoring camera is on a removable board with a ribbon connection; see [The Driver Monitoring Camera Malfunction Case (C3X)](#the-driver-monitoring-camera-malfunction-case-c3x).
* The NVMe SSD has been removed in favor of 128GB of onboard eMMC storage.
* Speakers have been overhauled to be two speakers.
* It is significantly lighter.
* It uses a mount that's smaller than the comma three's mount.
* A Red Panda is now included with the device, which now includes built-in CAN-FD support.
* Camera changed to OX03C10
* The power architecture was upgraded to use a boost regulator with the supercapacitors for more stable voltage and reliability.

**Evolutions**:

* Real-Time-Clock removed and not populated, to be filled in by GPS soon after boots.
* comma switched from [off-the-shelf Thundercomm D845 SOM](https://www.thundercomm.com/product/d845-som/) to their [in-house custom LightningHard SOM](https://blog.comma.ai/096release/#agnos-9) ([FCC ID](https://fcc.report/FCC-ID/2BFC6-LIGHTNINGH)).
  * [Modified PMIC to better handle thermals](https://www.reddit.com/r/Comma_ai/comments/1m93ddx/comment/n56rj4i/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
* ["No chiplet" Red Panda](https://discord.com/channels/469524606043160576/871838269405556736/1374440250486554644)
* ~ April 2025: [Different Panels that need more commands to start up in high heat](https://github.com/commaai/openpilot/issues/34971#issuecomment-2778764248)
* comma started preloading a `dongle_id` into `/persist/comma/` to speed up device setup and make registration more reliable.

### The Bad Sounding C3X Speaker Case

**Symptoms**:

* Notification sounds are distorted, weak, warbly, or "like a toy running low on batteries."
* The speakers still make sound, but alerts do not sound normal.

**Diagnosis**:

Open the device and inspect the spring contacts for the speakers. If the contacts are bent out of shape, they may not be making proper contact with the speaker pads.

If the spring contacts look fine or the issue persists after reseating them, consider software corruption as another possible cause. Reinstalling or reflashing the device may be worth trying before assuming both speakers are bad.

There is also a related public [commaai/openpilot issue about persistent and silent C3X speaker malfunction](https://github.com/commaai/openpilot/issues/36088), but this bent-contact case was resolved as a physical contact issue.

**Resolution**:

Carefully bend the speaker spring contacts back into position so they make solid contact again, then reassemble and test a notification sound.

**Examples**:

* [TangentDelta (parity_zero)'s C3X ✅](https://discord.com/channels/469524606043160576/954493346250887168/1507052419039756492)
  * The notification sound was distorted and weak.
  * The speaker spring contacts were bent way out of shape.
  * After bending the contacts back into position, the speakers sounded normal again.

### The No Panda on C3X Case (Software)

**Symptoms**:

* No [Panda]

**Resolution**:

Run through https://github.com/commaai/openpilot/issues/33016

Note: Use the `nightly` branch of openpilot. `master-ci` is not available anymore.

**Examples**:

* [Ed Moore's C3X](https://discord.com/channels/469524606043160576/1263672324973138033/1270345888950124671)

### The No Panda on C3X Case (Hardware)

**Symptoms**:

* No [Panda]
* The software solution at https://github.com/commaai/openpilot/issues/33016 did not work after 10+ attempts.

**Resolution**:

Have comma openpilot installed.

Remove the SOM and reseat it.

Reboot and wait.

Was it possible that the SOM might not be seated properly?

**Examples**:

* [ceem0money's C3X](https://discord.com/channels/469524606043160576/1263672324973138033/1370771997188952116)

### The Fried Panda Case (C3X)

**Symptoms**:

* No [Panda]
* Reseating the SOM (See [The No Panda on C3X Case (Hardware)](#the-no-panda-on-c3x-case-hardware)) does not resolve the issue.

**Cause**:

comma staffer Adeeb [explained on Discord](https://discord.com/channels/469524606043160576/1436852432503046294/1448044893304782879):

> not through the OBD C. there’s a debug connector if you open up the device where serial and a bunch of other stuff is exposed
> we removed it since the panda was getting fried on 3Xs with bad USB cables shorting VIN to the data lines

On some C3X units, an internal debug connector configuration made the Panda chip vulnerable to bad USB/OBD-C cables. Specifically, if a bad cable shorted VIN (12V) to the data lines, the high voltage would fry the Panda.

**Resolution**:

* There is no remediation. The Panda is fried.
* You will likely need to replace the device, panda chip, and/or board.

**Examples**:

* This issue does not have widespread public examples yet, but has been confirmed by comma staff.

### The Wide Camera Malfunction Case (C3X)

**Symptoms**:

* "Camera Malfunction, wideRoadCamera"
* "Camera Frame Rate Low, Reboot Your Device"

**Resolution**:

Unlike the [The Camera Malfunction Case (C3)](#the-camera-malfunction-case-c3), this is a very hard to fix issue on the C3X as the wide road camera is soldered onto the main board.

Your choices are limited and the software workaround is still a compromise, but it is much less clunky than the old hand-applied hack.

* Reseat the SOM (20% chance of fixing it)
* Use a fork/build with a **Disable Wide Road Camera** toggle.
  * StarPilot has this as a UI toggle via [firestar5683/StarPilot@8846b90](https://github.com/firestar5683/StarPilot/commit/8846b907d7a08ec93eca7f4d3b6d494e57b1ef92), which adds a persistent `DisableWideRoad` param, exposes it in settings, and disables `wideRoadCamera` in `camerad` after reboot.
  * If you need this workaround and are not comfortable maintaining your own patch, using StarPilot may be easier than applying the old hack by hand.
  * If you want to port the toggle to another fork, ask the StarPilot/custom-forks folks or prabh123 for help instead of starting from the older sunnypilot patch.
  * Daily driving performance has been reported as pretty similar with current models, but red light/sign detection and sharp turns may be slightly worse. Treat this as a workaround for broken hardware, not a real repair.

**Examples**:

* [prabh123's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1399198229861634098)
  * [jyoung8607's log analysis](https://discord.com/channels/469524606043160576/871838269405556736/1398377902051164170)
    * "Took a look at your route. We do get an image from your ecamera, but only intermittently. **If and only if you can replicate this on current upstream openpilot** I would guess the actual image sensor is okay, but I suspect one of the four CSI data transfer lanes is dropping out. Your best option is probably comma's out-of-warranty flat rate repair service. There have been extremely large changes in camera support code recently, and this hypothesis is **not applicable** while running potentially outdated forks."
    * This advice referred to comma's former flat-rate service, which is no longer available for out-of-warranty C3X devices.
  * Reseating the SOM didn't work.
  * Originally opted for and produced the hack to disable the wide camera on sunnypilot to resolve issue. Still works, but the StarPilot toggle above is now the cleaner version of the workaround.
    * "Yeah, I'm not gonna lie. It's the same on the highway. Right turns in roads are worse, but they were never any good anyway. We always use Pause Lateral on turns, so it's all good"

### The Driver Monitoring Camera Malfunction Case (C3X)

The C3X driver-monitoring (DM) camera is on a removable board with a ribbon connection, as shown in [Pizzapilot's photo and report (StarPilot Discord)](https://discord.com/channels/1387432184121393333/1552722035216748598/1553085836357279806).

**Symptoms**:

* Driver-camera preview is unavailable or intermittent. The preview button may be greyed out, or it may show "camera starting" without producing an image.
* Cleaning the connection or board may appear to help, but the camera can fail again shortly afterward.

**Diagnosis**:

* Follow the software troubleshooting in [General Notes](#general-notes), starting with current stock openpilot where supported. If the fork offers a raw driver-camera view, compare it with the normal driver preview. Working raw output only confirms that frames were produced at that moment.
* Power off and disconnect the device before opening it. Take reference photos and inspect the DM ribbon connection and board for residue or visible damage. An experienced owner or repairer may reseat the connection and clean accessible contacts with appropriate electronic-contact cleaner. Allow complete drying before reconnecting power.
* Reassemble and test while parked with normal in-car power. Record how long the camera works, whether failure returns, and any differences from wall-power operation. Those differences alone do not establish a vehicle-power fault.

**Resolution**:

No lasting repair or root cause was confirmed in the report below. Cleaning briefly restored driver preview, but the failure returned. Treat cleaning and reseating as diagnostic attempts; if failure recurs, further diagnosis is needed.

**Examples**:

* [Pizzapilot ('18 Volt ACC)'s C3X — StarPilot Discord](https://discord.com/channels/1387432184121393333/1552722035216748598) ❌ **Unresolved as of September 30, 2026.**
  * September 24: [Driver preview was mostly greyed out; when available, it stayed at "camera starting" without starting.](https://discord.com/channels/1387432184121393333/1552722035216748598/1552865194441449514)
  * September 25: [Completed a full AGNOS reflash](https://discord.com/channels/1387432184121393333/1552722035216748598/1553026433088225401), but [the driver camera still failed, including on wall power at home](https://discord.com/channels/1387432184121393333/1552722035216748598/1553029625909612627).
  * [Confirmed the camera board was removable and photographed the connector](https://discord.com/channels/1387432184121393333/1552722035216748598/1553085836357279806), then [cleaned it with alcohol and waited for it to dry](https://discord.com/channels/1387432184121393333/1552722035216748598/1553086007237287937). The alcohol concentration was not specified.
  * [Reported residue on the board and continued driver-preview failure](https://discord.com/channels/1387432184121393333/1552722035216748598/1553093918793408653), although [the raw driver-camera feed worked when selected as StarPilot's onroad camera view](https://discord.com/channels/1387432184121393333/1552722035216748598/1553096064104403111).
  * [Cleaned more board residue](https://discord.com/channels/1387432184121393333/1552722035216748598/1553096235584594013), after which [normal driver preview also started working](https://discord.com/channels/1387432184121393333/1552722035216748598/1553097235200344076).
  * [The camera worked for about five seconds in the car, then failed before leaving Park](https://discord.com/channels/1387432184121393333/1552722035216748598/1553102225386115075). In contrast, [it had worked for about ten minutes on wall power at home](https://discord.com/channels/1387432184121393333/1552722035216748598/1553102470698508390).
  * [Nik summarized that cleaning seemed to help but intermittent failure remained](https://discord.com/channels/1387432184121393333/1552722035216748598/1553117054314352793).
  * September 30: [Still seeking a replacement camera; the owner reported that comma support declined to provide replacement parts.](https://discord.com/channels/1387432184121393333/1552722035216748598/1554843997980065904) No successful replacement or lasting repair was reported in this follow-up.

### The Bad Step Down DC/DC Regulator Case

**Symptoms**:

* Behavior is similar to [The Blown Fuse Case](#the-blown-fuse-case)
* Fuse reading short to ground
* [Fuses themselves are good](#the-blown-fuse-case)
* With a thermal camera, a specific chip is identified as the source of the short.

![Regulator and Thermal Camera View](https://github.com/user-attachments/assets/be2e76e0-cf4f-4b3e-ab10-6687a16dae46)


**Diagnosis**:

A short to ground was detected on the fuse. After removing the fuse, the short was traced to a step-down buck regulator chip. By injecting 1V to the VN side of the diode side, a thermal camera was used to trace the short back to this chip. With the buck regulator removed, the short was no longer present.

**Resolution**:

Replace the faulty SY8368AQQC chip. It's a tight 3x3mm QFN3x3-12 package though.

Datasheet: https://www.lcsc.com/datasheet/C207642.pdf

Unfortunately, it does not seem there has been a successful repair with this case yet. If you have success, please report it here.

**Vendors**:

* Just search for SY8368AQQC on your favorite electronics part vendor. The last 3 letters are just a date code and will vary.

**Additional Notes**:

It is recommended to also check the integrity of the "L" inductor to avoid burning the MOSFET of the new MCU.

**Examples**:

* [ZUM(zum114)'s C3X 🛑](https://discord.com/channels/469524606043160576/871838269405556736/1423032049136173056)
  * [Initial Post](https://discord.com/channels/469524606043160576/871838269405556736/1422027156829241386)
  * ["Little short video from the thermal cam on the buck chip"](https://discord.com/channels/469524606043160576/871838269405556736/1423040186769608857)
  * ["Welp, same chip popped again so I give up "](https://discord.com/channels/469524606043160576/871838269405556736/1426776980443107328)

### The Bad Power IC (MP1701) Case

**Symptoms**:

* Does not boot

**Resolution**:

_Work in progress_

* Replace the faulty MP1701 chip.

**Examples**:

* [Drago's customer's C3X](https://discord.com/channels/469524606043160576/871838269405556736/1469159211446304912)

## comma four (C4)

Released: 2025-11-08

Codename: mici

https://blog.comma.ai/comma-four/

The comma four was announced at [COMMA_CON 2025](https://www.reddit.com/r/Comma_ai/comments/1nr5zvn/comma_con_2025/).

It is comma's first major form factor redesign. Instead of a large landscape phone on windshield form factor, it is now shaped like a small windshield dashcam with a much smaller but touch GUI display about the size of a radar detector's display.

[Some specifications include](https://discord.com/channels/469524606043160576/1436852432503046294/1437501443253866558):

* Tiny form factor.
* OLED touchscreen (536x240).
* Upgraded speaker.
* Snapdragon 845 with enhanced cooling system such as a Noctua fan and better thermal design.
* SOM and Red Panda (continuing from C3X) are on the same board now.
* Cameras are on separate boards.
* No supercapacitors, for improved power stability.
* Re-introduced u-blox GPS module, which was deleted on later C3s and the C3X.
* Onboard eSIM, replacing the physical SIM slot though a physical SIM slot on the board is still present but you'll need to take off the top of the device to access it.
  * Only one can be used at a time. Circuitry will switch and favor the removable SIM if both are present.
  * The embedded eSIM replaces the removable eSIM or UICC that was used on previous comma devices.
* 3x OS04C10 cameras with improved night performance.
* New mount with instant cure adhesive.
  * It has more surface area contact with the windshield for better adhesion.
  * It is lighter
* 128GB storage still, but the camera records with [smaller file sizes](https://github.com/commaai/openpilot/blob/master/system/loggerd/loggerd.h#L37-L42) for longer recording times.
* New flexible OBD-C cable.
* [Different modem](https://discord.com/channels/469524606043160576/1436852432503046294/1456178902224474142)
* Reduced number of parts for higher reliability.

### The Bad Screen Case (C4)

**Symptoms**:

* The screen is physically damaged.
* The screen does not show an image, but the device otherwise appears to boot, such as remaining accessible over SSH or playing sounds.

**Resolution**:

_Work in progress. No verified replacement screen or successful C4 screen replacement is documented here yet._

* For a black screen, first rule out [The Cable Not Plugged In All The Way Case (C4)](#the-cable-not-plugged-in-all-the-way-case-c4). A blank screen alone does not establish that the panel is faulty.
* If the device is under warranty, [contact comma.ai support](https://comma.ai/support) first.

**Potential Replacement Sources (Unverified)**:

The Meizu Pro 7's **rear/secondary** AMOLED display is a sourcing lead. Its resolution is 240 × 536, matching the C4's 536 × 240 when rotated. [Meizu's specifications](https://m.meizu.com/in/pro7/spec/index.html) list a 1.9-inch rear display. This does **not** establish that comma uses the same panel or that a Meizu replacement will work in a C4.

* [Panox Display's 1.91-inch 240 × 536 AMOLED listing](https://www.panoxdisplay.com/amoled/1-91-amoled-display-240x536.html) identifies the offered panel as **ED191AM8M**, with a **RM67162** driver and a MIPI interface, and associates it with the Meizu Pro 7's secondary display. The listing describes the touch panel as customized. C4 compatibility is unverified.
* Search terms for further investigation: `Meizu Pro 7 rear display`, `Meizu Pro 7 secondary AMOLED`, and `ED191AM8M`. These are research leads, not tested replacement recommendations.

Before treating any candidate as compatible, the C4 panel's markings, flex cable, connector and pinout, supply voltages, dimensions, and touch interface need to be compared, followed by a successful replacement test. Please report any attempted replacement, including the exact part and whether both the image and touch work.

**References**:

* [openpilot enthusiasts Discord discussion with the AI-generated screen-source claim](https://discord.com/channels/771493367246094347/771493367779295304/1570535332942975036). The claim is unverified.
* [CNX Software's Meizu Pro 7 announcement](https://www.cnx-software.com/2017/07/27/meizu-pro-7-is-a-dual-camera-dual-display-android-smartphone/) provides background on the phone's secondary display, not evidence of C4 compatibility.

### The Cable Not Plugged In All The Way Case (C4)

**Symptoms**:

* Car is unidentifiable.
  * E.g. "Please submit a pull request to add the firmware versions to the proper vehicle", but it was working on some older comma device without hacks or forcing.
* You get CAN BUS errors.
* Car does not go into on-road mode.
* "Check Hardware" or similar errors.
* You used an old angled C3 or C3X cable and not the new straight cable comma has bundled.

**Resolution**:

**Use comma's new cable and push it in harder.**

The new OBD-C cable for the comma four is straight and it's not immediately obvious if it's seated properly. Pushing it in harder will seat it properly.

It should look like this:

![Cable inserted](https://github.com/user-attachments/assets/e3da361e-626c-4b25-ab96-ac3f6ac96b66)

You should not use the 90 degree OBD-C cable that was used on the C3 or C3X. The angled end is not designed for this purpose and will not fit.

> [!TIP]
> Since the stock C4 cable is straight-straight, you may want an angled connection. Erich confirmed that [this specific angled USB-C extension](https://amzn.to/4oYG6DS) works well when used with the stock cable.

If you still have issues, look at [The Not Fully Inserted OBD-C Cable Into Harness Box Case](#the-not-fully-inserted-obd-c-cable-into-harness-box-case) for the harness-box side and [The Bad OBD-C Cable Case](#the-bad-obd-c-cable-case) for actual cable faults.

**Examples**:

* [mau.maumau's C4](https://discord.com/channels/469524606043160576/524592892627517450/1448050351243657348)
  * Wasn't in all the way
  * Photo of correct cable above courtesy of mau.maumau
* [livinginkaos's C4](https://discord.com/channels/469524606043160576/1436852432503046294/1450975123157815477)
  * "upgraded from the 3x - if you utilized the 90 deg short cable"
* [caliber224's C4](https://discord.com/channels/469524606043160576/524327905937850394/1451785137195843747)
  * Radar state error / airbag warning light
* [daanigator_75882's C4](https://discord.com/channels/469524606043160576/524327905937850394/1468465889614631028)
  * "The screen is black. "
  * "Thank you - it turned out I was too gentle when plugging it in. This time I pushed that through really hard and it works!!"
* [janxman.'s C4](https://discord.com/channels/469524606043160576/524592892627517450/1496206614313697380)
  * Needed just a little more force to fully seat the cable.
  * Once it was in all the way, the device started showing the calibration percentage.

### The Can't Flash With comma's Cable Case (C4)

comma.ai omitted the `D+` and `D-` lines from the included comma four OBD-C cable to make it thinner and more flexible for easier installation, and to make the cable safer. [comma staff explained](https://discord.com/channels/469524606043160576/871838269405556736/1461885187687317644) that they had seen dead Pandas caused by bad cables shorting 12V onto the USB data lines. Those lines were only used for debugging and are not part of the [OBD-C standard](https://github.com/commaai/hardware/blob/master/harness/OBD-C.sch.pdf), so removing them also prevents that failure mode; see [The Fried Panda Case (C3X)](#the-fried-panda-case-c3x). As a result, the cable can carry power and CAN data between the harness box and the comma four, but it cannot provide the USB data connection needed to flash the device from a computer with https://flash.comma.ai/.

When tested with a simple USB-C cable tester, the missing `D+` and `D-` lines look like this:

![comma four cable in usb tester, showing no D+ and D- lines](https://github.com/user-attachments/assets/440de012-f9e0-4ab7-bdee-f520ad45fc24)

**Symptoms**:

* The computer does not detect the comma four when using the included comma.ai OBD-C cable for flashing.
* https://flash.comma.ai/ does not show or connect to the comma four.
* The same cable still works normally between the harness box and the comma four in the vehicle.
* A simple USB-C cable tester shows that `D+` and `D-` are not connected. This is expected for the included comma four OBD-C cable and does not by itself mean that the cable is defective.

**Resolution**:

* **If you experience any issue while flashing, first switch to [this USB 3.1 Gen 2 cable on Amazon](https://amzn.to/450U8xw), which is known to work and was recommended by Erich, a community moderator.** Using this specific, readily available cable removes one major variable from the flashing setup, even if your current cable appears to support data or has worked for something else.
* Use a known-good USB 3.1 Gen 2 or better USB-C cable that supports data between the computer and the comma four. Do not use the included comma.ai OBD-C cable as the computer data cable when flashing.
* Connect the comma four's top USB-C port to an adequate power source and its side USB-C port to the computer with the known-good data cable. See [The Press Any Key To Shutdown Case](#the-press-any-key-to-shutdown-case) for more flashing power guidance.
* If the computer still cannot detect the device, remove hubs, docks, and adapters from the data path, then try another known-good data cable, browser, or computer.

**Examples**:

* [pfn0's C4](https://discord.com/channels/469524606043160576/954493346250887168/1532103466493673572)

**References**:

* [Erich's cable recommendation](https://discord.com/channels/469524606043160576/1436852432503046294/1534011423049383956)

## comma chestnut

Released: 2026-08-12

https://blog.comma.ai/chestnut/

> [!NOTE]
> **Editor’s note:** I don’t own a chestnut or an officially compatible comma device. This section was generated by Codex from the linked sources. Own a chestnut and want to help? We’d welcome a human editor who can test the guidance and keep this section accurate. AI assistance is welcome! [Open an issue](https://github.com/ophwug/docs/issues) or submit a pull request with corrections, tested fixes, or an offer to help edit.

chestnut is a desktop GPU compute upgrade for the comma four. Its USB-to-PCIe board connects the GPU to the comma so openpilot can run larger driving models. The [official shop and setup guide](https://comma.ai/shop/chestnut) describe two options: a dock for your own GPU and power supply, or a ready to drive kit.

* The ready to drive kit includes an AMD Radeon RX 9060 8GB, a 3m USB3 cable, a vehicle power cable, and mounting strips, in addition to the dock and GPU assembly accessories.
* The GPU gets separate power from the vehicle's 12V accessory/cigarette-lighter socket. It also needs a USB data connection to the comma.
* Connect the GPU power cable to the dock before seating the GPU. Secure the GPU with the supplied standoffs and thumb nuts, then connect its 8-pin power lead.
* Secure the assembly in the passenger footwell or, if there is room, under the passenger seat. Leave airflow around the GPU and clearance for the seat to move.

Use [the documented `release-chestnut` installer](https://installer.comma.ai/commaai/release-chestnut) for the official openpilot setup. The [openpilot README](https://github.com/commaai/openpilot/blob/ec95db3f1fa19f76940497fedfdb62e09ea19912/README.md#branches) lists the chestnut-specific release and development branches.

The official in-car setup is for comma four. Older-device setups are community experiments: [geohot said that C3X was not really tested and had known GPS issues](https://discord.com/channels/469524606043160576/1185723603191337001/1537496880739647571). The C3X GPS case below documents those reports without establishing official compatibility.

**Software note (checked 2026-10-03):** The [published `release-chestnut` 0.11.2 build](https://github.com/commaai/openpilot/blob/473eba53f280743d09c5bebc2d0613ea46883e02/openpilot/selfdrive/selfdrived/alerts_offroad.json) only has a chestnut-specific branch-selection alert. Detection, slow-USB, overheating, GPU/power, and model-error alerts are present in [newer development code](https://github.com/commaai/openpilot/blob/ec95db3f1fa19f76940497fedfdb62e09ea19912/openpilot/selfdrive/selfdrived/alerts_offroad.json). Both builds report version 0.11.2, so check the installed branch when comparing messages. For an overheating report, check airflow around the GPU as instructed by the setup guide.

### The Chestnut GPU Not Detected or USB Link Too Slow Case

**Symptoms**:

* The chestnut-class model is unavailable even though the assembly is plugged in.
* On newer development builds, an alert reports missing chestnut hardware, a slow USB connection, or an unavailable GPU/PCIe link.
* A longer replacement USB cable gives unreliable connections.

**Diagnosis**:

USB detection and GPU availability are separate checks. The bridge can appear over USB while the GPU has no external power or working PCIe connection; see the power-loss example in [The Chestnut Power Loss During Engine Start Case](#the-chestnut-power-loss-during-engine-start-case).

The [development diagnostics](https://github.com/commaai/openpilot/blob/ec95db3f1fa19f76940497fedfdb62e09ea19912/openpilot/system/hardware/chestnut/status.py) flag a negotiated USB speed below 5000 Mbps as slow and distinguish missing GPU power from a missing PCIe link. Normal model loading alone does not establish a hardware failure.

**Resolution**:

* With the car parked, start with the supplied USB3 cable and check the separate 12V power connection. Connect the data cable to chestnut's **USB3.2 port**, as shown in [comma's connection guide](https://github.com/commaai/comma_hack_7#run-on-chestnut).
* If you added a longer cable, extension, or hub, test a direct connection with the supplied cable first. A USB-C connector or advertised charging wattage does not establish that a cable can maintain the required data connection.
* If USB is detected but the PCIe link remains unavailable, disconnect power and USB before checking the GPU's seating, securing hardware, and power lead. Reassemble following the official setup guide.
* For bench testing, follow [comma's USB GPU check](https://github.com/commaai/comma_hack_7#run-on-chestnut), which expects `chestnut GPU check passed.`

**Examples**:

* [SirWilliam's C4 with a DIY RX 9060 XT 16GB setup](https://discord.com/channels/469524606043160576/1185723603191337001/1554850114135265472)
  * Reported unreliable eGPU detection and [identified a 16.5ft replacement cable](https://discord.com/channels/469524606043160576/1185723603191337001/1554852897169346640).
  * The discussion recommended testing the supplied cable first. A successful repair of this particular setup was not established in the cited messages.
* [demiller9's optical-cable report](https://discord.com/channels/469524606043160576/1185723603191337001/1555016941121310802)
  * Reported that a phoossno optical USB-C cable had worked for several weeks.
  * [Later clarified that the tested length was 7.5m](https://discord.com/channels/469524606043160576/1185723603191337001/1555338191073050796). Treat this as one tested configuration, rather than a guarantee for every optical cable or installation.

**References**:

* [inertiaimpact's advice to test the supplied cable before changing the cable setup](https://discord.com/channels/469524606043160576/1185723603191337001/1554886327076388875)
* [comma's chestnut connection guide and GPU checker](https://github.com/commaai/comma_hack_7#run-on-chestnut)
* [Development USB, GPU, and power diagnostics](https://github.com/commaai/openpilot/blob/ec95db3f1fa19f76940497fedfdb62e09ea19912/openpilot/system/hardware/chestnut/status.py)

### The Chestnut Power Loss During Engine Start Case

**Symptoms**:

* The chestnut-class model fails while loading or running when the engine starts or an automatic start-stop system restarts it.
* The GPU is unavailable after starting from an engine-off, ignition-on state.
* USB may still detect the bridge, while the big model fails to load or the small model is used instead.

**Diagnosis**:

comma's [openpilot issue #38947](https://github.com/commaai/openpilot/issues/38947) documents engine-crank voltage drops that can brown out chestnut while the big model is active or loading. A vehicle outlet that supplies GPU power late is a related setup problem and can also leave the GPU unavailable when the model first tries to load.

**Resolution**:

* Park the car before troubleshooting. Check the 12V socket and chestnut power connection, and make sure GPU power is available before retrying.
* After restoring power, cycle ignition or restart the comma device. Users have reported needing the comma restart even after GPU power returned. Newer development diagnostics also direct users to cycle ignition after power loss or restoration.
* This is recovery guidance. It does not prevent the next engine-crank voltage drop. **As of 2026-10-03, issue #38947 remains open, and the proposed automatic retry in PR #38886 was closed without merging.** A retry proposal is not a shipped permanent fix.

**Examples**:

* [Adgower's C4](https://discord.com/channels/469524606043160576/1185723603191337001/1550162035877216299)
  * Reported that engine start-stop interrupted chestnut operation and reconnecting the comma four restored it.
  * For a stuck small-model state after power loss, reported restoring chestnut power before restarting the comma four.
* [Lincoln Navigator power/PCIe report in PR #38886](https://github.com/commaai/openpilot/pull/38886#issuecomment-5716592141)
  * USB remained detected at 5000 Mbps while GPU power and PCIe were unavailable.
  * Reconnecting restored GPU power, but restarting the comma four was still needed to load the big model.

**References**:

* [Engine-crank/start-stop brownout issue #38947](https://github.com/commaai/openpilot/issues/38947)
* [Closed, unmerged retry PR #38886](https://github.com/commaai/openpilot/pull/38886), including [the maintainer's decision to revisit it later](https://github.com/commaai/openpilot/pull/38886#issuecomment-5723044701)
* [Development power-loss and restoration guidance](https://github.com/commaai/openpilot/blob/ec95db3f1fa19f76940497fedfdb62e09ea19912/openpilot/system/hardware/chestnut/status.py)

### The GPS Signal Loss With Chestnut Case (C3X)

**Symptoms**:

* GPS reception becomes poor or disappears when chestnut is connected to a C3X.
* Routes in [comma connect] have missing or noisy GPS positions.

**Diagnosis**:

This case concerns community C3X setups. [comma staff acknowledged C3X GPS issues and limited testing](https://discord.com/channels/469524606043160576/1185723603191337001/1537496880739647571). USB-related interference is a suspected contributor: users reported GPS improvement after changing the USB cable or adding ferrite chokes. These reports do not establish that every C3X setup will behave the same way.

**Resolution**:

* Compare GPS reception with chestnut connected and disconnected while parked to see whether its connection affects reception.
* Users have reported improvements from an optical USB cable or ferrite chokes on the USB cable near both the comma and chestnut. The specific outcomes and remaining limitations are below.
* Verify reception on your own setup and report the cable, GPU, software branch, and result. Improving GPS reception does not establish official support for the C3X configuration.

**Examples**:

* [inertiaimpact's C3X with a DIY RX 9060 XT 16GB setup](https://discord.com/channels/469524606043160576/1185723603191337001/1542756524798119997)
  * Reported a route with no GPS points using the supplied cable, then a full GPS route after switching to [this specific 7.5m optical USB-C cable](https://www.amazon.com/dp/B0G1MC445S).
  * This was a community GPU setup, rather than the ready to drive kit.
* [whoisdomi ('23 Ioniq 6 SEL)'s C3X](https://discord.com/channels/469524606043160576/1185723603191337001/1553017812488945795)
  * Reported restored GPS reception with ferrite chokes near both ends of the cable.
  * GPS lock still took longer than with chestnut disconnected. The user also tried copper tape but did not think it made much difference.

**References**:

* [geohot's C3X testing and GPS caveat](https://discord.com/channels/469524606043160576/1185723603191337001/1537496880739647571)
* [The Poor GPS Signal Case](#the-poor-gps-signal-case) for other causes of poor reception.

# See Also

* https://docs.comma.ai/concepts/glossary/ - An official glossary of terms

[cdiscord]: https://discord.comma.ai/
[on-road]: https://docs.comma.ai/concepts/glossary/#onroad
[comma connect]: https://docs.comma.ai/concepts/glossary/#comma-connect
[Panda]: https://docs.comma.ai/concepts/glossary/#panda
