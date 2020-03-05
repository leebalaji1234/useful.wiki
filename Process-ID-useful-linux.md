https://www.garron.me/en/bits/find-process-id-pid-program.html

https://linuxjourney.com/lesson/monitor-processes-ps-command
# PID STATUS
`cat /proc/50776/status`
# PID of PHP
`pidof php`
# PID of php count
`pidof php | wc -w`
# **PROCESS OUTPUT**
 `ps -o pid,%cpu,%mem,state,start,user,command -p 50776`
* > USER: The effective user (the one whose access we are using)
* > PID: Process ID
* > %CPU: CPU time used divided by the time the process has been running
* > %MEM: Ratio of the process's resident set size to the physical memory on the machine
* > VSZ: Virtual memory usage of the entire process
* > RSS: Resident set size, the non-swapped physical memory that a task has used
* > TTY: Controlling terminal associated with the process
* > STAT: Process status code
* > START: Start time of the process
* > TIME: Total CPU usage time
* > COMMAND: Name of executable/command

Process status code
----------------
* R: running or runnable, it is just waiting for the CPU to process it
* S: Interruptible sleep, waiting for an event to complete, such as input from the terminal
* D: Uninterruptible sleep, processes that cannot be killed or interrupted with a signal, usually to make them go away you have to reboot or fix the issue
* Z: Zombie, we discussed in a previous lesson that zombies are terminated processes that are waiting to have their statuses collected
* T: Stopped, a process that has been suspended/stopped

