A page that provides a detailed explanation of each scheduling methodology you chose to use, and a justification of each choice.

Our choices for scheduling are First-In-First-Out (hereafter referred to as FIFO) and Round Robin (referred to as RR.) We choose these two because there should be a large difference in turnaround time and wait time, which will really show how much of a difference your choice in scheduler makes.

FIFO is the first and easiest form of scheduling, but it has the worst turnaround time. RR is a higher level form of scheduling with a much better rate of turnaround. By using these two in juxtaposition, we will be able to see what a difference each scheduler can make to a program.

FIFO - FIFO is a scheduler that processes the jobs in the order that they have come into the ready-queue. That is to say, the earlier a process arrives, the higher the priority it is assigned. For example: if the order they arrive in the ready-queue is P3, P2, P4, P1, then the order that they will be completed in is P3, P2, P4, P1. P3 has the highest assigned priority; P1 has the lowest. If two processes arrive at the same time, then the one with the lowest ID will take priority. It is the most simple scheduler to implement, but it does not have great overall turnaround or wait times.

RR - RR is a scheduler that gives each process an predetermined, equal amount of time to complete. This amount of time, called a quantum or slice, is fixed and is determined by the programmers. All processes have the same priority (0).