# Creating a Scene

Virtual world creation in Unity starts with creating a **Scene**. Scene can be created in Unity by Right click -> Create -> Scene in the Project Folder. Scene is a container for objects that are present in Unity project overview can be seen on Image 1 and consists of the following:

* Scene hierarchy - list of all objects added to the Scene
* Project folder - OS directory of the project in tree view
* Project files - file content of the Project folder
* Inspector - list of components and component data on selected object
* Object component - Script (behaviour) that is set on the GameObject

Object put in the scene is called **GameObject**. GameObject consists of components (behaviours) from which object is composed. There is one default component which every GameObject must have called **Transform**. This component locates object in the 3D world, gives it orientation and scale.

<p align="center">
<img src="https://github.com/MARUSimulator/marus-example/assets/45695445/b729ca4d-10f0-497c-afa0-e88b96e8a5d4" alt="Unity">
</p>
<p align="center">
Image 1: MARUS simulator user interface.
</p>

Unity component is a _C#_ script that is also a class that derives from [MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) base class. It gives the user a possibility to implement callback functions that are automatically called by Unity in the GameObject lifecycle.

Newly created Unity scene comes with 2 GameObjects: Main Camera and Directional Light. As the name says, Main Camera is what a player will see when game is started, and Directional Light is a light source for the scene.

To add a new empty GameObject to the scene, in the Scene hierarchy press Right Click -> Create Empty. You can also add other commonly used primitive objects by Right Click -> 3D Object.

# Adding water object
Next step is to add water/ocean to the created scene. Water can be used for multiple purposes:
looking nice and realistic, generating disturbances caused by water (optical), waves or currents
(physical).
Following steps will explain adding ocean to your scene, configuring waves that can interact
with objects and adding ocean current that moves objects. There is also an option for an object
to influence waves (boat wakes) but that is out of the scope of this document.

