
## 1. Project Overview

### 1.1 Project Description

This project aims to develop and integrate a complete embedded Linux system on the **STM32MP157D-DK1 development board**, using Buildroot as the embedded Linux build system.

The project will consolidate previous Advanced Embedded Software Development (AESD) assignments into a single, reproducible embedded Linux application.

The main application will combine a TCP/IP server with a custom Linux character device driver. Remote clients will be able to communicate with the embedded target over Ethernet, while the server will use the character device to store and retrieve received data through a kernel-managed circular buffer.

The project covers the complete embedded Linux development workflow, including:

- Embedded Linux image configuration and generation.
- Buildroot external tree integration.
- Linux kernel and device driver development.
- POSIX socket programming.
- Multithreaded userspace application development.
- Kernel/userspace communication.
- Root filesystem customization.
- Hardware deployment and validation.
- Functional and integration testing.

The final objective is to deliver a working embedded Linux system running on physical hardware, supported by reproducible build instructions and professional technical documentation.

### 1.2 Project Goals

The main goals are:

1. **Embedded Linux platform:** Configure and build a customized Linux distribution for the STM32MP157D-DK1 using Buildroot.
2. **Kernel development:** Integrate a custom Linux character device driver implementing a circular buffer.
3. **Userspace development:** Integrate a TCP server capable of handling remote client connections.
4. **Kernel/userspace integration:** Establish communication between the TCP server and the character device through standard Linux device interfaces.
5. **System integration:** Package the kernel module and userspace application into the generated Buildroot image.
6. **Testing and reliability:** Validate the complete data path, concurrent access, error handling, and application lifecycle.
7. **Reproducibility:** Document the configuration, build, deployment, and testing procedures.

### 1.3 Motivation

This project provides an opportunity to consolidate several embedded software development concepts into a real hardware platform.

Rather than treating kernel development, userspace programming, and embedded Linux configuration as independent activities, the project demonstrates how these components interact in a complete embedded system.

It also provides practical experience with Buildroot-based system integration and the engineering practices required to deliver a maintainable embedded Linux solution.

---

## 2. Target Hardware Platform

**Development board:** STM32MP157D-DK1

**SoC:** STM32MP157D

**Architecture:**
- ARM Cortex-A7: Application processor running embedded Linux.
- ARM Cortex-M4: Real-time coprocessor, outside the initial project scope.

**Available interfaces:**
- Ethernet.
- USB.
- SD card.
- Serial console.

The initial implementation will run entirely on the Cortex-A7.

The physical development board will be used to validate the generated Linux image, network connectivity, kernel module integration, and application behavior.

---

## 3. System Architecture

### 3.1 High-Level Architecture

The system consists of four main layers:

1. Hardware platform.
2. Embedded Linux operating system.
3. Kernel-space character device driver.
4. Userspace TCP server and remote TCP clients.

### 3.2 Architecture Diagram

```mermaid
flowchart TB
    Client["Remote TCP Client"]
    Ethernet["Ethernet Interface"]

    subgraph Board["STM32MP157D-DK1"]
        subgraph SoC["STM32MP157D SoC"]
            subgraph A7["ARM Cortex-A7 — Embedded Linux"]
                subgraph User["Userspace"]
                    Server["AESD TCP Server"]
                end

                subgraph Kernel["Linux Kernel"]
                    Network["TCP/IP Network Stack"]
                    Driver["AESD Character Device Driver"]
                    Buffer["Circular Buffer"]
                end
            end

            M4["ARM Cortex-M4<br/>Out of Initial Scope"]
        end

        subgraph Build["Buildroot Generated System"]
            Rootfs["Root Filesystem"]
            Init["System Initialization"]
        end
    end

    Client <-->|TCP/IP| Ethernet
    Ethernet <--> Network
    Network <--> Server
    Server <-->|read / write| Driver
    Driver <--> Buffer
    Rootfs --> Server
    Init --> Server
```

### 3.3 Data Flow

The expected communication flow is:

