Connection-Handling

MYESTRO AirPointr consists of a sensor module and a software package that recognizes gestures and provides them to third party applications. The software package includes a WebSocket server that listens on port 8081. As a client connects to the server, it will continuously receive gesture messages encoded as JSON.
The software package can be configured using a user interface. The configuration can be saved and will be loaded automatically on application startup.

Gesture Messages
A gesture message will be transmitted periodically to all clients. It holds information about the relative pointer position and detected swipes. Each message is encoded as JSON. Note: If enabled, the software package will simulate the native mouse-pointer as well as keyboard-events.
Message Format
Each message is encoded in a JSON object with following attributes:
“type”: <string>
Gesture messages have the type “pointer”.
“active”: <boolean>
Holds if the pointer is detected and being tracked. Note: If the pointer is lost, it will go back to the relative position (0.5, 0.5).
“click”: <boolean>
Holds true if a click was raised. Please see section “Click-Gesture” for more information how a “click” will be generated.
“x”: <number> [0 .. 1]
“y”: <number> [0 .. 1]
Relative position of the mouse cursor. The top-left position is defined as (0, 0) and the bottom-right position is defined (1, 1). If enabled in the configuration, the native mouse will be simulated.
“leftSwipe”: <boolean>
“rightSwipe”: <boolean>
Holds true if a left or right swipe has been detected. If enabled, keyboard events (left-key, right-key) will be simulated.
Example

{
    "type": "pointer",
    "active": true,
    "x": 0.5,
    "y": 0.25,
    "click": false,
    "leftSwipe": false,
    "rightSwipe": false
}


Click-Gesture
A “click” gesture should be raised if the user hovers a “clickable” user element. The software package does not know about “clickable” user elements. Thus the third party software has to tell the software package that the pointer has hovered a “clickable” user element. The already established WebSocket connection is used to transmit a “click” event from the third party application to the software package.
Message Format
Each message is encoded in a JSON object with following attributes:
“type”: <string>
Click messages have the type “click”.
“active”: <boolean>
Holds true the pointer has hovered a “clickable” element. Thus the software application will wait the configured time until a click is raised. If enabled in the configuration a left-mouse-click will be simulated. Note: If the user has left the “clickable” element, a click-message with active = false should be sent. Thus the “click”-process will be stopped immediately.
Example

{
    "type": "click",
    "click": false
}


Overlay
The software package provides an overlay that hides the default mouse pointer. The overlay is used to smooth the visible mouse pointer (which is only updated at 30Hz) and provides a circle-animation if a “click” is about to be raised. The “click”-position is defined by the pointing finger.

![Overlay](https://github.com/airpointr/kiosk/blob/gh-pages/images/image00.png)