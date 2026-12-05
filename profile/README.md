# Mergen

**AI can write firmware. Hardware has the final say.**

Mergen is an open-source system that writes Zephyr RTOS firmware with AI agents and tests it on real hardware. An agent writes the code. A test rig builds it, flashes it to a board, feeds it real or emulated sensor data and checks what the board does. The test decides pass or fail. The AI does not.

## Status

Early development. Nothing is released yet. Repositories will appear here as each part is published.

## How it works

1. You describe the product. Mergen writes requirements, each with a test. You approve them before any code is written.
2. An AI agent writes the Zephyr firmware.
3. The test rig builds it and flashes it to a real board.
4. An FPGA can act as a sensor and replay edge cases exactly. The real sensor can be connected too.
5. A separate radio talks to the board, and a power analyser measures its current.
6. When a test fails, the agent reads the result, changes the code and runs the test again.

## What a project produces

Requirements, software design, wiring diagram, development tickets, a verification report and the full source code with its git history.

## Work in progress

Four tracks are built side by side:

- **Test rig:** real and FPGA-emulated sensors, a separate BLE radio, current measurement.
- **Agent workflow:** from a written requirement to code that passes its test on the rig.
- **Infrastructure:** a rig manager and scheduler that run tests on the hardware.
- **Documentation:** how to deploy Mergen and how to build and configure a rig.

## Links

- Website: https://getmergen.dev

## Licence

Apache-2.0 · © 2026 Erdem Simsek
