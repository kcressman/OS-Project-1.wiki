<!-- A page that provides a detailed explanation of your overall simulator and how it works. Make sure you discuss major data storage components, pieced of functionality, and side organization. Please do not just post large screenshots of your code. Diagrams of your program, such as UML diagrams or data flow diagrams, are strongly encouraged, though they still need to be described in the report. -->

The first task for our simulation will be modeling the system the simulation will take place within. The system will include four processors and depending on the scenario, each processor will assume varying attributes. Forty processes will be instantiated to run on the four available processors depending on the resources available. A single instance of each processor and process will look like this: 

<ul>
<li>Processor</li>
<ul>
<li>Speed (3 or 4 GHz)</li>
<li>Memory Available (2, 4 or 8 GB)</li>
</ul>
</ul>
<ul>
<li>Process</li>
<ul>
<li>ID</li>
<li>Service Time (10*10^6 - 10*10^12 cycles)</li>
<li>Memory Requirements (1 - 8 GB)</li>
<li>Wait Time</li>
<li>Total Time (service + wait)</li>
</ul>
</ul>

For scenario 1 of the simulator which each of the 4 processors has 3Ghz of speed and 8GB of memory. It was capable of accepting each process. For the First In First Out it was the easiest to implement. Everything was stored in vectors because arrays use a fixed amount while vectors do not. Structs were also used to hold different data types for the processors and process objects. They were ways to access because they can be managed using indices. The structs for the processes were randomly assigned a long int vector for its service time because the number value was so great. The structs for the processors also had long int vectors assigned to hold its speed and an int to hold its memory.
Scenario 1 FIFO:
- A loop was made from 1 - 4 to be the processors. It was the inner loop for the outer loop of 40 for the processes. Since the struct for this was ordered upon entry every process was able to go its full time. 

Scenario 1 RR:
- A copy of the starter vector that stored the service times were made. A copy needed to be made because it must be stored to subtract what is left to then get the processes appropriate wait time which is the arrival of the process plus the exit of the 1st time it entered the system minus its nth arrival. This all depends on how many times it needs to reenter the system. Since Round Robin was used it needs a quantum to let it know how long it can run and then be kicked out until its next turn. Once the service time drops below the quantum that number gets stored as the exit but the quantum does not change. Once the first time through the 40 processes a new function was created to use recursion and store the extended data of the processes that did not finish.