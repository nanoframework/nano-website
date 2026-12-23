---
title: "2026: a big year for small devices"
description: "From Raspberry Pi Pico and VS Code debugging to generics and in-field updates: a look back at a busy year for .NET nanoFramework."
author: laurent-ellerbach
date: 2026-12-23
tags: [community, engineering, hardware, tooling]
cover: ./cover.png
coverAlt: "A colorful workbench with microcontroller boards, sensors, screens and a laptop representing a year of connected-device projects."
draft: true
---

At the beginning of the year, we knew there was plenty to do. Looking back now, I'm not sure we realized quite how much would fit into twelve months.

New boards, better tools, more ways to connect things, and a lot of work on what comes next. Some changes are easy to spot: plug in a new board and write some C#. Others are buried in the runtime, where a good day means nobody notices anything went wrong. Both matter. 🙂

So, as of December 23, here's a look at what happened across .NET nanoFramework in 2026. This isn't every pull request. We'd be here until next year. More than 1,000 PRs excluding obvious bumps have been merged, with 33 different author accounts in the public repositories. We'll come back to the people (and bots) behind those numbers.

One distinction before we start: **v1 is the current stable generation; v2 is still in preview**. The first part covers work on the v1 side and shared tools. The second looks at the v2 work happening primarily in `develop` branch across repos.

## Raspberry Pi Pico joined the family

This was a particularly fun one. Support arrived for the Raspberry Pi Pico with **RP2040**, including the wireless Pico W, followed by the **Pico 2 and Pico 2 W** with RP2350. That's a lot of Pico in one sentence, but it means you can use C# and .NET nanoFramework across both generations, including their Wi-Fi variants.

