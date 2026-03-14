The **Development Templates** in the TISM framework are designed to give developers a rapid, error-free starting point for creating custom cooperative tasks. Because TISM relies on a strict state-machine architecture and a message-passing system instead of traditional preemptive threading, tasks must be structured in a specific way. The templates provide this exact boilerplate.

The framework provides two primary templates: **`TaskTemplate.c`** and **`TaskTemplate_minimal.c`**.

### 1. `TaskTemplate.c` (The Detailed Guide)
This template includes extensive comments, debugging hooks, and logging examples to help developers understand the lifecycle of a task.
*   **State Retention:** In a cooperative multitasking system, functions return and yield control back to the scheduler. Therefore, local stack variables are lost between execution cycles. The template demonstrates the use of `static` variables (e.g., `static int YourVariable1, YourVariable2;`) to ensure data persists between runs without cluttering the global scope.
*   **The Standard Signature:** Every task must follow the same signature: `uint8_t TaskTemplate(TISM_Task ThisTask)`. It receives a snapshot of its own configuration and must return a `uint8_t` (returning anything other than `OK` will halt the system).
*   **The State Machine Skeleton:** The core of the task is a `switch(ThisTask.TaskState)` statement. The template outlines the mandatory states: `INIT` (for startup/hardware configuration), `RUN` (the main execution loop), `STOP`, and `DOWN`. 
*   **Built-in Logging:** It provides examples of using `TISM_EventLoggerLogEvent` tied to the task's specific debug level (`ThisTask.TaskDebug`), ensuring that developers can trace execution without causing console text collisions.

### 2. `TaskTemplate_minimal.c` (The Practical Implementation)
This is a stripped-down version with all educational comments removed, intended for direct copying and pasting. Crucially, it demonstrates exactly how a task should handle incoming mail during the `RUN` state:
*   **Message Processing Loop:** It shows a `while` loop using `TISM_PostmanTaskMessagesWaiting(ThisTask)` to process the inbox.
*   **Handling System Messages:** It demonstrates how to properly read a message (`TISM_PostmanTaskReadMessage`), respond to mandatory system checks like `TISM_PING` by sending a `TISM_ECHO` back via the Postman, and finally delete the message from the buffer using `TISM_PostmanTaskDeleteMessage` to free up the slot.
*   **Graceful Shutdown:** It shows how to transition from the `STOP` state to the `DOWN` state using `TISM_SchedulerSetMyTaskAttribute(ThisTask, TISM_SET_TASK_STATE, DOWN)` to safely retire the task.

---

### How to Get Started with the TISM Framework

To build a new application using TISM, a developer should follow these steps:

**Step 1: Create your Custom Task(s)**
1.  Copy `TaskTemplate_minimal.c` and rename it (e.g., `SensorTask.c`).
2.  Rename the main function inside the file to match your task (e.g., `uint8_t SensorTask(TISM_Task ThisTask)`).
3.  Add your hardware setup code to the `INIT` case.
4.  Add your operational logic and custom message handling to the `RUN` case. Ensure you keep the `TISM_PING` responder intact so the Watchdog doesn't think your task has frozen.

**Step 2: Register the Task in `main.c`**
You must tell the TISM system that your task exists so the dual-core schedulers can allocate CPU time to it.
1.  Open `main.c` and `#include` your new C file at the top (e.g., `#include "SensorTask.c"`). 
2.  Inside the `main(void)` function, after `TISM_InitializeSystem()` is called, add your task to the registry using the `TISM_RegisterTask` API.
3.  You must provide three arguments: a pointer to your task's function, a short string name (max 8 characters), and a priority level. For example:
    `TISM_RegisterTask(&SensorTask, "Sensor1", PRIORITY_NORMAL);`.

**Step 3: Build and Run**
Once the tasks are registered, the `main.c` bootstrap sequence will automatically configure the required dual-core environment using `multicore_launch_core1(StartCore2)`. It then hands over control to the primary scheduler via `TISM_Scheduler(CORE0)`. The system will cycle all registered tasks through their `INIT` states, switch the global system state to `RUN`, and your custom state machines will begin executing. Ensure that your source files are correctly included in the `CMakeLists.txt` file (e.g., appended to `add_executable(TISM ... )`) to compile the project.