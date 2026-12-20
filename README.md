M2MQTT for Unity
====================

> **About this fork:** this is a fork of [gpvigano/M2MqttUnity](https://github.com/gpvigano/M2MqttUnity) that turns the project into a Unity Package Manager (UPM) package. The [package README](Packages/com.des1gnerw1tch.m2mqttunity/README.md) documents the changes this fork made: the upgrade to Unity 6.3, the new package layout, installing, the sample scenes (which require uGUI) and how to edit them, and the project settings each consuming project needs. The rest of this README is mostly unchanged from the original project, except for the [Install via Package Manager](#install-via-package-manager-this-fork) section.

This is a simple [Unity3d](http://unity3d.com/) project for using [M2MQTT](https://github.com/eclipse/paho.mqtt.m2mqtt) with Unity.
The M2MQTT library was modified to run also on UWP/HoloLens.

An example scene is provided with a UI for controlling the connection to the broker and for testing messaging.

**Requires Unity 6000.0 (Unity 6) or higher.** (The original project required Unity 2017.1 or higher.)

 ![image](https://raw.githubusercontent.com/gpvigano/M2MqttUnity/master/images/M2MqttUnity_UI.png)

### Install via Package Manager (this fork)
This fork packages M2MQTT for Unity as a Unity Package Manager (UPM) package, so it can be used in other projects. In your project, open **Window → Package Manager → + → Install package from git URL…** and enter:

```
https://github.com/des1gnerw1tch/M2MqttUnity.git?path=/Packages/com.des1gnerw1tch.m2mqttunity#v1.0.0
```

The package's source lives in [Packages/com.des1gnerw1tch.m2mqttunity](Packages/com.des1gnerw1tch.m2mqttunity). See its [README](Packages/com.des1gnerw1tch.m2mqttunity/README.md) for details.

### Getting started
To try this project with Unity press the button **Clone or download** and choose [**Download ZIP**](https://github.com/gpvigano/M2MqttUnity/archive/master.zip). Save and unzip the archive to your hard disk and then you can open it with Unity.
An example scene, M2MqttUnity_Test, is provided in the package's "Sample scenes" sample (import it from the Package Manager; see the [package README](Packages/com.des1gnerw1tch.m2mqttunity/README.md#working-on-the-sample-scenes)), with a UI for controlling the connection to a MQTT broker and to test publishing and receiving messages.
You can find in the same folder also a scene slightly changed to test the project in VR/AR/MR (M2MqttUnity_TestXR).

### Building on different platform and devices
This project was tested with different versions of Unity (2017.1.0, 2017.1.4, 2018.2) with the following platforms:
* Windows Standalone
* Android (as simple app and for GearVR)
* Universal Windows Platform (desktop and HoloLens, using Unity 2017.1.4 or higher).

These setting were used for all the platforms:
* Other settings:
  * *Scripting Define Symbols* = SSL
* Resolution
  * *Default is fullscreen* = no
  * *Run in Background* = yes

Specific settings for Android:
* Set the *Package Name*
* for **GearVR**:
  * check Virtual Reality Supported (or XR for newer versions of Unity)
  * add *Oculus* in *Virtual Reality SDKs*
  * set *Minimum API Level* to 19
  * put your "oculussig..." file(s) in Assets/Plugins/Android/Assets

Specific settings for Universal Windows Platform:
* build with Unity 2017.1.4 or newer
* set the *Package Name*
* *Other settings*: set *API Compatibility Level* to .NET 4.6
* *Publishing settings*: check *InternetClient* in *Capabilities*  
* *Scripting Backend* set to .NET (deprecated in 2018.2) or IL2CPP (not for 2017.1)
* for **HoloLens**:
  * check *Virtual Reality Supported* (or XR for newer versions of Unity)
  * add *Windows Holographic* (*Windows Mixed Reality* in newer versions) in *Virtual Reality SDKs*

SSL connection problems found with some combination of Unity versions/platforms.


### Contributing

Contributions from you are welcome!

If you find bugs or you have any new idea for improvements and new features you can raise an issue on GitHub (please follow the suggested template, filling the proper sections). To open issues or make pull requests please follow the instructions in [CONTRIBUTING.md](https://github.com/gpvigano/M2mqttUnity/blob/master/CONTRIBUTING.md).

### License

Released under the [MIT License](https://github.com/gpvigano/M2MqttUnity/blob/master/LICENSE.txt).

The included (slightly modified) [M2MQTT](https://github.com/eclipse/paho.mqtt.m2mqtt) library is licensed under [Eclipse Public License 1.0](https://github.com/eclipse/paho.mqtt.m2mqtt/blob/master/LICENSE).