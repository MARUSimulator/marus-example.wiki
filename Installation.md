# Introduction
Robot system simulation has been recognized as a one of the most important research tools for robotics development because it provides a complete development environment to model, program and simulate robots. The rapid development of the commercially available computers gave the modern simulator platforms a wide variety of opportunities:

* accelerate the engineering design cycle, and reduce its costs
* provide an accelerated, safe, and fully controlled virtual testing and verification environment
* generate, expeditiously and at low cost, large amounts of training data for machine learning
* facilitate the development of more intelligent robots
* facilitate the understanding of human–robot interactions

Many different simulation platforms, both paid and open source, can be found for robot system simulation, depending on the research domain and specific use case. One of the most widely used simulator for general purpose robotics is the open sourced and ROS developed [Gazebo simulator](https://gazebosim.org/home). While it is great for most use cases, we found that for underwater and on-water robotic simulation it is lacking support for realistic visual data. While many simulators offer a sandbox approach to simulation that facilitates safe testing environment, but they are lacking in tools that enable collecting data for training and validating machine learning algorithms. Our motivation is having a simulator that can offer advanced capabilities of generating realistic environment allowing for closer-to-reality validation and verification of applications developed for maritime vehicles. Additionally, we want a simulator that can utilize the use of XR (AR/VR) headsets to enable virtual remote vessel operation or to simulate diving experience with human-robot interaction. With that in mind, we decided to use Unity. Although, it is not a robotics simulation tool, it’s game engine capabilities offer high-end graphics, GPU utilization for parallelizable computations, simplicity of test scene design, implementation and configuration and many already internally developed tools for simulation physics simulation. Unity’s popularity is backed up with a very broad and versatile community that provides many examples and their own solutions for common problems in game design. Among many capabilities, there are few that caught our interest: ocean simulation with dynamic waves and object interaction; realistic lighting simulation, ease of generating surrounding scenery. We developed our solution to connect and bidirectionally communicate from ROS system to
Unity simulator exploiting gRPC networking framework. With it we extended Unity’s physics engine with water body physics (buoyancy, currents, waves, etc.), robotic sensors, thrusters, motors, data recording and visualization tools. Simulator in it’s current state is already used for most of our projects. More advanced features and sensors are still in active development. We plan to extend it’s domain of operation to other classes of robots, land or aerial.



## Architecture overview
Communication between robot simulator and robot control algorithms is implemented as a separate project. Since currently robotic community is transitioning from using ROS to using ROS2, a ROS-agnostic communication solution is required so it can be just plugged-in as a separate node inside distributed robotic system. On the other side, depending on the user use case, one can use many different simulator solutions for the robotic system simulation, either as a full-blown simulator or as a simulated part of a larger distributed system, e.g. simulation of a complex physical model
implemented in Matlab that is a part of larger simulated world that is implemented in Unity. Exactly for those reasons [gRPC](https://grpc.io/) is used as a communication framework. It offers a simple service and message definition using Protocol Buffers and works across many different platforms that are implemented using different programming languages. Once a communication model (services, remote procedures, messages, etc.) are implemented, they can be compiled to the programming language of choice and only service callback implementation is left to be implemented on the server side. Once a communication models are established, ROS does not care whether from the other side is Unity or some other simulator. Same is true conversely - Unity does not care whether ROS, ROS2 or some other robotic backend is used. ROS backend communicates with MARUS client via gRPC as can be seen in the figure 1. On the ROS side one instantiates the gRPC adapter server that is also a ROS node which acts as a proxy. ROS adapter node can receive data from MARUS and distribute it to the corresponding ROS topics. MARUS can also subscribe to the ROS topic and receive data directly from ROS.
![Unity - ROS communication](https://github.com/MARUSimulator/marus-example/assets/7031963/ed64bede-9906-440b-bc5b-2f8777e822cd)

gRPC offers data streaming capabilities for server requests and/or for server response. One of the most common communication patterns between ROS and a simulator is sensor data streaming. Once gRPC node is run on the ROS side, Unity opens a session for sensor streaming and can stream sensor readings using gRPC communication framework. Communication from ROS to MARUS is also possible, but it is instantiated from the MARUS. Simulator client sends a request that it wants to receive data stream from a named ROS topic. So, ROS can not initiate a communication between MARUS and ROS, but communication is bidirectional.

## Simulator capabilities

Unity offers simple and intuitive UI tool for virtual world generation which makes it a perfect choice for robotic test scene creation. Since it is a widely popular game engine, it comes with solutions for any platform support, for rendering, lighting, and physics in 3D virtual environment, together with the Asset Store, where a large community shares their code, models and solutions. Specifically for marine robot simulation, a variety of sensors and sensor types are implemented and actively being developed on. Here are listed most commonly used ones that are implemented and tested:

* IMU - measures linear acceleration, as well as angular velocity and orientation
* GNSS - gives geolocation of the object
* Camera - images and video footage
* Depth - measures depth of the object underwater
* Range - measures range to the object in front of it
* 3D Lidar - gives 3D point cloud around it
* Sonar (Primitive) - gives range and bearing to the object it follows
* Sonar3D (Primitive) - using ray tracing, gives 3D point cloud
* Sonar2D (Primitive) - using ray tracing, gives 2D point cloud
* Acoustic modem - transmits and receives acoustic messages
* AIS - ship tracking  
For robot actuation, there are multiple controllers implemented, and more being
developed:

* Keyboard controller - generates speed using keyboard keys
* Thruster - generates force (given datasheet)

For 3D scene setup and visualization a community-developed water shader was improved. It can generate water waves from which a static pressure can be calculated for any point underwater. Based on that, a buoyancy force is calculated and applied for every object submerged in the water. In the scene, also a sea currents and other noises and disturbances can be applied to the objects. For more advanced ocean system features we bought "Crest Ocean System" asset from community store. It offers: simulated light transport including reflection, refraction, scattering, caustics approximation, shadows; highly configurable wave generation (Gerstner or FFT); dynamic wave-object interaction; ocean currents; configurable underwater rendering and many more features. For visualization, we developed support for displaying common objects in robotics: coordinate systems, paths, point clouds, etc. similar to the ROS RViz 3D visualizer. One can also sync simulator coordinate systems to the ROS tf coordinate systems for them to be displayed in the MARUS. For many real world applications, the simulator must be able to perform simulation in time that is faster/slower then the real time. MARUS can set and control simulation speed while simulation is running. Faster-then-realtime simulation is used for simulating many test cases as fast as possible, but one has to be careful because faster simulations perform less frames per second and simulations are not as accurate. Slower-then-realtime simulation is used when computation time of a simulation subsystem is significant and simulator is not able to produce enough frames
per second.
Future work will be oriented to the extension of sensors, actuators and tools for simulation controls for more realistic and visually attractive simulation. We would also like to extend our toolbox to a wider domain of robotics, e.g. drones, wheeled robots or legged robots for simultaneous simulation of multi-physics robotic systems.

# Linux installation

There are two possibilities for the installation of MARUS in Linux OS: "Normal installation" and "Docker installation". It is suggested to try setting up "Docker installation" for testing because it is quicker and easier to setup. 

## Normal installation

### **Requirements**
* Make sure you have git-lfs installed on your system `sudo apt install git-lfs` 
* Make sure your [ssh key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) is added to GitHub! If not you will get "Please make sure you have the correct access rights
and the repository exists" error when trying to build submodules in the later part of the installation 

* [UnityHub](https://docs.unity3d.com/hub/manual/InstallHub.html#install-hub-linux)
* Unity Editor (you can do it through UnityHub) - version indicated on [marus-core](https://github.com/MARUSimulator/marus-core). At first UnityHub run you will get popup as shown in the following.
  *  You can skip this window at this point, and install unity editor later. When you try to opet marus-example project UnityHub will recognize which editor version is project using and recommend installation for you.

<img src="https://github.com/MARUSimulator/marus-example/assets/7031963/9c8db821-d1a2-45df-be6e-af2bc667bc1a" alt="install_editor" width="60%" height="60%" name="install_editor" style={  display: block;
  margin-left: auto;
  margin-right: auto;
  width: 50%;}/>

* Blender - install with `sudo apt install blender`


### **Setup marus-example project**
The best way to install the simulator is by downloading an example Unity project.
    
* Clone [marus-example](https://github.com/MARUSimulator/marus-example) repository to your preferred folder.
  * `git clone git@github.com:MARUSimulator/marus-example.git`
* After cloning, run following command in the `marus-example` directory to pull `marus-core` submodule:
  * `git submodule update --init --recursive`
    * If you get "Please make sure you have the correct access rights and the repository exists" error make sure your ssh key is generated and added to GitHub.
* When properly cloned, `marus-example` should have non-empty `marus-core` repository inside Assets folder.
* After everything is cloned successfully, import the project in UnityHub:
  * Open UnityHub 
  * Under Projects tab press Open.
  * From the browser menu, select root directory of `marus-example` project. 
  * If you have no Unity Editor version installed, UnityHub should recommend version. Install recommended version of Unity Editor.
    * **Note:** In the figure version is **2021.3.3f1**, which was the version that was used in the `marus-example` at that time. <img src="https://github.com/MARUSimulator/marus-example/assets/7031963/0856f22f-1597-4b50-a0eb-22b2da53d405" alt="Editor version recommendation" width="50%" height="50%" name="Editor version recommendation"/>
  * In the next window you don't have to add any modules and can just continue to installation.
* Click on the project and wait for Unity to open and import the project, it can take some time to import all assets.
* Open ExampleScene.unity from Unity (`Assets/Scenes/ExampleScene.unity`). You should see scene as in figure. <img src="https://github.com/MARUSimulator/marus-example/assets/7031963/11c93698-3c68-4b2f-801f-28f03985bb97" alt="Example scene you should see in MARUS." width="50%" height="50%" name="Example scene you should see in MARUS."/>

### **Setup ROS backend**
1. MARUS is compatible with ROS1 and ROS2. Recommended is ROS2 Humble ([installation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)).
2. Create colcon (ROS2) or catkin (ROS1) workspace (e.g. ~/ros_ws/src)
3. Clone [grpc_ros_adapter](https://github.com/MARUSimulator/grpc_ros_adapter) in the `src` folder of workspace (e.g. ~/ros_ws/workspace/src). 
   1. `git clone https://github.com/MARUSimulator/grpc_ros_adapter.git`
   2. If using **ROS1** stay on the default branch. 
   3. If using **ROS2**, checkout to galactic branch which works well for galactic and humble. 
      * `git checkout galactic`
4. Install all the python dependencies. Position yourself in grpc_ros_adapter and run: 
`pip3 install -r requirements.txt`
1. Build and source colcon/catkin workspace. 
   * Position yourself in root of the workspace (e.g. `cd ~/ros_ws/src`) and run:
   * **ROS2**:
     * `source /opt/ros/{ROS_DISTRO}/setup.bash && colcon build`
     * `source ~/ros_ws/install/setup.bash`
   * ROS1:
     * `source /opt/ros/{ROS_DISTRO}/setup.bash && catkin build`
     *  `source ~/ros_ws/devel/setup.bash`
2. Finally run the ROS server with:
   * **ROS2**:
     * `ros2 launch grpc_ros_adapter ros2_server_launch.py`
   * ROS1:
     * `roslaunch grpc_ros_adapter launch_server.launch`
3. After you press play button in the `marus-example` Unity project you should see "Connected to ROS Server" in Unity Console as show in the next figure. ![Connected to ROS message in Unity console](https://github.com/MARUSimulator/marus-example/assets/7031963/a3f9b6cf-cb20-49ef-a65d-b9f3f1d16dd8)

      
## Docker installation	(only for Nvidia GPU!)

### **Requirements**

* Make sure you have Nvidia drivers installed (>=510). That can be validated using `nvidia-smi` command in terminal.
* Install Nvidia-container-toolkit (>= 1.12.1). How-to can be found on link: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html.
* Make sure your ssh key is added to GitHub! ([github ssh](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account))

### **Building and running MARUS in docker**
* Clone [marus-docker](https://github.com/MARUSimulator/marus-docker/)
  * `git clone git@github.com:MARUSimulator/marus-docker.git`
* In the `marus-docker` folder run: 
  * `docker build -t marus_docker . --build-arg ssh_prv_key="$(cat ~/.ssh/id_rsa)"  --build-arg ssh_pub_key="$(cat ~/.ssh/id_rsa.pub)`
  * This can take few minutes to build. 
**Note:** if not using default id_rsa key for github, mofify above command.
* Finally run the MARUS docker image: `docker run --rm  --name marus_container -v /tmp/.X11-unix:/tmp/.X11-unix  --gpus all  --runtime nvidia -e DISPLAY=$DISPLAY  --privileged -it marus_docker /bin/bash`

Now you have docker container with `marus-example` and ROS backend installed on Ubuntu 20.04.

### **Running the simulator**

* First open UnityHub in terminal by executing:
  * `unityhub`
* Now register/login to unityhub with your account
* After you are logged in open `marus-example` (`~/marus-example`)
    * After importing, `marus-example` is ready to use.
* To connect with ROS open running MARUS container in new terminal:
  * `docker exec -it marus_container /bin/bash`
* Finally run the ROS server with:
    * **ROS2**:
    	* `ros2 launch grpc_ros_adapter ros2_server_launch.py`
    * ROS1:
      * `roslaunch grpc_ros_adapter launch_server.launch`
* At this point if you press play button in the `marus-example` Unity project you should see message in the Unity Console as shown in the image.


# Windows installation
## **Requirements**

* Make sure your ssh key is added to GitHub! 
  * If not you will get "Please make sure you have the correct access rights and the repository exists" error when trying to build submodules in the later part of the installation. [git ssh](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) 
  * **Note**: when you install Ubuntu in WSL make sure you have ssh key setup there as well! 
* [UnityHub](https://unity.com/download)
* [Blender](https://www.blender.org/download/)
* Unity Editor (you can do it through UnityHub) - version indicated on [marus-core](https://github.com/MARUSimulator/marus-core).
  * At first UnityHub run you will get popup as shown in the figure ref{fig:install_editor}. You can skip this window at this point, and install unity editor later. 
  * When you try to open `marus-example` project UnityHub will recognize which editor version is project using and recommend installation for you.  
* [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install). You can install any Ubuntu version. For ROS2 server it is recommended to use Ubuntu 22.04.
    * `wsl --install -d Ubuntu-22.04`

## **Setup marus-example project**
The best way to install the simulator is by downloading an example Unity project.
    
* Clone [marus-example](https://github.com/MARUSimulator/marus-example) repository to your preferred folder.
  * `git clone git@github.com:MARUSimulator/marus-example.git`
* After cloning, run following command in the `marus-example` directory to pull `marus-core` submodule:
  * `git submodule update --init --recursive`
    * If you get "Please make sure you have the correct access rights and the repository exists" error make sure your ssh key is generated and added to GitHub.
* When properly cloned, `marus-example` should have non-empty `marus-core` repository inside Assets folder.
* After everything is cloned successfully, import the project in UnityHub:
  * Open UnityHub 
  * Under Projects tab press Open.
  * From the browser menu, select root directory of `marus-example` project. 
  * If you have no Unity Editor version installed, UnityHub should recommend version. Install recommended version of Unity Editor.
    * **Note:** In the figure version is **2021.3.3f1**, which was the version that was used in the `marus-example` at that time. <img src="https://github.com/MARUSimulator/marus-example/assets/7031963/0856f22f-1597-4b50-a0eb-22b2da53d405" alt="Editor version recommendation" width="50%" height="50%" name="Editor version recommendation"/>
  * In the next window you don't have to add any modules and can just continue to installation.
* Click on the project and wait for Unity to open and import the project, it can take some time to import all assets.
* Open ExampleScene.unity from Unity (`Assets/Scenes/ExampleScene.unity`). You should see scene as in figure. <img src="https://github.com/MARUSimulator/marus-example/assets/7031963/11c93698-3c68-4b2f-801f-28f03985bb97" alt="Example scene you should see in MARUS." width="50%" height="50%" name="Example scene you should see in MARUS."/>


    
## **Setup ROS backend**
For the normal installation in Windows we use WSL for running ROS server.

1. Make sure you have WSL2 with Ubuntu installed (listed in requirements)
2. To test if GUI works by default in WSL (Win11), test by opening any program (e.g. gedit). Follow these instructions to use GUI applications from within the WSL environment if previous **test failed** (Win10):
   1. Install [VcXsrv Windows X Server software](https://sourceforge.net/projects/vcxsrv/)
   2. Create config.xlaunch with xml provided here:
		```
		<?xml version="1.0" encoding="UTF-8"?>
		<XLaunch WindowMode="MultiWindow" ClientMode="NoClient"
		LocalClient="False" Display="-1" LocalProgram="xcalc"
		RemoteProgram="xterm" RemotePassword="" PrivateKey=""
		RemoteHost="" RemoteUser="" XDMCPHost="" XDMCPBroadcast="False"
		XDMCPIndirect="False" Clipboard="True" ClipboardPrimary="True"
		ExtraParams="-nowgl" Wgl="True" DisableAC="True" XDMCPTerminate="False"
		/>
		```
   3. Double click on config.xlaunch to run the X Server
   4. In WSL2 export DESKTOP environmental variable:
      * `export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}'):0.0`
   5. At this point you should be able to run GUI applications from WSL linux distribution.
3. Install desktop version of ROS in WSL. MARUS is compatible with ROS1 and ROS2. Recommended is ROS2 Humble ([installation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)).
4. Create colcon (ROS2) or catkin (ROS1) workspace (e.g. ~/ros_ws/src)
5. Clone [grpc_ros_adapter](https://github.com/MARUSimulator/grpc_ros_adapter) in the `src` folder of workspace (e.g. ~/ros_ws/workspace/src). 
   1. `git clone https://github.com/MARUSimulator/grpc_ros_adapter.git`
   2. If using **ROS1** stay on the default branch. 
   3. If using **ROS2**, checkout to galactic branch which works well for galactic and humble. 
      * `git checkout galactic`
6. Install all the python dependencies. Position yourself in grpc_ros_adapter and run: `pip3 install -r requirements.txt`
7. Build and source colcon/catkin workspace. 
   * Position yourself in root of the workspace (e.g. `cd ~/ros_ws/src`) and run:
   * **ROS2**:
     * `source /opt/ros/{ROS_DISTRO}/setup.bash && colcon build`
     * `source ~/ros_ws/install/setup.bash`
   * ROS1:
     * `source /opt/ros/{ROS_DISTRO}/setup.bash && catkin build`
     *  `source ~/ros_ws/devel/setup.bash`
8. Finally run the ROS server with:
   * **ROS2**:
     * `ros2 launch grpc_ros_adapter ros2_server_launch.py`
   * ROS1:
     * `roslaunch grpc_ros_adapter launch_server.launch`
9. After you press play button in the `marus-example` Unity project you should see "Connected to ROS Server" in Unity Console as show in the next figure.
