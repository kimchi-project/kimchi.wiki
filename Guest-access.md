User will access the guest by VNC, spice and console.
All of them should be HTML5 client with encryption (wss://) support.  
### VNC Display
now user can access the guest easily by [noVNC](http://kanaka.github.io/noVNC/).  
But still need some improvement:
* set the client size automatically
* [show the guest name correctly](https://github.com/kimchi-project/kimchi/issues/88), when guest name is unicode string. 
* a kimchi special back ground.

### Spice Display [TODO]

Spice will not make it into release 1.0. It's exciting that we will be able to support it soon.
* [There is already a html5 spice client available](http://www.spice-space.org/page/Html5). 
* And the client support is as easy as novnc.
* We can use the same websockify code for both types of connection.

This [HTML5 spice](http://www.spice-space.org/page/Html5) lacks support for many features, such as audio, video.
looks like it's early code so far. But it would get better.
If we start using the client a lot, maybe there will be motivation to improve it.