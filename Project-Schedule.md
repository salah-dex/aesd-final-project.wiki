# AESD Final Project — Development Schedule

## 1. Project Timeline

The project is organized into three development sprints, with a target effort of 36 hours.

| Sprint | Title | Objective | Estimated effort |
|---|---|---|---:|
| Sprint 1 | Buildroot Platform Bring-up | Establish a working embedded Linux platform | 12h |
| Sprint 2 | Driver and Application Integration | Integrate the character driver and TCP server | 12h |
| Sprint 3 | Testing, Reliability and Delivery | Validate, improve and document the complete system | 12h |
| **Total** | | | **36h** |

Each sprint has a defined objective, deliverables, tasks, acceptance criteria and Definition of Done (DoD).

---

# 2. Sprint 1 — Buildroot Platform Bring-up

**Duration:** 12 hours

**Objective:** Establish a working Buildroot development environment and boot a customized Linux image on the STM32MP157D-DK1 development board.

### Expected deliverables

- Verified Buildroot configuration and external tree.
- Documented host development environment.
- Configured target platform.
- Successfully generated Linux image.
- Successful boot on physical hardware.
- Basic hardware and Ethernet validation.
- Documented build and deployment procedure.

### Sprint 1 Backlog

#### S1-01 — Verify hardware and Buildroot external tree compatibility

**Estimate:** 3 hours

**Priority:** Critical

**Assignment:** Developer

**Status:** Backlog

**Description:**

Investigate the STM32MP157D-DK1 hardware platform and evaluate the compatibility of Bootlin's `buildroot-external-st` repository.

Verify:
- Board support and available configurations.
- Buildroot version compatibility.
- External tree structure.
- Kernel and U-Boot configurations.
- Device tree availability.
- Required dependencies and host tools.
- SD card deployment procedure.
- Serial console configuration.

**Acceptance criteria:**
- [ ] Hardware specifications and boot interfaces are documented.
- [ ] Relevant Buildroot configuration has been identified, or the absence of exact board support is documented.
- [ ] External tree compatibility has been evaluated.
- [ ] Relevant kernel, bootloader and device tree configurations have been identified.
- [ ] Potential blockers and required adaptations are documented.
- [ ] A proposed configuration strategy is available.

**Definition of Done:**

A documented technical investigation exists, identifying a viable Buildroot configuration strategy for the target board, with compatibility assumptions and unresolved issues explicitly stated.

**Dependencies:** None.

---

#### S1-02 — Set up the host development environment

**Estimate:** 1.5 hours

**Priority:** High

**Assignment:** Developer

**Status:** Backlog

**Description:**

Prepare the host machine for Buildroot development and verify the required dependencies.

Tasks:
- Install required host packages and development tools.
- Verify available storage and build resources.
- Clone the selected Buildroot repository.
- Obtain the selected external tree.
- Verify repository versions and dependencies.

**Acceptance criteria:**
- [ ] Required host dependencies are installed.
- [ ] Buildroot source is available locally.
- [ ] External tree is available locally.
- [ ] Repository versions are identified and recorded.
- [ ] Initial configuration commands execute successfully.

**Definition of Done:**

The host environment can execute Buildroot configuration commands using the selected source repositories, with dependencies and setup instructions documented.

**Dependencies:** S1-01.

---

#### S1-03 — Configure Buildroot for STM32MP157D-DK1

**Estimate:** 2 hours

**Priority:** High

**Assignment:** Developer

**Status:** Backlog

**Description:**

Select and configure the Buildroot target configuration.

Tasks:
- Select the appropriate board defconfig or create an adapted configuration.
- Configure the external tree.
- Verify target architecture and toolchain settings.
- Review kernel and bootloader configuration.
- Review root filesystem settings.
- Pin relevant source versions.

**Acceptance criteria:**
- [ ] Target architecture and configuration are correct.
- [ ] External tree is correctly integrated.
- [ ] Required kernel and bootloader configuration is selected.
- [ ] Configuration can be reproduced.
- [ ] Configuration changes are documented.

**Definition of Done:**

A reproducible Buildroot configuration for the target platform is available and passes configuration validation.

**Dependencies:** S1-01, S1-02.

---

#### S1-04 — Generate the reference embedded Linux image

**Estimate:** 2 hours

**Priority:** High

**Assignment:** Developer

**Status:** Backlog

**Description:**

Build the selected Buildroot configuration and generate the reference embedded Linux image.

Tasks:
- Execute the Buildroot build.
- Investigate and resolve build errors.
- Verify generated artifacts.
- Record build configuration and output locations.

