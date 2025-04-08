As of Spring 2025, we accomplished nearly all of our goals presented by the sponsor. Some things however did go unfinished/unpolished. These include

### Unfinished features
- Adding a "reset to default settings" button in the settings gui.
- More relevant Unit Tests

### Known Issues
- The current method for grabbing camera device names and indexes are not reliable and are susceptible to mapping the a camera name with an incorrect index.
- When you refresh the camera devices in settings on Windows, the current camera feed freezes and OpenCV yells saying it is unable to record. To remedy this you can just change the camera device in settings, click apply, then change it back.
- The Unit Tests need another look through. The settings tests gave false positives however we did not have time to go and fix it.