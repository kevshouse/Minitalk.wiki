_Hi Blackox, please assume the role and skills of a creative C code tutor and experienced code analyst. I have uploaded my School 42 Minitalk project and the School's project PDF. My code works to some degree, it probably has many issues, code smells, overly long and complex functions, and sub-optimal control-structures. Please walk me through the process of refactoring and designing tests for the various modules that we will identify._


1. Initial Code Assessment
Objective: Identify core issues before refactoring
Key Focus Areas:
Signal handling reliability (SIGUSR1/SIGUSR2 race conditions)
Bitwise transmission logic efficiency
Memory management (leaks in client/server)
Error handling completeness (PID validation, kill() failures)
Code structure (function length, global variable usage justification)
2. Modularization Strategy
A. Signal Module

```c

// Proposed functions  
void    setup_signal_handlers(struct sigaction *sa, void (*handler)(int));  
void    send_bit(pid_t pid, char bit);  
void    await_confirmation(void);  
```
Why: Isolate signal logic to prevent race conditions and simplify debugging
B. Bitwise Communication Module

```c

// Proposed functions  
void    encode_char_to_bits(char c, pid_t pid);  
char    decode_bits_to_char(int *received_bits);  
void    reset_bit_counter(void);  
```
Why: Separate data encoding/decoding from transmission logic
C. Error Handling Module

```c

// Proposed functions  
void    validate_pid(pid_t pid);  
void    check_kill_error(pid_t pid);  
void    fatal_error(const char *msg); 
``` 
Why: Centralize error checks and improve error messaging
3. Critical Refactoring Targets
Priority 1: Signal Race Conditions

Problem: Non-atomic signal handling causing lost bits
Solution:
```c

void    sigaction_config(struct sigaction *sa) {  
  sigemptyset(&sa->sa_mask);  
  sigaddset(&sa->sa_mask, SIGUSR1);  // Block other signals during handling  
  sigaddset(&sa->sa_mask, SIGUSR2);  
  sa->sa_flags = SA_SIGINFO | SA_NODEFER;  
}  
```
Priority 2: Memory Efficiency

Problem: Malloc/free mismatches in message buffering
Solution:
```c

// Server-side circular buffer  
#define BUF_SIZE 1024  
static char    g_buffer[BUF_SIZE];  
static int     g_buf_pos = 0;  

void    buffer_char(char c) {  
  if (g_buf_pos >= BUF_SIZE - 1) flush_buffer();  
  g_buffer[g_buf_pos++] = c;  
}  
```
4. Test Design Framework
A. Unit Tests (Use Criterion/Catch2)

```c

// Signal transmission test  
CR_TEST(bit_transmission_accuracy) {  
  pid_t test_pid = getpid();  
  send_bit(test_pid, 1);  
  send_bit(test_pid, 0);  
  // Verify received bits match sent sequence  
}  
```
B. Integration Tests

```bash

# Test script example  
for i in {1..100}; do  
  ./client $SERVER_PID "Test ${i}" &  
done  
# Verify server output matches all 100 messages  
```
C. Stress Tests

```c

// Client-side massive message test  
void    send_10mb_file(pid_t pid) {  
  char *big_data = malloc(10 * 1024 * 1024);  
  // Fill with pattern  
  send_message(pid, big_data);  
}  
```
5. Performance Optimization
* Current Issue: 100 chars/1s = 10ms per char (Too slow!)
  * Optimization Plan:
    * Replace usleep() with signal-driven timing
    * Implement bit-batching (send 2-4 bits per signal using signal queues)
    * Use sigqueue() instead of kill() for payload attachment (Bonus-compatible)
6. Code Smell Elimination
    * Smell 1: Long signal handler functions

Fix:
```c

void    sig_handler(int sig) {  
  static int    bit_count = 0;  
  static char   received_char = 0;  

  received_char |= (sig == SIGUSR1) << bit_count++;  
  if (bit_count == 8) {  
    buffer_char(received_char);  
    reset_reception(&bit_count, &received_char);  
  }  
}  
    * Smell 2: Global variables without access control
```
Fix:
```c

// server.c  
static volatile sig_atomic_t g_received_bit = 0;  

int     get_received_bit(void) {  
  return (g_received_bit);  
}  

void    set_received_bit(int value) {  
  g_received_bit = value;  
}  
```
7. Action Plan
* Implement Modularization (2-4 hours)
* Write Unit Tests (1-2 hours)
* Profile Performance (valgrind --tool=callgrind)
* Iterative Refactoring (3-5 cycles)
* Final Stress Testing (1 hour)
Debugging Tip:

```bash

# Use signal debugger  
strace -e trace=signal -p <server_pid>  
```