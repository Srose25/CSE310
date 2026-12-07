Question 1
What is "throughput" in the context of OS scheduling goals?
[ ] The time it takes for a process to produce its first response.
[ ] Ensuring all processes get exactly the same amount of CPU time.
[ ] Keeping the CPU busy as much as possible.
[ ] Completing as many processes/threads as possible per unit of time.
 
Question 2
What is the "convoy effect" associated with First-Come, First-Served (FCFS) scheduling?
[ ] The scheduler requiring advance knowledge of future CPU burst durations.
[ ] Short processes getting stuck waiting behind long processes that arrived earlier.
[ ] Processes being executed in a completely random, unpredictable order.
[ ] Frequent context switching leading to reduced overall performance.
 
Question 3
What is a major drawback of the Shortest-Job-First (SJF) scheduling algorithm?
[ ] It tends to maximize the average waiting time, especially for short processes.
[ ] It gives equal priority to all processes, regardless of their burst time.
[ ] It is exclusively a non-preemptive algorithm and cannot interrupt running processes.
[ ] It requires knowing the length of the next CPU burst, which is usually difficult to predict accurately.
 
Question 4
The Round Robin (RR) scheduling algorithm assigns each process a small, fixed unit of CPU time known as a:
[ ] CPU burst prediction.
[ ] Priority number.
[ ] Process Control Block (PCB).
[ ] Time slice or quantum.
 
Question 5
What potential problem is particularly associated with Priority Scheduling algorithms?
[ ] Starvation of low-priority processes if there's a continual supply of high-priority processes.
[ ] Unfair penalization of processes with short CPU bursts.
[ ] All processes eventually converging to the same medium priority level.
[ ] Excessive context switching compared to Round Robin.
 
Question 6
What is the purpose of the "aging" technique sometimes used in priority scheduling?
[ ] To accurately measure the age (total lifetime) of each completed process.
[ ] To assign the highest priorities only to processes that have been running the longest.
[ ] To prevent starvation by gradually increasing the priority of processes that have been waiting for a long time.
[ ] To decrease the priority of processes as they consume more CPU time.
 
Question 7
What key feature distinguishes Multilevel Feedback Queue scheduling from basic Multilevel Queue scheduling?
[ ] Each queue is restricted to using the First-Come, First-Served (FCFS) algorithm.
[ ] Processes can migrate between different queues based on their execution behavior (e.g., CPU usage, waiting time).
[ ] Processes are assigned to one queue upon creation and remain there permanently.
[ ] It eliminates the concept of process priorities entirely.
 
Question 8
What is context switching in an operating system?
[ ] The process by which virtual memory addresses are translated into physical memory addresses.
[ ] The mechanism of saving the state (context) of the currently running process/thread and restoring the state of another one to allow the CPU to switch between them.
[ ] The algorithm used by the CPU scheduler to determine the next process to run.
[ ] The act of moving data between different levels of the CPU cache hierarchy.
 
Question 9
Which pieces of information are typically part of the saved "context" of a process or thread during a context switch?
[ ] The complete contents of the process's virtual address space.
[ ] Program Counter (PC), CPU registers, stack pointer, and process state.
[ ] A list of all system calls made by the process up to that point.
[ ] Only the unique Process ID (PID) and its assigned priority level.
 
Question 10
What is the key difference between preemptive and non-preemptive (cooperative) multitasking?
[ ] Non-preemptive multitasking typically provides better responsiveness for interactive user applications.
[ ] In preemptive multitasking, the OS can forcibly interrupt a running process to switch to another; in non-preemptive, processes must voluntarily yield control.
[ ] Preemptive multitasking is generally simpler for the operating system to implement than non-preemptive.
[ ] Preemptive multitasking depends entirely on processes calling a specific yield() function periodically.
 
Question 11
What is a major benefit provided by the virtual memory abstraction?
[ ] Process isolation, preventing processes from interfering with each other's memory spaces.
[ ] Elimination of the need for disk-based swap or page files.
[ ] Allowing threads within the same process to have completely separate virtual address spaces.
[ ] Significantly faster access to physical RAM compared to accessing it directly.
 
