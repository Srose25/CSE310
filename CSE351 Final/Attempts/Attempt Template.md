#Final Assesment Attempt Template
## Section 1


### **Question 1**

According to the course overview, which of the following is NOT listed as a main learning objective for successful graduates?
 - [ ] List and explain the main concepts of parallelism and concurrency.
 - [ ] Design threaded code that takes advantage of multicore processors.
 - [ ] Enhance code to take advantage of multiple functional units.
 - [ ] Master advanced C# memory management techniques.


### **Question 2**

What specific version of Python is highly recommended for use in this course according to the reading?
 - [ ] Any version of Anaconda Python
 - [ ] Python 2.7.x
 - [ ] The latest version of Python.
 - [ ] Python 3.6 or higher


### **Question 3**

What is the fundamental difference between parallelism and concurrency as defined in the text?
 - [ ] Concurrency requires multiple cores, while parallelism does not.
 - [ ] Parallelism involves tasks literally executing at the same time, while concurrency involves tasks making progress in overlapping time periods.
 - [ ] Parallelism is only used for I/O-bound tasks, while concurrency is for CPU-bound tasks.
 - [ ] Concurrency improves speedup, while parallelism improves throughput.


### **Question 4**

Which concept, parallelism or concurrency, strictly requires multiple processing units (e.g., multiple cores) to be achieved?
 - [ ] Parallelism
 - [ ] Both require multiple processing units equally.
 - [ ] Concurrency
 - [ ] Neither strictly requires multiple processing units.


### **Question 5**

Applying the same image filter to different blocks of a large image simultaneously is an example of which type of parallelism?
 - [ ] Data Parallelism
 - [ ] Sequential Processing
 - [ ] Task Parallelism
 - [ ] Pipeline Parallelism


### **Question 6**

Which characteristic best describes fine-grained parallelism according to the reading?
 - [ ] Lower communication overhead compared to coarse-grained parallelism.
 - [ ] Suitable for loosely coupled systems like distributed computing.
 - [ ] Large tasks executing concurrently with infrequent communication.
 - [ ] Small tasks executing concurrently with frequent communication and synchronization.


### **Question 7**

How is "Speedup" defined in the context of parallel performance?
 - [ ] The total number of tasks completed per unit of time.
 - [ ] The ratio of sequential execution time to parallel execution time (Ts / Tp).
 - [ ] The proportion of the program that cannot be parallelized.
 - [ ] The execution time of the parallel program multiplied by the number of processors.


### **Question 8**

What is the main implication of Amdahl's Law regarding parallel computing?
 - [ ] The inherently sequential portion of a program limits the maximum achievable speedup.
 - [ ] Parallelism only benefits I/O-bound tasks.
 - [ ] Superlinear speedup is impossible to achieve in practice.
 - [ ] Speedup increases linearly with the number of processors indefinitely.


### **Question 9**

What does the phrase "The Free Lunch is Over" signify in the context of computing performance?
 - [ ] Single-core processors are becoming more powerful than multi-core processors.
 - [ ] Software developers must now pay for parallel processing libraries.
 - [ ] Moore's Law has completely stopped.
 - [ ] Clock speeds are no longer increasing significantly, requiring software to be explicitly parallelized for performance gains on multi-core processors.


### **Question 10**

What is the primary effect of the Global Interpreter Lock (GIL) in CPython?
 - [ ] It simplifies memory management but prevents true parallelism for CPU-bound tasks using the threading module.
 - [ ] It automatically parallelizes all Python code without programmer intervention.
 - [ ] It only affects the multiprocessing module, not the threading module.
 - [ ] It allows multiple threads to execute Python bytecode truly in parallel on multiple cores.


### **Question 11**

Based on the implications of the GIL, when is using Python's multiprocessing module generally preferred over the threading module?
 - [ ] When minimizing resource overhead for task creation is the top priority.
 - [ ] For I/O-bound tasks that require shared memory for easy communication.
 - [ ] When integrating with C extensions that are not thread-safe.
 - [ ] For CPU-bound tasks where true parallelism on multiple cores is needed to improve performance.


### **Question 12**

Which of the following tasks is most likely to be CPU-bound?
 - [ ] Performing complex mathematical calculations for a physics simulation.
 - [ ] Reading configuration settings from a small disk file.
 - [ ] Downloading a large file over the network.
 - [ ] Waiting for user input from the keyboard.


### **Question 13**

What is a key characteristic of threads created within the same process, as described in the text?
 - [ ] They share the same memory space and resources like global variables.
 - [ ] They bypass the Global Interpreter Lock entirely.
 - [ ] They are heavier and have more overhead than processes.
 - [ ] They operate in completely separate memory spaces.


### **Question 14**

What is a "critical section" in the context of concurrent programming?
 - [ ] An error condition that causes the program to terminate immediately.
 - [ ] A thread that has the highest priority.
 - [ ] A segment of code where a shared resource is accessed, requiring exclusive access to prevent race conditions.
 - [ ] The part of the program responsible for creating threads.


### **Question 15**

What is the primary purpose of using a threading.Lock in Python?
 - [ ] To allow multiple threads to access shared data simultaneously without conflict.
 - [ ] To automatically detect and resolve deadlocks between threads.
 - [ ] To speed up the execution of I/O-bound tasks.
 - [ ] To ensure only one thread can execute a specific block of code (critical section) at a time, preventing race conditions.


### **Question 16**

Besides lists and dictionaries, what other fundamental Python concept is explicitly mentioned in Section 1.1 as important to review for this course?
 - [ ] Decorators
 - [ ] Generators
 - [ ] Python Classes (OOP)
 - [ ] Asynchronous Programming (asyncio)


### **Question 17**

