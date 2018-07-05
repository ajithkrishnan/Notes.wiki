# SOFTWARE RENDERING

### SOURCE 

(https://en.wikipedia.org/wiki/Software_rendering)

It is the process of creating an image from a model. It is the last step in the animation process and gives the final appearance to the models, like shading, reflections, shadows, motion blurs etc.

Rendering is of two types: **real-time rendering**(online rendering) and **pre-rendering**(offline rendering)

- **real-time rendering**: render in the matter of milliseconds. eg. Video games
- **pre-rendering**: rendering each frame takes hours or days. eg. Movies with CGI

## SOFTWARE FALLBACK

For various reasons like hardware failure, broken drivers etc. sometimes we have to configure the CPU to assume some or all of the functions of the GPU. This is called software fallback.

# OPENGL

### SOURCE 

[OpenGL wiki](https://www.khronos.org/opengl/wiki/FAQ)

## WHAT IS OPENGL?

OpenGL is the **specification** for a rendering system. It defines the API through which the client application can control the system. 

Hardware vendors like NVIDIA write implementations of the OpenGL rendering system. These implementations are called **drivers**. The drivers convert OpenGL API commands into GPU commands.

OpenGL API only deals with rendering graphics. It cannot provide functions for GUI, animations etc. GLUT is a library used to create a OpenGL window.

OpenGL does not have a source code. It is just a set of specifications available on the official Khronos Group website. Unlike ISO standards, the OpenGL specifications are open source. **Mesa3D** is an open source implementation of OpenGL.

# COMMANDS

- **python -c 'import tensorflow as tf; print(tf._version_)'** : option **c** terminates the option list and passes the program as a string.
- **nproc --all** : returns the total number of processors in the CPU (use this with the **make** command)
- **rm -rf /path/to/directory** : removes write protected files (use this to remove git cloned repositories)

# SYSTEMMD

### Source 

https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units

## SYSTEMMD 

Systemmd is an init system for linux based OS. An init system is responsible for initializing certain components/services after the Linux Kernel has booted. The targets of systemmd are called **units** and these units are represented by files called **unit files** (eg. bluetooth.service). 

## SERVICE MANAGEMENT

The service management for systemmd is done using the **systemctl** command.

- **sudo systemctl start application.service** : starts the service
- **sudo systemctl stop application** : stops the service (we can omit the extension .service, systemctl automatically detects it)
- **sudo systemctl restart application** : restarts a stopped service
- **sudo systemctl reload application** : reloads the configuration files of the service without restarting (only if it has this functionality)

## TTY - TeleTypeWriters

### Source

https://www.youtube.com/watch?v=-Ul-f3hPJQM

https://askubuntu.com/questions/481906/what-does-tty-stand-for 

https://www.youtube.com/watch?v=07Q9oqNLXB4

https://askubuntu.com/questions/14284/why-is-a-virtual-terminal-virtual-and-what-why-where-is-the-real-terminal

tty is used to refer to virtual consoles(or terminals) and not the GUI based terminals. One of the applications for tty sessions is when the GUI terminal freezes, we can drop down to the tty session and kill the process using **htop** or **top**.

The tty terminals can be accessed using **Ctrl+Alt+F1** through **Ctrl+Alt+F6**. **Ctrl+Alt+F7** toggles between GUI and tty. 

