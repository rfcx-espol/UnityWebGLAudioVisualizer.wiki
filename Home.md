# About the Project

UnityWebGLAudioVisualizer is a Web based real time audio visualizer for Espol's Protected Forest live sensoring project, which was possible through the collaboration with Telefónica S.A

This module is developed in Unity3D and is using C# for it's source code, and it's also using JavaScript integration through unity jslib plugin so that it can communicate with the web browser processing. 

This repository is just for the visualizer module, the front end of it all, for the back end you can find the source at:
* rfcx-espol/rfcx-espol-server

# Setup

For working on this module of the project you need the following:
* Unity 2017.2.1p1 (64-bit)
* Unity WebGl build Module

# Unity Add-ons
* Bad Racoon 3D Visualizer
* Handpainted Forest Environment Free Sample

# Project Structure
* Assets
  * 3D Assets
    * Sensor
  * Plugins
    * WebGL
  * Prefabs
  * Scripts
  * Standard Assets
    * Effects
  * Utilities
    * Bad Raccon
    * Handpainted Forest
  * Forest Scene.unity

# Scene Structure Overview
* Forest Scene
  * Camera Controller
    * Graphics
    * WaveCamera
    * MainCamera
  * Environment
    * Trees
    * Terrain [Floor]
    * Illumination
    * Audio Sensors
    * Browser Communications
  * Canvas
    * Wave Canvas
  * EventSystem