When creating a thread using a class that inherits from threading.Thread, how should the thread's main logic execution be initiated according to the text?
 - [ ] By calling the join() method immediately after creating the thread object.
 - [ ] By directly calling the run() method from the main thread.
 - [ ] By using the threading.execute(my_thread_object) function.
 - [ ] By calling the start() method, which internally calls the run() method in a new thread.


### **Question 18**

Which function within the threading module is specifically designed to schedule a target function to be executed once after a specific delay (in seconds) has passed?
 - [ ] threading.Timer(delay, target_function)
 - [ ] threading.schedule(delay, target_function)
 - [ ] time.sleep(...) followed by the function call
 - [ ] threading.Thread(target=..., delay=...)


### **Question 19**

According to the described thread lifecycle, what state is a thread in after its start() method has been called but before the operating system scheduler has actually allocated CPU time for it to execute?
 - [ ] Blocked
 - [ ] Running
 - [ ] Runnable (or Ready)
 - [ ] New


### **Question 20**

What term describes the specific situation where two or more threads are blocked forever, each waiting for a lock or resource that is held by another thread in the same waiting group?
 - [ ] Livelock
 - [ ] Race Condition
 - [ ] Deadlock
 - [ ] Critical Section violation


## Section 2


### **Question 21**

Python threads are generally best suited for which type of tasks?
 - [ ] CPU-bound tasks (like complex calculations).
 - [ ] Tasks that must execute in a guaranteed order.
 - [ ] I/O-bound tasks (like network requests or disk access).
 - [ ] Tasks requiring intense graphical rendering.


### **Question 22**

What is the primary impact of the Global Interpreter Lock (GIL) in CPython on CPU-bound tasks using threads?
 - [ ] It allows true parallel execution, significantly speeding up calculations.
 - [ ] It prevents true parallel execution on multiple cores, limiting speedup.
 - [ ] It automatically distributes CPU-bound work across all available cores.
 - [ ] It only affects I/O-bound tasks, not CPU-bound ones.


### **Question 23**

What term describes bugs in multithreaded programs that seem to disappear or change when you try to observe them (e.g., using a debugger or print statements)?
 - [ ] Deadlocks
 - [ ] Heisenbugs
 - [ ] Deterministic errors
 - [ ] Race conditions


### **Question 24**

Code is considered "thread-safe" if it:
 - [ ] Functions correctly and produces predictable results even when executed concurrently by multiple threads.
 - [ ] Avoids using any shared variables between threads.
 - [ ] Uses the Global Interpreter Lock (GIL) for all operations.
 - [ ] Runs significantly faster when multiple threads are used.


### **Question 25**

What is identified as the most common source of thread safety problems?
 - [ ] Insufficient CPU cores available.
 - [ ] Shared mutable state (data that can be changed and accessed by multiple threads).
 - [ ] Performing only atomic operations.
 - [ ] Using too many threads in a thread pool.


### **Question 26**

Which of the following events can trigger a context switch
 - [ ] A thread completing its execution normally.
 - [ ] A thread making a blocking system call (like waiting for I/O).
 - [ ] A thread allocating memory.
 - [ ] The program starting up initially.


### **Question 27**

What information is typically saved as part of a thread's "context" during a context switch?
 - [ ] The contents of the entire main memory (RAM).
 - [ ] Only the thread's priority level.
 - [ ] The source code of the thread's function.
 - [ ] Program Counter (PC), CPU registers, and stack pointer.


### **Question 28**

What is a potential negative consequence of excessive context switching, sometimes referred to as "thrashing"?
 - [ ] Improved performance due to better CPU utilization.
 - [ ] Degraded performance as the system spends more time switching than executing code.
 - [ ] Reduced memory usage by threads.
 - [ ] Elimination of the need for the GIL.


### **Question 29**

What is a primary benefit of using a thread pool instead of creating new threads for every task?
 - [ ] It reduces the overhead of thread creation and destruction by reusing existing worker threads.
 - [ ] It bypasses the Global Interpreter Lock for CPU-bound tasks.
 - [ ] It eliminates the need for any synchronization primitives.
 - [ ] It guarantees that tasks will always execute in the order they are submitted.


### **Question 30**

In the ThreadPoolExecutor Example, how are multiple download tasks submitted to the pool to run concurrently?
 - [ ] Using executor.submit() individually for each URL in a loop.
 - [ ] By calling download_page() sequentially within the with block.
 - [ ] By manually creating and starting a new threading.Thread for each URL inside the with block.
 - [ ] Using executor.map(download_page, urls), which maps the function to the iterable of URLs.


### **Question 31**

Why did the CPU-bound factorial calculation example run significantly slower with the thread pool compared to the sequential version in CPython?
 - [ ] The overhead of thread management and context switching, combined with the GIL preventing parallel execution, outweighed any benefits.
 - [ ] The sequential version likely benefited from superior CPU caching effects.
 - [ ] The concurrent.futures module is inefficient for mathematical operations.
 - [ ] The math.factorial function is inherently single-threaded and cannot be sped up.


### **Question 32**

What is the main danger of using shared memory directly for inter-thread communication without proper synchronization mechanisms like locks?
 - [ ] It is significantly slower than using Queues or other IPC mechanisms.
 - [ ] It consumes excessive amounts of RAM compared to other methods.
 - [ ] High potential for race conditions leading to corrupted data and unpredictable results.
 - [ ] It is not possible for threads within the same process to share memory in Python.


### **Question 33**

What fundamental principle does the standard queue.Queue data structure follow for element retrieval?
 - [ ] Random Access by Index.
 - [ ] Last-In, First-Out (LIFO).
 - [ ] Highest Priority First (HPF).
 - [ ] First-In, First-Out (FIFO).


### **Question 34**

