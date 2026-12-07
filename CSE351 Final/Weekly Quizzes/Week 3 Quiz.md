Question 1
Python threads are generally best suited for which type of tasks?
[ ] CPU-bound tasks (like complex calculations).
[ ] Tasks that must execute in a guaranteed order.
[ ] I/O-bound tasks (like network requests or disk access).
[ ] Tasks requiring intense graphical rendering.
 
Question 2
What is the primary impact of the Global Interpreter Lock (GIL) in CPython on CPU-bound tasks using threads?
[ ] It allows true parallel execution, significantly speeding up calculations.
[ ] It prevents true parallel execution on multiple cores, limiting speedup.
[ ] It automatically distributes CPU-bound work across all available cores.
[ ] It only affects I/O-bound tasks, not CPU-bound ones.
 
Question 3
What term describes bugs in multithreaded programs that seem to disappear or change when you try to observe them (e.g., using a debugger or print statements)?
[ ] Deadlocks
[ ] Heisenbugs
[ ] Deterministic errors
[ ] Race conditions
 
Question 4
Code is considered "thread-safe" if it:
[ ] Functions correctly and produces predictable results even when executed concurrently by multiple threads.
[ ] Avoids using any shared variables between threads.
[ ] Uses the Global Interpreter Lock (GIL) for all operations.
[ ] Runs significantly faster when multiple threads are used.
 
Question 5
What is identified as the most common source of thread safety problems?
[ ] Insufficient CPU cores available.
[ ] Shared mutable state (data that can be changed and accessed by multiple threads).
[ ] Performing only atomic operations.
[ ] Using too many threads in a thread pool.
 
Question 6
Which of the following events can trigger a context switch
[ ] A thread completing its execution normally.
[ ] A thread making a blocking system call (like waiting for I/O).
[ ] A thread allocating memory.
[ ] The program starting up initially.
 
Question 7
What information is typically saved as part of a thread's "context" during a context switch?
[ ] The contents of the entire main memory (RAM).
[ ] Only the thread's priority level.
[ ] The source code of the thread's function.
[ ] Program Counter (PC), CPU registers, and stack pointer.
 
Question 8
What is a potential negative consequence of excessive context switching, sometimes referred to as "thrashing"?
[ ] Improved performance due to better CPU utilization.
[ ] Degraded performance as the system spends more time switching than executing code.
[ ] Reduced memory usage by threads.
[ ] Elimination of the need for the GIL.
 
Question 9
What is a primary benefit of using a thread pool instead of creating new threads for every task?
[ ] It reduces the overhead of thread creation and destruction by reusing existing worker threads.
[ ] It bypasses the Global Interpreter Lock for CPU-bound tasks.
[ ] It eliminates the need for any synchronization primitives.
[ ] It guarantees that tasks will always execute in the order they are submitted.
 
Question 10
In the ThreadPoolExecutor Example, how are multiple download tasks submitted to the pool to run concurrently?
[ ] Using executor.submit() individually for each URL in a loop.
[ ] By calling download_page() sequentially within the with block.
[ ] By manually creating and starting a new threading.Thread for each URL inside the with block.
[ ] Using executor.map(download_page, urls), which maps the function to the iterable of URLs.
 
Question 11
Why did the CPU-bound factorial calculation example run significantly slower with the thread pool compared to the sequential version in CPython?
[ ] The overhead of thread management and context switching, combined with the GIL preventing parallel execution, outweighed any benefits.
[ ] The sequential version likely benefited from superior CPU caching effects.
[ ] The concurrent.futures module is inefficient for mathematical operations.
[ ] The math.factorial function is inherently single-threaded and cannot be sped up.
 
Question 12
What is the main danger of using shared memory directly for inter-thread communication without proper synchronization mechanisms like locks?
[ ] It is significantly slower than using Queues or other IPC mechanisms.
[ ] It consumes excessive amounts of RAM compared to other methods.
[ ] High potential for race conditions leading to corrupted data and unpredictable results.
[ ] It is not possible for threads within the same process to share memory in Python.
 
Question 13
What fundamental principle does the standard queue.Queue data structure follow for element retrieval?
[ ] Random Access by Index.
[ ] Last-In, First-Out (LIFO).
[ ] Highest Priority First (HPF).
[ ] First-In, First-Out (FIFO).
 
Question 14
What is a major advantage of using queue.Queue for inter-thread communication highlighted in the text?
[ ] It allows direct modification of items already present in the queue.
[ ] It is inherently thread-safe, handling internal locking automatically.
[ ] It provides significantly faster communication speeds than direct shared memory access.
[ ] It never blocks threads, even when the queue is temporarily empty or full.
 
Question 15
In the Queue examples, what is the purpose of the producer thread putting None into the queue?
[ ] To clear the queue of all previously added items.
[ ] To represent an error condition that occurred during the production process.
[ ] To instruct the consumer thread to pause its processing temporarily.
[ ] To act as a sentinel value, signaling to the consumer(s) that no more valid items will be produced.
 
Question 16
What does the internal counter of a counting semaphore typically represent?
[ ] The number of available "permits" or "slots" for accessing a shared resource.
[ ] The total number of threads currently blocked and waiting for the semaphore.
[ ] The number of times the semaphore has been successfully released.
[ ] The priority level assigned to the semaphore by the operating system.
 
Question 17
What is the key functional difference between a binary semaphore and a counting semaphore?
[ ] Only counting semaphores are compatible with Python's with statement for automatic acquire/release.
[ ] A binary semaphore's counter is limited to 0 and 1 (acting like a mutex/lock), while a counting semaphore's counter can be any non-negative integer.
[ ] Binary semaphores are intended for inter-process communication, whereas counting semaphores are for inter-thread communication.
[ ] Binary semaphores are generally faster but offer less thread safety compared to counting semaphores.
 
Question 18
In the Semaphore example, using the "with semaphore:" statement provides a convenient way to:
[ ] Reset the semaphore's internal counter back to its initial value.
[ ] Only call the semaphore.acquire() method without needing a corresponding release().
[ ] Automatically call semaphore.acquire() before entering the block and semaphore.release() upon exiting the block (ensuring release even if errors occur).
[ ] Check the current value of the semaphore's counter without altering it or blocking.
 
Question 19
What is the main function of a threading.Barrier synchronization primitive?
[ ] To make a group of threads wait until all participating threads have reached a specific synchronization point before any are allowed to proceed.
[ ] To efficiently queue tasks for execution by a pre-allocated pool of worker threads.
[ ] To provide exclusive access (mutual exclusion) to a critical section of code (similar to a lock).
[ ] To limit the number of threads that can simultaneously access a pool of resources (similar to a counting semaphore).
 
Question 20
What happens when a thread calls the barrier.wait() method on a threading.Barrier object?
[ ] It immediately returns a unique worker ID assigned by the barrier and continues execution without blocking.
[ ] The thread blocks until the specified number of 'parties' (threads) required by the barrier have all called wait().
[ ] It attempts to acquire an exclusive lock associated with the barrier, blocking if the lock is held.
[ ] It unconditionally decrements the barrier's internal counter tracking waiting threads.
