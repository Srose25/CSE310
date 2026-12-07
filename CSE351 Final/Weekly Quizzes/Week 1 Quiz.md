Question 1
According to the course overview, which of the following is NOT listed as a main learning objective for successful graduates?
[ ] List and explain the main concepts of parallelism and concurrency.
[ ] Design threaded code that takes advantage of multicore processors.
[ ] Enhance code to take advantage of multiple functional units.
[ ] Master advanced C# memory management techniques.
 
Question 2
What specific version of Python is highly recommended for use in this course according to the reading?
[ ] Any version of Anaconda Python
[ ] Python 2.7.x
[ ] The latest version (3.13.x mentioned)
[ ] Python 3.6 or higher
 
Question 3
What is the fundamental difference between parallelism and concurrency as defined in the text?
[ ] Concurrency requires multiple cores, while parallelism does not.
[ ] Parallelism involves tasks literally executing at the same time, while concurrency involves tasks making progress in overlapping time periods.
[ ] Parallelism is only used for I/O-bound tasks, while concurrency is for CPU-bound tasks.
[ ] Concurrency improves speedup, while parallelism improves throughput.
 
Question 4
Which concept, parallelism or concurrency, strictly requires multiple processing units (e.g., multiple cores) to be achieved?
[ ] Parallelism
[ ] Both require multiple processing units equally.
[ ] Concurrency
[ ] Neither strictly requires multiple processing units.
 
Question 5
Applying the same image filter to different blocks of a large image simultaneously is an example of which type of parallelism?
[ ] Data Parallelism
[ ] Sequential Processing
[ ] Task Parallelism
[ ] Pipeline Parallelism
 
Question 6
Which characteristic best describes fine-grained parallelism according to the reading?
[ ] Lower communication overhead compared to coarse-grained parallelism.
[ ] Suitable for loosely coupled systems like distributed computing.
[ ] Large tasks executing concurrently with infrequent communication.
[ ] Small tasks executing concurrently with frequent communication and synchronization.
 
Question 7
How is "Speedup" defined in the context of parallel performance?
[ ] The total number of tasks completed per unit of time.
[ ] The ratio of sequential execution time to parallel execution time (Ts / Tp).
[ ] The proportion of the program that cannot be parallelized.
[ ] The execution time of the parallel program multiplied by the number of processors.
 
Question 8
What is the main implication of Amdahl's Law regarding parallel computing?
[ ] The inherently sequential portion of a program limits the maximum achievable speedup.
[ ] Parallelism only benefits I/O-bound tasks.
[ ] Superlinear speedup is impossible to achieve in practice.
[ ] Speedup increases linearly with the number of processors indefinitely.
 
Question 9
What does the phrase "The Free Lunch is Over" signify in the context of computing performance?
[ ] Single-core processors are becoming more powerful than multi-core processors.
[ ] Software developers must now pay for parallel processing libraries.
[ ] Moore's Law has completely stopped.
[ ] Clock speeds are no longer increasing significantly, requiring software to be explicitly parallelized for performance gains on multi-core processors.
 
Question 10
What is the primary effect of the Global Interpreter Lock (GIL) in CPython?
[ ] It simplifies memory management but prevents true parallelism for CPU-bound tasks using the threading module.
[ ] It automatically parallelizes all Python code without programmer intervention.
[ ] It only affects the multiprocessing module, not the threading module.
[ ] It allows multiple threads to execute Python bytecode truly in parallel on multiple cores.
 
Question 11
Based on the implications of the GIL, when is using Python's multiprocessing module generally preferred over the threading module?
[ ] When minimizing resource overhead for task creation is the top priority.
[ ] For I/O-bound tasks that require shared memory for easy communication.
[ ] When integrating with C extensions that are not thread-safe.
[ ] For CPU-bound tasks where true parallelism on multiple cores is needed to improve performance.
 
Question 12
Which of the following tasks is most likely to be CPU-bound?
[ ] Performing complex mathematical calculations for a physics simulation.
[ ] Reading configuration settings from a small disk file.
[ ] Downloading a large file over the network.
[ ] Waiting for user input from the keyboard.
 
Question 13
What is a key characteristic of threads created within the same process, as described in the text?
[ ] They share the same memory space and resources like global variables.
[ ] They bypass the Global Interpreter Lock entirely.
[ ] They are heavier and have more overhead than processes.
[ ] They operate in completely separate memory spaces.
 
Question 14
What is a "critical section" in the context of concurrent programming?
[ ] An error condition that causes the program to terminate immediately.
[ ] A thread that has the highest priority.
[ ] A segment of code where a shared resource is accessed, requiring exclusive access to prevent race conditions.
[ ] The part of the program responsible for creating threads.
 
Question 15
What is the primary purpose of using a threading.Lock in Python?
[ ] To allow multiple threads to access shared data simultaneously without conflict.
[ ] To automatically detect and resolve deadlocks between threads.
[ ] To speed up the execution of I/O-bound tasks.
[ ] To ensure only one thread can execute a specific block of code (critical section) at a time, preventing race conditions.
 
Question 16
Besides lists and dictionaries, what other fundamental Python concept is explicitly mentioned in Section 1.1 as important to review for this course?
[ ] Decorators
[ ] Generators
[ ] Python Classes (OOP)
[ ] Asynchronous Programming (asyncio)
 
Question 17
When creating a thread using a class that inherits from threading.Thread, how should the thread's main logic execution be initiated according to the text?
[ ] By calling the join() method immediately after creating the thread object.
[ ] By directly calling the run() method from the main thread.
[ ] By using the threading.execute(my_thread_object) function.
[ ] By calling the start() method, which internally calls the run() method in a new thread.
 
Question 18
Which function within the threading module is specifically designed to schedule a target function to be executed once after a specific delay (in seconds) has passed?
[ ] threading.Timer(delay, target_function)
[ ] threading.schedule(delay, target_function)
[ ] time.sleep(...) followed by the function call
[ ] threading.Thread(target=..., delay=...)
 
Question 19
According to the described thread lifecycle, what state is a thread in after its start() method has been called but before the operating system scheduler has actually allocated CPU time for it to execute?
[ ] Blocked
[ ] Running
[ ] Runnable (or Ready)
[ ] New
 
Question 20
What term describes the specific situation where two or more threads are blocked forever, each waiting for a lock or resource that is held by another thread in the same waiting group?
[ ] Livelock
[ ] Race Condition
[ ] Deadlock
[ ] Critical Section violation
