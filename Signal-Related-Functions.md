For the Minitalk project, you’ll need to use these signal-related functions to implement the communication protocol. Here’s how they fit into your code and what functions you’ll need to write:

### **Key Functions & Their Roles**

| Function        | Purpose                                                                 | Where to Use                                                                 |
|-----------------|-------------------------------------------------------------------------|------------------------------------------------------------------------------|
| `sigaction`     | Define custom signal handlers with advanced control (replaces `signal`). | Server/client to handle incoming `SIGUSR1`/`SIGUSR2` signals.               |
| `sigemptyset`   | Initialize an empty signal set (exclude all signals).                   | Server/client setup to clear blocked signals before adding specific ones.    |
| `sigaddset`     | Add a signal (e.g., `SIGUSR1`) to a signal set.                        | Used with `sigaction` to block signals during handler execution.             |
| `kill`          | Send a signal to a process (e.g., client → server).                     | Client uses this to transmit bits (`SIGUSR1`/`SIGUSR2`) to the server PID.  |
| `getpid`        | Retrieve the current process’s PID.                                    | Server prints its PID for the client to use.                                 |
| `pause`/`sigsuspend` | Block execution until a signal is received (waits for ACKs).          | Client-side to synchronize bit transmission with server ACKs.               |




Functions You Need to Write
1. Server-Side Functions
setup_signal_handlers
Use sigaction to register handlers for SIGUSR1 and SIGUSR2.
Example:

```c

struct sigaction sa;
sa.sa_flags = SA_SIGINFO; // Use SA_SIGINFO for advanced handling
sa.sa_sigaction = &handle_signal; // Your custom handler
sigemptyset(&sa.sa_mask);
sigaddset(&sa.sa_mask, SIGUSR1); // Block SIGUSR1 during handler execution
sigaction(SIGUSR1, &sa, NULL);
sigaction(SIGUSR2, &sa, NULL);
```
handle_signal (Signal Handler)
Decode incoming signals (SIGUSR1 = 0, SIGUSR2 = 1) and reconstruct the message.
Example:

```c

void handle_signal(int sig, siginfo_t *info, void *context) {
    (void)context;
    static char c = 0;
    static int bit_index = 0;

    // Decode signal to bit (0 or 1)
    if (sig == SIGUSR1)
        c |= (0 << bit_index); // SIGUSR1 = 0
    else if (sig == SIGUSR2)
        c |= (1 << bit_index); // SIGUSR2 = 1

    bit_index++;
    if (bit_index == 8) {
        write(1, &c, 1); // Print the character
        c = 0;
        bit_index = 0;
    }

    // Send ACK back to client
    kill(info->si_pid, SIGUSR1);
}
```
2. Client-Side Functions
send_bit
Use kill to send SIGUSR1 or SIGUSR2 based on the bit value.
Example:

```c

void send_bit(int pid, int bit) {
    if (bit == 0)
        kill(pid, SIGUSR1);
    else
        kill(pid, SIGUSR2);

    // Wait for ACK (blocking)
    pause(); // Or use sigsuspend() for safer blocking
}
```
send_message
Convert a string to binary bits and send them sequentially.
Example:

```c

void send_message(int pid, char *str) {
    int i = 0;
    while (str[i]) {
        char c = str[i];
        for (int bit = 0; bit < 8; bit++) {
            int current_bit = (c >> bit) & 1; // LSB-first
            send_bit(pid, current_bit);
        }
        i++;
    }
    // Send null terminator
    for (int bit = 0; bit < 8; bit++)
        send_bit(pid, 0);
}
```
Critical Implementation Notes
Signal Masking:
Use sigemptyset and sigaddset to block unwanted signals during critical sections (e.g., while handling a signal).

ACK System:

Server sends SIGUSR1 back to the client as an acknowledgment.

Client uses pause() or sigsuspend() to wait for ACKs (prevents signal race conditions).

Bit Order:
Decide whether to send bits LSB-first or MSB-first (ensure client and server agree!).

PID Handling:
Server prints its PID using getpid():

```c

printf("Server PID: %d\n", getpid());
```
Testing Tips
Test edge cases: empty strings, special characters, multi-byte UTF-8.

Use usleep sparingly (if at all) to avoid slowing down the client.

Debug with printf (but never in signal handlers—use global flags instead).

By structuring your code around these functions and system calls, you’ll meet the project requirements while ensuring reliable signal-based communication. Let me know if you need code snippets for specific parts! 💡