What is a major advantage of using queue.Queue for inter-thread communication highlighted in the text?
 - [ ] It allows direct modification of items already present in the queue.
 - [ ] It is inherently thread-safe, handling internal locking automatically.
 - [ ] It provides significantly faster communication speeds than direct shared memory access.
 - [ ] It never blocks threads, even when the queue is temporarily empty or full.


### **Question 35**

In the Queue examples, what is the purpose of the producer thread putting None into the queue?
 - [ ] To clear the queue of all previously added items.
 - [ ] To represent an error condition that occurred during the production process.
 - [ ] To instruct the consumer thread to pause its processing temporarily.
 - [ ] To act as a sentinel value, signaling to the consumer(s) that no more valid items will be produced.


### **Question 36**

What does the internal counter of a counting semaphore typically represent?
 - [ ] The number of available "permits" or "slots" for accessing a shared resource.
 - [ ] The total number of threads currently blocked and waiting for the semaphore.
 - [ ] The number of times the semaphore has been successfully released.
 - [ ] The priority level assigned to the semaphore by the operating system.


### **Question 37**

What is the key functional difference between a binary semaphore and a counting semaphore?
 - [ ] Only counting semaphores are compatible with Python's with statement for automatic acquire/release.
 - [ ] A binary semaphore's counter is limited to 0 and 1 (acting like a mutex/lock), while a counting semaphore's counter can be any non-negative integer.
 - [ ] Binary semaphores are intended for inter-process communication, whereas counting semaphores are for inter-thread communication.
 - [ ] Binary semaphores are generally faster but offer less thread safety compared to counting semaphores.


### **Question 38**

In the Semaphore example, using the "with semaphore:" statement provides a convenient way to:
 - [ ] Reset the semaphore's internal counter back to its initial value.
 - [ ] Only call the semaphore.acquire() method without needing a corresponding release().
 - [ ] Automatically call semaphore.acquire() before entering the block and semaphore.release() upon exiting the block (ensuring release even if errors occur).
 - [ ] Check the current value of the semaphore's counter without altering it or blocking.


### **Question 39**

What is the main function of a threading.Barrier synchronization primitive?
 - [ ] To make a group of threads wait until all participating threads have reached a specific synchronization point before any are allowed to proceed.
 - [ ] To efficiently queue tasks for execution by a pre-allocated pool of worker threads.
 - [ ] To provide exclusive access (mutual exclusion) to a critical section of code (similar to a lock).
 - [ ] To limit the number of threads that can simultaneously access a pool of resources (similar to a counting semaphore).


## Section 3


### **Question 40**

What happens when a thread calls the barrier.wait() method on a threading.Barrier object?
 - [ ] It immediately returns a unique worker ID assigned by the barrier and continues execution without blocking.
 - [ ] The thread blocks until the specified number of 'parties' (threads) required by the barrier have all called wait().
 - [ ] It attempts to acquire an exclusive lock associated with the barrier, blocking if the lock is held.
 - [ ] It unconditionally decrements the barrier's internal counter tracking waiting threads.


### **Question 41**

What is a key characteristic of a process as defined in Section 5.1?
 - [ ] It shares memory directly with all other processes.
 - [ ] It is managed solely by the Python interpreter, not the OS.
 - [ ] It cannot access system resources like files.
 - [ ] It has its own private, isolated memory space.


### **Question 42**

How does memory usage differ fundamentally between processes and threads within the same application?
 - [ ] Threads have independent memory spaces, while processes share the same memory space.
 - [ ] Processes have independent memory spaces, while threads share the same memory space.
 - [ ] Both processes and threads always share the exact same memory space.
 - [ ] Neither processes nor threads can access main memory directly.


### **Question 43**

Which Python module provides the primary interface for creating and managing processes?
 - [ ] threading
 - [ ] os
 - [ ] subprocess
 - [ ] multiprocessing


### **Question 44**

What does the os.getpid() function return?
 - [ ] The Process ID (PID) of the parent process.
 - [ ] The priority level of the current process.
 - [ ] The unique Process ID (PID) of the currently executing process.
 - [ ] The total number of active processes on the system.


### **Question 45**

Why is Inter-Process Communication (IPC) necessary?
 - [ ] Because processes have separate, isolated memory spaces and cannot directly share variables.
 - [ ] Because threads within the same process need a way to communicate.
 - [ ] Because operating systems do not allow processes to run concurrently.
 - [ ] Because the Global Interpreter Lock prevents any data sharing.


### **Question 46**

What significant limitation of CPython's threading model can be overcome by using multiple processes?
 - [ ] The maximum number of threads allowed per process.
 - [ ] The Global Interpreter Lock (GIL), allowing true parallelism for CPU-bound tasks.
 - [ ] The need for synchronization primitives like Locks.
 - [ ] The ability to perform I/O operations efficiently.


### **Question 47**

What is mentioned as a challenge associated with using Inter-Process Communication (IPC)?
 - [ ] Data consistency is automatically guaranteed without synchronization.
 - [ ] It eliminates the possibility of deadlocks.
 - [ ] Higher overhead and complexity compared to inter-thread communication via shared memory.
 - [ ] It is generally faster than direct memory access within threads.


### **Question 48**

Which specific queue class from the reading is designed to be process-safe for communication between different processes?
 - [ ] queue.Queue
 - [ ] multiprocessing.SimpleQueue
 - [ ] multiprocessing.Queue
 - [ ] collections.deque


### **Question 49**

What does the mp.Pipe() function return when called?
 - [ ] A shared memory block accessible by both processes.
 - [ ] A process pool object.
 - [ ] A pair of connection objects representing the two ends of the pipe.
 - [ ] A single queue object shared between processes.


### **Question 50**

For which scenario is mp.Pipe() typically best suited according to the text?
 - [ ] Direct communication between two closely related processes (e.g., parent/child).
 - [ ] Broadcasting messages to all active processes.
 - [ ] Sharing large NumPy arrays efficiently.
 - [ ] Distributing tasks to a large pool of worker processes.


