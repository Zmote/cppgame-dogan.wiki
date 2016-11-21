#SFML
## Using other libraries with SFML
* SFML works with more powerful GUI libraries like Qt and wxWidgets. All you have to do is to embed the SFML context within the said library and SFML will react to key events as usual. See [SFML Section: Playing with the window](http://www.sfml-dev.org/tutorials/2.4/window-window.php#playing-with-the-window) for more information.
## OpenGL support
* SFML allows to draw windows with OpenGL, which is very powerful, but can be very complex. SFML has own drawing, windowing, event handling libraries, but in case you'd wish to use OpenGL, it's available. See [SFML OpenGL](http://www.sfml-dev.org/tutorials/2.4/window-opengl.php)