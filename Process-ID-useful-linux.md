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

# multithread code
`<?php `
`class Process{`
    `public $pid;`
    `public $command;`
	`private $errorFile;`
	`public $logstatus = [];`

    `public function __construct($cl=false,$errorFile = false){`
		`if($errorFile != false){`
			`$this->errorFile = $errorFile;`
		`}`
        `if ($cl != false){`
            `$this->command = $cl; `
            `$this->runCom();`
        `}`
    `}`
    `private function runCom(){`
        `//$command = 'nohup '.$this->command.' > /dev/null 2>&1 & echo $!';`
		`//$command = ''.$this->command.' 1>&2 > /auto/cam/web/wwwin-cam/html/acp/api/processmanagement/temp/out.txt & echo $!';`
		`$command = 'nohup '.$this->command.'> '.$this->errorFile.' & echo $!';`
		`//bg %1 >/tmp/stdout 2>/tmp/stderr `
		`//ps -o pid,%cpu,%mem,state,start -p 123`
		`//pidof php`
        `exec($command ,$op);`
		`//print_r($op);`
        `$this->pid = (int)$op[0];`
    `}`

    `public function setPid($pid){`
        `$this->pid = $pid;`
    `}`

    `public function getPid(){`
        `return $this->pid;`
    `}`

    `public function status($nottoday_yesterday =false){`
        `//$command = 'ps -p '.$this->pid;`
		`$command = 'ps -o pid,%cpu,%mem,state,start,user,command -p '.$this->pid;`
        `exec($command,$op);`
        `if (!isset($op[1])){`
			`$this->logstatus = [];`
			`return false;`
		`}else{`
			`if($op[1]){ `
`$op[0] = str_replace(' ','|',trim($op[0]));`
`$op[1] = str_replace(' ','|',trim($op[1]));`
`$arrFirst = explode('|',trim($op[0]));`
`$arrFirst = array_filter($arrFirst);`
`$arrFirst = array_values($arrFirst);`
`$arrSecond = explode('|',trim($op[1]));`
`$arrSecond = array_filter($arrSecond);`
`$arrSecond = array_values($arrSecond);`
`$arrSet = [];`
`$arrSet['pid'] = $arrSecond[0];`
`$arrSet['cpu'] = $arrSecond[1];`
`$arrSet['mem'] = $arrSecond[2];`
`$arrSet['state'] = $arrSecond[3];`
`$dateStr = '';`
`$dateStr = date('d-m-Y').' '.$arrSecond[4];`
`//$arrSet['started'] = (time() > strtotime($dateStr))?$arrSecond[4].' '.$arrSecond[5]:$arrSecond[4];`
`$arrSet['started'] = $nottoday_yesterday?$arrSecond[4].' '.$arrSecond[5]:$arrSecond[4];`
`$arrSet['user'] = $nottoday_yesterday ? $arrSecond[6]:$arrSecond[5];`
`$cmd =$nottoday_yesterday? $arrSecond[7]:$arrSecond[6];`
`for($i=$nottoday_yesterday?8:7;$i<=count($arrSecond);$i++){`
`$cmd .=' '.$arrSecond[$i];`
`}`
`$arrSet['cmd'] = $cmd; `
`$this->logstatus = $arrSet;`
`}`
         `return true;`
		`}`
    `}`

    `public function start(){`
        `if ($this->command != '')$this->runCom();`
        `else return true;`
    `}`

    `public function stop(){`
        `$command = 'kill -9 '.$this->pid;`
        `exec($command);`
        `if ($this->status() == false)return true;`
        `else return false;`
    `}`
`}`
`?>`