**Acceptance criteria:**
- [ ] Build completes successfully.
- [ ] Required bootloader, kernel and filesystem artifacts are generated as appropriate for the selected configuration.
- [ ] No unresolved build errors remain.
- [ ] Build artifacts and configuration are identified.

**Definition of Done:**

A complete reference image and its required deployment artifacts have been generated successfully from the documented configuration.

**Dependencies:** S1-03.

---

#### S1-05 — Deploy and boot Linux on the target board

**Estimate:** 2 hours

**Priority:** High

**Assignment:** Developer

**Status:** Backlog

**Description:**

Deploy the generated image to the STM32MP157D-DK1 and validate the boot process.

Tasks:
- Prepare the SD card.
- Deploy the generated artifacts.
- Configure the boot process if required.
- Connect the serial console.
- Power on the board.
- Inspect bootloader and kernel logs.

**Acceptance criteria:**
- [ ] SD card is correctly prepared.
- [ ] The target board boots using the generated image.
- [ ] Bootloader and kernel logs are accessible.
- [ ] Linux reaches a usable userspace environment.
- [ ] Boot issues and configuration changes are documented.

**Definition of Done:**

The physical development board successfully boots the generated Linux image, with evidence captured from the serial console.

**Dependencies:** S1-04.

---

#### S1-06 — Validate basic hardware functionality and document the platform

**Estimate:** 1.5 hours

**Priority:** Medium

**Assignment:** Developer

**Status:** Backlog

**Description:**

Perform basic runtime validation and document the development workflow.

Tasks:
- Verify kernel and board identification.
- Verify Ethernet interface availability.
- Validate basic network connectivity where the environment permits.
- Verify serial console access.
- Document build and deployment procedures.
- Record known limitations.

**Acceptance criteria:**
- [ ] Linux identifies the target platform.
- [ ] Ethernet interface is detected and basic connectivity is validated, where available.
- [ ] Serial console access is documented.
- [ ] Build procedure is documented.
- [ ] Deployment and boot procedure is documented.
- [ ] Known limitations and remaining blockers are recorded.

**Definition of Done:**

A working reference platform is documented with reproducible build/deployment instructions and evidence of basic hardware functionality.

**Dependencies:** S1-05.

---

### Sprint 1 Completion Criteria

Sprint 1 is complete when:
- A reproducible Buildroot configuration exists.
- A reference Linux image has been generated.
- The physical STM32MP157D-DK1 boots the image.
- Basic hardware and network functionality has been validated.
- Build and deployment documentation is available.

---

# 3. Sprint 2 — Driver and Application Integration

**Duration:** 12 hours

**Objective:** Integrate the custom AESD character device driver and TCP server into the Buildroot-generated Linux image.

### Expected deliverables

- Character device driver integrated into Buildroot.
- TCP server integrated into Buildroot.
- Automatic driver/application startup configured.
- TCP-to-character-device communication validated.
- Initial integration tests available.

### Sprint 2 Backlog

#### S2-01 — Integrate the AESD character driver

**Estimate:** 2 hours

**Priority:** Critical

**Description:**

Adapt the existing `aesdchar` driver for the selected Linux kernel and integrate it as a Buildroot package.

**Acceptance criteria:**
- [ ] Driver builds against the selected kernel.
- [ ] Module is included in the generated image.
- [ ] Module loads successfully.
- [ ] `/dev/aesdchar` is accessible.
- [ ] Basic read/write operations are validated.

**Definition of Done:**

The character driver is integrated into the Buildroot image and its basic device operations are validated on the target.

**Dependencies:** Sprint 1 completed.

---

#### S2-02 — Integrate the TCP server application

**Estimate:** 2 hours

**Priority:** Critical

**Description:**

Adapt and integrate the existing `aesdsocket` application as a Buildroot package.

**Acceptance criteria:**
- [ ] Application builds successfully.
- [ ] Binary is included in the target filesystem.
- [ ] Application starts successfully.
- [ ] TCP connections can be established.
- [ ] Basic client/server communication is validated.

**Definition of Done:**

The TCP server is packaged into the embedded Linux image and successfully communicates with a remote client.

**Dependencies:** Sprint 1 completed.

---

#### S2-03 — Configure system initialization and application lifecycle

**Estimate:** 2 hours

**Priority:** High

**Description:**

Configure driver loading and TCP server startup using the selected Buildroot initialization mechanism.

