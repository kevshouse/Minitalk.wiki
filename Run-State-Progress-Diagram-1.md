```mermaid
graph TD
    A[Client: main] --> B[Client: ft_atoi_validate]
    B --> C[Client: sigaction]
    C --> D[Client: send_char]
    D --> E[Client: send_bit]
    E --> F[Client: send_signal]
    F --> G[Client: wait_for_ack]
    G --> H[Server: sig_handler]
    H --> I[Server: write to stdout]
    I --> H

```

```mermaid
graph TD
    A[Client: main] --> B[Client: ft_atoi_validate]
    B --> C[Client: sigaction]
    C --> D[Client: send_char]
    D --> E[Client: send_bit]
    E --> F[Client: send_signal]
    F --> G[Client: wait_for_ack]
    G --> H[Server: sig_handler]
    H --> I[Server: write to stdout]
    I --> H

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

    %% State transitions
    H -->|Signal Received| H1[client_pid: info->si_pid]
    H -->|Bit Received| H2[bit_count: bit_count + 1]
    H -->|Character Constructed| H3[c: updated character]
    H -->|Write to stdout| H1
```