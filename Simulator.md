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