# Logic for Managing Inactive Clients

To effectively manage inactive clients in your server application, you can implement a mechanism that tracks the last time each client sent a signal. This will allow you to identify and reset entries for clients that have been inactive for a specified duration. Here’s a structured approach to achieve this:

1. Modify the Client Structure
   First, you need to add a timestamp or a counter to the t_client structure to track the last activity time. You can use a simple counter 
   that increments each time a signal is received, or you can use a time-based approach.

   Example Modification:

   ```c
   #include <time.h> // Include for time functions

   typedef struct s_client
   {
       int         pid;
       char        buffer[5];
       int         bit_count;
       int         byte_count;
       size_t      expected_bytes;
       time_t      last_active; // Timestamp of the last signal received
   } t_client;
   ```
2. Update Last Active Timestamp
   In your signal handler, update the last_active timestamp whenever a signal is received from a client. This will help you track when the             last communication occurred.

   Example Update in Signal Handler:

   ```c
   void handle_signal(int sig, siginfo_t *info, void *context)
   {
       (void)context;
       t_client *client = get_client(info->si_pid);
       if (!client) return;

       // Update last active time
       client->last_active = time(NULL); // Set current time as last active

       // Existing logic to handle the signal...
   }
   ```
3. Implement Cleanup Logic
   You can implement a periodic cleanup function that checks all clients and resets those that have been inactive for a specified duration.    This function can be called at regular intervals (e.g., every few seconds) using a timer or within the main loop.

   Example Cleanup Function:

   ```c
   #define INACTIVITY_TIMEOUT 10 // Time in seconds before a client is considered inactive

   void cleanup_inactive_clients(void)
   {
       time_t current_time = time(NULL);
       for (int i = 0; i < MAX_CLIENTS; i++)
       {
           if (g_clients[i].pid != 0) // Check if the client is active
           {
               // Check if the client has been inactive for too long
               if (difftime(current_time, g_clients[i].last_active) > INACTIVITY_TIMEOUT)
               {
                   // Reset the client entry
                   ft_memset(&g_clients[i], 0, sizeof(t_client));
               }
           }
       }
   }
   ```
4. Call the Cleanup Function
   You can call the cleanup_inactive_clients function periodically in your main loop or set it up with a timer signal.

   Example in Main Loop:

   ```c

   int main(void) {
       // Setup signal handlers...
   
       while (1)
       {
           pause(); // Wait for signals
           cleanup_inactive_clients(); // Check for inactive clients
       }
       return (0);
   }
   ```
### Conclusion
By implementing this logic, you can effectively manage inactive clients in your server application. The key steps involve:

* Modifying the client structure to include a timestamp for the last activity.
* Updating this timestamp whenever a signal is received.
* Implementing a cleanup function that resets client entries based on inactivity.
* Periodically calling the cleanup function to maintain the integrity of your client management system.
This approach will help ensure that your server can handle new clients even when the g_clients array is full, thus improving the overall robustness of your application.