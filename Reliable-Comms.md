1. Bidirectional Tx/Rx Logic
Both client and server must handle transmission (sending signals) and reception (signal handlers).
Key Components:

Client:

Tx: Sends bits via SIGUSR1/SIGUSR2.

Rx: Listens for SIGUSR1 (ACK) to proceed.

Server:

Rx: Processes incoming bits and builds bytes.

Tx: Sends SIGUSR1 (ACK) for each received bit.

### 2. Error Scenarios & Retransmission Strategies
* Common Failure Modes:
* Signal Loss: ACK or data bit never arrives (e.g., process scheduling delays).
* Bit Corruption: Misinterpretation of signals (rare but possible).
* Client/Server Crashes: Partial data transmission.




```mermaid
sequenceDiagram
    participant Client
    participant Server

    rect rgba(200,200,200,0.1)
        Note over Client,Server: Mechanism 1: Timeout + Retry
        Client->>Server: SIGUSR1 (Bit 0)
        Note left of Client: Start 1s timeout
        alt ACK Received
            Server->>Client: SIGUSR1 (ACK)
            Note left of Client: Cancel timeout
        else Timeout Expired
            Note left of Client: Timeout triggers
            Client->>Server: SIGUSR1 (Bit 0) [Resend]
        end
    end

    rect rgba(200,200,200,0.1)
        Note over Client,Server: Mechanism 2: Sequence Numbering
        Client->>Server: Bit 3 (Seq:5)
        alt Valid Sequence
            Server->>Client: SIGUSR1 (ACK)
        else Invalid Sequence
            Server->>Client: SIGUSR2 (NACK)
            Client->>Server: Bit 3 (Seq:5) [Resend]
        end
    end

    rect rgba(200,200,200,0.1)
        Note over Client,Server: Mechanism 3: Checksum Validation
        Client->>Server: Byte + Checksum
        alt Checksum Match
            Server->>Client: SIGUSR1 (ACK)
        else Checksum Mismatch
            Server->>Client: SIGUSR2 (NACK)
            Client->>Server: Resend Full Byte
        end
    end
```

3. Enhanced Protocol Design
Step-by-Step Workflow:


```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: SIGUSR1 (Bit 0, Seq 0)
    Note over Client: Start timeout via SIGALRM
    Server->>Client: SIGUSR1 (ACK)
    Client->>Client: Cancel timeout
    alt Timeout Expiry
        Client->>Server: Resend Bit 0
    end
    Server->>Server: Validate sequence/checksum
    alt Checksum Fail
        Server->>Client: SIGUSR2 (NACK)
        Client->>Server: Resend previous byte
    end


```

### Key Insights
* Timeout + Retry:
  * Always useful, even for bonus tasks like Unicode/multi-client.
  * Minimal effort, prevents catastrophic failures (e.g., infinite waits).
* Sequence Numbering:
  * Only relevant if you’re handling multiple clients and need to disambiguate overlapping bit streams.
  * Adds complexity but ensures per-client data integrity.
* Checksum Validation:
  * Rarely aligns with bonus goals. Focus on UTF-8 or multi-client instead.
* Bonus Priorities
  * Mandatory First: Ensure the base project works flawlessly with timeout/retry.
  * UTF-8 Support: Already covered in your earlier analysis (critical for bonus).
  * Multi-Client Handling:
    * Requires PID tracking and isolated buffers (no need for sequence numbers unless signals overlap).

### Example: Unicode + Multi-Client Bonus
* Required:
  * Server buffers per client (PID-keyed structs).
  * UTF-8 state machines for each client.
* Optional Enhancements:
  * Timeout + Retry for each client’s bit stream.
  * Sequence numbers to reject stale signals from crashed clients.
* Final Recommendation
  * Do Implement for Bonus:
    * Timeout + Retry (universal reliability).
    * UTF-8 Decoding (non-negotiable for Unicode support).
    * Multi-Client Buffering (PID-based state management).
  * Avoid Unless Explicitly Required:
    * Sequence numbering and checksums (overcomplicate the bonus).

Focus on core bonus objectives first. Advanced error handling is a "bonus on top of the bonus" – impressive but unnecessary unless specified.
