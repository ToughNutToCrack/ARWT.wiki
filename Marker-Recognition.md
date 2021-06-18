## Scene setup

A basic marker recognition scene is composed by;

#### Camera

* The Camera gameobject **must** be called “Main Camera”
* Clear Flags: **Depth only** or **Solid color with alpha at 0**
* **“Camera Controller”** component attached
* To add the camera right-click in the Hierarchy and select **ARWT → WebARCamera**

![](https://toughnuttocrack.it/static/media/2.f88082e3.PNG)


#### Detection Manager

This manager receives tracking information and emits three key events.

* **onMarkerDetected(m)**
* **onMarkerVisible(m)**
* **onMarkerLost(m)**
m is an object of type MarkerInfo and contains the name, visibility state, position, rotation, and scale of the tracked marker.

![](https://toughnuttocrack.it/static/media/3.69d891cd.PNG)


#### Controller

A controller is a component that subscribes to the DetectionManager’s events and handles the state of the object or objects that we want on our AR scene.ARWT provides two examples of controllers; A **GenericController** and a **MultiMarkerController**.

* #### Generic Controller

![](https://toughnuttocrack.it/static/media/4.3b0532b6.PNG)

_MarkerToListen:_ A string variable that needs the name of the marker we want to work and search for. The marker’s name is the name of the .patt file that you can find inside “Resources → Markers”

_Child:_ Drag here the parent Gameobject of the objects you want to use on the marker. This is the gameobject that will be placed on top of the marker, rotated, scaled, and activated/deactivated according to the tracking events.

![](https://toughnuttocrack.it/static/media/5.cc7c815f.PNG)

Disable the child before building the project. This action prevents seeing the objects in the scene before tracking occurs.

_UpdateSpeed:_ Each frame that a marker is tracked, the Child object position is updated. To avoid the scattering that is caused by positioning the object directly of the tracked marker position, we lerp between the tracked positions. UpdateSpeed represents the speed of the transition.

_Position Threshold:_ Represents the minimum distance that is necessary to surpass to update the transform of the child object. Each frame ARWT receives a different transform of the tracked marker, with this setting you can exclude minimum variations avoiding micro-movements.

* #### MultiMarkerController

![](https://toughnuttocrack.it/static/media/6.38126663.PNG)

Similar to the GenericController but allows many markers for the same child object.

In the same scene, **you can have more than 1 controller**. Check the “ARMultipleMarker” example scene for more.


### Creating a marker

![](https://toughnuttocrack.it/static/media/7.c5688a58.PNG)

ARWT has the possibility to create a marker directly inside Unity (ARWT → MarkerGenerator).

![](https://toughnuttocrack.it/static/media/8.e3eff5a8.PNG)

_Marker Image:_ Insert a square image. This will be the center of the marker.

_Marker Name:_ The name of the generated .patt name. This is the name that you need to specify in the controller component.

_Image Size:_ Size of the generated image. 512px is default.

_Border percentage:_ This is the dimension of the border that will be added to the chosen image. We highly raccomend avoiding dimensions smaller than 50. Using lower dimensions can make the marker unrecognizable.

_Border Color:_ Use very dark colors.

Click generate to output a new image inside Resources → Images and a .patt file inside _Resources → Markers_

To generate a marker you can also use the official AR.js marker training tool. (https://jeromeetienne.github.io/AR.js/three.js/examples/marker-training/examples/generator.html)

Once created, drag the .patt file inside the _Resources → Markers_ and add the name of the marker in your controllers.


### Example scenes

![](https://toughnuttocrack.it/static/media/9.73cd7a8d.PNG)

* _ARMarker Rotate and Scale_

A ready-to-build scene that provides an example of basic interactions. Check the InteractionController script for more.

* _ARMarker Simple Button_

A ready-to-build scene with an example of UI button.

* _ARMarker Multiple Marker_

A ready-to-build scene with a MultipleMarkerController and a GenericController in the same scene.

### Build

When you build your WebGL project, you can choose a template from _Project Settings → Resolution_ and _Presentation → WebGL Template._

ARWT provides a basic WebAR template, ready for your customization. Be sure to select it before building.

![](https://toughnuttocrack.it/static/media/10.47ca709c.PNG)

To run a server on localhost and test your project from a mobile device there are many different solutions, we usually use live-server-https (https://www.npmjs.com/package/live-server-https). To set up your machine, install npm, and install the package, we remind you to the official guides.

### Current limitations

#### UI - Canvas elements responsiveness

ARWT reworks how Canvas scales across multiple resolutions. On a Canvas, remove the default _Canvas Scaler_ component and add our custom _UI Scaler_ component.

![](https://toughnuttocrack.it/static/media/11.f64bf9e7.PNG)

The first child of the Canvas **must be a panel**, expanded, and anchored to the center. Drag the child panel inside the Panel property of the UI Scaler component.

At the moment the panel adapts correctly to the end resolution but children don’t scale up or down. This means that all the elements are displayed in the correct position but don’t increase or decrease their size according to resolution. 

To avoid errors, use ARWT built-in canvas.

![](https://toughnuttocrack.it/static/media/12.6eb5d56e.PNG)

#### Safari - VideoPlayer

The Unity VideoPlayer component works correctly and you can set it up like in any other project.
On Chrome everything works fine.
On Safari the video works but it is played in fullscreen. This means that Safari will open a different video player that covers the camera and the augmented reality.

#### Unity Mobile WebGL warning

At the moment we simply remove it. We hope that Unity will officially support this kind of build target near in the future.

#### Other official WebGL incompatibilities
https://docs.unity3d.com/Manual/webgl-browsercompatibility.html

Send us any feedback and report to help with the development. Fork and make a pull request if you improve the library, we'll be happy to integrate your changes.
