## a detailed explanation of the functions in both the server's and the client's files.

### Server's main.c Functions
#### 1. main()
Purpose: This is the entry point of the server application.
Functionality:
It initializes a sigaction structure to set up signal handlers for SIGUSR1 and SIGUSR2.
It uses sigemptyset to initialize the signal mask to an empty set.
The sigaction function is called twice to register the sig_handler function for both SIGUSR1 and SIGUSR2.
The server prints its process ID (PID) to the standard output using ft_putpid(getpid()).
It enters an infinite loop with pause(), which suspends the process until a signal is received.
Code Snippet:
```c

int	main(void)
{
	struct sigaction	sa;

	sigemptyset(&sa.sa_mask);
	sa.sa_sigaction = sig_handler;
	sa.sa_flags = SA_SIGINFO | SA_NODEFER;
	if (sigaction(SIGUSR1, &sa, NULL) < 0)
	{
		write(STDERR_FILENO, "Error: SIGUSR1 setup failed\n", 28);
		exit(EXIT_FAILURE);
	}
	if (sigaction(SIGUSR2, &sa, NULL) < 0)
	{
		write(STDERR_FILENO, "Error: SIGUSR2 setup failed\n", 28);
		exit(EXIT_FAILURE);
	}
	write(1, "Server PID: ", 12);
	ft_putpid(getpid());
	write(1, "\n", 1);
	while (1)
		pause();
	return (0);
}
```
#### Server's sig_handler.c Functions
1. sig_handler(int sig, siginfo_t *info, void *context)
Purpose: This function is called whenever the server receives a signal (SIGUSR1 or SIGUSR2).
Functionality:
It uses static variables to keep track of the client's process ID (client_pid), the current bit count (bit_count), and the character being built (c).
When a signal is received, it checks if it's from the same client by comparing client_pid with info->si_pid.
It then determines the bit value based on the signal received (SIGUSR1 for 0, SIGUSR2 for 1) and shifts it into the correct position in the character c.
Once 8 bits are received (bit_count reaches 8), it writes the character to standard output using write(1, &c, 1). If the character is a null terminator ('\0'), it writes a newline instead.
After processing, it sends an acknowledgment signal back to the client using kill(client_pid, MY_SIG_BIT0).
Code Snippet:
```c

void	sig_handler(int sig, siginfo_t *info, void *context)
{
	static pid_t	client_pid = 0;
	static int		bit_count = 0;
	static char		c = 0;

	(void)context;
	if (client_pid == 0)
		client_pid = info->si_pid;
	if (client_pid != info->si_pid)
		return;
	c |= (sig == MY_SIG_BIT1) << (7 - bit_count);
	bit_count++;
	if (bit_count == 8)
	{
		if (c)
			write(1, &c, 1);
		else
			write(1, "\n", 1);
		bit_count = 0;
		c = 0;
	}
	usleep(50);
	kill(client_pid, MY_SIG_BIT0);
}
```
#### Client's main.c Functions
1. main(int argc, char *argv[])
Purpose: This is the entry point of the client application.
Functionality:
It checks if the correct number of command-line arguments is provided (server PID and message to send).
It converts the server PID from a string to an integer using ft_atoi.
It sets up a signal handler for SIGUSR1 to receive acknowledgments from the server.
It iterates over each character in the message and calls tx_char to send each character.
After sending all characters, it sends a null terminator ('\0') to indicate the end of the message.
Code Snippet:
```c

int	main(int argc, char *argv[])
{
	int					server_pid;
	struct sigaction	sa;
	int					i;

	if (argc != 3)
	{
		write(2, "Usage: ", 7);
		write(2, argv[0], ft_strlen(argv[0]));
		write(2, " <server_pid> <string_to_send>\n", 31);
		return (1);
	}
	server_pid = ft_atoi(argv[1]);
	sa.sa_handler = ack_handler;
	sigemptyset(&sa.sa_mask);
	sa.sa_flags = 0;
	sigaction(SIGUSR1, &sa, NULL);
	i = 0;
	while (argv[2][i] != '\0')
	{
		tx_char(server_pid, argv[2][i]);
		i++;
	}
	tx_char(server_pid, '\0');
	return (0);
}
```
#### Client's bit_tx.c Functions
1. tx_bit(int server_pid, int bit)
Purpose: Sends a single bit to the server using signals.
Functionality:
It sets the global variable g_ack_received to 0, indicating that an acknowledgment has not yet been received.
It calls send_signal(server_pid, bit) to send the appropriate signal (SIGUSR1 for 0, SIGUSR2 for 1).
It then calls wait_for_ack() to block until an acknowledgment signal is received from the server.
Code Snippet:
```c

void	tx_bit(int server_pid, int bit)
{
	g_ack_received = 0;
	send_signal(server_pid, bit);
	wait_for_ack();
}
```
#### 2. ack_handler(int sig)
Purpose: Signal handler for acknowledgment signals.
Functionality:
This function is called when the client receives an acknowledgment signal (SIGUSR1).
It sets the global variable g_ack_received to 1, indicating that the acknowledgment has been received.
Code Snippet:
```c

void	ack_handler(int sig)
{
	(void)sig;
	g_ack_received = 1;
}
```
#### 3. send_signal(int server_pid, int bit)
Purpose: Sends a signal to the server based on the bit value.
Functionality:
If the bit is 1, it sends SIGUSR2 to the server using the kill() function.
If the bit is 0, it sends SIGUSR1.
If the signal transmission fails, it writes an error message to standard error and exits the program.
Code Snippet:
```c

void	send_signal(int server_pid, int bit)
{
	if (bit)
	{
		if (kill(server_pid, SIGUSR2) < 0)
		{
			write(STDERR_FILENO, "Error: Sig transmission failed\n", 31);
			exit(EXIT_FAILURE);
		}
	}
	else
	{
		if (kill(server_pid, SIGUSR1) < 0)
		{
			write(STDERR_FILENO, "Error: Sig transmission failed\n", 31);
			exit(EXIT_FAILURE);
		}
	}
}
```
#### 4. wait_for_ack(void)
Purpose: Waits for an acknowledgment signal from the server.
Functionality:
It enters a loop that continuously checks the value of g_ack_received.
The loop sleeps for 100 microseconds (usleep(100)) until g_ack_received is set to 1 by the ack_handler.
Code Snippet:
```c

void	wait_for_ack(void)
{
	while (!g_ack_received)
	{
		usleep(100);
	}
}
```
### Summary
The server's main.c sets up signal handling and waits for incoming signals.
The server's sig_handler.c processes incoming signals to reconstruct and print messages.
The client's main.c parses input and sends messages by calling tx_char for each character.
The client's bit_tx.c handles the transmission of individual bits and waits for acknowledgments.
This project effectively demonstrates the use of Unix signals for inter-process communication, bit manipulation, and the implementation of a client-server architecture in C.


