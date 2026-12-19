## Automatic Conveyor Sorting System
<p><strong>Electrical &amp; Electronics Engineering Learning Portfolio | Anesu Kupeta | Aditya University</strong></p>
<p>This project is part of my hands-on learning journey as an Electrical and Electronics Engineering student. It demonstrates an automatic, height-based conveyor sorting system using PLC programming, industrial communication and HMI development.</p>
<p>I integrated CODESYS, a virtual PLC, Factory I/O and a custom HMI to implement, monitor and test the sorting process in a simulated industrial environment.</p>
<h2>Project Demonstration</h2>

<h3>Real-Time HMI Dashboard</h3>

<img src="screenshots/HMI_Dashboard.webp" alt="Working HMI Dashboard" width="100%">

<h3>Factory I/O Simulation</h3>

<img src="screenshots/Factory_IO_Simulation.png" alt="Conveyor Sorting Simulation" width="100%">

<details>
<summary>View PLC programming and Modbus communication screenshots</summary>

<h3>PLC System Control</h3>
<img src="screenshots/PLC_System_Control.webp" width="100%">

<h3>Ladder Logic</h3>
<img src="screenshots/Ladder_Logic.webp" width="100%">

<h3>Modbus TCP/IP Communication</h3>
<img src="screenshots/Modbus_IO_Mapping.webp" width="100%">

</details>

## 1. Project objectives

Develop a sequential PLC program for automatic height-based sorting.
Implement the same sorting sequence in Structured Text (ST) and Ladder Diagram (LD).
Establish industrial communication between the PLC and simulation.
Design an HMI for operator control, monitoring and production counting.

## 2. System architecture
```text
CODESYS HMI
    ↕
CODESYS Control Win V3 x64 (SoftPLC)
PLC_PRG + SORTING_LD — active MainTask, 20 ms
    ↕
Modbus TCP/IP
    ↕
Factory I/O — Sorting by Height (Basic)
Sensors, entry conveyor, transfer station and exit conveyors
```
<p>CODESYS acts as the Modbus TCP server and Factory I/O as the client. The PLC receives sensor states from the simulated plant and sends actuator commands back to Factory I/O. The HMI provides the operator interface for system control and real-time monitoring.</p>

## 3. Operating principle

The operator selects Auto mode and starts the system.
The entry conveyor delivers a pallet to the transfer station.
Height detection determines whether the box is small or large.
The PLC retains the classification while the pallet passes through the sorting station.
Small boxes are transferred to the left conveyor; large boxes to the right.
Entry and exit sensor feedback controls the sequence and production counts.
The cycle repeats automatically.

## 4. PLC program structure

Program	Function
`PLC_PRG`	Active system run latch, start rising-edge detection, simulated safety permissive and panel lights; earlier sorting networks retained but commented out
`SORTING_ST`	Earlier Structured Text implementation retained in the same application; not called by `MainTask`
`SORTING_LD`	Active Ladder Diagram sorting sequence with 40 networks, sensor history, reset logic and production counting
`FIO`	Global variables for mapped sensors and actuators
`GVL_HMI`	HMI start, stop and reset commands
Task execution
<p>The application uses a cyclic <code>MainTask</code> with a 20 ms interval. It executes <code>PLC_PRG</code> first, followed by SORTING_LD. <code>PLC_PRG</code> contains 29 networks, including 22 earlier sorting networks that are retained but commented out.</p>
<p><code>SORTING_ST</code> remains available for comparison but is not scheduled. Only <code>SORTING_LD</code> controls the sorting actuators within the active task.</p>
Sequential control
<p>The LD sequence copies <code>SORT_STEP</code> to <code>SCAN_STEP</code> at the beginning of each scan, then derives Boolean step flags. This makes the sequence predictable and prevents multiple state transitions from cascading within a single scan.</p>
<p>The <code>HIGH_SENSOR</code> latches <code>LARGE_OBJECT</code> to retain the height classification. Entry and exit sensor history flags detect a new arrival before advancing the sequence or incrementing the respective <code>WORD</code> counter.</p>
<p>The total production count is calculated as the sum of the small and large counts and is also assigned to FIO.COUNTER_DISPLAY.</p>
Sequence step	Action
0 / 10	Feed, detect height and load
20	Select sorting direction
30	Transfer small box left
40	Transfer large box right
50	Monitor left collection and count
60	Monitor right collection and count