The work involved much more than making an LED blink. It brought up the platform on [ChibiOS](https://github.com/ChibiOS), added firmware and flashing support, and kept going through networking, storage, peripherals and the inevitable fixes that follow real-world testing. [Raspberry Pi even shared the news](https://www.linkedin.com/posts/raspberrypi_all-raspberry-pi-pico-boards-thats-both-activity-7486415043677528064-Y7oJ), which was lovely to see.

You can follow the work in the pull requests for [RP2040 and Pico W](https://github.com/nanoframework/nf-interpreter/pull/3301), [Pico 2](https://github.com/nanoframework/nf-interpreter/pull/3443) and [Pico 2 W networking](https://github.com/nanoframework/nf-interpreter/pull/3450). And a thank you to the ChibiOS team: good partnerships make this sort of work possible.

The hardware story didn't stop there. We added board support for [M5Stack CoreS3](https://github.com/nanoframework/nanoFramework.M5Stack/pull/430) and [StickS3](https://github.com/nanoframework/nanoFramework.M5Stack/pull/435). There was also [ESP32 camera support](https://github.com/nanoframework/nf-interpreter/pull/3556), thanks to a community contribution. More boards and peripherals mean more projects to try, but also more combinations to test. We haven't forgotten that part.

On the STM32 side, the [B-L475E-IOT01A Discovery kit](https://github.com/nanoframework/nf-interpreter/pull/3503) and [STM32H735G-DK Discovery kit](https://github.com/nanoframework/nf-interpreter/pull/3591) joined the supported targets. We also [updated support for the STM32F429I Discovery E01 revision](https://github.com/nanoframework/nf-interpreter/pull/3554), with its older B01 revision moving to the [community targets](https://github.com/nanoframework/nf-Community-Targets/pull/266).

The B-L475E-IOT01A came with an interesting challenge. Its [Inventek ISM43362 Wi-Fi module](https://github.com/nanoframework/nf-interpreter/pull/3511) has its own networking stack, so getting it connected needed a dedicated implementation. Its built-in TLS only supports the old TLS 1.0 and 1.1 protocols, while the board doesn't have enough memory to fit the alternative TLS stack alongside the rest of the firmware. As a result, this target supports Wi-Fi networking **without TLS or HTTPS** in nanoFramework. That limitation is worth knowing before choosing it for a connected project. And whatever platform you'll chose, you'll definitely not use it with TLS 1.0 or 1.1 😉.

## Fewer firmware choices, in a good way

If you've flashed an ESP32 before, you may remember choosing between firmware variants based on whether your board used UART or USB. Sometimes you knew exactly which one you needed. Sometimes you made an educated guess and crossed your fingers.

Adrian's work on port detection let us [simplify the ESP32 firmware list from 21 packages to 11](/how-we-went-from-21-firmware-packages-to-11-and-why-youll-love-it/). On supported targets, the firmware can detect the connection instead of requiring a separate image for each option. The names changed too, so existing users should check the migration table in that post.

Fewer variants also mean fewer builds for us to maintain. Everybody wins, including the person trying to find the right firmware before their coffee gets cold.

## nanoff got a lot of attention

The nanoFirmwareFlasher, better known as **nanoff**, does a lot of work before your application ever reaches a board. This year we made it handle the [ESP32 serial protocol directly](https://github.com/nanoframework/nanoFirmwareFlasher/pull/331) instead of depending on esptool. It also gained [native STM32 flashing through DFU and JTAG](https://github.com/nanoframework/nanoFirmwareFlasher/pull/332), using a C# implementation in place of external ST tools, followed by [further STM32 and JTAG improvements](https://github.com/nanoframework/nanoFirmwareFlasher/pull/363). That makes the tool leaner and removes separate executables from those workflows.

That's useful in companies where security policies restrict which external tools can run. It doesn't remove the need to follow those policies, of course, but having fewer separate tools to assess and approve can make things simpler. nanoff also gained [Raspberry Pi Pico support](https://github.com/nanoframework/nanoFirmwareFlasher/pull/334), alongside plenty of improvements to board detection and flashing.

On supported ESP32 devices already running nanoFramework, nanoff can also [request download mode](https://github.com/nanoframework/nanoFirmwareFlasher/pull/380) instead of asking you to hold the BOOT button when the usual reset sequence isn't available. The button prompt remains a fallback if needed. Your fingers get a little break.

And there's more coming: **nanoff v3**, planned alongside nanoFramework v2, is being developed with a [verb-based command line](https://github.com/nanoframework/nanoFirmwareFlasher/pull/374) and new capabilities for v2, including [MCUboot update workflows](https://github.com/nanoframework/nanoFirmwareFlasher/pull/418). The new command structure changes the existing CLI, so scripts will need attention when moving to v3. It's preview work for now, not a change to the current stable workflow.

## VS Code grew up

One of the biggest developer-experience changes this year was [cross-platform debugging in VS Code](https://github.com/nanoframework/nf-VSCodeExtension/pull/375). Breakpoints, inspecting values and following the execution of your code on a small device are now part of that workflow too. And the experience is now the same on Windows, Mac or Linux, ARM64 and x64 🥳.

Getting there meant building a bridge between VS Code's Debug Adapter Protocol and nanoFramework's Wire Protocol. We wrote about [what it took](/what-it-took-to-implement-vs-code-debugging-for-net-nanoframework/) if you enjoy the details behind the button you click.

The extension also gained [support for nanoFramework tests](https://github.com/nanoframework/nf-VSCodeExtension/pull/444), alongside improvements to deployment, device detection and project handling. And it now helps you work with both stable v1 projects and preview v2 projects. The underlying versions are different; the aim is to make choosing and switching between them less painful.

For a broader look at editors, libraries and the tools around them, we also wrote about [making embedded development more approachable](/embedded-development-shouldn-t-mean-starting-from-scratch/).

On the v1 side, we also added a [POSIX nanoCLR for macOS and Linux](https://github.com/nanoframework/nf-interpreter/pull/3313), making it possible to run unit tests on a virtual device without a physical board. Virtual and real-device tests answer different questions; [both have a place](/test-the-logic-then-test-the-device/). We'll come back to further virtual-device work for v2 below.

We also added a [.NET nanoFramework agent for GitHub Copilot](https://github.com/nanoframework/nf-VSCodeExtension/pull/584). It gives the assistant platform-specific guidance, including the rather important idea that a desktop .NET API isn't automatically available on a microcontroller. You still need to review, build and test the result. Your board remains unimpressed by confident-looking code that doesn't work. 😉

## Visual Studio and the debugger kept moving too

VS Code wasn't the only editor getting attention. On the **v1 side**, the Visual Studio extension gained [ARM64 support for Visual Studio 2022 and 2026](https://github.com/nanoframework/nf-Visual-Studio-extension/pull/921), alongside the existing x64 support. We also fixed [managed resource generation](https://github.com/nanoframework/nf-Visual-Studio-extension/pull/957) with newer Visual Studio resource editors (not: it's always a pain 😉). Less time wondering why an image won't build, more time using it on your device.

The shared debugger library got some attention as well. Improvements to [serial device discovery](https://github.com/nanoframework/nf-debugger/pull/405) addressed detection stalls and rescans, while a [debugger fix for indexer arguments](https://github.com/nanoframework/nf-debugger/pull/397) helped make inspecting values behave as expected. These aren't the flashiest changes, perhaps, but finding the board you've just plugged in is a pretty good start to a debugging session.

For **v2, still in preview**, the Visual Studio 2022/2026 extension's [Device Explorer was rebuilt](https://github.com/nanoframework/nf-Visual-Studio-extension/pull/966), and the [Wi-Fi configuration editor](https://github.com/nanoframework/nf-Visual-Studio-extension/pull/969) gained support for multiple profiles. There is also work on deployment compatibility checks, so the tools can help catch mismatches between an application and the device before deployment.

And because generics aren't much fun if you can't inspect them, the v2 debugger gained [support for generic types and methods](https://github.com/nanoframework/nf-debugger/pull/421), with [better views for generics and enums](https://github.com/nanoframework/nf-Visual-Studio-extension/pull/991). Network debugging is coming along too; we'll get back to that below. A lot of work across the editor, debugger and firmware, all to make that moment at a breakpoint a little more useful.

## More ways for devices to talk

Connected projects got some attention too.

The new [Home Assistant integration](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1608) uses MQTT discovery to help devices announce sensors, switches and other entities. Instead of spending your evening hand-writing discovery configuration, you can get on with building the thing you wanted in the first place.

On ESP32, we added [ESP-NOW support](https://github.com/nanoframework/nf-interpreter/pull/3448), opening another option for communication between devices. The device bindings also gained an [SX1262 LoRa driver and sample](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1516), along with new sensors, displays, audio components and other useful parts. It's always nice to see a community contribution turn into something the next person can use.

And for those exploring AI-connected devices, the web server gained [MCP resources support](https://github.com/nanoframework/nanoFramework.WebServer/pull/374), alongside improvements to its MCP tools and agent skills. Small devices can take part in these experiments too, provided we keep their very real resource limits in mind.

Of course, connectivity isn't just about adding features. There were fixes for [MQTT connection recovery](https://github.com/nanoframework/nanoFramework.m2mqtt/pull/445), [Wi-Fi retry behavior](https://github.com/nanoframework/System.Device.Wifi/pull/351), sockets and TLS handling. They may not all make the headline, but they make a difference when a device has been running for long months rather than minutes. And when something does go wrong out there, [good logging](/when-your-device-leaves-the-desk-logging-becomes-your-best-friend/) helps you understand what happened.

The [ESP32 RMT driver](https://github.com/nanoframework/nanoFramework.Hardware.Esp32.Rmt/pull/128) was also reworked for the newer ESP-IDF API and improved performance. This is a **breaking API change** on the v1 side, so applications using RMT need updating alongside the matching firmware. The samples and affected bindings received updates too.

Across the wider library collection, many other updates, fixes and dependency improvements also helped strengthen quality, reliability and security. Not every improvement needs its own headline, but together they matter. Our article on [security foundations](/security-is-foundation-not-last-minute-feature/) looks at the practices and product decisions behind them.

## IoT devices: a busy year for bindings

The [IoT Device repository](https://github.com/nanoframework/nanoFramework.IoT.Device) had quite a year too. If there's a sensor or peripheral on your desk, there's a good chance someone else has already had the same idea. Here's the 2026 list of bindings added or improved through December 23, grouped by what they do. These changes landed on the v1 `main` branch unless noted otherwise; check package and firmware versions for your setup.

### Air quality and environment

- **[SGP41](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1764)**: VOC and NOx gas sensing, with an algorithm to derive indices from raw readings.
- **[PMS5003 and PMSA003I](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1722)**: particulate-matter sensors, with shared PMSx003 code.
- **DHTxx on ESP32**: existing temperature and humidity bindings gained [RMT channel configuration](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1473) and a [one-wire read fix](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1701).

### Motion and orientation

- **[BMI270](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1493), [LSM6DSL](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1703) and [QMI8658](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1753)**: accelerometer and gyroscope bindings.
- **[LIS3DH](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1714)** accelerometer and **[LIS3MDL](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1702)** magnetometer.
- The existing **[BNO055](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1727)** binding received an orientation telemetry update.

### Light, gestures and distance

- **[PAJ7620](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1507)** gesture sensing and **[APDS9960](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1736)** gesture, proximity and light sensing.
- **[LTR-553ALS-WA](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1494)** and **[VCNL4040](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1715)** for proximity and ambient light.
- **[VL53L1X](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1713)** distance sensing. The existing **HC-SR04 on ESP32** also received [RMT updates](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1666).

### Health sensing

- **[MAX30100](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1734)** pulse oximeter and heart-rate sensor, followed by a [sample](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1735).

### Power, current and GPIO

- **[AXP2101](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1492)** and **[M5PM1](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1629)** power management, with GPIO control on M5PM1; the AXP2101 binding was also [migrated to preview v2](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1513).
- **[AW9523X](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1591)** GPIO and LED controller, and **[INA236](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1712)** current and power monitor.
- The existing **[BQ2579x](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1731)** binding received fixes to several property setters.

### Displays, touch and LEDs

- **[CST816D](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1752)** capacitive touch controller and **[LCMEN2R13EFC1](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1504)** e-paper display support for the Heltec Vision Master E213.
- Existing **WS28xx LEDs on ESP32** received [RMT updates](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1666).

### Audio

- New control bindings for the **[AW88298 amplifier and ES7210 audio ADC](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1628)**, and the **[ES7243E audio ADC and ES8156 audio DAC](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1625)**. Audio streams use I2S; the bindings configure the chips over I2C.
- The existing **[YX5300](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1694)** player gained playback controls and status queries, plus a [sample update](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1756).
- Not a hardware binding, but too much fun to leave out: [text-to-speech](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1728) arrived with English and French, followed by [further improvements](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1755). Yes, your microcontroller can have something to say now.

### RFID, NFC and radio

- **[M24SR](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1704)** dynamic NFC tag and **[RDM6300](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1711)** RFID reader bindings.
- The existing **PN5180** gained [card emulation](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1487); [ISO 15693 work](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1472) added ICODE card support and updated Card, MIFARE, Ultralight, PN5180, PN532 and MFRC522 code. M24SR received [follow-up improvements](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1705) too.
- **[SX1262 LoRa](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1516)** driver and sample for sending and receiving radio packets.

### Connected-device helpers

Alongside the Home Assistant integration mentioned above, **[Multicast DNS](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1509)**, the **[DHCP server](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1559)** and **[AT modem](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1538)** received improvements or fixes. We also added [core device discovery for MCP](https://github.com/nanoframework/nanoFramework.IoT.Device/pull/1720). Not every useful part of an IoT project has a pin you can wire up.

That's quite a collection for one year. Thank you to everyone who added a binding, tested one on a real device, fixed an existing one or contributed a sample. It all makes the next project a little easier to start.

## Building firmware became more approachable

In March, we moved firmware target configuration from CMake presets to [Kconfig](/build-configuration-updated-to-kconfig-options/). CMake still handles the build machinery; Kconfig describes the firmware features and their dependencies.

This was a **breaking change for custom firmware builds**, not something we want to hide in a footnote. But it gives contributors a more familiar way to explore options, validate combinations and maintain target configurations. If you have your own target or build scripts, the migration documentation is worth a read.

Behind the scenes, we also kept improving build environments, pipelines and tests. The [dev containers](https://github.com/nanoframework/nf-interpreter/tree/main/.devcontainer) help native contributors work with the right toolchains without installing every embedded SDK on their own machine. That's not quite the same as making toolchains simple, but it's a pretty good start. We also shared a closer look at [repeatable builds and releases](/ci-cd-and-dependency-management/).

## Better documentation, more things to try

New features are much more useful when you can figure out how to use them. This year we added [getting-started guidance for Raspberry Pi Pico and VS Code](https://github.com/nanoframework/nanoframework.github.io/pull/222), including a [VS Code guide](https://docs.nanoframework.net/content/getting-started-guides/getting-started-managed-vscode.html) for getting a project onto a device. The native build documentation was also updated for [Kconfig](https://docs.nanoframework.net/content/building/kconfig-options.html) and the other changes to the build process. We explored how guides, API references and samples fit together in [Documentation is part of the platform](/documentation-is-part-of-the-platform/).

The [samples](https://github.com/nanoframework/Samples) grew too. There are new examples for the [ESP32-S3-BOX-Lite screen and buttons](https://github.com/nanoframework/Samples/pull/467) and the [Waveshare ESP32-S3 Touch LCD screen](https://github.com/nanoframework/Samples/pull/481). Existing [ESP32 RMT samples](https://github.com/nanoframework/Samples/pull/473) were updated for the newer API, and the [managed resources sample](https://github.com/nanoframework/Samples/pull/482) gained more resources and a graphics project.

We also made the secure client sample more helpful when a connection fails, with [additional TLS and certificate error details](https://github.com/nanoframework/Samples/pull/483). Because “it didn't connect” is technically useful information, but a little more detail can save a lot of head-scratching.

And for those exploring **v2**, the documentation was updated to explain the [new assembly format and compatibility checks](https://github.com/nanoframework/nanoframework.github.io/pull/225), with corresponding guide and troubleshooting changes. Thanks to everyone who writes, tests and updates these explanations and examples. A good sample is often the difference between “where do I start?” and “oh, I can build this.”

And there are many more documentation updates coming, still this year or very early 2027.

## Meanwhile, in v2: generics and a lot more

Now for the `develop` branch. **The following work is for the upcoming v2 generation, and should be here very soon early 2027!**

Generics are the feature many of you have been waiting for. The [preview was introduced in 2025](/hello-here-generics-are-here-for-nanoframework/), and throughout 2026 the team kept working through generic types, collections, interfaces, reflection, debugging and a great many edge cases. If `List<T>` looks simple from the outside, the runtime would like a word. IT's much more complex than you can expect.

This isn't just about recognizing a new bit of syntax. The interpreter, metadata processor, libraries and debugger all need to agree on what a generic type means. This year brought [new generic metadata](https://github.com/nanoframework/nf-interpreter/pull/3628), [reflection improvements](https://github.com/nanoframework/nf-interpreter/pull/3639), [better debugger views](https://github.com/nanoframework/nf-Visual-Studio-extension/pull/991) and plenty of tests. Thanks to José and everyone helping find the cases that only show up after you try something slightly unexpected.

There's also groundwork for **async/await**: [runtime primitives](https://github.com/nanoframework/nf-interpreter/pull/3679) and matching [core-library primitives and tests](https://github.com/nanoframework/CoreLibrary/pull/330) have landed. That's groundwork, not a promise that the complete programming model is ready today.

Just before our December 23 snapshot, a [native thread-pool dispatcher](https://github.com/nanoframework/nf-interpreter/pull/3692) and its [core-library counterpart](https://github.com/nanoframework/CoreLibrary/pull/337) landed as more of that groundwork. The dispatcher PR reported tests on the virtual nanoCLR, not on hardware, and the broader async/await stack still needs work.

And the development experience is changing under the hood too. Work on the [nanoFramework SDK](https://github.com/nanoframework/nanoFramework.NET.Sdk/pull/3) and the [core library's move to SDK-style projects](https://github.com/nanoframework/CoreLibrary/pull/324) is preparing a more familiar project and build model for v2.

Testing is moving forward with it. The preview [test framework](https://github.com/nanoframework/nanoFramework.TestFramework/pull/348) moved to SDK-style projects, with a separate test SDK and a reworked test adapter for Windows, Linux and macOS. Test discovery and filtering received attention too. Because when you're changing the runtime, having a good way to find out what you've broken is rather important. 😉

If you want to experiment, the [generics preview guide](https://github.com/nanoframework/nf-interpreter/blob/main/README-GENERICS.md) is the place to start. You'll need matching preview firmware and libraries; stable v1 and preview v2 libraries shouldn't be mixed in the same project. It's a preview, so please test on your own hardware and tell us what you find.

## v2: devices in the field and on the network

There are some exciting pieces beyond generics.

In December, [initial in-field update support](https://github.com/nanoframework/nf-interpreter/pull/3666) landed in `develop`, using MCUboot on selected STM32-based targets. The work includes separate firmware images, update and recovery flows, and confirmation or rollback mechanisms. It's an important step toward managing devices after they've left the workbench. It is also **partial and target-specific** today: ESP32 support isn't included in that implementation yet. [Sponsorship](https://github.com/sponsors/nanoframework) is needed for this!

Another piece is [network debugging](https://github.com/nanoframework/nf-interpreter/pull/3605), with related [Visual Studio support](https://github.com/nanoframework/nf-Visual-Studio-extension/pull/972), for supported targets. Debugging and deploying without a cable can be useful when the device is inconveniently located. The current network channel is not encrypted, though, so use it only on a trusted network and check the implementation's platform limitations.

The v2 virtual device also gained networking work for [Linux](https://github.com/nanoframework/nf-interpreter/pull/3567), [Windows](https://github.com/nanoframework/nf-interpreter/pull/3582) and [macOS](https://github.com/nanoframework/nf-interpreter/pull/3604). That opens more opportunities to exercise networked code without always reaching for a physical board. Real hardware still gets the final vote.

Finally, the runtime's [idle behavior was reworked](https://github.com/nanoframework/nf-interpreter/pull/3658) to sleep until work or a timer needs attention rather than continually polling. Low-power behavior depends on the platform and configuration; ESP32 automatic light sleep, for example, is opt-in. For battery-powered projects, work like this can be just as interesting as a shiny new API.

## The people behind the pull requests and community work

There is a temptation in a year-in-review post to count features, add a few exclamation marks and call it a day. But a lot of this year's work started with someone trying something, finding a problem and taking the time to tell us about it.

Still, a few numbers help tell the story. In our December 23 snapshot, we counted **1,012 merged PRs across 81 public repositories**, after filtering out obvious dependency and version bumps by title. Those PRs came from **33 authors**, including the automated Copilot and nfbot accounts. This counts PR authors, not everyone who reviewed, tested, reported an issue or helped someone else along the way.

A special thank you to [José Simões](https://github.com/josesimoes), who authored 625 of those PRs. That's a remarkable amount of work across the platform. I, [Laurent Ellerbach](https://github.com/Ellerbach), contributed 139, while [Adrian Soundy](https://github.com/AdrianSoundy) contributed 20. Among the other frequent authors were [dkovyazin](https://github.com/dkovyazin) with 11, [networkfusion](https://github.com/networkfusion) with 9, and [Wielebny666](https://github.com/Wielebny666) with 7. Thank you as well to [Vagabond-K](https://github.com/Vagabond-K), [WilliamBZA](https://github.com/WilliamBZA), [torbacz](https://github.com/torbacz) to name a few who are frequent contributors also over years and everyone else who contributed.

PR counts don't measure the value of a contribution. A single carefully investigated bug report, a review that catches a tricky problem, or an answer that helps someone get their first board running can make a real difference too.

Another special thank you to [Stéphane Sibué](https://github.com/Sydney680928), whose projects brought some wonderful ideas to nanoFramework this year: [MOGWAI NANO](https://github.com/Sydney680928/MogwaiNano), a scripting engine for microcontrollers, and [C# drivers for the PicoCalc](https://github.com/Sydney680928/PicoCalcNanoFramework). We've shared questions, ideas and discoveries along the way, and it's been a great example of collaboration: someone builds something new, shares what they learn, and the whole community gets to explore it too. Thank you, Stéphane!

That's something we see on our [Discord server](https://discord.gg/net-nanoframework-478725473862549535), which had more than 3,100 members in December. There are questions, ideas, projects, troubleshooting sessions and plenty of conversations that never turn into a pull request. A special thank you to **AlbertK**, who has helped so many people find their way through a problem. And thank you to everyone who takes the time to answer, share what they've learned or simply make someone feel welcome.

Thank you to everyone who contributed code, reviewed a change, tested a preview, improved a binding, wrote documentation, answered a question or shared a project. And thank you to the maintainers who kept looking after the stable platform while building the next one. That isn't always glamorous work. It is valuable work.

If you want a closer look at how all these pieces fit together, our [engineering fundamentals series](/small-devices-serious-engineering-code-quality-in-nanoframework/) covers the work behind the platform, from testing and releases to [community and support](/a-great-platform-is-also-a-community/).

2026 gave us plenty to celebrate, and still more to learn. Try something new, share what works and what doesn't, and let's see what we can build together next. Happy coding! 🚀