## Crest Ocean System
Crest ocean system is Unity Assets that provide realistic Ocean visuals and easy and realistic modifications of different sea states. This asset is not free, but it is highly recommended where is it required to have nice ocean visuals. Additional information about features of this asset can be found in the [Crest Unity Asset store page](https://assetstore.unity.com/packages/tools/particles-effects/crest-ocean-system-urp-141674). For easier integration of Crest Ocean System with MARUS simulator we provide how-to guide in this chapter which should help MARUS users start using this asset. 
For any additional information regarding this ocean, check [Crest user manual](https://crest.readthedocs.io/en/stable/).

### Adding ocean
1. Create empty object and call it something descriptive (e.g. "Ocean")
2. Add "Crest Ocean Renderer" script to the object
3. Register main camera by dragging "Main Camera" to "Camera" property
4. Change "Ocean Parameters" as needed
      * Ocean Material is responsible for ocean color and transparency
5. Make new material of type "Crest/Ocean" and edit it to achieve desired visibility through water.

<p align="center">
<img src="https://github.com/MARUSimulator/marus-example/assets/45695445/ceea242d-47f9-4c4f-b5bb-d5463d3cb93c" alt="tutorial_add_ocean">
</p>
<p align="center">
Image 2: Adding Crest Ocean System to the MARUS.
</p>

### Rendering underwater
1. Add "Crest Underwater Renderer" to Main Camera object

<p align="center">
<img src="https://github.com/MARUSimulator/marus-example/assets/45695445/9168221a-dba6-4adc-b6fd-128983e46db9" alt="tutorial_add_underwater">
</p>
<p align="center">
Image 3: Adding Underwater rendering to MARUS.
</p>

### Adding waves
1. Create empty object and call it something descriptive (e.g. "Waves")
2. Add "Crest Shape FFT" script to the object
3. Choose wave spectrum in inspector as needed

<p align="center">
<img src="https://github.com/MARUSimulator/marus-example/assets/45695445/f428a78e-094e-4685-be81-e81aa7691201" alt="tutorial_add_waves">
</p>
<p align="center">
Image 4: Adding waves to MARUS.
</p>

### Adding directional currents (flow)
1. Check "Create Flow Sim" box in "Crest Ocean Renderer"
    * Make sure the "Flow Enable" checkbox is enabled in Ocean material
2. Add object (e.g. plane) with mesh renderer property
    * Name it (e.g. "OceanCurrent")
    * Position under area where flow will be modified
3. Create new material with shader of type "Crest/Inputs/Flow/Fixed Direction"
    * Change settings of speed and direction in the material
    * Apply material to "Mesh Renderer" component of "OceanCurrent" object
4. Add "Crest Register Flow Input" script to "OceanCurrent" to register it with "Ocean"


<p align="center">
<img src="https://github.com/MARUSimulator/marus-example/assets/45695445/c769b9ec-84f8-433a-a6b6-509d81acb115" alt="tutorial_add_water_currents">
</p>
<p align="center">
Image 4: Adding currents to MARUS.
</p>


## Free assets


# Creating a vehicle

After a water body has been generated, it is time to generate a first vehicle -  Autonomous Surface Vehicle (ASV). 

## Adding a vehicle GameObject
1. First add empty GameObject to the scene and call it **marus_boat**. Set tag of this object to Vehicle. This can be done by clicking on the _marus_boat_ in hierarchy and setting Tag to _Vehicle_ in Inspector as shown if Image 5. If Vehicle tag doesn't exist it can be created using _Add Tag_ option.

<p align="center">
<img src="https://github.com/MARUSimulator/marus-example/assets/45695445/ad880e98-509d-4c72-a918-50e4f84d24a5" alt="VehicleTag">
</p>
<p align="center">
Image 5: Adding vehicle tag.
</p>

2. Now we add a 3D model to our boat object. Under _Assets/Models/marus_boat/_ folder there is a fbx model called  **marus_boat_model**. Using mouse, click on it and drag it to the object marus_boat. 
    
3. To make _marus_boat_ to be influenced by game physics, it must have a **RigidBody** component. Click on Add Component in the _Inspector_ and search for _RigidBody_ script. Here you can modify the values for vehicle parameters. Set mass of the vehicle to 100.

## Adding boat Buoyancy
### Crest Ocean system
### Free alternatives

## Adding thrusters and sensors
1. Right Click on the _marus_boat_ GameObject and select Create Empty to create child
object. Create one named **sensors** and another one named **thrusters**.

2. Similar as before, Right Click to the sensors GameObject and create new object named **IMU**. Add component to it called _Imu Sensor ROS_ by pressing on Add Component button in inspector view. This component will automatically add the _Imu Sensor_ script as well as _Tf Streamer ROS_ script. Now, you can modify different sensor parameter such as sample frequency of the sensor and noise. Under _Address_ field, write the name of the topic on which you want to send the sensor reading to. Using the same principle you can add other sensors such as camera, LiDAR and GPS.
    
3. Now, Right Click to the _thrusters_ GameObject and add new GameObject called _T1_. Make sure that _thrusters_ GameObject has all zeros under Position and Rotation fields in _Transform_ component, and all ones in the Scale field. Right Click to the _T1_ and add a _Pwm Thruster_ script and leave the voltage to 16V

4. Set the position of the thruster to: 
    
    * Position: [0.6, 0.2, 0]
    * Rotation: [0, 0, 0]
    * Scale: [1, 1, 1]
    
5. Repeat from 2 step with new truster name _T2_, with same rotation and scale. Set the position of this sensor to
    
    * Position: [-0.6, 0.2, 0]
    
6. Now, on the _thrusters_ object add the **Thruster Controller** script. Under Thrusters field, add the _T1_ and _T2_ thrusters, as shown in Image 6. This controller receives the commands from ROS and distributes the PWM out to the individual thrusters, so the order does matter! 
<p align="center">
<img src="https://github.com/MARUSimulator/marus-example/assets/45695445/21bd12b5-0720-441f-a6c8-52bba29aac08" alt="VehicleTag">
</p>
<p align="center">
Image 6: Thruster Controller script.
</p>

7. To the _marus_boat_ GameObject add **AUV Ros Controller** script. Also, set _Thruster Controller_ field to _thrusters_ object. This can be done by taking _thrusters_ from unity hierarchy and dragging it to the field in the inspector. 

## Controlling the vehicle

### Controlling from Unity

In this task you will try to move simulated vessel using simple keyboard controller. This functionality can be enabled using ASV Primitive Controller script. By adding this script to GameObject you will be able to control object using WASD key input. 
1. Open premade scene located at Assets/Scenes/ExampleSceneCrest. This script has _marus_boat_ inluded.
2. Add _ASV Primitive Controller_ script to the _marus_boat_ object. In the_ marus_boat_ Inspector view, click on the AddComponent button and find the _ASV Primitive Controller_ script. Once the controller is added you will be able to change Linear and Rotational speed using two parameters called _Lin Speed_ and _Rot Speed_. 
3. To start controlling the vessel, run the simulation using play button. Then by pressing C key on your keyboard you will select your agent as the one to be controlled. This will be visible in the console as the message "Selected agent: ..."
4. You will now be able to move the object using the WASD keys.

### Controlling from ROS
In this task you will control a vehicle in MARUS simulator from ROS backend. Idea is to have a vessel in the simulator with the three thrusters added to it. This prefab was previously created for you and it is located in the /Assets/Models/marus_boat. Explanation on how to place thrusters on the vehicle can be found in sections before. Goal of this is to simply publish a control signal for thrusters on ROS side and get the vessel moving in simulator. 
1. Drag-and-drop prefab of the vessel into the scene (Assets/Models/marus_boat). This prefab already has buoyancy enabled, multiple sensors and thrusters added. If you already have _marus_boat_ in your scene you can skip this step and use that object instead.
2. Add _AUV ROS Controller_ component to the marus_boat object. This can be done by clicking on the marus_boat in the Hierarchy and pressing Add Component in inspector. Set Thrusters Contoller field by taking the _thrusters_ game object and dragging it to the _Thrusters Contoller_ field in the inspector.
3. Start ROS server. Source your colcon(ROS2) or catkin(ROS1) workspace that has **grpc_ros_adapter** package included. Run server using following command:
 `roslaunch grpc_ros_adapter launch_server.launch`
4. At this point ROS server is running and you can start the simulation by pressing the play button in Unity. To confirm that everything is working correctly try listing all topics in the terminal using `rostopic list` command. You should be able to see topic _marus_boat/pwm_out_ and also all the different sensor topics which can be visualized using _Rviz_.
5. Now by publishing message to _marus_boat/pwm_out_ topic the vessel in the simulator should move. This can be done in terminal using command: 
    
    
```
rostopic pub /marus_boat/pwm_out std_msgs/Float32MultiArray
    "layout:
        dim:
           - label: ''
           size: 0
           stride: 0
         data_offset: 0
     data: [1, 1, 0]" -r 15 
```
            
6. The vessel should be moving forward in this point. By republishing different values in data parameter of topic you can get different movements of the vessel.
    

