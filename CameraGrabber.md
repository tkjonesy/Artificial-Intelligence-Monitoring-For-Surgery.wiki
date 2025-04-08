The `CameraGrabber` is an Abstract Class thats purpose is to grab the camera names and indexes from the user's device. Because each device has a different way of grabbing the camera names, there are child Classes that extend `CameraGrabber` such as 
- `GenericCameraGrabber`
- `MacOSCameraGrabber`
- `WindowsCameraGrabber`
- `LinuxCameraGrabber`

Each one of these Classes implement the `getPlatformCameraNames` method that will get the camera names using device-specific methods.

### MacOSCameraGrabber

The way MacOS grabs its cameras is by using the `system_profiler` with `SPCameraDataType` command. This returns a list of devices connected. **One BIG problem with this is the inconsistencies with the command. The camera names DO NOT LINE UP with its index that OpenCV uses.** This is a known issue that has not been resolved as of Spring 2025.

### WindowsCameraGrabber

The way windows grabs its cameras is by using OpenCV's `getDeviceDescriptions` method. Like MacOS, **This does not always correlate with the device index OpenCV uses. It is also not consistent in working so camera names may be "Camera 0" or "Camera 1" , etc**.

### LinuxCameraGrabber 

The way linux grabs the cameras is by using the `v4l2-ctl` with `--list-devices` command. **This method is NOT TESTED since no teammate has a linux device to test this, but it seems like it may work.