Question 12
While threads within a single process share resources like the heap and code segment, what does each thread typically possess individually?
[ ] Its own independent set of operating system file handles.
[ ] Its own unique virtual address space distinct from other threads in the process.
[ ] Its own private stack used for local variables, function parameters, and return addresses.
[ ] Its own isolated copy of the process's entire heap memory.
 
Question 13
What is the main purpose of cache coherence protocols in modern multi-core processors?
[ ] To completely disable CPU caching when multiple cores are actively accessing shared memory.
[ ] To dynamically increase the size of the L1 cache available to each core based on workload.
[ ] To enable CPU cores to directly write data into the private caches of other cores.
[ ] To ensure that all cores maintain a consistent and correct view of shared memory data, despite having their own private caches.
 
Question 14
What is "false sharing" in the context of multi-core processor caches?
[ ] When multiple threads deliberately attempt to utilize the same L1 cache simultaneously to improve performance.
[ ] An error state where the cache coherence protocol provides incorrect data to a requesting core.
[ ] When different threads modify logically distinct variables that happen to reside on the same physical cache line, causing unnecessary cache coherence traffic.
[ ] The situation where a cache line is shared between a CPU cache and the GPU's dedicated memory.
 
Question 15
How does Hyperthreading (or Simultaneous Multithreading - SMT) enhance CPU performance?
[ ] A single physical core duplicates some internal execution resources (like registers) to appear as multiple logical cores to the OS, allowing faster switching between threads to hide latency.
[ ] It allows a single core to execute instructions from different processes concurrently within the same clock cycle without a traditional context switch.
[ ] It physically fuses multiple processor cores into a single, more powerful logical core optimized for complex sequential tasks.
[ ] It assigns specific physical cores to handle only background operating system tasks, freeing up other cores for applications.
 
Question 16
What is the defining characteristic of a Non-Uniform Memory Access (NUMA) computer architecture?
[ ] Processors communicate directly with each other without accessing main memory.
[ ] The time required for a processor to access a particular piece of memory depends on the physical location of that memory relative to the processor's node (local vs. remote access times differ).
[ ] All memory access times are guaranteed to be uniform, regardless of which processor is accessing which memory location.
[ ] All main memory access must go through a large, shared L3 cache accessible equally by all processors.
 
Question 17
What architectural feature makes Graphics Processing Units (GPUs) particularly effective for certain parallel computing tasks?
[ ] A small number of extremely large, powerful cores designed for high-speed sequential instruction execution.
[ ] Specialized hardware units dedicated to executing operating system scheduling algorithms.
[ ] Direct, high-bandwidth connections to network interfaces for efficient distributed processing.
[ ] A massively parallel design with thousands of smaller cores optimized for SIMD (Single Instruction, Multiple Data) operations.
 
Question 18
What primarily limits the parallel I/O performance of traditional spinning Hard Disk Drives (HDDs)?
[ ] The physical movement time of the read/write head (seek time) required to access different data locations, making concurrent random access inefficient.
[ ] The fundamental limit imposed by the maximum rotational speed (RPM) of the disk platters.
[ ] An inability to store complex file system metadata structures effectively.
[ ] The absence of any caching mechanisms within the operating system's file system drivers.
 
Question 19
What distinguishes advisory file locking from mandatory file locking?
[ ] Advisory locking relies on processes cooperating to explicitly check for and respect locks, while mandatory locking is enforced by the operating system kernel itself.
[ ] Mandatory file locking generally offers higher performance but less reliability compared to advisory locking.
[ ] Advisory locking always applies to the entire file, whereas mandatory locking permits locking specific byte ranges within a file.
[ ] Only advisory locking mechanisms are capable of causing deadlock situations between competing processes.
 
Question 20
What key benefit does file system journaling provide for modern operating systems?
[ ] Improved data integrity and faster file system recovery after unexpected system crashes or power failures by logging metadata changes before applying them.
[ ] The capability to efficiently store individual files that are larger than the total physical capacity of the storage device.
[ ] Significantly increased raw read and write speeds by bypassing the need for operating system buffer caches.
[ ] Automatic, transparent compression and decompression of file data to save disk space.
