```mermaid
graph TD
    A[Client: main] --> B[Client: ft_atoi_validate]
    B --> C[Client: sigaction]
    C --> D[Client: send_char]
    D --> E[Client: send_bit]
    E --> F[Client: send_signal]
    F --> G[Client: wait_for_ack]
    G -->|Wait for ACK| H[Server: sig_handler]
    H -->|Receive Bit| I[Server: Process Bit]
    I -->|Send ACK| J[Server: kill `MY_SIG_BIT0`]
    J -->|ACK Sent| K[Client: ack_handler]
    K -->|Set g_ack_received = 1| G
    G -->|ACK Received| L[Client: Proceed to Next Bit]
    L --> D

    %% States of static variables
    subgraph Client_States
        direction TB
        A1[client_pid: N/A] --> A2[bit_count: N/A] --> A3[c: N/A]
    end

    subgraph Send_Char_States
        direction TB
        D1[client_pid: N/A] --> D2[bit_count: N/A] --> D3[c: N/A]
    end

    subgraph Send_Bit_States
        direction TB
        E1[client_pid: N/A] --> E2[bit_count: N/A] --> E3[c: N/A]
    end

    subgraph Wait_for_Ack_States
        direction TB
        G1[client_pid: N/A] --> G2[bit_count: N/A] --> G3[c: N/A]
    end

    subgraph Server_States
        direction TB
        H1[client_pid: 0] --> H2[bit_count: 0] --> H3[c: 0]
    end

    %% Connections to states
    A --> A1
    A --> A2
    A --> A3
    D --> D1
    D --> D2
    D --> D3
    E --> E1
    E --> E2
    E --> E3
    G --> G1
    G --> G2
    G --> G3
    H --> H1
    H --> H2
    H --> H3
```