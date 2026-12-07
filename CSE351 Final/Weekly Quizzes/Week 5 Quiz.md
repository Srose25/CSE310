Question 1
What is a key characteristic of a process as defined in Section 5.1?
[ ] It shares memory directly with all other processes.
[ ] It is managed solely by the Python interpreter, not the OS.
[ ] It cannot access system resources like files.
[ ] It has its own private, isolated memory space.
 
Question 2
How does memory usage differ fundamentally between processes and threads within the same application?
[ ] Threads have independent memory spaces, while processes share the same memory space.
[ ] Processes have independent memory spaces, while threads share the same memory space.
[ ] Both processes and threads always share the exact same memory space.
[ ] Neither processes nor threads can access main memory directly.
 
Question 3
Which Python module provides the primary interface for creating and managing processes?
[ ] threading
[ ] os
[ ] subprocess
[ ] multiprocessing
 
Question 4
What does the os.getpid() function return?
[ ] The Process ID (PID) of the parent process.
[ ] The priority level of the current process.
[ ] The unique Process ID (PID) of the currently executing process.
[ ] The total number of active processes on the system.
 
Question 5
Why is Inter-Process Communication (IPC) necessary?
[ ] Because processes have separate, isolated memory spaces and cannot directly share variables.
[ ] Because threads within the same process need a way to communicate.
[ ] Because operating systems do not allow processes to run concurrently.
[ ] Because the Global Interpreter Lock prevents any data sharing.
 
Question 6
What significant limitation of CPython's threading model can be overcome by using multiple processes?
[ ] The maximum number of threads allowed per process.
[ ] The Global Interpreter Lock (GIL), allowing true parallelism for CPU-bound tasks.
[ ] The need for synchronization primitives like Locks.
[ ] The ability to perform I/O operations efficiently.
 
Question 7
What is mentioned as a challenge associated with using Inter-Process Communication (IPC)?
[ ] Data consistency is automatically guaranteed without synchronization.
[ ] It eliminates the possibility of deadlocks.
[ ] Higher overhead and complexity compared to inter-thread communication via shared memory.
[ ] It is generally faster than direct memory access within threads.
 
Question 8
Which specific queue class from the reading is designed to be process-safe for communication between different processes?
[ ] queue.Queue
[ ] multiprocessing.SimpleQueue
[ ] multiprocessing.Queue
[ ] collections.deque
 
Question 9
What does the mp.Pipe() function return when called?
[ ] A shared memory block accessible by both processes.
[ ] A process pool object.
[ ] A pair of connection objects representing the two ends of the pipe.
[ ] A single queue object shared between processes.
 
Question 10
For which scenario is mp.Pipe() typically best suited according to the text?
[ ] Direct communication between two closely related processes (e.g., parent/child).
[ ] Broadcasting messages to all active processes.
[ ] Sharing large NumPy arrays efficiently.
[ ] Distributing tasks to a large pool of worker processes.
 
Question 11
How does mp.Manager() facilitate safe sharing of objects like lists and dictionaries between processes?
[ ] By creating copies of the objects in each process's memory space.
[ ] By using a separate server process to manage the actual objects and providing proxies to worker processes.
[ ] By relying on the operating system's file system for sharing.
[ ] By pickling objects and sending them through an internal pipe.
 
Question 12
What is the primary advantage of using multiprocessing.shared_memory (introduced in Python 3.8)?
[ ] It allows direct memory access without pickling, offering lower overhead, especially for large numerical data.
[ ] It automatically handles complex object serialization better than mp.Queue.
[ ] It provides built-in locking mechanisms superior to mp.Lock.
[ ] It works seamlessly across different machines on a network.
 
Question 13
If shared_int = mp.Value('i', 10) creates a shared integer, how do you access or modify its underlying value?
[ ] By using index notation (e.g., shared_int[0] += 1).
[ ] By treating shared_int directly as an integer (e.g., shared_int += 1).
[ ] By calling a get() method (e.g., shared_int.get()).
[ ] By using the .value attribute (e.g., shared_int.value += 1).
 
Question 14
What does the map() method of a multiprocessing.Pool achieve?
[ ] It creates a shared dictionary mapping keys to values across processes.
[ ] It asynchronously submits individual tasks to the pool without waiting for completion.
[ ] It maps memory regions between the parent and child processes.
[ ] It applies a given function to each item in an iterable, distributing the work among the pool's worker processes and collecting results.
 
Question 15
What is the key difference in execution behavior between pool.map() and pool.apply_async()?
[ ] map() is synchronous (blocks until all results are ready), while apply_async() is asynchronous (returns immediately with a result object).
[ ] map() can only handle functions with one argument, while apply_async() handles multiple arguments via args=.
[ ] map() uses threads internally, while apply_async() uses processes when called on a mp.Pool.
[ ] map() requires a callback function for results, while apply_async() does not.
 
Question 16
In the Pool Example (using apply_async without a callback), how are the results from the asynchronous tasks collected into the output list?
[ ] The apply_async function populates the list directly upon completion.
[ ] The results are automatically appended to a globally defined list.
[ ] By iterating through the list of result objects (results) and calling .get() on each object ([p.get() for p in results]).
[ ] The pool.join() method returns the list of results.
 
Question 17
When using pool.apply_async with a callback function, what is the purpose of calling pool.close() followed by pool.join()?
[ ] To signal that no more tasks will be submitted and then wait for all submitted tasks in the pool to complete their execution.
[ ] To immediately terminate all worker processes in the pool without waiting for tasks.
[ ] To trigger the execution of the callback functions for any pending results.
[ ] To restart the worker processes in the pool with updated configurations.
 
Question 18
What is stated as the most significant reason to choose processes over threads in Python, especially for performance-critical applications?
[ ] To simplify communication between concurrent tasks through easier shared memory access.
[ ] To guarantee a specific order of execution for concurrent operations.
[ ] To overcome the GIL limitation for CPU-bound tasks and achieve true parallelism across multiple cores.
[ ] To reduce overall memory consumption and minimize context switching overhead.
 
Question 19
Compared to threads, what is a noted drawback or challenge when using processes?
[ ] Inability to effectively utilize multiple CPU cores for computation.
[ ] Generally less suitable for handling I/O-bound tasks efficiently.
[ ] Higher resource overhead (memory, context switching) and more complex Inter-Process Communication (IPC).
[ ] Lack of fault isolation, meaning a crash in one process often affects others.
 
Question 20
Where must process-safe synchronization primitives like multiprocessing.Lock, multiprocessing.Semaphore, etc., be imported or created from to work correctly across process boundaries?
[ ] The built-in os module.
[ ] The standard queue module.
[ ] The multiprocessing module or a multiprocessing.Manager object.
[ ] The threading module (these are not process-safe).
