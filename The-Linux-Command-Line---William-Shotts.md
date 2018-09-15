### Source 
The Linux Command Line

# Ch 8 : Advanced Keyboard Tricks

## History Expansion

```bash
$ !!
``` 
> Repeat the last command
```bash
$ !$ 
```
> Repeat the arguments to the last command

# Ch 9 : Permissions

## Changing Your Password

```sh
$ passwd <user>
```

# Ch 10 : Processes

## How a Process Works

When the system starts up, the kernel launches a program called *init* (found under /etc/init/), which in turn launches system services (like wifi, bluetooth etc.) in the form of *daemon programs*. The kernel assigns PIDs for each process, which are incremental in nature. init has PID 1. 

## Viewing processes
```bash
$ ps
```
The *TIME* field shows the CPU time consumed by the process.
```bash
$ ps x
```
The x option tells ps to display all processses regardless of what terminal they are running on.

The *STAT* field shows the status of the process: *R* - running process; *S* - Sleeping process; *D* - Uninterruptible sleep (waiting for I/O device)
```sh
$ ps aux
```
This shows more info, inlcuding processes run by other users like root and *%MEM*.

## Controlling Processes

### Pushing a Process to the Background
```bash
$ xlogo &
```
> Pushes the process to the background.

![xlogo](https://github.com/ajithkrishnan/Notes/tree/master/media/Linux/Linux-1.png)

The output means a job 1 (this is called a jobspec) has been started with PID 29525.
```bash
$ jobs
```
>Lists the running jobs.
```sh
$ bg %1
```
Pushes a job to the background. Useful if the & sign was not added initially.

### Bringing a Process back to the Foreground
```sh
$ fg %1
```
The no. specifies the job no. of the process.

## Signals
```sh
$ kill -9 <PID>
```
>Sends the KILL signal to the kernel directly instead of the target program.
```sh
$ killall -9 xlogo
```
>Kills multiple xlogo process which are running. 

# Ch 11: The Environment

Programs often use configuration files to save their settings or to adjust their behaviour. Sometimes they look into the values stored in the environment by the shell.

```sh
$ alias | less
```
> Displays all the aliases

**PATH** - A colon seperated list of directories which are searched when the name of an executable program is entered. Only these directories will be searched. These are mostly **bin** directories.  

## How is the Environment Established?

At system startup, the bash program is launched which in turn reads configuration scripts called startup files. The order in which these files are read depends on whether the shell session is a login shell session(Where the username and password is required) or a non-login shell session(When we start a shell session in the GUI).

### Startup Files for Login Shell Sessions
> **/etc/profile** - global configuration file for all users
 
> **~/.profile** - User specific configuration script (or ~/.bash_profile). Can override the global file. If this file cannot be found, then bash attempts to read ~/.bash_login or ~/.profile (in this order)

### Startup Files for Non-Login Shell Sessions
> **/etc/bash.bashrc** - Global config. script

> **~/.bashrc **- User configuration script

```sh
$ export PATH
```
> This command tells the shell to make the contents of the PATH variable available to its child processes.

