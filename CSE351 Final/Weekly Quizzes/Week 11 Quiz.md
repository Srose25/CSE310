Question 1
What is the most significant difference regarding the Global Interpreter Lock (GIL) when comparing CPython threading to C#/.NET threading?
[ ] The GIL affects only I/O-bound operations in C#, whereas it affects CPU-bound operations in Python.
[ ] Python's GIL provides superior parallelism for CPU-bound tasks compared to C#'s model.
[ ] C#/.NET does not have a GIL, enabling threads to execute truly in parallel on multiple CPU cores for CPU-bound work.
[ ] Both CPython and C#/.NET implement an identical GIL mechanism with the same limitations.
 
Question 2
Compared to Python's threading and multiprocessing modules, what library is considered the cornerstone of modern C# concurrency, introducing abstractions like Task and Task<TResult>?
[ ] The System.Threading.Thread class, used exclusively for all concurrency.
[ ] The async and await keywords, which function independently of any library.
[ ] The Task Parallel Library (TPL), found primarily in System.Threading.Tasks.
[ ] Direct manipulation of the System.Threading.ThreadPool.
 
Question 3
Which class in the System.Threading namespace is used to represent and directly create a managed operating system thread in C#?
[ ] Thread
[ ] ThreadPool
[ ] BackgroundWorker
[ ] Task
 
Question 4
In the "ParameterizedThreading" code example, how is the string messageToSend passed to the DoWorkWithParameter method executed by the new thread?
[ ] By setting a public property on the Thread object before starting it.
[ ] It is automatically captured by a lambda expression used to create the thread.
[ ] Through a thread-local static variable accessible only by the worker thread.
[ ] As an object argument passed to the workerThread.Start(messageToSend) method call.
 
Question 5
Which method must be called on a Thread object to make the current thread pause and wait until that specific Thread object finishes its execution?
[ ] Sleep()
[ ] Wait()
[ ] Start()
[ ] Join()
 
Question 6
What is the primary difference in application lifetime behavior between foreground and background threads in .NET?
[ ] There is no functional difference; IsBackground is only used for debugging labels.
[ ] Background threads keep the application alive, while foreground threads do not.
[ ] Foreground threads are automatically terminated when the main thread exits, unlike background threads.
[ ] A .NET application will exit even if background threads (IsBackground = true) are still running, but it will wait for all foreground threads to complete.
 
Question 7
What is the primary purpose of using the lock keyword (which uses System.Threading.Monitor implicitly) in C#?
[ ] To perform atomic read and write operations on integer variables without explicit locking.
[ ] To acquire a mutual-exclusion lock on an object, ensuring only one thread can execute the code block (critical section) at any given time.
[ ] To temporarily pause the execution of the current thread for a specified duration.
[ ] To signal one or more waiting threads that a specific condition has been met.
 
Question 8
Beyond the simple mutual exclusion provided by the lock keyword, what additional advanced synchronization capabilities does the System.Threading.Monitor class offer directly?
[ ] The ability to create locks that span multiple application processes.
[ ] Built-in detection and automatic resolution of potential deadlock situations.
[ ] Optimized locking mechanisms specifically designed for frequent read operations.
[ ] Condition variable support via methods like Wait, Pulse, and PulseAll for complex coordination scenarios.
 
Question 9
What capability does System.Threading.Mutex offer that is generally not available with the lock keyword or Monitor class in C#?
[ ] It can be used for system-wide synchronization between threads in different processes, if given a unique name.
[ ] It provides significantly lower overhead for locking within a single process.
[ ] It automatically releases the lock if the thread holding it encounters an unhandled exception.
[ ] It does not allow specifying a timeout when waiting to acquire the lock.
 
Question 10
What is the main use case for System.Threading.SemaphoreSlim as described in the reading?
[ ] To perform high-performance atomic updates on shared numeric variables.
[ ] To allow threads to signal each other when specific events occur, replacing ManualResetEventSlim.
[ ] To limit the number of threads that can concurrently access a specific resource or execute a particular section of code.
[ ] To provide strict mutual exclusion (only one thread allowed at a time), similar to a lock.
 