### **Question 51**

How does mp.Manager() facilitate safe sharing of objects like lists and dictionaries between processes?
 - [ ] By creating copies of the objects in each process's memory space.
 - [ ] By using a separate server process to manage the actual objects and providing proxies to worker processes.
 - [ ] By relying on the operating system's file system for sharing.
 - [ ] By pickling objects and sending them through an internal pipe.


### **Question 52**

What is the primary advantage of using multiprocessing.shared_memory (introduced in Python 3.8)?
 - [ ] It allows direct memory access without pickling, offering lower overhead, especially for large numerical data.
 - [ ] It automatically handles complex object serialization better than mp.Queue.
 - [ ] It provides built-in locking mechanisms superior to mp.Lock.
 - [ ] It works seamlessly across different machines on a network.


### **Question 53**

If shared_int = mp.Value('i', 10) creates a shared integer, how do you access or modify its underlying value?
 - [ ] By using index notation (e.g., shared_int[0] += 1).
 - [ ] By treating shared_int directly as an integer (e.g., shared_int += 1).
 - [ ] By calling a get() method (e.g., shared_int.get()).
 - [ ] By using the .value attribute (e.g., shared_int.value += 1).


### **Question 54**

What does the map() method of a multiprocessing.Pool achieve?
 - [ ] It creates a shared dictionary mapping keys to values across processes.
 - [ ] It asynchronously submits individual tasks to the pool without waiting for completion.
 - [ ] It maps memory regions between the parent and child processes.
 - [ ] It applies a given function to each item in an iterable, distributing the work among the pool's worker processes and collecting results.


### **Question 55**

What is the key difference in execution behavior between pool.map() and pool.apply_async()?
 - [ ] map() is synchronous (blocks until all results are ready), while apply_async() is asynchronous (returns immediately with a result object).
 - [ ] map() can only handle functions with one argument, while apply_async() handles multiple arguments via args=.
 - [ ] map() uses threads internally, while apply_async() uses processes when called on a mp.Pool.
 - [ ] map() requires a callback function for results, while apply_async() does not.


### **Question 56**

In the Pool Example (using apply_async without a callback), how are the results from the asynchronous tasks collected into the output list?
 - [ ] The apply_async function populates the list directly upon completion.
 - [ ] The results are automatically appended to a globally defined list.
 - [ ] By iterating through the list of result objects (results) and calling .get() on each object ([p.get() for p in results]).
 - [ ] The pool.join() method returns the list of results.


### **Question 57**

When using pool.apply_async with a callback function, what is the purpose of calling pool.close() followed by pool.join()?
 - [ ] To signal that no more tasks will be submitted and then wait for all submitted tasks in the pool to complete their execution.
 - [ ] To immediately terminate all worker processes in the pool without waiting for tasks.
 - [ ] To trigger the execution of the callback functions for any pending results.
 - [ ] To restart the worker processes in the pool with updated configurations.


### **Question 58**

What is stated as the most significant reason to choose processes over threads in Python, especially for performance-critical applications?
 - [ ] To simplify communication between concurrent tasks through easier shared memory access.
 - [ ] To guarantee a specific order of execution for concurrent operations.
 - [ ] To overcome the GIL limitation for CPU-bound tasks and achieve true parallelism across multiple cores.
 - [ ] To reduce overall memory consumption and minimize context switching overhead.


### **Question 59**

Compared to threads, what is a noted drawback or challenge when using processes?
 - [ ] Inability to effectively utilize multiple CPU cores for computation.
 - [ ] Generally less suitable for handling I/O-bound tasks efficiently.
 - [ ] Higher resource overhead (memory, context switching) and more complex Inter-Process Communication (IPC).
 - [ ] Lack of fault isolation, meaning a crash in one process often affects others.


## Section 4


### **Question 60**

Where must process-safe synchronization primitives like multiprocessing.Lock, multiprocessing.Semaphore, etc., be imported or created from to work correctly across process boundaries?
 - [ ] The built-in os module.
 - [ ] The standard queue module.
 - [ ] The multiprocessing module or a multiprocessing.Manager object.
 - [ ] The threading module (these are not process-safe).


### **Question 61**

What is "throughput" in the context of OS scheduling goals?
 - [ ] The time it takes for a process to produce its first response.
 - [ ] Ensuring all processes get exactly the same amount of CPU time.
 - [ ] Keeping the CPU busy as much as possible.
 - [ ] Completing as many processes/threads as possible per unit of time.


### **Question 62**

What is the "convoy effect" associated with First-Come, First-Served (FCFS) scheduling?
 - [ ] The scheduler requiring advance knowledge of future CPU burst durations.
 - [ ] Short processes getting stuck waiting behind long processes that arrived earlier.
 - [ ] Processes being executed in a completely random, unpredictable order.
 - [ ] Frequent context switching leading to reduced overall performance.


### **Question 63**

What is a major drawback of the Shortest-Job-First (SJF) scheduling algorithm?
 - [ ] It tends to maximize the average waiting time, especially for short processes.
 - [ ] It gives equal priority to all processes, regardless of their burst time.
 - [ ] It is exclusively a non-preemptive algorithm and cannot interrupt running processes.
 - [ ] It requires knowing the length of the next CPU burst, which is usually difficult to predict accurately.


### **Question 64**

The Round Robin (RR) scheduling algorithm assigns each process a small, fixed unit of CPU time known as a:
 - [ ] CPU burst prediction.
 - [ ] Priority number.
 - [ ] Process Control Block (PCB).
 - [ ] Time slice or quantum.


### **Question 65**

