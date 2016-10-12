MYESTRO AirPointr consists of a sensor module and a software package that recognizes gestures and provides them to third party applications. The software package includes a WebSocket server that listens on port 8081. As a client connects to the server, it will continuously receive gesture messages encoded as JSON.

The software package can be configured using a user interface. The configuration can be saved and will be loaded automatically on application startup.

# Gesture Messages

A gesture message will be transmitted periodically to all clients. It holds information about the relative pointer position and detected swipes. Each message is encoded as JSON. 

Note: If enabled, the software package will simulate the native mouse-pointer as well as keyboard-events.

## Message Format

Each message is encoded in a JSON object with following attributes:

* “type”: _string_ - Gesture messages have the type “pointer”.
* “active”: _boolean_ - Holds if the pointer is detected and being tracked. Note: If the pointer is lost, it will go back to the relative position (0.5, 0.5).
* “click”: _boolean_ - Holds true if a click was raised. Please see section “Click-Gesture” for more information how a “click” will be generated.
* “x”: _number_ [0 .. 1]
* “y”: _number_ [0 .. 1] - Relative position of the mouse cursor. The top-left position is defined as (0, 0) and the bottom-right position is defined (1, 1). If enabled in the configuration, the native mouse will be simulated.
* “leftSwipe”: _boolean_
* “rightSwipe”: _boolean_ - Holds true if a left or right swipe has been detected. If enabled, keyboard events (left-key, right-key) will be simulated.

## Example

```javascript
{
    "type": "pointer",
    "active": true,
    "x": 0.5,
    "y": 0.25,
    "click": false,
    "leftSwipe": false,
    "rightSwipe": false
}
```