1. A remote client establishes a TCP connection with the embedded target.
2. The TCP server accepts the connection.
3. The server receives incoming data.
4. Received data is written to `/dev/aesdchar`.
5. The character device stores the data in its circular buffer.
6. The server retrieves stored data through the character device when requested by the application protocol.
7. The server transmits the corresponding response to the remote client.

The exact data-handling behavior, including message boundaries, concurrent clients, and circular buffer semantics, will be validated during implementation.

### 3.4 Main Software Components

| Component | Responsibility |
|---|---|
| Buildroot | Generate the embedded Linux system |
| Linux Kernel | Manage hardware, networking, processes and drivers |
| AESD Character Driver | Expose circular-buffer storage through `/dev/aesdchar` |
| AESD TCP Server | Handle remote TCP connections and communicate with the driver |
| Root Filesystem | Provide application binaries, modules, configuration and initialization |
| Integration Tests | Validate communication and system behavior |

---

## 4. Build System Selection

### 4.1 Buildroot

Buildroot has been selected as the embedded Linux build system.

The selection is based on:

- A relatively simple and efficient configuration workflow.
- Fast iteration during application and driver integration.
- Customization of the Linux kernel and root filesystem.
- Straightforward integration of external packages.
- Suitability for a focused embedded Linux project.

Buildroot will be responsible for generating the toolchain, bootloader/kernel components as configured, and the target root filesystem.

### 4.2 External Buildroot Tree

The following external project has been identified as a potential starting point:

**Bootlin Buildroot External ST**

https://github.com/bootlin/buildroot-external-st

Its compatibility with the STM32MP157D-DK1 must be investigated before adoption.

The investigation will cover:
- Supported ST development boards.
- Buildroot release compatibility.
- Existing board configurations.
- Linux kernel and U-Boot configurations.
- Device tree availability.
- External packages and dependencies.
- Build and deployment instructions.

Only verified and relevant configurations will be reused.

### 4.3 Build System Documentation

Official resources:

- Buildroot: https://buildroot.org/
- Buildroot documentation: https://buildroot.org/docs.html
- Bootlin external ST tree: https://github.com/bootlin/buildroot-external-st

---

## 5. Previous AESD Assignments Reused

The project will reuse and consolidate the following work.

### 5.1 TCP Socket Application

Previous work includes:
- TCP server implementation (`aesdsocket`).
- Client/server communication.
- POSIX socket APIs.
- Multithreading and synchronization.
- File descriptor management.
- TCP data reception and processing.

**Application in the final project:** The TCP server will provide the network interface for remote clients and communicate with the custom character device.

### 5.2 Linux Character Device Driver

Previous work includes:
- Custom character device implementation (`aesdchar`).
- Circular buffer management.
- Dynamic major number registration.
- Device file operations: `open()`, `read()`, `write()` and `release()`.
- Mutex-based synchronization.
- Kernel module initialization and cleanup.

**Application in the final project:** The driver will provide kernel-space storage accessible through `/dev/aesdchar`.

### 5.3 Buildroot Integration

Previous work includes:
- Buildroot external tree creation.
- Custom Buildroot configuration (`aesd_qemu_defconfig`).
- Custom packages (`aesd-assignments`, `ldd`, `aesdchar`).
- Root filesystem overlays.
- Initialization scripts.
- Kernel module integration.

**Application in the final project:** These concepts will be adapted to the STM32MP157D-DK1 target rather than reused blindly from the previous QEMU configuration.

### 5.4 Assignment Consolidation

The final implementation will demonstrate meaningful reuse of at least three AESD assignments.

The exact assignment references and corresponding evidence will be added to the repository documentation once the final mapping is confirmed.

---

## 6. Course Topics and Their Application

### 6.1 Topics Already Covered

The project will apply previously studied concepts, including:

| Topic | Application |
|---|---|
| Embedded C | Character driver and userspace application |
| Linux system programming | File operations and POSIX APIs |
| TCP/IP networking | TCP server and client communication |
| Multithreading | Concurrent connection handling |
| Synchronization | Mutexes and shared data protection |
| Linux kernel modules | Character device driver |
| Buildroot | Embedded Linux image generation |
| Root filesystem customization | Application and module integration |

### 6.2 Topics to Consolidate or Investigate Further

