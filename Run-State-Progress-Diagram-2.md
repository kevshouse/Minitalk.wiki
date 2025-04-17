```mermaid
---
config:
  look: handDrawn
  layout: fixed
  theme: forest
---
flowchart TD
 subgraph Client_States["Client_States"]
    direction TB
        A3["c: N/A"]
        A2["bit_count: N/A"]
        A1["client_pid: N/A"]
  end
 subgraph Send_Char_States["Send_Char_States"]
    direction TB
        D3["c: N/A"]
        D2["bit_count: N/A"]
        D1["client_pid: N/A"]
  end
 subgraph Send_Bit_States["Send_Bit_States"]
    direction TB
        E3["c: N/A"]
        E2["bit_count: N/A"]
        E1["client_pid: N/A"]
  end
 subgraph Wait_for_Ack_States["Wait_for_Ack_States"]
    direction TB
        G3["c: N/A"]
        G2["bit_count: N/A"]
        G1["client_pid: N/A"]
  end
 subgraph Server_States["Server_States"]
    direction TB
        H3["c: 0"]
        H2["bit_count: 0"]
        H1["client_pid: 0"]
  end
    A["Client: main"] --> B["Client: ft_atoi_validate"] & A1 & A2 & A3
    B --> C["Client: sigaction"]
    C --> D["Client: send_char"]
    D --> E["Client: send_bit"] & D1 & D2 & D3
    E --> F["Client: send_signal"] & E1 & E2 & E3
    F --> G["Client: wait_for_ack"]
    G -- Wait for ACK --> H["Server: sig_handler"]
    H -- Receive Bit --> I["Server: Process Bit"]
    I -- Send ACK --> J@{ label: "Server: kill `MY_SIG_BIT0`" }
    J -- ACK Sent --> K["Client: ack_handler"]
    K -- "Set g_ack_received = 1" --> G
    G -- ACK Received --> L["Client: Proceed to Next Bit"]
    L --> D
    A1 --> A2
    A2 --> A3
    D1 --> D2
    D2 --> D3
    E1 --> E2
    E2 --> E3
    G1 --> G2
    G2 --> G3
    H1 --> H2
    H2 --> H3
    G --> G1 & G2 & G3
    H --> H1 & H2 & H3
    J@{ shape: rect}

```