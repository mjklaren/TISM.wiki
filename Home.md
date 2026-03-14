# TISM - "The Incredible State Machine"

### Architecture and Core Concepts of TISM

TISM is a framework designed for the Raspberry Pi Pico (RP2040 and RP2350) that utilizes **cooperative (non-preemptive) multitasking**. It allows developers to write complex, event-driven programs using state machines. The architecture is built on several core concepts:

*   **Global System State**: All data essential for the system's operation is stored centrally in one large global `TISM_System` struct.
*   **Dual-Core Scheduling**: The framework takes advantage of both processor cores of the Raspberry Pi Pico. A separate instance of the `TISM_Scheduler` runs on each core. Core 0 evaluates the task list from bottom to top, while Core 1 does this in the opposite direction.
*   **Priority Mechanism**: Tasks are assigned a priority (HIGH, NORMAL, or LOW). This mechanism is based on a "wake-up timer" (in microseconds): tasks with a high priority have a shorter waiting time between executions and are therefore allocated CPU time more frequently.
*   **Thread-safe Messaging System**: Instead of direct function calls, tasks communicate with each other via messages. Each task has its own incoming circular message buffer (inbound queue), and each scheduler (core) has its own outgoing queue. This prevents data races and makes the system highly modular.

---

### Components of the Framework

The TISM system is modularly built from several C files, each carrying a specific responsibility (more details via the page-links on the right):

**Core Components**
*   **`main.c`**: The starting point of the application. This is where the TISM system is initialized, all user tasks are registered via `TISM_RegisterTask()`, and the schedulers for both cores are launched.
*   **`TISM.h`**: The main header file. It defines all macros, error codes, message types (such as `TISM_PING` or `TISM_ACK`), and important data structures like `TISM_Task`, `TISM_System`, and `TISM_Message`. Components can be easily enabled or disabled via macros in this file (e.g., disabling the watchdog or multicore support).
*   **`TISM.c`**: Contains the logic for initializing the system (`TISM_InitializeSystem`), task registration, and supporting basic functions, such as converting strings to network payloads.
*   **`TISM_Scheduler.c`**: The engine of the system. This process continuously iterates over the active task list and decides whether a task can be executed based on the "wake-up timer", the task state (such as sleeping or active), and the priority. Furthermore, it guarantees thread-safety via *critical sections* and *mutexes*. An instance of this scheduler runs completely autonomous on each core of the RP2040/RP2350.

**Inter-process Communication & Events**
*   **`TISM_Postman.c`**: The process responsible for the actual delivery of messages. At the end of a scheduling cycle, the postman checks the scheduler's outbound queue and delivers these messages to the inbound queues of the target tasks.
*   **`TISM_IRQHandler.c`**: A central point for hardware interrupts. Instead of writing individual interrupt routines, tasks can 'subscribe' to specific GPIO events via a message. When a hardware event occurs, the IRQ handler sends a message to the subscribed tasks.

**Time and System Management**
*   **`TISM_SoftwareTimer.c`**: A library for scheduling tasks in time. This allows virtual or software timers to be set, which send a message to the requesting task after a configured time (in milliseconds) has elapsed.
*   **`TISM_Watchdog.c`**: (Disabled per default) An internal monitor, running at a low priority. It periodically checks, using 'ping' messages, whether other tasks are still responding and whether they are not holding onto too much CPU time (blocking).
*   **`TISM_EventLogger.c`**: Provides thread-safe console logging. It receives log requests via the message queues from both cores and prints them in a standardized format with timestamps to STDOUT or STDERR.

**Network and External Interfaces**
*   **`TISM_UartMX.c`**: Makes the system multi-host compatible. It sends and receives TISM messages between multiple Picos via UART (e.g., via RS485, via Wifi using a DT-09 or a serial cable). It supports error-checking (CRC-16), acknowledgements,retransmissions (retries), unicasts and broadcasts.
*   **`TISM_NetworkManager.c`**: Automatically discovers other devices in the network in collaboration with `TISM_UartMX`. It works with "discovery" and "introduce" broadcasts to build a network topology (a 'neighborhood' with host IDs and task IDs).
*   **`TISM_Console.c`**: An interactive serial console with a menu structure for monitoring the system. Developers can use it to query memory usage, display remote hosts, manually execute pings, and view the overall status of tasks.

**Development Templates**
*   **`TaskTemplate.c` & `TaskTemplate_minimal.c`**: Templates that demonstrate how quickly a custom TISM task can be written. They show the use of the TISM-specific `INIT`, `RUN`, and `STOP` states and how to process incoming mail.

For more details, click on the respective page-titles on the right.
