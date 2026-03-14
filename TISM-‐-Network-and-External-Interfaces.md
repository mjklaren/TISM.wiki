The **Network and External Interfaces** category of the TISM framework extends the system's message-passing architecture beyond a single Raspberry Pi Pico. It allows multiple Pico devices to communicate seamlessly over a physical connection, acting as a unified, multi-host system. 

This category comprises two main modules: **`TISM_UartMX.c`** (handling the physical transmission) and **`TISM_NetworkManager.c`** (handling network topology and device discovery). Note that both of these modules can be entirely excluded from compilation by defining `TISM_DISABLE_UARTMX` in `TISM.h` to save resources if networking is not required.

### 1. `TISM_UartMX.c` (Message eXchange via UART)
**Function and Intended Purpose:**
This module manages the physical layer of external communication. It allows the exchange of standard TISM messages via the UART interface, making it compatible with peer-to-peer (P2P) serial cables or network adapters like RS485, DT-06, or HC-12. 

**How it works:**
*   **Interrupt-Driven Reception:** Incoming UART data is captured byte-by-byte using a hardware interrupt handler (`TISM_UartMXHandler`), which rapidly writes the raw bytes into a circular buffer (`UartBuffer`) to prevent data loss.
*   **Packet Parsing & Validation:** The main `TISM_UartMX` task operates a state machine that reads from this buffer, scanning for `START_MARKER` and `END_MARKER` bytes. It validates incoming packets by checking the protocol version, network ID, message sizes, and by calculating a **CRC-16-CCITT checksum** to detect data corruption. 
*   **Reliability & Retries:** To ensure messages aren't lost, the module implements a **sliding window transmit retry mechanism**. When a packet is sent, a copy is kept in `TxRetryBuffer`. The module waits for a positive acknowledgment (`TISM_ACK`). If an ACK is not received within a timeout period, the packet is retransmitted up to a defined maximum number of retries. It also uses sequence numbers to detect and drop duplicate packets via a brief history buffer (`RxSequenceHistory`).
*   **Subscription Model:** Similar to the hardware interrupt handler, tasks do not read all network traffic. Instead, they explicitly "subscribe" to specific message types, and the UartMX module routes matching incoming network messages to those tasks.

**Key APIs and Usage:**
*   **`TISM_UartMXSubscribe(TISM_Task ThisTask, uint8_t MessageType)`**: Sends a thread-safe message to the UartMX task, subscribing the calling task to all incoming network messages that match the specified `MessageType`.
*   **`TISM_UartMXUnsubscribe(TISM_Task ThisTask, uint8_t MessageType)`**: Cancels a previous subscription for a specific message type.
*   **`TISM_UartMXPacketsWaiting()`**: Returns the number of raw bytes waiting in the incoming UART buffer.

---

### 2. `TISM_NetworkManager.c` (Network Topology & Discovery)
**Function and Intended Purpose:**
While `TISM_UartMX` handles moving bytes from one board to another, `TISM_NetworkManager` provides the logic to make the network "smart." It dynamically manages a "network neighborhood" by keeping track of which remote hosts are active and what tasks they are running. 

**How it works:**
*   **Network List:** The module maintains a dynamic, linear linked list of known remote hosts (`RemoteHost` structs) and their associated tasks. Because multiple tasks might query this list simultaneously across different cores, access to the list is strictly protected by a hardware mutex (`NetworkMutex`).
*   **Automatic Discovery:** The Network Manager periodically broadcasts `TISM_INTRODUCE` messages so other devices know it exists. More importantly, if a local task tries to send a message to a `HostID` or `Hostname` that the system does not recognize, the Network Manager will automatically pause the action and broadcast a `TISM_DISCOVER` message to the entire network to find the missing device. 
*   **Task Resolution:** Because a specific task (like "SensorTask") might be assigned `TaskID 3` on one Pico but `TaskID 5` on another, the Network Manager can resolve string names to numeric Task IDs across the network using `TISM_RESOLVE_TASKNAME` and `TISM_RESOLVE_TASKID` messages. 

**Key APIs and Usage:**
*   **`TISM_NetworkManagerResolveHostID(TISM_Task ThisTask, uint8_t HostID, RemoteHost *Host, bool ContactHost)`**: Thread-safe function that looks up a numeric `HostID`. If it is found, it copies the remote host's data into the provided `Host` struct. If it is not found and `ContactHost` is set to `true`, it automatically triggers a general network discovery broadcast.
*   **`TISM_NetworkManagerResolveHostname(TISM_Task ThisTask, const char *Hostname, bool ContactHost)`**: Similar to the above, but looks up a host by its string name (up to 8 characters) and returns its numeric `HostID`. If unknown, it sends a targeted discovery broadcast.
*   **`TISM_NetworkManagerResolveTaskname(TISM_Task ThisTask, uint8_t HostID, char *TaskName, bool ContactHost)`**: Asks a specific remote host to return the numeric `TaskID` for a given string `TaskName`. If the host's task list isn't locally cached, it sends a remote request over the network.
*   **`TISM_NetworkManagerResolveTaskID(TISM_Task ThisTask, uint8_t HostID, uint8_t TaskID, char *TaskName, bool ContactHost)`**: The reverse of the above; retrieves the string name of a numeric `TaskID` running on a remote host.
*   **`TISM_NetworkManagerNumberOfRemoteHosts(void)`**: A quick, thread-safe way to get the total number of remote devices currently registered in the active network list.
*   **`TISM_NetworkManagerDiscoverHost(TISM_Task ThisTask, uint8_t SequenceNumber, RemoteHost *Host)`**: Allows a task (like a serial console) to iterate through the entire list of known hosts one by one using a sequence index.