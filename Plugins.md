Contributing a plugin must follow these rules for acceptance.
- Shinobi can run if this plugin is not present
- Required dependencies must have an installation process included
- Plugin must be a separate process (a daemon)
- Plugin interfaces with `camera.js` through `socket.io-client`.
 - OpenCV plugin can be reviewed as an <a href="https://github.com/moeiscool/Shinobi/blob/master/plugins/opencv/shinobi-opencv.js">example.</a>