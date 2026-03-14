**Inter-process Communication & Events** in the TISM framework rely heavily on a message-passing architecture rather than direct function calls. This design prevents data races between the two processor cores and allows tasks to remain decoupled. This category consists of two main modules: **`TISM_Postman.c`** (for general messaging) and **`TISM_IRQHandler.c`** (for hardware interrupt events).

### 1. `TISM_Postman.c` (The Messaging System)
**Function and Intended Purpose:**
`TISM_Postman.c` is the core messaging delivery service of the framework. It provides a **thread-safe mechanism to deliver messages between tasks**, even if those tasks are running on different processor cores. It manages inbound and outbound "postboxes" built upon circular buffers (ring buffers).

**How it works:**
*   **Queue Structures:** Every registered task is assigned its own unique `InboundMessageQueue` (a circular buffer). Additionally, each running instance of the `TISM_Scheduler` (one per processor core) has an `OutboundMessageQueue`.
*   **Sending a Message:** When a task wants to send a message to another task, it does not write directly to the recipient's inbox. Instead, it writes a `TISM_Message` struct into the `OutboundMessageQueue` of the core it is currently running on. 
*   **The Delivery Process:** At the end of a scheduling cycle, the `TISM_Scheduler` checks if its outbound queue contains any messages. If it does, the scheduler invokes the `TISM_Postman` process. The Postman reads the messages from the scheduler's outbound queue and routes them into the specific `InboundMessageQueue` of the target tasks.
*   **Thread Safety:** Because only one instance of the `TISM_Postman` can run at a time to process a specific outbound queue, the delivery mechanism remains completely thread-safe. If a circular buffer becomes full, new data is discarded to prevent the buffer's "head" from overtaking the "tail".

**Key APIs and Usage:**
The framework provides four main wrapper functions that tasks use to interact with their mailboxes easily:
*   **`TISM_PostmanTaskWriteMessage(TISM_Task ThisTask, uint8_t RecipientHostID, uint8_t RecipientTaskID, uint8_t MessageType, uint32_t Payload0, uint32_t Payload1)`**: Writes a message to the outbound queue. You specify the target host and task, a message type (e.g., `TISM_PING` or custom user types), and two 32-bit payloads which can hold raw data or pointers. Returns `true` on success or `false` if the buffer is full.
*   **`TISM_PostmanTaskMessagesWaiting(TISM_Task ThisTask)`**: Returns the integer number of unread messages currently waiting in the calling task's inbound queue.
*   **`TISM_PostmanTaskReadMessage(TISM_Task ThisTask)`**: Peeks at the first unread message in the queue. It returns a pointer to a `TISM_Message` struct without deleting it from the buffer (it does not move the buffer's tail).
*   **`TISM_PostmanTaskDeleteMessage(TISM_Task ThisTask)`**: Advances the buffer's tail by +1, effectively deleting the message that was just read. *Note: Reading and deleting are split into two actions so a task can safely read a message pointer before freeing the slot.*

### 2. `TISM_IRQHandler.c` (Hardware Interrupt Events)
**Function and Intended Purpose:**
`TISM_IRQHandler.c` centralizes the handling of external hardware interrupts (IRQs), such as a button press or a sensor triggering a GPIO pin. Instead of forcing developers to write complex, non-blocking Interrupt Service Routines (ISRs) that might conflict with the scheduler, this module **translates hardware interrupts into standard TISM messages**. 

**How it works:**
*   **Subscription Model:** Tasks that need to monitor hardware pins send a "subscription" message to the `TISM_IRQHandler`. The IRQ Handler maintains a linear linked list of these subscriptions for each GPIO pin.
*   **The Hardware Callback:** When a physical interrupt occurs on a GPIO pin, a generic, low-level function called `TISM_IRQHandlerCallback` is triggered by the hardware. This callback acts as fast as possible: it immediately writes the raw event details into a special global circular buffer called `IRQHandlerInboundQueue` and acknowledges the hardware interrupt. 
*   **Message Distribution:** The `TISM_Scheduler` constantly monitors the `IRQHandlerInboundQueue`. When it sees raw hardware events waiting, it wakes up the `TISM_IRQHandler` task. The IRQ Handler task processes the queue, looks up which user tasks are subscribed to that specific GPIO pin via its linear list, and uses the Postman to send standard TISM messages to those tasks. The delivered message will use the **GPIO number as the `MessageType`** and the specific event trigger (like an edge rise) as the payload.

**Key APIs and Usage:**
*   **`TISM_IRQHandlerSubscribe(TISM_Task ThisTask, uint8_t GPIO, uint32_t Events, bool GPIOPullDown, uint32_t AntiBounceTimeout)`**: The single API used to subscribe to a pin. 
    *   `GPIO`: The pin number you want to monitor.
    *   `Events`: The specific triggers to watch for (e.g., `GPIO_IRQ_EDGE_RISE`, `GPIO_IRQ_EDGE_FALL`, `GPIO_IRQ_LEVEL_LOW`). You can also pass `IRQ_UNSUBSCRIBE` to cancel a subscription.
    *   `GPIOPullDown`: Set to `true` to initialize the pin with an internal pull-down resistor.
    *   `AntiBounceTimeout`: A built-in software debouncer. You can specify a timeout period in microseconds. If the pin fluctuates rapidly (like a mechanical button bouncing), the handler will ignore subsequent interrupts until this timeout expires.