Memory Address
CPU Cycles (aka CPU time)
CPU Priority ER NI nice value -> to assign a different cpu priority:

'''

	Example to lower the priority:

	renice 16 [-p <PID>]

	where <PID> is the process ID

	example: "renice 20 -p 1919"

'''
        # identity :PID (Process ID) and user
	student@mysql-debian:~$ ps aux | grep term
        student   2266  0.3  0.6 412552 28020 ?        Sl   13:16   0:00 /usr/lib/gnome-terminal/gnome-terminal-server
                                                                           |
                                                                           |--full path of command taht started the process


        student   2429  0.0  0.0  12728  2232 pts/0    S+   13:19   0:00 grep term
	   |        |
	   |	    |
	   |	    |
	   |        |--This is the Process ID (PID)
	   |
	   |---This is the user id of the owner process (UID)



'''Processes strated by other processes
For a visulization of inheritance/which processes started wchich processes use "pstree"