**Acceptance criteria:**
- [ ] Character driver loads during system initialization.
- [ ] Device node is available before application startup.
- [ ] TCP server starts automatically.
- [ ] Startup ordering is correct.
- [ ] Shutdown behavior is defined and tested.

**Definition of Done:**

The driver and TCP server start and stop correctly as part of the embedded Linux system lifecycle.

**Dependencies:** S2-01, S2-02.

---

#### S2-04 — Integrate the TCP server with the character device

**Estimate:** 2 hours

**Priority:** Critical

**Description:**

Adapt the TCP server to use `/dev/aesdchar` as its storage interface instead of its previous regular-file storage mechanism.

Review:
- Device file opening and closing.
- Read/write behavior.
- Data boundaries.
- Synchronization.
- Error handling.
- Concurrent client behavior.

**Acceptance criteria:**
- [ ] TCP server successfully opens the character device.
- [ ] Received TCP data is written to the driver.
- [ ] Stored data can be retrieved through the driver.
- [ ] Responses are correctly transmitted to clients.
- [ ] File descriptor lifecycle is handled correctly.
- [ ] Basic concurrent access is validated.

**Definition of Done:**

The complete TCP-to-character-device data path works on the physical board and is validated using a remote client.

**Dependencies:** S2-01, S2-02.

---

#### S2-05 — Implement initial integration tests

**Estimate:** 4 hours

**Priority:** Medium

**Description:**

Create repeatable tests for the integrated system.

**Acceptance criteria:**
- [ ] Basic TCP communication test exists.
- [ ] Multiple message reception is validated.
- [ ] Character device storage behavior is validated.
- [ ] TCP server and driver integration is tested.
- [ ] Test instructions and results are documented.

**Definition of Done:**

A repeatable integration test procedure validates the main application data path and produces documented results.

**Dependencies:** S2-04.

---

### Sprint 2 Completion Criteria

- Driver and application are integrated into Buildroot.
- Both components start correctly on boot.
- TCP data is correctly transferred through `/dev/aesdchar`.
- Initial integration tests pass.
- Known integration limitations are documented.

---

# 4. Sprint 3 — Testing, Reliability and Delivery

**Duration:** 12 hours

**Objective:** Improve system reliability, validate edge cases, automate testing where practical, and finalize project documentation.

### Expected deliverables

- Functional and integration test coverage.
- Validated circular buffer behavior.
- Improved error handling and lifecycle management.
- Documented test results.
- Final technical documentation.
- Demonstration evidence from physical hardware.

### Sprint 3 Backlog

#### S3-01 — Validate character driver behavior and circular buffer edge cases

**Estimate:** 3 hours

**Priority:** Critical

**Description:**

Review and test circular buffer behavior, including:
- Buffer wraparound.
- Multiple writes.
- Reads across buffer boundaries.
- Partial reads.
- Concurrent access.
- Synchronization and data integrity.

**Acceptance criteria:**
- [ ] Circular buffer behavior is validated.
- [ ] Wraparound behavior is tested.
- [ ] Read/write edge cases are tested.
- [ ] Concurrent access is tested.
- [ ] No identified data corruption or synchronization issue remains unresolved.

**Definition of Done:**

The character driver passes the defined functional tests, and identified issues have been corrected or documented.

**Dependencies:** Sprint 2 completed.

---

#### S3-02 — Validate network and application lifecycle behavior

**Estimate:** 2 hours

**Priority:** High

**Description:**

Test application behavior under abnormal network and process conditions.

Scenarios:
- Client disconnection.
- Multiple clients.
- Unexpected connection termination.
- Application shutdown.
- Driver access errors.
- Socket and file descriptor cleanup.

**Acceptance criteria:**
- [ ] Network disconnections are handled correctly.
- [ ] Multiple client behavior is validated.
- [ ] Application shutdown releases resources.
- [ ] Error conditions are handled without uncontrolled termination.
- [ ] Relevant logs are available.

**Definition of Done:**

The TCP server behaves predictably under the defined lifecycle and network failure scenarios.

**Dependencies:** S2-04.

---

#### S3-03 — Improve error handling and system reliability

**Estimate:** 2 hours

**Priority:** High

**Description:**

Review and improve error handling across the driver, application and system initialization.

**Acceptance criteria:**
- [ ] Relevant system calls are checked.
- [ ] Resource cleanup is validated.
- [ ] Synchronization assumptions are reviewed.
- [ ] Startup failures are handled appropriately.
- [ ] Logging provides useful diagnostic information.

**Definition of Done:**

Critical reliability issues identified during testing have been addressed and the remaining limitations are documented.

