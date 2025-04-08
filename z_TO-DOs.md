As of Spring 2025, we accomplished nearly all of our goals presented by the sponsor. Some things however did go unfinished/unpolished. These include

### Unfinished features
- Adding a "reset to default settings" button in the settings gui.
- More relevant Unit Tests

### Known Issues
- The current method for grabbing camera device names and indexes are not reliable and are susceptible to mapping the a camera name with an incorrect index.
- When you refresh the camera devices in settings on Windows, the current camera feed freezes and OpenCV yells saying it is unable to record. To remedy this you can just change the camera device in settings, click apply, then change it back.
- The Unit Tests need another look through. The settings tests gave false positives however we did not have time to go and fix it.
- When installing the software via the packaged release on Mac and Windows, the OS warns the user it may cause a virus. To fix these you need to sign and verify the program via the Mac method and Windows method. However because this uses external libraries that are unsigned like OnnxRuntime and OpenCV, the signing process is complicated.
- When opening the program, the camera resolution is set to a specific value, however when switching to a camera with a higher/lower resolution the resolution changes. This causes the drawn text and lines to be much smaller and thinner.