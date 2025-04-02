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