**Dependencies:** S3-01, S3-02.

---

#### S3-04 — Automate tests and capture validation evidence

**Estimate:** 2 hours

**Priority:** Medium

**Description:**

Improve repeatability by automating relevant host-side tests and collecting execution evidence.

**Acceptance criteria:**
- [ ] Relevant test scripts are available.
- [ ] Tests can be executed using documented commands.
- [ ] Test results are recorded.
- [ ] Evidence from the physical board is captured.
- [ ] Known test limitations are documented.

**Definition of Done:**

The main functional and integration tests can be repeated and their results are documented.

**Dependencies:** S3-01, S3-02.

---

#### S3-05 — Final documentation and project delivery

**Estimate:** 3 hours

**Priority:** Critical

**Description:**

Finalize the repository and verify all course deliverables.

**Acceptance criteria:**
- [ ] README contains project description and navigation links.
- [ ] Project Overview Wiki page is complete.
- [ ] Schedule Wiki page reflects actual progress.
- [ ] Architecture documentation is available.
- [ ] Build and deployment instructions are reproducible.
- [ ] Test procedures and results are documented.
- [ ] GitHub Issues and Projects board reflect the final status.
- [ ] Demonstration evidence is available.
- [ ] Final repository structure is reviewed.

**Definition of Done:**

The repository and documentation are complete, the system is demonstrated on physical hardware, and all course deliverables have been reviewed.

**Dependencies:** S3-03, S3-04.

---

### Sprint 3 Completion Criteria

- Functional and integration tests are completed.
- Circular buffer behavior is validated.
- Network and lifecycle edge cases are reviewed.
- Reliability issues are addressed or documented.
- Final documentation is available.
- Physical hardware demonstration evidence is captured.
- Course deliverables are satisfied.

---

# 5. Global Project Definition of Done

A task is considered complete only when:

1. Its implementation or investigation is finished.
2. All associated acceptance criteria are satisfied.
3. Relevant tests or verification steps have been executed.
4. No unresolved critical issue remains hidden.
5. Technical documentation is updated where necessary.
6. Changes are committed to the repository.
7. Evidence is available where the task requires hardware or runtime validation.

A task must not be marked complete solely because its code has been written.

---

# 6. Dependencies and Risk Management

| Dependency / Risk | Impact | Mitigation |
|---|---|---|
| Missing exact board support in the external tree | High | Investigate alternative configurations and required adaptations in Sprint 1 |
| Buildroot version incompatibility | High | Pin compatible versions after investigation |
| Host environment limitations | Medium | Verify dependencies and build resources early |
| SD card deployment issues | High | Validate boot artifacts and deployment procedure |
| Kernel API incompatibility | High | Adapt the driver to the selected kernel |
| Driver/application integration issues | High | Test each component independently before integration |
| Concurrent access and synchronization bugs | High | Include targeted tests and code reviews |
| Limited project time | Medium | Prioritize a working end-to-end data path |

Dependencies between tasks must be maintained in GitHub Issues and reflected in the project board.

---

# 7. GitHub Project Tracking

### Issue Management

Each backlog task should be created as an individual GitHub Issue.

Recommended issue labels:
- `sprint-1`, `sprint-2`, `sprint-3`
- `buildroot`
- `kernel-driver`
- `userspace`
- `integration`
- `testing`
- `documentation`
- `blocked`

### GitHub Projects Board

Recommended columns:

1. Backlog
2. Ready
3. In Progress
4. In Review
5. Done
6. Blocked

### Issue Assignment

All issues are assigned to the individual project developer.

**Developer:** Salaheddine Ghanem

### Progress Tracking

The schedule is the planning reference. GitHub Issues track implementation details and GitHub Projects tracks current execution status.

Actual completion dates, issue links and estimates should be updated as development progresses.

---

# 8. Sprint Review and Retrospective

At the end of each sprint, review:

- Planned versus actual effort.
- Completed acceptance criteria.
- Remaining tasks and blockers.
- Technical decisions made.
- Lessons learned.
- Tasks carried over to the next sprint.

The schedule must be updated to reflect actual progress rather than leaving the original planning estimates as reported completion data.

---

# 9. Project Links

| Resource | Link |
|---|---|
| GitHub Repository | Pending |
| Project Overview | Pending Wiki creation |
| Project Schedule | Pending Wiki creation |
| GitHub Projects Board | Pending |
| Sprint 1 Issues | Pending |
| Sprint 2 Issues | Pending |
| Sprint 3 Issues | Pending |