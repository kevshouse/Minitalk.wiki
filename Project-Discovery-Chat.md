**You**

_I am working on the School 42 minitalk project. Please give me sound guidance in creating this project in a managable way. I want my project to be modular with a straight forward approach._

**BLACKBOXAI**


_Thinking..._
_Okay, let's tackle this Minitalk project. The user wants a modular and straightforward approach, so I need to break it down into manageable parts._

_First, understanding the requirements: the project involves a client and server that communicate using only SIGUSR1 and SIGUSR2 signals. The server must print its PID on startup, and the client sends a string to the server using that PID. The communication must be efficient, with no delays, and handle multiple clients sequentially._

_I should start by outlining the main components. The server needs to listen for signals, decode them into characters, and print the received string. The client needs to send each bit of the message as a signal. Since signals can't carry data directly, we'll use the signals to represent bits (0 and 1), probably SIGUSR1 for 0 and SIGUSR2 for 1, or vice versa._

_Modularity is key. Let's separate the code into different modules. For the server, handling signals, setting up signal handlers, and processing incoming bits. For the client, breaking down the string into bits and sending signals accordingly. Using global variables might be necessary here, but the project allows one per program, so I need to justify that. The server could have a global variable to accumulate the received bits and another for the current character being built. Wait, but the project says one global variable per program. Hmm, maybe structure the server's global as a struct that holds both the current character and the bit count. Similarly for the client if needed._

_Error handling is crucial. The server must not crash, so signal handlers need to be set up properly. The client should check arguments, ensure the PID is valid, and handle errors like invalid PID or failed signals. Also, memory leaks are a no-go, so any malloc'd memory must be freed, but since we're dealing with signals, maybe dynamic allocation isn't needed much except perhaps in the server for storing the string, but the server can print each character as it's received, so maybe just build the string character by character and print when a null terminator is received._

_For the server, when a signal is received, it appends a 0 or 1 to the current character. After 8 bits, it checks if it's a null terminator, then prints the accumulated string. The server needs to reset after each character and after the full string is received. The client sends each bit by sending the appropriate signal, waiting for a bit of time between signals to allow the server to process. But the problem is that sending signals too quickly might cause them to be lost since Linux doesn't queue signals of the same type. So the client needs to wait for an acknowledgment from the server after each bit. Wait, but the bonus part mentions the server acknowledging each message. In the mandatory part, maybe the client just sends all bits without waiting, but that could lead to lost signals. Oh, the note says Linux doesn't queue signals, so if multiple SIGUSR1 are sent before the server handles them, some might be lost. So the client must wait for the server to process each signal before sending the next. But how? The mandatory part doesn't include acknowledgments, so maybe the client uses a delay between each signal. But the user mentioned that the server must display the string without delay, and if 100 characters take a second, it's too slow. So each character is 8 bits, 100 characters are 800 bits. If each bit takes 1ms, that's 0.8 seconds, which is acceptable. So maybe the client sends a bit, waits a short time (usleep), then sends the next. But without acknowledgment, there's a risk of signal loss. This is a problem. Wait, the bonus part adds acknowledgments, but mandatory doesn't. So in the mandatory part, how to handle signal loss? Maybe the server's signal handler is fast enough to process each bit before the next arrives. But if the client sends too quickly, signals could be lost. So perhaps the client must pace the signals with usleep, but finding the right delay is tricky. Alternatively, using sigaction with SA_NODEFER or SA_RESTART flags? Not sure. This is a potential issue. The user needs to ensure that the client sends bits at a pace the server can handle, perhaps using a small usleep between each signal. Testing will be important here._

***

## Modular Approach
**For modular code,** separate the client and server into different files. The server can have a signal handler that accumulates bits, builds characters, and prints when done. The client can have functions to convert the string to bits and send each bit as a signal. Using helper functions for sending bits, setting up signal handlers, etc., will make the code modular.

The **Makefile** should compile both client and server executables. 
* Using libft is allowed, so if the user has a printf implementation, they can use it for printing.
* The server's PID is obtained via getpid(), and the client takes the server's PID as an argument.