What potential problem is particularly associated with Priority Scheduling algorithms?
 - [ ] Starvation of low-priority processes if there's a continual supply of high-priority processes.
 - [ ] Unfair penalization of processes with short CPU bursts.
 - [ ] All processes eventually converging to the same medium priority level.
 - [ ] Excessive context switching compared to Round Robin.


### **Question 66**

What is the purpose of the "aging" technique sometimes used in priority scheduling?
 - [ ] To accurately measure the age (total lifetime) of each completed process.
 - [ ] To assign the highest priorities only to processes that have been running the longest.
 - [ ] To prevent starvation by gradually increasing the priority of processes that have been waiting for a long time.
 - [ ] To decrease the priority of processes as they consume more CPU time.


### **Question 67**

What key feature distinguishes Multilevel Feedback Queue scheduling from basic Multilevel Queue scheduling?
 - [ ] Each queue is restricted to using the First-Come, First-Served (FCFS) algorithm.
 - [ ] Processes can migrate between different queues based on their execution behavior (e.g., CPU usage, waiting time).
 - [ ] Processes are assigned to one queue upon creation and remain there permanently.
 - [ ] It eliminates the concept of process priorities entirely.


### **Question 68**

What is context switching in an operating system?
 - [ ] The process by which virtual memory addresses are translated into physical memory addresses.
 - [ ] The mechanism of saving the state (context) of the currently running process/thread and restoring the state of another one to allow the CPU to switch between them.
 - [ ] The algorithm used by the CPU scheduler to determine the next process to run.
 - [ ] The act of moving data between different levels of the CPU cache hierarchy.


### **Question 69**

Which pieces of information are typically part of the saved "context" of a process or thread during a context switch?
 - [ ] The complete contents of the process's virtual address space.
 - [ ] Program Counter (PC), CPU registers, stack pointer, and process state.
 - [ ] A list of all system calls made by the process up to that point.
 - [ ] Only the unique Process ID (PID) and its assigned priority level.


### **Question 70**

What is the key difference between preemptive and non-preemptive (cooperative) multitasking?
 - [ ] Non-preemptive multitasking typically provides better responsiveness for interactive user applications.
 - [ ] In preemptive multitasking, the OS can forcibly interrupt a running process to switch to another; in non-preemptive, processes must voluntarily yield control.
 - [ ] Preemptive multitasking is generally simpler for the operating system to implement than non-preemptive.
 - [ ] Preemptive multitasking depends entirely on processes calling a specific yield() function periodically.


### **Question 71**

What is a major benefit provided by the virtual memory abstraction?
 - [ ] Process isolation, preventing processes from interfering with each other's memory spaces.
 - [ ] Elimination of the need for disk-based swap or page files.
 - [ ] Allowing threads within the same process to have completely separate virtual address spaces.
 - [ ] Significantly faster access to physical RAM compared to accessing it directly.


### **Question 72**

While threads within a single process share resources like the heap and code segment, what does each thread typically possess individually?
 - [ ] Its own independent set of operating system file handles.
 - [ ] Its own unique virtual address space distinct from other threads in the process.
 - [ ] Its own private stack used for local variables, function parameters, and return addresses.
 - [ ] Its own isolated copy of the process's entire heap memory.


### **Question 73**

What is the main purpose of cache coherence protocols in modern multi-core processors?
 - [ ] To completely disable CPU caching when multiple cores are actively accessing shared memory.
 - [ ] To dynamically increase the size of the L1 cache available to each core based on workload.
 - [ ] To enable CPU cores to directly write data into the private caches of other cores.
 - [ ] To ensure that all cores maintain a consistent and correct view of shared memory data, despite having their own private caches.


### **Question 74**

What is "false sharing" in the context of multi-core processor caches?
 - [ ] When multiple threads deliberately attempt to utilize the same L1 cache simultaneously to improve performance.
 - [ ] An error state where the cache coherence protocol provides incorrect data to a requesting core.
 - [ ] When different threads modify logically distinct variables that happen to reside on the same physical cache line, causing unnecessary cache coherence traffic.
 - [ ] The situation where a cache line is shared between a CPU cache and the GPU's dedicated memory.


### **Question 75**

How does Hyperthreading (or Simultaneous Multithreading - SMT) enhance CPU performance?
 - [ ] A single physical core duplicates some internal execution resources (like registers) to appear as multiple logical cores to the OS, allowing faster switching between threads to hide latency.
 - [ ] It allows a single core to execute instructions from different processes concurrently within the same clock cycle without a traditional context switch.
 - [ ] It physically fuses multiple processor cores into a single, more powerful logical core optimized for complex sequential tasks.
 - [ ] It assigns specific physical cores to handle only background operating system tasks, freeing up other cores for applications.


### **Question 76**

What is the defining characteristic of a Non-Uniform Memory Access (NUMA) computer architecture?
 - [ ] Processors communicate directly with each other without accessing main memory.
 - [ ] The time required for a processor to access a particular piece of memory depends on the physical location of that memory relative to the processor's node (local vs. remote access times differ).
 - [ ] All memory access times are guaranteed to be uniform, regardless of which processor is accessing which memory location.
 - [ ] All main memory access must go through a large, shared L3 cache accessible equally by all processors.


### **Question 77**

What architectural feature makes Graphics Processing Units (GPUs) particularly effective for certain parallel computing tasks?
 - [ ] A small number of extremely large, powerful cores designed for high-speed sequential instruction execution.
 - [ ] Specialized hardware units dedicated to executing operating system scheduling algorithms.
 - [ ] Direct, high-bandwidth connections to network interfaces for efficient distributed processing.
 - [ ] A massively parallel design with thousands of smaller cores optimized for SIMD (Single Instruction, Multiple Data) operations.


### **Question 78**