Question 11
Which synchronization primitive, like ManualResetEventSlim, is primarily used for signaling between threads, where one or more threads wait (Wait()) until another thread signals (Set())?
[ ] Event Wait Handles (AutoResetEvent, ManualResetEvent, ManualResetEventSlim).
[ ] Mutex.
[ ] ReaderWriterLockSlim.
[ ] SemaphoreSlim.
 
Question 12
In which scenario is System.Threading.ReaderWriterLockSlim particularly advantageous compared to a simple lock?
[ ] When synchronization is needed between threads operating in separate application processes.
[ ] When write operations are significantly more common than read operations.
[ ] When only strict mutual exclusion (one thread at a time for any access) is required.
[ ] When a shared resource is read very frequently by multiple threads but modified (written to) only occasionally.
 
Question 13
What type of operations are provided by the static methods in the System.Threading.Interlocked class?
[ ] Mechanisms for acquiring and releasing locks on file system resources.
[ ] Methods for managing complex, multi-step transactions across several shared variables.
[ ] Tools for creating and managing condition variables for thread signaling.
[ ] Simple, low-level atomic operations (e.g., increment, decrement, add, compare-and-swap) on shared primitive types, often avoiding the need for heavier locking mechanisms.
 
Question 14
What is the central abstraction provided by the Task Parallel Library (TPL) in C# to represent an asynchronous operation?
[ ] System.Threading.ThreadPool.
[ ] System.Action or System.Func delegates.
[ ] System.Threading.Thread.
[ ] Task (for operations without a return value) or Task<TResult> (for operations with a return value).
 
Question 15
What is the most common way to execute a CPU-bound operation asynchronously using the TPL, typically utilizing the ThreadPool?
[ ] ThreadPool.QueueUserWorkItem(state => { /* CPU-bound work */ });
[ ] Parallel.Invoke(() => { /* CPU-bound work */ });
[ ] Task.Run(() => { /* CPU-bound work */ });
[ ] new Thread(() => { /* CPU-bound work */ }).Start();
 
Question 16
Which static method of the Task class allows a thread to block until all tasks within a provided collection have finished their execution?
[ ] Task.FromResult()
[ ] Task.WhenAll() (this method itself is async and returns a task representing the aggregate operation)
[ ] Task.WaitAll()
[ ] Task.WaitAny()
 
Question 17
What is the primary goal of using the async and await keywords when performing potentially long-running operations (especially I/O-bound ones)?
[ ] To force methods marked with async to execute synchronously and block the caller.
[ ] To enable asynchronous operations without blocking the calling thread, making applications more responsive and scalable.
[ ] To provide an alternative syntax for the lock statement for critical sections.
[ ] To achieve true parallelism for CPU-bound computations more easily than using Task.Run.
 
Question 18
When the await operator is applied to a Task that has not yet completed, what is its crucial behavior?
[ ] It throws an InvalidOperationException because the Task is not complete.
[ ] It blocks the current thread synchronously until the awaited Task finishes execution.
[ ] It typically registers a continuation for the rest of the method and returns control immediately to the caller of the async method.
[ ] It cancels the underlying asynchronous operation represented by the Task.
 
Question 19
Why are the collections within the System.Collections.Concurrent namespace generally preferred over standard collections like List<T> or Dictionary<TKey, TValue> when accessed by multiple threads?
[ ] They are designed to be thread-safe, incorporating internal synchronization mechanisms to prevent data corruption during concurrent access and modifications.
[ ] They automatically handle serialization for inter-process communication.
[ ] They strictly enforce a specific access order (like FIFO or LIFO) even during concurrent operations.
[ ] They consume significantly less memory per item stored compared to their standard counterparts.
 
Question 20
Which concurrent collection class is specifically highlighted as being exceptionally useful for implementing producer-consumer scenarios, offering built-in blocking and bounding capabilities?
[ ] ConcurrentBag<T>
[ ] ConcurrentDictionary<TKey, TValue>
[ ] ConcurrentQueue<T>
[ ] BlockingCollection<T>
