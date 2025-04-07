# FrameManager

The `FrameManager` class is responsible for distributing the Frames captured by the camera device. The frame pipeline consists of 4 threads and 3 tread-safe queues. 

## Timer Task

The Timer task runs every (1000 / fps) second(s). It is responsible for hot-swapping the camera device if it needs changing, and capturing the raw frame from the camera. The raw frame is then added to the `rawFrameQueue`.

## Frame Processing Thread

The `processExecutor` is a `SingThreadExecutor` that handles processing each frame from the `rawFrameQueue`. \
The first step is to grab the raw frame from the `rawFrameQueue`. If the current frame count is the threshold for `processEveryNthFrame`, then  the `inferenceExecutor` runs an inference and returns the objects detected. \
Whether the `inferenceExecutor` ran or not, the image then goes through the drawing of the frame like bounding boxes, rotation, and the timer. \ 
Once the `processedFrame` is completed, the frame is added to the `processedFrameQueue`. If the session is active and video recording is enabled, the `processedFrame` is added to the `recordingFrameQueue`.

## Display Thread

The `displayExecutor` is responsible for sending the processed frame to the frontend to render the image.

## Recording Thread

The `recordingExecutor` is responsible for sending the processed frame to the `FileSession` to add it to the recording.

### Diagram

![Frame Manager flow](https://a.dropoverapp.com/cloud/download/84cbd128-bdf4-4509-99e3-5ae183e02c24/7b772030-7fc4-4365-8dbb-12d9d2b32ffc)