What primarily limits the parallel I/O performance of traditional spinning Hard Disk Drives (HDDs)?
 - [ ] The physical movement time of the read/write head (seek time) required to access different data locations, making concurrent random access inefficient.
 - [ ] The fundamental limit imposed by the maximum rotational speed (RPM) of the disk platters.
 - [ ] An inability to store complex file system metadata structures effectively.
 - [ ] The absence of any caching mechanisms within the operating system's file system drivers.


### **Question 79**

What distinguishes advisory file locking from mandatory file locking?
 - [ ] Advisory locking relies on processes cooperating to explicitly check for and respect locks, while mandatory locking is enforced by the operating system kernel itself.
 - [ ] Mandatory file locking generally offers higher performance but less reliability compared to advisory locking.
 - [ ] Advisory locking always applies to the entire file, whereas mandatory locking permits locking specific byte ranges within a file.
 - [ ] Only advisory locking mechanisms are capable of causing deadlock situations between competing processes.


## Section 5


### **Question 80**

What key benefit does file system journaling provide for modern operating systems?
 - [ ] Improved data integrity and faster file system recovery after unexpected system crashes or power failures by logging metadata changes before applying them.
 - [ ] The capability to efficiently store individual files that are larger than the total physical capacity of the storage device.
 - [ ] Significantly increased raw read and write speeds by bypassing the need for operating system buffer caches.
 - [ ] Automatic, transparent compression and decompression of file data to save disk space.


### **Question 81**

In the Boss-Worker pattern, what is the primary responsibility of the "boss"?
 - [ ] Executing the tasks received from worker threads.
 - [ ] Consuming results produced exclusively by other bosses.
 - [ ] Directly communicating results back to external clients.
 - [ ] Distributing tasks to worker threads and potentially managing them.


### **Question 82**

What is the main role of the "worker" threads in the Boss-Worker pattern?
 - [ ] To manage the lifecycle of the boss thread.
 - [ ] To aggregate results from other worker threads.
 - [ ] To create and distribute tasks to the boss thread.
 - [ ] To receive tasks from the boss and execute them independently.


### **Question 83**

In the provided Boss-Worker code example, how does the boss typically distribute tasks to the workers?
 - [ ] By directly calling methods on each worker thread object.
 - [ ] By writing tasks to a shared file accessed by workers.
 - [ ] By putting task descriptions into a shared queue.Queue.
 - [ ] By using multiprocessing.Pipe for each worker.


### **Question 84**

What do "producer" threads do in the Producer-Consumer pattern?
 - [ ] Directly send data to clients without using a buffer.
 - [ ] Manage the lifecycle of consumer threads.
 - [ ] Generate data or tasks and place them into a shared buffer or queue.
 - [ ] Retrieve data from a shared buffer and process it.


### **Question 85**

What is the role of "consumer" threads in the Producer-Consumer pattern?
 - [ ] Create the shared buffer used for communication.
 - [ ] Retrieve data or tasks from a shared buffer or queue and process them.
 - [ ] Generate data and place it into the shared buffer.
 - [ ] Signal producers to stop generating data.


### **Question 86**

What is a primary benefit or purpose of the Producer-Consumer pattern?
 - [ ] Eliminating the need for any shared buffer between threads.
 - [ ] Decoupling the rate of data generation (production) from the rate of data processing (consumption).
 - [ ] Ensuring that producers always run faster than consumers.
 - [ ] Guaranteeing exclusive access for producers over consumers.


### **Question 87**

What distinguishes the Bounded Buffer pattern from the basic Producer-Consumer pattern?
 - [ ] Only one producer and one consumer are allowed.
 - [ ] The shared buffer has a fixed, maximum size.
 - [ ] The shared buffer has an unlimited capacity.
 - [ ] No synchronization is required between producers and consumers.


### **Question 88**

Under what condition will a producer block (wait) in the Bounded Buffer pattern?
 - [ ] When the shared buffer is full.
 - [ ] Only when the buffer size is explicitly set to zero.
 - [ ] Whenever a consumer is accessing the buffer.
 - [ ] When the shared buffer is empty.


### **Question 89**

Under what condition will a consumer block (wait) in the Bounded Buffer pattern?
 - [ ] Whenever a producer is adding an item to the buffer.
 - [ ] When the shared buffer is full.
 - [ ] Only when explicitly paused by a producer thread.
 - [ ] When the shared buffer is empty.


### **Question 90**

What is the typical role of the "server" in the Client-Server pattern?
 - [ ] To act solely as a passive intermediary, forwarding requests between different clients.
 - [ ] To listen for incoming client connections, process client requests, and send back responses.
 - [ ] To execute computationally intensive tasks locally based on client commands without sending responses.
 - [ ] To actively initiate connections to multiple clients and request data or services from them.


### **Question 91**

What do "clients" typically do in the Client-Server pattern?
 - [ ] Manage the server's resources and delegate request processing tasks.
 - [ ] Provide essential services or data to the server upon the server's request.
 - [ ] Listen for incoming connections from other clients to form a peer-to-peer network.
 - [ ] Initiate connections to the server, send requests for services or data, and receive responses.


### **Question 92**

What is the main synchronization challenge in the Reader-Writer problem?
 - [ ] Preventing reader threads from accessing the resource whenever any writer thread is waiting.
 - [ ] Allowing multiple reader threads to access a shared resource concurrently while ensuring that writer threads have exclusive access.
 - [ ] Guaranteeing that only one reader or one writer can access the resource at any given moment
 - [ ] Always giving writer threads priority access over any waiting reader threads.


### **Question 93**

In reader-priority solutions to the Reader-Writer problem, which group (readers or writers) might potentially face starvation if there is a continuous stream of incoming readers?
 - [ ] Writers
 - [ ] Both readers and writers face equal risk of starvation.
 - [ ] Neither group, as reader-priority solutions inherently prevent starvation.
 - [ ] Readers


### **Question 94**

