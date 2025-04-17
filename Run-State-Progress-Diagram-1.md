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