## 5. I/O integration
<p>The Modbus server mapping connects the control panel, height/pallet sensors, transfer station and collection sensors with PLC variables in the <code>FIO</code> global variable list.</p>
I/O group	Representative PLC variables
Panel and simulation inputs	`START_PB`, `STOP_PB`, `EMERGENCY_STOP`, `RESET_PB`, `AUTO_MODE`, `FACTORY_RUNNING`
Detection and collection	`HIGH_SENSOR`, `LOW_SENSOR`, `PALLET_SENSOR`, `LOADED`, `LEFT_ENTRY`, `LEFT_EXIT`, `RIGHT_ENTRY`, `RIGHT_EXIT`
Conveyors and transfer actuators	`CONVEYOR_ENTRY`, `CONVEYOR_LEFT`, `CONVEYOR_RIGHT`, `LOAD`, `UNLOAD`, `TRANSFER_LEFT`, `TRANSFER_RIGHT`
Panel outputs	`START_LIGHT`, `STOP_LIGHT`, `RESET_LIGHT` (mapped; reset light operation not independently verified)
Production counter output	`COUNTER_DISPLAY` (`WORD`)
<p>The height classification relies on <code>HIGH_SENSOR</code>; <code>LOW_SENSOR</code> is mapped but is not needed by the active sorting sequence.</p>

## 6. Human-Machine Interface (HMI)
<p>The custom CODESYS visualization includes:</p>
START, STOP and RESET buttons
System run, Auto mode, safety-permission and Factory I/O status indicators
Dynamic conveyor and transfer-command indicators
Live small, large and total production counts bound to `SORTING_LD.SMALL_COUNT`, `SORTING_LD.LARGE_COUNT` and `SORTING_LD.TOTAL_COUNT`
<p>HMI commands are separate <code>BOOL</code> variables in GVL_HMI. A rising-edge detector handles HMI start, while the stop command disables the system run latch.</p>
<p>The reset command clears the small and large counters. When the system is stopped, reset also returns the sorting sequence to step 0 and clears classification and sensor-history flags.</p>
<p>The visualization manager includes <code>TargetVisu</code> and <code>WebVisu</code> objects. Remote web access has not been independently tested.</p>

## 7. Development environment

Component	Configuration
PLC IDE	CODESYS V3.5 SP22 Patch 6
Controller	CODESYS Control Win V3 x64, device version 3.5.22.60
Main task	Cyclic, 20 ms; `PLC_PRG` followed by `SORTING_LD`
Simulation	Factory I/O — Sorting by Height (Basic)
Communication	Modbus TCP/IP
Programming languages	Ladder Diagram (LD), Structured Text (ST)
Visualization	CODESYS Visualization

## 8. Simulation results

Successful PLC-to-Factory I/O communication
Both small and large boxes observed being sorted
HMI start/stop and counter reset confirmed during testing
Dynamic conveyor indicators and live counters demonstrated
Final CODESYS build: 0 errors and 0 warnings
<p>One live HMI screenshot showed 4 small boxes and 24 large boxes, giving a total of 28. This is an example production count, not a measured sorting accuracy or throughput benchmark.</p>

## 9. Challenges and lessons learned

Challenge	Solution / lesson
PLC login and connection issues	Corrected runtime communication and verified Modbus mapping
Pallets stopping at the sorting station	Traced the sequential control and transfer sensor feedback
Ladder sequence not progressing	Corrected memory flag reset coils and step-transition logic
HMI data type compilation error	Moved `WORD` counter variables out of Boolean visibility properties and retained them as text variables
Avoiding interference between HMI and mapped inputs	Used separate HMI command variables integrated into the PLC control logic
<p>The project strengthened my understanding of PLC scan cycles, state-based control, feedback, data types, I/O mapping and systematic troubleshooting.</p>

## 10. Project scope and future improvements

### Project scope
<p>This project demonstrates PLC-based industrial automation through a virtual commissioning environment using CODESYS and Factory I/O. It integrates sequential control, sensor feedback, Modbus TCP/IP communication, HMI visualization and real-time production monitoring.</p>
<p>Conveyor animations represent PLC actuator commands rather than independent motor feedback, while production counter reset and simulation scene reset operate independently.</p>
<p>Physical commissioning and industrial safety validation are outside the current project scope.</p>

### Future improvements
<p>The current program contains fault-monitoring declarations, but a timeout-based fault detection routine has not yet been implemented. Future development will focus on:</p>
Fault detection and diagnostics
Alarm logging and production trends
Additional simulation and commissioning tests
HMI reset integration and visualization rebinding for the alternative ST implementation
<p>The results presented reflect the development simulation tests. The exported source and configuration were reviewed without an additional independent PLC runtime test.</p>

## 11. Resources and acknowledgements
<p>The simulation uses the built-in Factory I/O Sorting by Height (Basic) scene. Official Factory I/O CODESYS tutorials and samples were used as learning references.</p>
<p>My portfolio documents the adapted control logic, HMI configuration, integration, testing and troubleshooting. Factory I/O and CODESYS are third-party products.</p>
Factory I/O documentation
CODESYS tutorials for Factory I/O
CODESYS
<p>Project files, screenshots and a demonstration will be added as they are reviewed for publication.</p>
---
<p><strong>Anesu Kupeta</strong><br>
B.Tech Electrical &amp; Electronics Engineering — Aditya University<br>
This project is part of my documented engineering learning journey.</p>