In the classic Dining Philosophers problem, what must each philosopher acquire simultaneously to be able to eat?
 - [ ] Explicit permission from all other philosophers currently seated at the table.
 - [ ] A fresh bowl of rice delivered by a central serving mechanism.
 - [ ] A single, unique chopstick assigned exclusively to that philosopher.
 - [ ] Two chopsticks (specifically, the ones immediately to their left and right).


### **Question 95**

What classic concurrency issue is primarily illustrated by the Dining Philosophers problem if not implemented carefully?
 - [ ] Livelock, where philosophers repeatedly pick up and put down their chopsticks in a conflicting pattern without ever eating.
 - [ ] Starvation, where philosophers who think for too long never get a chance to pick up chopsticks.
 - [ ] Deadlock, where each philosopher acquires one resource (their left chopstick) and waits indefinitely for the other resource held by their neighbor.
 - [ ] Race conditions related to accessing the shared central food supply.


### **Question 96**

In the Sleeping Barber problem scenario, what does the barber do when there are no customers waiting in the shop chairs and none currently being served?
 - [ ] Practices cutting hair on a mannequin head continuously.
 - [ ] Goes to sleep in the barber chair until a customer arrives and wakes him.
 - [ ] Reads a newspaper or magazine while remaining awake in the chair.
 - [ ] Leaves the shop premises entirely until summoned by a waiting customer.


### **Question 97**

What happens to a potential customer arriving at the barber shop described in the Sleeping Barber problem when all the waiting room chairs are already occupied?
 - [ ] The customer waits standing near the doorway until a chair becomes available.
 - [ ] The customer gives up and leaves the shop immediately without getting a haircut.
 - [ ] The customer asks another waiting customer to share their chair.
 - [ ] The customer bypasses the waiting room and wakes up the sleeping barber directly.


### **Question 98**

In the Cigarette Smokers problem, what does the "agent" entity provide in each cycle?
 - [ ] Only one of the three ingredients, chosen at random each time.
 - [ ] All three necessary ingredients, allowing any smoker to proceed immediately.
 - [ ] A fully pre-rolled cigarette distributed to one randomly selected smoker.
 - [ ] Two out of the three distinct ingredients (e.g., tobacco and paper, but lacking matches) required to make a cigarette.


### **Question 99**

What core concurrency challenge is highlighted by the synchronization requirements in the Cigarette Smokers problem?
 - [ ] Ensuring that only one smoker can acquire the necessary resources at a time and preventing deadlocks where smokers wait indefinitely for the missing resource.
 - [ ] Managing the inherent randomness of the agent's resource selection process fairly.
 - [ ] Preventing the smokers from attempting to share their initial ingredient with each other.
 - [ ] Distributing the three ingredients among the smokers as efficiently as possible.


## Section 6


### **Question 100**

What is the fundamental technique employed in Monte Carlo simulations?
 - [ ] Constructing highly detailed, deterministic physical models of the system under investigation.
 - [ ] Using repeated random sampling of inputs or processes to obtain numerical results or statistical estimates
 - [ ] Applying graph traversal algorithms to find optimal paths or solutions.
 - [ ] Deriving exact solutions by solving complex mathematical equations analytically.


### **Question 101**

What is the most significant difference regarding the Global Interpreter Lock (GIL) when comparing CPython threading to C#/.NET threading?
 - [ ] The GIL affects only I/O-bound operations in C#, whereas it affects CPU-bound operations in Python.
 - [ ] Python's GIL provides superior parallelism for CPU-bound tasks compared to C#'s model.
 - [ ] C#/.NET does not have a GIL, enabling threads to execute truly in parallel on multiple CPU cores for CPU-bound work.
 - [ ] Both CPython and C#/.NET implement an identical GIL mechanism with the same limitations.


### **Question 102**

Compared to Python's threading and multiprocessing modules, what library is considered the cornerstone of modern C# concurrency, introducing abstractions like Task and Task<TResult>?
 - [ ] The System.Threading.Thread class, used exclusively for all concurrency.
 - [ ] The async and await keywords, which function independently of any library.
 - [ ] The Task Parallel Library (TPL), found primarily in System.Threading.Tasks.
 - [ ] Direct manipulation of the System.Threading.ThreadPool.


### **Question 103**

Which class in the System.Threading namespace is used to represent and directly create a managed operating system thread in C#?
 - [ ] Thread
 - [ ] ThreadPool
 - [ ] BackgroundWorker
 - [ ] Task


### **Question 104**

In the "ParameterizedThreading" code example, how is the string messageToSend passed to the DoWorkWithParameter method executed by the new thread?
 - [ ] By setting a public property on the Thread object before starting it.
 - [ ] It is automatically captured by a lambda expression used to create the thread.
 - [ ] Through a thread-local static variable accessible only by the worker thread.
 - [ ] As an object argument passed to the workerThread.Start(messageToSend) method call.


### **Question 105**

Which method must be called on a Thread object to make the current thread pause and wait until that specific Thread object finishes its execution?
 - [ ] Sleep()
 - [ ] Wait()
 - [ ] Start()
 - [ ] Join()


### **Question 106**

What is the primary difference in application lifetime behavior between foreground and background threads in .NET?
 - [ ] There is no functional difference; IsBackground is only used for debugging labels.
 - [ ] Background threads keep the application alive, while foreground threads do not.
 - [ ] Foreground threads are automatically terminated when the main thread exits, unlike background threads.
 - [ ] A .NET application will exit even if background threads (IsBackground = true) are still running, but it will wait for all foreground threads to complete.


### **Question 107**

What is the primary purpose of using the lock keyword (which uses System.Threading.Monitor implicitly) in C#?
 - [ ] To perform atomic read and write operations on integer variables without explicit locking.
 - [ ] To acquire a mutual-exclusion lock on an object, ensuring only one thread can execute the code block (critical section) at any given time.
 - [ ] To temporarily pause the execution of the current thread for a specified duration.
 - [ ] To signal one or more waiting threads that a specific condition has been met.


