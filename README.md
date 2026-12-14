<img src="./board.svg" width="100%" alt="Meet Bhatt — Embedded Firmware Engineer">

**Available for freelance embedded firmware projects** · [Contact me on LinkedIn ↗](https://www.linkedin.com/in/meetbhatt2113)

I’m Meet Bhatt. I write firmware for DC fast chargers and build tools for hardware developers. I can help bring up a new board, connect a device to an existing controller, or track down a fault on the bench.

![C](https://img.shields.io/badge/C-124153?labelColor=79ffe0&style=flat-square) ![C++](https://img.shields.io/badge/C%2B%2B-124153?labelColor=79ffe0&style=flat-square) ![Python](https://img.shields.io/badge/Python-124153?labelColor=79ffe0&style=flat-square) ![Embedded Linux](https://img.shields.io/badge/Embedded%20Linux-14263d?labelColor=b1e1ff&style=flat-square) ![Yocto](https://img.shields.io/badge/Yocto-14263d?labelColor=b1e1ff&style=flat-square) ![IoT](https://img.shields.io/badge/IoT-14263d?labelColor=b1e1ff&style=flat-square)

### What I can help you build

| Project | What I can deliver |
| --- | --- |
| EV charging | EVerest integration, RFID authorization and OCPP session debugging |
| Device communication | CAN and Modbus RTU drivers, register maps and bench tests for meters and power modules |
| Embedded Linux | NXP i.MX board bring-up, Yocto builds and Python test scripts |

**Have a project in mind?** [Message me on LinkedIn](https://www.linkedin.com/in/meetbhatt2113) with your board or MCU, the interface you’re using, what needs to work and your target date.

### Open-source contribution · [salitronic/eda-agent](https://github.com/salitronic/eda-agent)

While testing the bridge in EasyEDA Pro, I found that an outdated editor tab could overwrite newer PCB edits. I [added a guard against conflicting saves](https://github.com/salitronic/eda-agent/pull/547), [fixed PCB layer lookup in Edge](https://github.com/salitronic/eda-agent/pull/546) and [corrected tool failures found during live testing](https://github.com/salitronic/eda-agent/pull/548).

The maintainer cherry-picked these fixes into `main` with me credited as author. [View my commits →](https://github.com/salitronic/eda-agent/commits/main/?author=meetbhatt2113)

### My project · [Embedded HW Design Agent](https://github.com/meetbhatt2113/embedded-hw-design-agent)

I built this tool to catch schematic and PCB problems before fabrication. Its [62 review rules](https://github.com/meetbhatt2113/embedded-hw-design-agent/blob/main/docs/RULES.md) check for issues such as floating enable pins, missing pull-ups and overloaded regulators.

- **Explore a design** — [CAN and RS-485 industrial node](https://github.com/meetbhatt2113/embedded-hw-design-agent/tree/main/examples/can_rs485_node)
- **Try the reviewer** — Follow the [setup instructions](https://github.com/meetbhatt2113/embedded-hw-design-agent#readme), then run `hwtool review examples/bad_stm32` on the [STM32 example with six intentional errors](https://github.com/meetbhatt2113/embedded-hw-design-agent/tree/main/examples/bad_stm32).
- **Contribute** — Found a missed fault or false positive? [Open an issue](https://github.com/meetbhatt2113/embedded-hw-design-agent/issues/new) with a minimal example you can share publicly, the expected result and the actual output.

### From the bench

**Why did the charger start a session but deliver zero current?** I trace the RFID authorization and precharge sequence in EVerest, then compare the requested current with the CAN messages from the power modules. That helps narrow the search to the charging sequence, the controller or the power supply.

[MQTT protocol](https://github.com/meetbhatt2113/MQTT-Protocol) · [0101 pattern detector](https://github.com/meetbhatt2113/Detect-0101-pattern) · [All repositories →](https://github.com/meetbhatt2113?tab=repositories)
