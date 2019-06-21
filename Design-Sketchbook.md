# Vision
Run RViz (potentially the whole ros visualization tool suite) _anywhere_

This means on platforms with no DDS implementation, or necessarily ways to install all of ROS2.

Wouldn't it be nice if using RViz was as easy as spinning up a Jupyter notebook?

* A QA tester in their startup's garage opens their browser to the visualizer for a drone on the LAN without needing a development environment set up. They keep an eye on localization while putting the robot through its weekly release testing.
* A roboticist runs a logistics robot on a test run through a warehouse, holding a tablet with an RViz display to watch the robot's planned trajectory in response to various obstacles.
* A delivery robot in the field reports an error to the backend via an cellular connection. An operator in another city opens up the web-based fleet management dashboard in their browser, sees that the robot is reporting that it's stuck. They launch RViz with one click, and can see immediately from the camera and laser scanner feedback that it has gotten cornered by a stray shopping cart. The operator manually backs the robot off by 100cm and gives it a trajectory hint to get it back on its way.
* A developer at their desk watches rosbag replays in a native RViz client on their desktop.

# Goals
* Goal 0: Add web browsers and mobile devices as first-class platforms for RViz visualizations
* Goal 1: Share _most_ code between Destkop, Web, and Mobile targets
* Goal 2: Find a minimal path, releasable at every stage and with no regressions, from the current state of RViz to this goal
* Goal 3: Don't depend on providing a DDS implementation for the target platform

## High level tool choices based on above
* Goal 1 implies
  * OGRE as a graphics framework
  * C++ for the majority of the shared codebase
* The above, and Goals 0 and 1 suggest
  * Emscripten as a C++ -> WebAssembly cross-compiler
  * Use of highly portable C++ for the modules involved directly in RViz
    * This necessitates putting abstraction layers in front of interfaces like filesystem and network, to swap in the Emscripten, Mobile, Desktop versions

## Architecture (Top Down) 

* Frontend
  * Runs on end user machine
  * Rendering
  * GUI
  * Application State
* Backend
  * Serves frontend (for web)
  * Owns ROS2 Pub/Sub

This comes out to these major parts to decouple
* GUI
* 3D Rendering 
* Communications (Frontend<->Backend<->ROS2) 
* Application State

## GUI
[Qt via Emscripten does not look great](http://vps2.etotheipiplusone.com:30176/redmine/projects/emscripten-qt/wiki/Demos/) It's possible the potential is higher than what's being demonstrated there, but gut instinct is to get much nicer results with far less work via web-native GUI.

### Desktop
#### Idea A - Qt
Decouple the Application State datastore from the Qt components, but continue to use Qt for cross-OS desktop applications.

#### Idea B - imgui
Plays a lot like React, can use Application State as input to GUI function.

Would be full rewrite of GUI.

#### Idea C - just use Browser
Then maybe you don't even need OSX and Windows builds of ROS2 at all. Put visualizers all in the browser and run ROS2 code in containers on those platforms.

Open question on that: Device drivers via Docker on Windows and Mac? libuvc, CAN, serial connections

### Mobile
#### Idea A - just use Web
Run a browser on the the mobile device.

#### Idea B - React Native
Get Android, iOS, etc, with the same code by using React Native.

### Browser
#### Idea A - React.js
Do a Redux-style approach, Application state is immutable tree - can be translated to Javascript and used as datastore to generate the React display. 

#### Idea B - Deku
Deku seems nice

#### Idea C - Qt via Emscripten
It's theoretically possible but it looks pretty bad.

Won't rule it out because it may be a stopgap to get a quick leg forward. But the author isn't thrilled about it. 

## 3D Rendering
### Idea A - OGRE everywhere
OGRE fully supports emscripten and is already being used in today's Qt app. 

## Communications
A native client running on the machine with the ROS2 installation may simply use a DDS rmw_implementation, e.g. rmw_fastrtps_cpp. Considerations below apply to the mobile or web client that do not have a native DDS implementation available.

### Browser: Idea A  - `rmw_websocket` C++ <-> C++ bridge
3D Rendering, Application State, and Communications are kept as fully shared modules.

* Frontend
  * Communications layer is C++/wasm, owns `rclcpp::Publisher`s and `rclcpp::Subscription`s 
  * RMW_IMPLEMENTATION is `rmw_websocket` 
    * this rmw_implementation uses a Websocket to connect to the Backend
    * All rmw API calls are simply forwarded, such that the server side can service them
* Backend
  * RMW_IMPLEMENTATION is DDS, e.g. rmw_fastrtps_cpp
  * Websocket Server
    * Receives rmw API calls, forwards to local rmw
    * Performs an rmw_wait loop, sends events up the Websocket blindly
      * Note that no special Javascript translation is necessary, because the other side is also C++
      * TODO: how much does difference frontend<->backend word size / endianness affect this plan?

rmw_websocket probably has a mirror images of `rmw_publisher_t`/`rmw_subscription_t` on each side of the bridge, some ID about them is used to direct traffic

## Application State
TODO