**Testing is crucial**. 
* The user should create test cases to send various strings, including edge cases like empty strings, special characters, and long messages. * Also, testing with multiple clients sending messages one after another to ensure the server handles them sequentially without restarting.

**In summary,** the steps are:
1. set up the server to listen for signals and decode them into characters, 
1. set up the client to send each bit as a signal, 
1. handle errors and edge cases, 
1. ensure no memory leaks, and test thoroughly. 

Keeping the code modular with separate functions for different tasks will make it manageable.

## Minitalk Project Guidance: Modular & Straightforward Approach

### 1. Project Structure
* Separate Client & Server Code
* Create client.c and server.c as standalone programs.
* Use client.h and server.h for shared definitions (e.g., signal macros, structs).
**Helper Functions**
* Modularize signal handling, bit manipulation, and error checking into separate files (e.g., utils.c).
### 2. Core Logic Breakdown
* Server
  * Initialization
  * Print PID using getpid().
  * Set up signal handlers with sigaction for SIGUSR1 (bit 0) and SIGUSR2 (bit 1).
* Signal Handling
  * Use a static variable to accumulate bits (8 bits = 1 character).
  * Print the character when all 8 bits are received.
  * Reset after receiving a NULL terminator.
* Global Variable Justification
  * Use one global variable (e.g., t_server_data) to track received bits and client PID if needed.
* Client
  * Argument Validation
  * Check for valid PID and non-empty string.
  * Bit Sending
  * Convert each character to 8 bits (LSB-first or MSB-first; pick one consistently).
  * Send SIGUSR1 for 0 and SIGUSR2 for 1 using kill(pid, signal).
  * Add small delays (usleep(100)) between signals to prevent signal loss (Linux doesn’t queue signals!).
### 3. Error Handling
* Mandatory Checks
  * Invalid PID, failed kill() calls, and unexpected signal interruptions.
  * Use ft_printf (from libft) for error messages.
* Memory Management
  * No dynamic allocation needed for the mandatory part. If used, ensure free() is called.
### 4. Signal Flow Optimization
* Minimize Delays
* Avoid sleep(); use usleep() with minimal intervals (e.g., 100-200µs) for pacing.
* Acknowledge Signals (Bonus)
* Implement server-to-client ACK signals (e.g., send SIGUSR1 after each byte).
### 5. Makefile & Libft Integration
* Makefile Rules
  * Compile client and server separately.
  * Include all, clean, fclean, re rules.
  * Example:
```
makefile

CLIENT = client
SERVER = server
LIBFT = libft/libft.a

all: $(CLIENT) $(SERVER)

$(CLIENT): client.c $(LIBFT)
  cc $(FLAGS) $< -o $@

$(SERVER): server.c $(LIBFT)
  cc $(FLAGS) $< -o $@
```
* Libft Usage
  * Place libft in a subdirectory and link it in your Makefile.
### 6. Testing Strategy
* Basic Tests
  * Send empty strings, special characters, and multi-line text.
  * Measure speed: 100 characters should take < 1 second.
* Multiple Clients
  * Use shell scripts to simulate concurrent clients (e.g., ./client PID1 "A" & ./client PID2 "B").
* Signal Loss Debugging
  * Add debug logs (e.g., ft_printf("Received bit %d\n", bit) in the server).
### 7. Bonus Tips
* Unicode Support
  * Extend bit processing to handle UTF-8 (multi-byte characters).
  * ACK Signals
    * Have the client wait for a server ACK before sending the next bit.
### 8. Recommended Workflow
* Implement the server’s PID printing and signal setup.
* Build the client’s bit-sending logic.
* Add string reconstruction on the server.
* Test with simple messages, then edge cases.
* Optimize speed and handle signal loss issues.
* Refactor into modular files and finalize error handling.

***

**_By following this structure, you’ll ensure a clean, maintainable codebase that meets all mandatory requirements and is primed for bonus features._**