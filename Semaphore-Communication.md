The **Minitalk** project at School 42 uses **UNIX signals (`SIGUSR1` and `SIGUSR2`)** as the physical mechanism for communication, but the actual *data* is encoded into binary bits and transmitted via these signals. Here's a breakdown of how data flows between the client and server:

---

### **1. Data Encoding & Transmission**
#### **Client Side**
- **Step 1: Character → Binary** 
  The client converts each character of the input message into its **8-bit ASCII binary representation**. 
  Example: `'A'` → `01000001`.

- **Step 2: Bit → Signal** 
  Each bit is sent as a UNIX signal: 
  - `0` → `SIGUSR1` 
  - `1` → `SIGUSR2`

- **Step 3: Sequential Transmission** 
  The client sends bits **one at a time** from LSB (Least Significant Bit) to MSB (Most Significant Bit) or vice versa (implementation-dependent). 
  After each bit, it **waits for an ACK** (acknowledgment signal) from the server before sending the next bit.

---

### **2. Server-Side Reception & Decoding**
#### **Server Side**
- **Step 1: Signal → Bit** 
  The server uses a signal handler to interpret incoming signals: 
  - `SIGUSR1` → `0` 
  - `SIGUSR2` → `1`

- **Step 2: Reconstructing Characters** 
  The server collects **8 bits** to reconstruct the original ASCII character. 
  Example: `01000001` → `'A'`.

- **Step 3: ACK Confirmation** 
  After receiving each bit, the server sends an **ACK signal** (typically `SIGUSR1`) back to the client to confirm successful reception.

---

### **3. Full Message Workflow**
1. **Client** sends the server’s PID and message as arguments. 
2. **Server** runs in an infinite loop, waiting for signals. 
3. **Bit-by-Bit Transmission**: 
   - Client sends a bit (`SIGUSR1`/`SIGUSR2`) → Server decodes it → Server sends ACK. 
   - Client pauses until it receives the ACK, ensuring no data loss. 
4. **Message Assembly**: 
   - Server appends each decoded character to a buffer. 
   - On receiving a `\0` (null terminator), it prints the complete message. 

---

### **Key Mechanisms**
| Component               | Implementation Details                                                                 |
|-------------------------|---------------------------------------------------------------------------------------|
| **Signals as Bits**     | `SIGUSR1` = `0`, `SIGUSR2` = `1` (simple binary encoding).                            |
| **ACK System**          | Server sends `SIGUSR1` back to client after each bit to confirm reception.            |
| **Synchronization**     | Client uses `pause()` or `sigsuspend()` to wait for ACKs, ensuring sequential sends.  |
| **PID Handling**        | Server shares its PID with the client; client uses `kill(pid, signal)` to send bits.  |
| **Bit Order**           | Bits are sent either LSB-first or MSB-first (must match client/server implementations).|

---

### **Example: Sending the Character `'A'` (ASCII 65)**
1. **Client** converts `'A'` to `01000001`. 
2. **Client** sends signals in sequence (e.g., LSB-first): 
   ```
   SIGUSR1 (0) → SIGUSR2 (1) → SIGUSR1 (0) → ... → SIGUSR1 (0)
   ```
3. **Server** decodes each bit and sends an ACK after each. 
4. After 8 bits, the server reconstructs `'A'` and prints it. 

---

### **Why This Works**
- **Signals as Carriers**: While signals are not designed for data transfer, their delivery guarantees (they cannot be lost) make them viable for simple, low-volume communication. 
- **ACKs for Reliability**: Ensures no bit is missed, even if signals are delayed or interrupted. 
- **Minimal Overhead**: No need for sockets/pipes; relies on OS-managed signals. 

---

### **Limitations**
- **Speed**: Signal handlers are slow (~1,000 bits/second). 
- **No Encryption**: Data is sent in plaintext via signals. 
- **Single Client**: Most implementations handle one client at a time. 

This mechanism is a creative use of UNIX signals to simulate a lightweight, reliable communication protocol! �💻 
