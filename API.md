The application provides a WebSocket-server that listens on port 8081. As an application connects to that WebSocket, it will receive gesture updates using a JSON-encoded message format.

WebSocket-SDKs are available for most programming languages. Digital signage applications are often written in HTML5/Javascript. The provided HTML5 example provides an easy-to-use SDK for HTML5 applications.

## Getting Started

The code shown below was copied from the HTML5 example. It uses [jQuery](https://jquery.com/) to interface with the WebBrowser. The [AirPointr HTML5 SDK](https://github.com/airpointr/kiosk/blob/master/examples/HTML5/js/airpointr.js) is used to automatically setup the WebSocket connection. For this example, the application was configured to simulate mouse and keyboard events. Thus we can use jQuery to handle mouse "mouse-enter/leave" and keyboard "keydown" events. As we reached a link, we tell the application to start the "click"-animation. A "click" will be handled just like a normal mouse click.

```javascript
$(document).ready(function() {
	// create AirPointr object
	// the optional gesture callback may be used to react on any gesture events such as
	// pointer and swipes events. In this example, we use the native pointer and swipe
	// events provides by AirPointr.
	var airpointr = new AirPointr();
	airpointr.connect();
	
	// register a keydown event handler and show "swipes"
	$(document).keydown(function(event) {
		if(event.which === 37) { // left arrow key
			$('#left').show(complete = function() { $('#left').hide(2500); });
		} else if(event.which === 39) { // right arrow key
			$('#right').show(complete = function() { $('#right').hide(2500); });
		}
	});
	
	// add hover function to all links and make them "clickable" by AirPointr
	$("a").each(function() {
		var link = $(this);
		link.bind('mouseenter', function(evnt) {
			airpointr.send('{"type": "click", "active": true}');
		});
		link.bind('mouseleave', function(evnt) {
			airpointr.send('{"type": "click", "active": false}');
		}); 
	})

	// when the box was clicked, place it somewhere else and change its color
	var box = $('#box'); // <a id="box" ></a>
	box.click(function(evnt) {
		box.css({
			left: Math.random() * ($(window).width() - box.width()),
			top: Math.random() * ($(window).height() - box.height()),
			'background-color': 'rgb(' + parseInt(Math.random() * 255) + ',' +
				parseInt(Math.random() * 255) + ',' +
				parseInt(Math.random() * 255) + ')'
		});
	});
}
```