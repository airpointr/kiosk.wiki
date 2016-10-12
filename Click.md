# Click-Gesture

A “click” gesture should be raised if the user hovers a “clickable” user element. The software package does not know about “clickable” user elements. Thus the third party software has to tell the software package that the pointer has hovered a “clickable” user element. The already established WebSocket connection is used to transmit a “click” event from the third party application to the software package.

# Message Format

Each message is encoded in a JSON object with following attributes:

* “type”: _string_ - Click messages have the type “click”.
* “active”: _boolean_ - Holds true the pointer has hovered a “clickable” element. Thus the software application will wait the configured time until a click is raised. If enabled in the configuration a left-mouse-click will be simulated. Note: If the user has left the “clickable” element, a click-message with active = false should be sent. Thus the “click”-process will be stopped immediately.

## Example

```javascript
{
    "type": "click",
    "click": false
}
````