### **Question 108**

Beyond the simple mutual exclusion provided by the lock keyword, what additional advanced synchronization capabilities does the System.Threading.Monitor class offer directly?
 - [ ] The ability to create locks that span multiple application processes.
 - [ ] Built-in detection and automatic resolution of potential deadlock situations.
 - [ ] Optimized locking mechanisms specifically designed for frequent read operations.
 - [ ] Condition variable support via methods like Wait, Pulse, and PulseAll for complex coordination scenarios.


### **Question 109**

What capability does System.Threading.Mutex offer that is generally not available with the lock keyword or Monitor class in C#?
 - [ ] It can be used for system-wide synchronization between threads in different processes, if given a unique name.
 - [ ] It provides significantly lower overhead for locking within a single process.
 - [ ] It automatically releases the lock if the thread holding it encounters an unhandled exception.
 - [ ] It does not allow specifying a timeout when waiting to acquire the lock.


### **Question 110**

What is the main use case for System.Threading.SemaphoreSlim as described in the reading?
 - [ ] To perform high-performance atomic updates on shared numeric variables.
 - [ ] To allow threads to signal each other when specific events occur, replacing ManualResetEventSlim.
 - [ ] To limit the number of threads that can concurrently access a specific resource or execute a particular section of code.
 - [ ] To provide strict mutual exclusion (only one thread allowed at a time), similar to a lock.


### **Question 111**

Which synchronization primitive, like ManualResetEventSlim, is primarily used for signaling between threads, where one or more threads wait (Wait()) until another thread signals (Set())?
 - [ ] Event Wait Handles (AutoResetEvent, ManualResetEvent, ManualResetEventSlim).
 - [ ] Mutex.
 - [ ] ReaderWriterLockSlim.
 - [ ] SemaphoreSlim.


### **Question 112**

In which scenario is System.Threading.ReaderWriterLockSlim particularly advantageous compared to a simple lock?
 - [ ] When synchronization is needed between threads operating in separate application processes.
 - [ ] When write operations are significantly more common than read operations.
 - [ ] When only strict mutual exclusion (one thread at a time for any access) is required.
 - [ ] When a shared resource is read very frequently by multiple threads but modified (written to) only occasionally.


### **Question 113**

What type of operations are provided by the static methods in the System.Threading.Interlocked class?
 - [ ] Mechanisms for acquiring and releasing locks on file system resources.
 - [ ] Methods for managing complex, multi-step transactions across several shared variables.
 - [ ] Tools for creating and managing condition variables for thread signaling.
 - [ ] Simple, low-level atomic operations (e.g., increment, decrement, add, compare-and-swap) on shared primitive types, often avoiding the need for heavier locking mechanisms.


### **Question 114**

What is the central abstraction provided by the Task Parallel Library (TPL) in C# to represent an asynchronous operation?
 - [ ] System.Threading.ThreadPool.
 - [ ] System.Action or System.Func delegates.
 - [ ] System.Threading.Thread.
 - [ ] Task (for operations without a return value) or Task<TResult> (for operations with a return value).


### **Question 115**

What is the most common way to execute a CPU-bound operation asynchronously using the TPL, typically utilizing the ThreadPool?
 - [ ] ThreadPool.QueueUserWorkItem(state => { /* CPU-bound work */ });
 - [ ] Parallel.Invoke(() => { /* CPU-bound work */ });
 - [ ] Task.Run(() => { /* CPU-bound work */ });
 - [ ] new Thread(() => { /* CPU-bound work */ }).Start();


### **Question 116**

Which static method of the Task class allows a thread to block until all tasks within a provided collection have finished their execution?
 - [ ] Task.FromResult()
 - [ ] Task.WhenAll() (this method itself is async and returns a task representing the aggregate operation)
 - [ ] Task.WaitAll()
 - [ ] Task.WaitAny()


### **Question 117**

What is the primary goal of using the async and await keywords when performing potentially long-running operations (especially I/O-bound ones)?
 - [ ] To force methods marked with async to execute synchronously and block the caller.
 - [ ] To enable asynchronous operations without blocking the calling thread, making applications more responsive and scalable.
 - [ ] To provide an alternative syntax for the lock statement for critical sections.
 - [ ] To achieve true parallelism for CPU-bound computations more easily than using Task.Run.


### **Question 118**

When the await operator is applied to a Task that has not yet completed, what is its crucial behavior?
 - [ ] It throws an InvalidOperationException because the Task is not complete.
 - [ ] It blocks the current thread synchronously until the awaited Task finishes execution.
 - [ ] It typically registers a continuation for the rest of the method and returns control immediately to the caller of the async method.
 - [ ] It cancels the underlying asynchronous operation represented by the Task.


### **Question 119**

Why are the collections within the System.Collections.Concurrent namespace generally preferred over standard collections like List<T> or Dictionary<TKey, TValue> when accessed by multiple threads?
 - [ ] They are designed to be thread-safe, incorporating internal synchronization mechanisms to prevent data corruption during concurrent access and modifications.
 - [ ] They automatically handle serialization for inter-process communication.
 - [ ] They strictly enforce a specific access order (like FIFO or LIFO) even during concurrent operations.
 - [ ] They consume significantly less memory per item stored compared to their standard counterparts.


### **Question 120**

Which concurrent collection class is specifically highlighted as being exceptionally useful for implementing producer-consumer scenarios, offering built-in blocking and bounding capabilities?
 - [ ] ConcurrentBag<T>
 - [ ] ConcurrentDictionary<TKey, TValue>
 - [ ] ConcurrentQueue<T>
 - [ ] BlockingCollection<T>
