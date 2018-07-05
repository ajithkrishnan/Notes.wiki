# DOCKER

## CHEATSHEET

https://github.com/wsargent/docker-cheat-sheet

## INTRODUCTION

### Containers

The process running inside a container only have access to the bare bones Linux distro which has been defined in the image (Dockerfile). It can only access the resources it is allowed to. 

### Visualization

Since docker uses the physical resources of the local system and since ROS is a distributed system, we can use the visualize data on the local system with inputs from the docker container. To visualize, simple change the $ROS_MASTER_URI and $GAZEBO_MASTER_URI addresses of the local system to the the addresses in the docker container. (use ifconfig to get the IP addresses; port nos. are standard for the ROS (11311) and Gazebo (11346)).

![Figure 1.1](https://github.com/ajithkrishnan/Machine-Learning/blob/master/media/Docker/docker1.png)

![Figure 1.2](https://github.com/ajithkrishnan/Machine-Learning/blob/master/media/Docker/docker2.png)

Launch **gzserver** on the docker container terminal and launch **gzclient --verbose** in the local terminal. Make sure to set the same GAZEBO_MASTER_URI on both the terminals (docker container and localhost).

Run **gzserver --verbose**  to get a detailed view of the execution.

**roscore &** launches roscore in the background. This enables us to run other commands in the same terminal. To terminate a background process, we must use **top** followed by **kill <roscore_PID>.**

- Source : (https://answers.ros.org/question/197750/whats-the-function-of-the-symbol-after-roscore/)

Use **ping <ip_address_of_client/server>** to see if a connection has been established between client and server.

If there are multiple systems trying to communicate with each other, each of them should have the same ROS_MASTER_URI (same as the address of the system on which roscore is running; this basically tells a Node where the Master is) and ROS_IP set to their own individual IP addresses. If the value is set to localhost, the ROS component will bind only to the loopback interface. This will prevent remote components from being able to talk to the local component. 

GAZEBO_MASTER_URI may not be set on the client or the server. In this case, set the environment variable manually on both the systems.

- Use command **xterm** in the docker container to launch the x11 terminal.

- Use command **glxinfo** in the docker container to get the info about OpenGL.

- **export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/mesa/libGL.so** : prevents fallback (execute in the container)

If the build process fails, the image created will be corrupted and the **name** and **tag** of the image will appear as <none>. Do not delete this intermediate image. On re-building the image (after editing the Dockerfile), the build process will begin from the intermediate image and not from the beginning. 

- **RUN /bin/bash "source ~/.bashrc"** : to execute the **source** command

## GUI WITH DOCKERS

### Source 

- https://medium.com/@SaravSun/running-gui-applications-inside-docker-containers-83d65c0db110

- http://fabiorehm.com/blog/2014/09/11/running-gui-apps-with-docker/

## NVIDIA-DOCKER

### Source

- https://github.com/NVIDIA/nvidia-docker/wiki/Installation-(version-1.0) 

- https://github.com/NVIDIA/nvidia-docker/wiki/nvidia-docker-plugin

**nvidia-docker run --rm nvidia/cuda nvidia-smi**

**nvidia-docker run --rm nvidia/cuda nvcc -V**

## DOCKERFILE

### RUN

The commands executed in a RUN command are not persistant. The RUN command starts a new child shell (bash or sh) and executes the shell commands and then exits the shell. The next RUN command will start a new child shell which will not carry on the environment variables from the previous child shell. This proves to be a hindrance when executing the **catkin_make** command. 

A solution would be to source the setup.sh file in the same RUN command as the **catkin_make**. 

### ENTRYPOINT

Another solution to the **catkin_make** problem stated above would be to create a shell script which sets the environment variables for ROS and then set this shell script as the entrypoint to the Docker image. So when the Docker container is run with the bash command, the interactive shell that opens already has the ROS ENVIRONMENT variables. Then **catkin_make** can be run inside the container.