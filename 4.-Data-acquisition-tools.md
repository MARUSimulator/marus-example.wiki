# Intro
Training deep neural network requires large amounts of annotated data. Annotating data is often
expensive in terms of time and money spent. It is also a very repetitive task which leads to human
errors and noise in the labeled data. This task will guide you through the process of using the
MARUS simulator for acquiring large amounts of annotated data. By now, you should be familiar with the overall usage of the simulator: modifying the scene, adding new objects, rearranging them, controlling the vehicles, adding script components and configuring the parameters.
In this task, you will create a scene with objects that you want to detect using a deep neural network. These can be buoys, boats or any other type of object. Create a somewhat realistic looking coastal scene by adding terrain, creating docks by using simple cube elements. Place and arrange the objects throughout the scene. Remember, your task will be to drive around it and collect the data from the camera.

# Data annotation scripts
When you are happy with your scene, you should create an empty Gameobject and name it _ObjectAnnotator_ or something similar. After that, attach the _Camera Object Detection Saver_ script to it.



Create a new Object class and assign it a name, then in "Objects in Class" you can add different object that you want to annotate as members of that particular class. In the Image 1, two classes are added, one being Markers and other being Boats. Markers class has one "Buoy" object that has been included in the scene and the Boats class has "Sailboat" included in the scene. The camera objects used for data acquisition must be added to Camera Views list. Note: it is possible to get data from more than one camera, but for this task use only one to avoid the performance issues. **Note:** Make sure that every object you wish to annotate has a mesh collider.

The script parameters are explained in the following paragraph.
    
1. **Save Frequency Hz** - frequency of annotation in Hz. Note: Set this value in relation to the speed of your vehicle used for data collection. You do not want to have frequency set to high as it will generate very similar images if the vehicle is moving rather slowly.

2. **Minimum Object Area** - allows you to remove small objects from the annotation. It is the minimum area of bounding box that will be logged (in pixels). You can leave the default value here.

3. **Min Vertical Position**- this parameter allows you to set the y-axis value under which points of an object will be ignored. Set this to zero if your ocean level is also at zero.

4. **Vertex Step** - this parameter is used when processing mesh vertices to determine which object is seen in camera. If vertex step is set to 5 - script will only check every fifth vertex. Higher number is less computationally heavy, but you lose some bounding box precision on the edges of the object.

5. **Dataset Folder** - full path to the folder where you want data to be saved. 

6. **Image Width** - shows Image width, same as width resolution in Game view screen.
**Advice:** Change Display resolution in Game view from Free Aspect to Full HD.

7. **Image Height** - shows Image height, same as height resolution in Game view screen.
**Advice:** Change Display resolution in Game view from Free Aspect to Full HD.

8. Dataset can be separated into train, validation and test subsets. Relations between these three subsets can be set using Train Size, Val Size and Test Size sliders. If you wish to have just the train and validation subsets, that can be accomplished by unchecking Generate test subset checkbox. 

<p align="center">
 <img src="https://github.com/MARUSimulator/marus-example/assets/45695445/e1ab056c-db24-4245-bcda-1a6066590b09" alt="objectAnnotator">
</p>
<p align ="center">
Image 1: Camera Object Detection Saver script setup
</p>


# Data collection
Now that you've added all the objects you want to detect inside the annotation script, you are almost ready to start collecting the dataset. Don't forget to add the boat object with one camera and a simple WASD controller to the scene. Now you can hit the Play button and start driving around your scene. Make sure to check the Enable option on the CameraObjectDetectionSaver component to start creating data. 

When you think that you have enough data, just stop the simulation and the dataset will be available in the directory you have set in the annotator component.





