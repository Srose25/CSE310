Question 1
In the Boss-Worker pattern, what is the primary responsibility of the "boss"?
[ ] Executing the tasks received from worker threads.
[ ] Consuming results produced exclusively by other bosses.
[ ] Directly communicating results back to external clients.
[ ] Distributing tasks to worker threads and potentially managing them.
 
Question 2
What is the main role of the "worker" threads in the Boss-Worker pattern?
[ ] To manage the lifecycle of the boss thread.
[ ] To aggregate results from other worker threads.
[ ] To create and distribute tasks to the boss thread.
[ ] To receive tasks from the boss and execute them independently.
 
Question 3
In the provided Boss-Worker code example, how does the boss typically distribute tasks to the workers?
[ ] By directly calling methods on each worker thread object.
[ ] By writing tasks to a shared file accessed by workers.
[ ] By putting task descriptions into a shared queue.Queue.
[ ] By using multiprocessing.Pipe for each worker.
 
Question 4
What do "producer" threads do in the Producer-Consumer pattern?
[ ] Directly send data to clients without using a buffer.
[ ] Manage the lifecycle of consumer threads.
[ ] Generate data or tasks and place them into a shared buffer or queue.
[ ] Retrieve data from a shared buffer and process it.
 
Question 5
What is the role of "consumer" threads in the Producer-Consumer pattern?
[ ] Create the shared buffer used for communication.
[ ] Retrieve data or tasks from a shared buffer or queue and process them.
[ ] Generate data and place it into the shared buffer.
[ ] Signal producers to stop generating data.
 
Question 6
What is a primary benefit or purpose of the Producer-Consumer pattern?
[ ] Eliminating the need for any shared buffer between threads.
[ ] Decoupling the rate of data generation (production) from the rate of data processing (consumption).
[ ] Ensuring that producers always run faster than consumers.
[ ] Guaranteeing exclusive access for producers over consumers.
 
Question 7
What distinguishes the Bounded Buffer pattern from the basic Producer-Consumer pattern?
[ ] Only one producer and one consumer are allowed.
[ ] The shared buffer has a fixed, maximum size.
[ ] The shared buffer has an unlimited capacity.
[ ] No synchronization is required between producers and consumers.
 
Question 8
Under what condition will a producer block (wait) in the Bounded Buffer pattern?
[ ] When the shared buffer is full.
[ ] Only when the buffer size is explicitly set to zero.
[ ] Whenever a consumer is accessing the buffer.
[ ] When the shared buffer is empty.
 
Question 9
Under what condition will a consumer block (wait) in the Bounded Buffer pattern?
[ ] Whenever a producer is adding an item to the buffer.
[ ] When the shared buffer is full.
[ ] Only when explicitly paused by a producer thread.
[ ] When the shared buffer is empty.
 
Question 10
What is the typical role of the "server" in the Client-Server pattern?
[ ] To act solely as a passive intermediary, forwarding requests between different clients.
[ ] To listen for incoming client connections, process client requests, and send back responses.
[ ] To execute computationally intensive tasks locally based on client commands without sending responses.
[ ] To actively initiate connections to multiple clients and request data or services from them.
 
Question 11
What do "clients" typically do in the Client-Server pattern?
[ ] Manage the server's resources and delegate request processing tasks.
[ ] Provide essential services or data to the server upon the server's request.
[ ] Listen for incoming connections from other clients to form a peer-to-peer network.
[ ] Initiate connections to the server, send requests for services or data, and receive responses.
 
Question 12
What is the main synchronization challenge in the Reader-Writer problem?
[ ] Preventing reader threads from accessing the resource whenever any writer thread is waiting.
[ ] Allowing multiple reader threads to access a shared resource concurrently while ensuring that writer threads have exclusive access.
[ ] Guaranteeing that only one reader or one writer can access the resource at any given moment
[ ] Always giving writer threads priority access over any waiting reader threads.
 
Question 13
In reader-priority solutions to the Reader-Writer problem, which group (readers or writers) might potentially face starvation if there is a continuous stream of incoming readers?
[ ] Writers
[ ] Both readers and writers face equal risk of starvation.
[ ] Neither group, as reader-priority solutions inherently prevent starvation.
[ ] Readers
 
Question 14
In the classic Dining Philosophers problem, what must each philosopher acquire simultaneously to be able to eat?
[ ] Explicit permission from all other philosophers currently seated at the table.
[ ] A fresh bowl of rice delivered by a central serving mechanism.
[ ] A single, unique chopstick assigned exclusively to that philosopher.
[ ] Two chopsticks (specifically, the ones immediately to their left and right).
 
Question 15
What classic concurrency issue is primarily illustrated by the Dining Philosophers problem if not implemented carefully?
[ ] Livelock, where philosophers repeatedly pick up and put down their chopsticks in a conflicting pattern without ever eating.
[ ] Starvation, where philosophers who think for too long never get a chance to pick up chopsticks.
[ ] Deadlock, where each philosopher acquires one resource (their left chopstick) and waits indefinitely for the other resource held by their neighbor.
[ ] Race conditions related to accessing the shared central food supply.
 
Question 16
In the Sleeping Barber problem scenario, what does the barber do when there are no customers waiting in the shop chairs and none currently being served?
[ ] Practices cutting hair on a mannequin head continuously.
[ ] Goes to sleep in the barber chair until a customer arrives and wakes him.
[ ] Reads a newspaper or magazine while remaining awake in the chair.
[ ] Leaves the shop premises entirely until summoned by a waiting customer.
 
Question 17
What happens to a potential customer arriving at the barber shop described in the Sleeping Barber problem when all the waiting room chairs are already occupied?
[ ] The customer waits standing near the doorway until a chair becomes available.
[ ] The customer gives up and leaves the shop immediately without getting a haircut.
[ ] The customer asks another waiting customer to share their chair.
[ ] The customer bypasses the waiting room and wakes up the sleeping barber directly.
 
Question 18
In the Cigarette Smokers problem, what does the "agent" entity provide in each cycle?
[ ] Only one of the three ingredients, chosen at random each time.
[ ] All three necessary ingredients, allowing any smoker to proceed immediately.
[ ] A fully pre-rolled cigarette distributed to one randomly selected smoker.
[ ] Two out of the three distinct ingredients (e.g., tobacco and paper, but lacking matches) required to make a cigarette.
 
Question 19
What core concurrency challenge is highlighted by the synchronization requirements in the Cigarette Smokers problem?
[ ] Coordinating complex conditions to ensure the correct smoker (the one with the third ingredient) is signaled and avoids deadlock or starvation.
[ ] Managing the inherent randomness of the agent's resource selection process fairly.
[ ] Preventing the smokers from attempting to share their initial ingredient with each other.
[ ] Distributing the three ingredients among the smokers as efficiently as possible.
 
Question 20
What is the fundamental technique employed in Monte Carlo simulations?
[ ] Constructing highly detailed, deterministic physical models of the system under investigation.
[ ] Using repeated random sampling of inputs or processes to obtain numerical results or statistical estimates
[ ] Applying graph traversal algorithms to find optimal paths or solutions.
[ ] Deriving exact solutions by solving complex mathematical equations analytically.