The following topics will receive additional attention where relevant:

| Topic | Planned application |
|---|---|
| Buildroot external trees | Board configuration and custom package integration |
| Bootloader and kernel configuration | Target boot process |
| Device trees | Hardware description and board support |
| Linux initialization | Driver loading and application startup |
| Kernel/userspace interfaces | Character device communication |
| Embedded Linux debugging | Serial console, kernel logs and runtime debugging |
| Integration testing | Complete network-to-driver data path |
| Reliability | Concurrency, error handling and lifecycle management |

*Note: This classification is a provisional project mapping. It should be checked against the actual course syllabus and completed assignments.*

---

## 7. External Open-Source Projects

| Project | Purpose | Resource |
|---|---|---|
| Buildroot | Embedded Linux build system | https://buildroot.org/ |
| Bootlin External ST | Potential ST board configurations and packages | https://github.com/bootlin/buildroot-external-st |
| Linux Kernel | Operating system and device driver framework | https://kernel.org/ |
| U-Boot | Bootloader | https://docs.u-boot.org/ |

The exact versions and configurations used will be recorded after Sprint 1 investigation.

---

## 8. Project Deliverables

The final project will include:

1. A public GitHub repository.
2. A reproducible Buildroot configuration for the target platform.
3. A generated embedded Linux image.
4. A documented hardware deployment and boot procedure.
5. An integrated Linux character device driver.
6. An integrated TCP server application.
7. Automated or repeatable functional and integration tests.
8. Technical documentation and architecture diagrams.
9. GitHub Wiki pages describing the overview and schedule.
10. GitHub Issues documenting development tasks and their Definitions of Done.
11. A GitHub Projects board showing project progress.
12. Demonstration evidence from the physical development board.

### Course Management Deliverables

- Individual project.
- Three development sprints.
- Approximately 36 hours of work.
- Sprint objectives and task estimates.
- Issue assignments.
- Acceptance criteria and Definitions of Done.
- Documented dependencies and blockers.

---

## 9. Repository Organization

Proposed repository structure:

```text
aesd-final-project/
│
├── README.md
│
├── buildroot/
│   ├── configs/
│   └── external.desc
│
├── external/
│   └── package/
│       ├── aesdchar/
│       └── aesdsocket/
│
├── kernel/
│   └── aesdchar/
│
├── application/
│   └── aesdsocket/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── scripts/
│
├── configs/
│
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── build-and-deployment.md
│   └── testing.md
│
└── .gitignore
```

This is a proposed logical organization. The final structure will be adjusted to follow Buildroot external tree conventions and avoid unnecessary duplication of source code.

---

## 10. Team Information

**Project type:** Individual AESD Final Project.

**Developer:** Salaheddine Ghanem.

**Responsibilities:**
- Requirements analysis.
- System architecture.
- Buildroot configuration.
- Kernel driver integration.
- Userspace application development.
- Testing and debugging.
- Technical documentation.
- Final delivery.

---

## 11. Project Planning and Tracking

The project is organized into three development sprints:

| Sprint | Objective | Planned effort |
|---|---|---:|
| Sprint 1 | Buildroot Platform Bring-up | 12 hours |
| Sprint 2 | Driver and Application Integration | 12 hours |
| Sprint 3 | Testing, Reliability and Delivery | 12 hours |
| **Total** | | **36 hours** |

**Project Schedule:** [Schedule](https://github.com/salah-dex/aesd-final-project/wiki/Project-Schedule)

**GitHub Repository:** [GitHub Repository](https://github.com/salah-dex/aesd-final-project)

**GitHub Projects Board:** [GitHub Projects Board](https://github.com/users/salah-dex/projects/6)

**GitHub Issues:** [Issues](https://github.com/users/salah-dex/projects/6)

---

## 12. Project Status

**Current phase:** Sprint 1 — Buildroot Platform Bring-up.

**Current priority:** Verify the compatibility of the Bootlin external Buildroot tree with the STM32MP157D-DK1.

No hardware bring-up or integration deliverables should be considered complete until they have been built, deployed and validated.

The project will progress incrementally, with each task reviewed against its acceptance criteria before moving to the next major activity.