# Introduction
The Visualizer bases it's emulation on the physical representation of the Protected Forest, so if at any given time, more sensors are added to the forest, this can be easily achieved in it's virtual representation.

Here we will detail this process for anyone who wants to add more sensors.

We expect that for anyone that tries to do this, have the basic understanding of Unity3D Engine and how to work their way through the scene and it's hierarchy. 

# Unity Concepts

Just to be able to be on the same page, there is just one concept that we need to know for this process, which is the Prefab concept, Unity has this feature in which you can save a previously constructed object, with all it's internal references and scripts, sizes, colors and all it's auto-contained properties already set and packaged as one object that you can later drag if needed to have a another object of the same type on your scene. This also allows you to be able to modify only this one object and all the instances of this prefab object in your scene will be affected by those changes.

# Process

We already have a sensor prefab created for the ease of adding more to the project. Basically you just drag this prefab into the scene hierarchy to create an instance of that prefab, then you just need to position it where you want it to be. 

After that you just need to set up the external references, since those cannot be saved by prefabs. So the Forest variable needs a ForestInput reference, which is the CameraController object, which you can just drag towards the empty reference in the sensor's ClickToShowSoundstrem script. The second reference you need is the BrowserCommunication one which goes into the sensor's RadioMutex script, which you can do by dragging the BrowserCommunication object towards this variable.

Finally remember to set the channel where the in the RadioMutex script from where the sensor will stream from. The channel must exist and the streaming service must be running in order for it to work. If one of those conditions is not correct, then Unity will throw an exception that it cannot connect to the streaming service.

Remember to add the sensor instance to it's corresponding place in the scene hierarchy to have the project maintain it's order.