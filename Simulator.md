<!-- A page that provides a detailed explanation of your overall simulator and how it works. Make sure you discuss major data storage components, pieced of functionality, and side organization. Please do not just post large screenshots of your code. Diagrams of your program, such as UML diagrams or data flow diagrams, are strongly encouraged, though they still need to be described in the report. -->

## The System ##
The first task for our simulation was to model the system the simulation will take place within in a way where the different scenarios and strategies could be set modularly. The system includes four processors and depending on the scenario, each processor will assume varying attributes. Forty processes are then instantiated to run on the four available processors depending on the scenario the user selects. For our implementation, we used structs for both of these:

<ul>
<li>Processor Struct</li>
<ul>
<li>Speed (3 or 4 GHz)</li>
<li>Memory Capacity (2, 4 or 8 GB)</li>
<li>Memory Available (remaining memory resources not in use)</li>
</ul>
</ul>
<ul>
<li>Process Struct</li>
<ul>
<li>ID</li>
<li>Service Time (10*10^6 - 10*10^12 cycles)</li>
<li>Memory Requirements (1 - 8 GB)</li>
<li>Wait Time</li>
<li>Remaining Time (service time - attained time)</li>
<li>Completed Time (what cycle the process finished on)</li>
</ul>
</ul>

## Strategies and Scenarios ##
Scenario 1 FIFO:
- A loop was made from 1 - 4 to be the processors. It was the inner loop for the outer loop of 40 for the processes. Since the struct for this was ordered upon entry every process was able to go its full time. 

Scenario 1 RR:
- A copy of the starter vector that stored the service times were made. A copy needed to be made because it must be stored to subtract what is left to then get the processes appropriate wait time which is the arrival of the process plus the exit of the 1st time it entered the system minus its nth arrival. This all depends on how many times it needs to re-enter the system. Since Round Robin was used it needs a quantum to let it know how long it can run and then be kicked out until its next turn. Once the service time drops below the quantum that number gets stored as the exit but the quantum does not change. Once the first time through the 40 processes a new function was created to use recursion and store the extended data of the processes that did not finish.

Scenario 3 FIFO:
For the process list container, the queue C++ library was utilized as it automatically handles the FIFO process as items are popped off of the queue. Each process progresses through its cycles based on the varying speed of the processors in this scenario until it completes its remaining service time and then the next process takes over as resources are freed up. When a new process is introduced from the queue, it's popped from the process list's queue, the current number of cycles elapsed is added to its wait time and then it is added to a completed queue when its remaining cycles get to 0. 

Scenario 3 RR:
This scenario also utilized the queue library. Since the round robin limits each processor to run for a certain set of cycles before yielding to the next, the process progresses based on the quantum. To get wait times, the cycle when the process completes is recorded and its service time is deducted to get the wait. The remaining time is used to both keep track of the progress as well as denote processes that have completed and will need to be skipped while looping through the queue. To facilitate looping through the queue, processes are added back to the end using emplace() method from the queue library when they have remaining cycles to complete. Otherwise, they're added to a second queue of all completed processes to reference later when the results are tallied. 