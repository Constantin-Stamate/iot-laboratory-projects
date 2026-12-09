# IoT Laboratory Projects

This repository contains a complete collection of embedded applications developed for laboratory
exercises in the **Internet of Things Course** at **UTM (Technical University of Moldova)**. The
projects are built on microcontroller boards using C++ and the Arduino framework, and cover the core
topics of embedded and IoT development: serial and inter-board communication, sensor data
acquisition, signal conditioning, actuator control, closed-loop control algorithms, finite state
machines and real-time multitasking with FreeRTOS.

The repository consists of:

- **14 standalone PlatformIO projects**, each focused on a single laboratory topic
- **Wokwi simulation setups** for running the projects without physical hardware
- **Individual documentation** for every project, including architecture, pin mapping and build steps

## Repository Architecture

The repository is organized as a collection of independent projects:

- Each project is maintained in its **own GitHub repository** and included here as a **Git submodule**.
- Each project can be **cloned, built, simulated and uploaded independently** of the others.
- Each project has its **own `README.md`** describing its features, architecture and usage in detail.

This structure keeps every laboratory work self-contained while providing a single entry point to
the whole course.

## Communication Protocols

- [serial-led-control](serial-led-control) — LED control through text commands received over the
  Serial interface
- [stdio-lcd-keypad](stdio-lcd-keypad) — Standard input/output redirected to an LCD display and a
  matrix keypad
- [serial-binary-protocol](serial-binary-protocol) — Two ESP32 boards exchanging framed binary packets
  over UART, with checksum validation, ACK/NACK responses, retries and duplicate detection
- [i2c-sensor-communication](i2c-sensor-communication) — Two ESP32 boards exchanging checksummed
  ultrasonic distance packets over the I2C bus, with a proximity alert on the master

## Sensors & Signal Processing

- [sensor-signal-acquisition](sensor-signal-acquisition) — Acquisition of sensor signals and their
  conversion to physical values
- [signal-conditioning](signal-conditioning) — Filtering and conditioning of raw sensor signals

## Actuators & Control Systems

- [relay-actuator-control](relay-actuator-control) — Switching of external loads through a relay
- [dc-motor-control](dc-motor-control) — Speed and direction control of a DC motor
- [hysteresis-control-system](hysteresis-control-system) — On/off regulation with a hysteresis band
- [pid-temperature-control](pid-temperature-control) — Closed-loop temperature regulation with a PID
  controller

## Finite State Machines

- [fsm-button-led-control](fsm-button-led-control) — LED behavior driven by button input through a
  finite state machine
- [traffic-light-fsm-control](traffic-light-fsm-control) — Traffic light controller modeled as a
  finite state machine

## Task Scheduling & Real-Time Systems

- [sequential-task-control](sequential-task-control) — Sequential, non-preemptive execution of
  multiple tasks
- [freertos-preemptive-system](freertos-preemptive-system) — Preemptive multitasking with FreeRTOS
  tasks, priorities and synchronization primitives

## Installation

1. **Clone the repository together with all projects**

```bash
   git clone --recurse-submodules https://github.com/Constantin-Stamate/iot-laboratory-projects
```

2. **Navigate to the repository directory**

```bash
   cd iot-laboratory-projects
```

3. **Initialize the submodules** (only if the repository was cloned without `--recurse-submodules`)

```bash
   git submodule update --init --recursive
```

4. **Navigate to the project you want to run**

```bash
   cd <project-name>
```

5. **Open the project folder in Visual Studio Code with the PlatformIO extension installed**

6. **Build the project using PlatformIO**

```bash
   pio run
```

7. **Run the project** in the Wokwi simulator or upload it to a physical board, following the
   instructions in the project's `README.md`.

## User Guide

To explore and use the projects in this repository, follow these steps:

- Choose a project from the sections above, based on the topic you want to study.
- Open its folder as a separate PlatformIO project, so that its own `platformio.ini` is used.
- Read the project's `README.md` to understand its architecture, wiring and expected behavior.
- Build the firmware and start the Wokwi simulation, or upload it to the board described in the
  project.
- Open the Serial Monitor to follow the output of the application and interact with it.
- To get the latest version of every project, update all submodules at once:

```bash
   git submodule update --remote --merge
```

## Technologies Used

- Programming Language: C++ (Arduino Framework)
- Real-Time Operating System: FreeRTOS
- Build System: PlatformIO
- Simulation: Wokwi
- IDE: Visual Studio Code + PlatformIO IDE
- Version Control: Git, GitHub (Git submodules)

## Resources

For a deeper understanding of the tools and concepts used in these projects:

- [PlatformIO Documentation](https://docs.platformio.org/) — the build system and toolchain manager
  used to compile, upload and monitor every project.

- [Arduino-ESP32 Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/) — the
  official reference for the Arduino core on ESP32, including Serial, Wire (I2C) and GPIO APIs.

- [FreeRTOS Documentation](https://www.freertos.org/) — the official reference for tasks, queues,
  semaphores and scheduling in the FreeRTOS kernel.

- [Wokwi Documentation](https://docs.wokwi.com/) — the online simulator used to run the projects and
  test their wiring without physical hardware.

- [Git Submodules – Pro Git Book](https://git-scm.com/book/en/v2/Git-Tools-Submodules) — a clear
  explanation of how submodules are cloned, updated and managed.

## Author

This repository was developed as part of the **Internet of Things Course** at **UTM (Technical
University of Moldova)**.

- GitHub: [Constantin-Stamate](https://github.com/Constantin-Stamate)
- Email: constantinstamate.r@gmail.com