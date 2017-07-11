### Linux
Linux statistics and monitoring commands

* Top - CPU usage, Memory usage, Swap Memory, Cache Size, Buffer Size, Process PID, User, Commands etc.
``` 
# top 
```

* VmStat - virtual memory, kernerl threads, disks, system processes, I/O blocks, interrupts, CPU activity
```
vmstat
```

* Lsof - disk files, network sockets, pipes, devices and processes
```
lsof
```

* Netstat - incoming and outgoing network packets
```
netstat -a
```

* Iostat - system input and output storage device statistics
```
iostat
```

* lsblk - Block Device Information
```
lsblk
```

* lsusb - USB Controllers Information
```
lsusb
```

* lspci - PCI Devices Information
```
lsusb
```

* fdisk - File System Information
```
fdisk 
```


### JVM 
JVM related statistics and monitoring commands.

#### JVM Memory info
jmap -heap PID

#### JVM Statistics
jstat -gc PID
