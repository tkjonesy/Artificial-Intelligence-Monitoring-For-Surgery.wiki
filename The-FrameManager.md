# FrameManager

The `FrameManager` class is responsible for distributing the Frames captured by the camera device. The frame pipeline consists of 4 threads and 3 tread-safe queues. 

### Timer Task

The Timer task runs every (1000 / fps) second(s). It is responsible for hot-swapping the camera device if it needs changing, and capturing the raw frame from the camera. The raw frame is then added to the `rawFrameQueue`.

### Frame Processing Thread

The `processExecutor` is a `SingThreadExecutor` that handles processing each frame from the `rawFrameQueue`.   