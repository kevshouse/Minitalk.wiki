```mermaid
---
config:
  look: handDrawn
  layout: elk
  theme: forest
---
flowchart TD
 subgraph Description["Description"]
    direction TB
        E1["Client: Sends bits using signals"]
        E2["Server: Receives bits and processes them"]
        E3["Server: Sends ACK signal back to client"]
        E4["Client: Waits for ACK before sending next bit"]
  end
    A["Client"] -- Send Bit SIGUSR1/SIGUSR2 --> B["Server"]
    B -- Process Bit --> C["Send ACK SIGUSR1"]
    C -- ACK Signal --> A
    A -- Wait for ACK --> D["g_ack_received"]
    D -- Set to 1 --> A
    A -- Send Next Bit --> B
    A --> E1 & E4
    B --> E2
    C --> E3



```