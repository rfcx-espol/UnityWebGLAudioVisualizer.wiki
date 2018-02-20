# Introduction

Here we will try to explain how the code works and their interactions between the non-external-plugins scripts, and also try to make a structure for them that represents the project's inner workings.

# Main Scripts

  * BrowserCommunication
  * ClickToShowSoundstream
  * ForestInput
  * RadioMutex
  * WavesController

# Code

## Browser Communication

This script is located in an object of the same name. The purpose of this script is to connect to the browser through a Dll import, and with a jslib plugin we can nid a javascript browser function defined in the jslib and a CSharp Unity function defined in the BrowserCommunication code that has the correct import tag and signature.

Here you will find the functions that communicate with the borwser to get the needed information of the Audio Data that is been streamed on the browser. And it's basically the core of the inner workings of how Unity get the data.

It is worth noting, that the processing itself is not handled in Unity, but in the browser instead. This is coded like this, because Unity WebGL API is fairly limited, and the kind of processing that was needed for this specific project, was not achievable with unity alone. So through this script connection to the browser, we can have the browser with javascript and html5 reproduce and process the audio, so that in Unity we get the processed data, which is an array of floats, which we get into Unity with the functions GetSamples() and GetFrequency().

With this array Unity handles all the visualization of waves and presentation for the end user.

The BrowserCommunication script also handles the changes of channels for where in the streaming service will it tell the browser to hear from, as well as stop function to cut the current streaming.

### Main Functions

* `public float[] GetSamples()`
* `public float[] GetFrequency()`
* `public void select_station(int s)`
* `public void stop_current_station()` 

## ClickToShowSoundstream

This script is located on each sensor object, and it serves as the interactive behavior of the sensor, which is checking for the player OnMouseDown() input. On the interaction triggered, then it tires to tell the RadioMutex script, through a reference, to try and connect to that specific channel, if it can, then it proceeds to tell the ForestInput script to enable the waveVisualizer in the UnityCanvas. Finally it is running and Update function which server for checking if the user has pressed the ESC button to exit the visualization of the waves and also stop the stream.

### Main Functions
* `public Update()`
* `public OnMouseDown()`

## ForestInput

ForestInput is the manager of the player input to disable the canvas and also has a function to have another script activate the canvas to show the waves, which in this case is the ClickToShowSoundstream script. This script is located in the CameraController object.

### Main Functions

* `public Update()`
* `public DisableWaves()`
* `public EnableVisualizer(int station)`

## RadioMutex

RadioMutex is a very simple script, which is located on each sensor, and has a public variable `int station` so that you can set the station number it will try to connect to the streaming service. This script only has one function that calls a function from the BrowserCommunication script.

### Main Functions

* `public do_set_station()`

## WavesController

The WaveController script is located in the UnityCanvas, it holds the references for the waves which is a script of the 3DVisualizer plugin, the scripts are OutputVis and SpectrumVis, which we will not go into detail here since their functionality can be found on the plugin documentation, we just replicated the code from OutputVis to SpectrumVis but instead of working with the time domain we modified it for the frequency domain. Basically this scripts handles the presentation of the visualizer panel in the canvas, set ups the name of the channel, and the enlargement of the visualizer as well.

### Main Functions

* `public void doStart()`
* `public void setSourceName(string name)`
* `public void Enlarge()`






