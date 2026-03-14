# TISM - Core Components

### 1. The Entry Point: `main.c`
**Function and Intended Purpose:**
This is the starting point of the application where the hardware is initialized and the user's custom tasks are registered into the TISM framework. It acts as the bootstrap mechanism for the cooperative multitasking environment. 

**How it works:**
The `main()` function begins by calling the initialization routine for the entire framework. Following this, it registers the developer's specific tasks (e.g., `ExampleTask1`, `ExampleTask2`) assigning them names and priority levels. If multi-core support is enabled, it utilizes the Pico SDK to launch `StartCore2()` on the second core, which then initiates a second instance of the TISM scheduler. Finally, it triggers the primary scheduler for Core 0 and handles system shutdowns or reboots when the schedulers eventually return.

**Key APIs and Usage:**
*   **`main(void)`**: The main application loop where task registration and core initialization occur.
*   **`StartCore2()`**: A wrapper function used by `multicore_launch_core1` to boot the `TISM_Scheduler(CORE1)` on the RP2040's secondary processor core.

### 2. The Central Definitions: `TISM.h`
**Function and Intended Purpose:**
This is the main header file containing all macro definitions, global data structures, error codes, and function prototypes necessary to interface with the framework. 

**How it works:**
It centralizes the configuration of the system. For instance, it defines standard error codes (ranging from `0x00` to `0x31`) and standard message types (from `0x32` to `0x63` for system messages, and `0x64` to `0xFE` for user messages). It also declares critical configuration limits, such as `MAX_TASKS` (default 30), and provides compiler directives to completely disable parts of the system, like `TISM_DISABLE_DUALCORE` or `TISM_DISABLE_WATCHDOG`. Furthermore, it defines the central, global structures like `TISM_System` (which holds all tasks and system states) and `TISM_Task` (the individual task properties).

### 3. Setup and Generic Tools: `TISM.c`
**Function and Intended Purpose:**
This file initializes the global state and provides the foundational tools to manipulate task registration and retrieve system information.

**How it works:**
It declares the single global variable, `TISM_System System`, which acts as the source of truth for the entire framework. During initialization, it prepares the hardware, generates a unique network Host ID, and dynamically registers essential built-in system tasks (like the Postman, EventLogger, Watchdog, and NetworkManager). It sets up the directions for the dual-core scheduler, instructing Core 0 to cycle upwards through the task queue and Core 1 to cycle downwards to prevent processing overlap.

**Key APIs and Usage:**
*   **`TISM_InitializeSystem()`**: Prepares the RP2040 device, registers system tasks, and assigns default values to the global system state.
*   **`TISM_RegisterTask(uint8_t (*Function)(TISM_Task), char *Name, uint32_t TaskPriority)`**: Appends a new user task to the global system structure, initializes its circular inbound message queue, and enforces the `MAX_TASKS` limit.
*   **`TISM_GetTaskID(char *TaskName)`** and **`TISM_GetTaskname(uint8_t TaskID)`**: Utility functions to cross-reference tasks between their string identifiers and numeric IDs.
*   **`TISM_IsTaskAwake(uint8_t TaskID)`**: A simple check to see if a task is currently active or sleeping.
*   **`TISM_IsSystemTask(uint8_t TaskID)`**: Determines if a task is an internal system task by verifying if its name starts with `"T_"`.
*   **Payload Converters**: Includes helpers like `TISM_StringToPayloads` and `TISM_PayloadsToString` to pack and unpack 8-character strings into the two 32-bit integer payload fields of a TISM message.

### 4. The Engine: `TISM_Scheduler.c`
**Function and Intended Purpose:**
This module executes non-preemptive (cooperative) multitasking. It continually loops through registered tasks, evaluating whether they have permission to use CPU time based on priority delays, sleep states, and core collisions.

**How it works:**
Each core runs its own instance of `TISM_Scheduler`. When looping through the tasks, the scheduler respects priorities (`PRIORITY_HIGH`, `PRIORITY_NORMAL`, `PRIORITY_LOW`), which represent sleep intervals in microseconds (a "wake-up timer"). Tasks with a high priority are assigned shorter delays and are evaluated more frequently. To ensure thread safety across both processor cores, it heavily leverages an RP2040 hardware spinlock via `mutex_enter_blocking(&System.RunningTaskMutex)` and a `critical_section_t` to guard task attributes from concurrent modification. Before running a task, the scheduler verifies the other core isn't already executing it (collision avoidance). After a task finishes executing, the scheduler invokes the `TISM_Postman` if there are any outbound messages waiting to be delivered.

**Key APIs and Usage:**
*   **`TISM_Scheduler(uint8_t ThisCoreID)`**: The infinite execution loop that manages wake-up timers, evaluates priority constraints, and calls tasks when they are ready.
*   **`TISM_SchedulerSetTaskAttribute(TISM_Task ThisTask, uint8_t TargetTaskID, uint8_t AttributeToChange, uint64_t Setting)`**: Safely modifies attributes of another task (e.g., putting it to sleep, waking it up, or changing its priority) using critical sections. It includes security checks that prevent normal user tasks from modifying core system tasks.
*   **`TISM_SchedulerSetMyTaskAttribute(TISM_Task ThisTask, uint8_t AttributeToChange, uint64_t Setting)`**: A convenience wrapper allowing a task to easily modify its own configuration.
*   **`TISM_SchedulerSetSystemState(TISM_Task ThisTask, uint8_t SystemState)`**: Allows tasks to transition the entire framework into different run levels, such as `INIT`, `RUN`, `STOP`, or `REBOOT`.
*   **`TISM_SchedulerIsTaskSleeping(uint8_t TaskID)`**: Safely reads the boolean sleep state of a specific task utilizing critical sections.