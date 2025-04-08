# OnnxRunner

The `OnnxRunner` Class is to act as the main wrapper Class that handles starting an inference, processing an inference, and adding logs to the log handler.

## Running an inference 

To use the `OnnxRunner` to run an inference with a YOLO model, you would use the `runInference` method that takes in a `Mat` Frame as a parameter and outputs an `OnnxOutput` record. \
If showing inference times are enabled, this is where the length of time an inference took. \
If any errors occur during this process, an error log will be forced to the frontend logging panel and added to the `AIMsLogger`.

### OnnxOutput

The `OnnxOutput` Record contains an array list of `Detections`. The purpose of the Record is strictly readability and Java standards. 

### Detection

The `Detection` Record is to act as a container to hold the label of the detection (person, pencil, staple, etc.), the bounding box endpoints, and the confidence score. 

## Processing the Detections

In order to ensure the detection processing is robust and does not output false changes if an inference "flickers" (in one frame the detection is present, but in the next it is gone, but in the next it is present again), we added a buffer system to verify each detection before it is considered an active detection. \
This system has 3 stages
### Stage 1
- The `processDetections` method is called with a list of `Detection` Objects from the inferencing.
- Each Object added to the `currentDetections` HashMap that has the label as the key, and number of occurrences as the value.
### Stage 2
- Each `DetectionWithCount` is added to the buffer HashMap that has the `DetectionWithCount` as the key and the number of consecutive inferences it has been present as the value.
- Once the number of consecutive inferences reaches a certain threshold (`bufferThreshold`), it is removed from the buffer HashMap and added to the `activeDetections` HashMap which has the label as the key, and count as the value.
### Stage 3
- When the label and count is added to the `activeDetections`, the count in the incoming object is compared with the already existing (0 if is does not exist) and compares if the new count is greater than or less than the already present value. If it is greater, then the label is considered "added" and if is is less than, it is "removed".
- If the incoming count is a 0, then it is seen as the entire label is removed.

### GIF of the processing process
![GIF of detection processing](https://a.dropoverapp.com/cloud/download/6642631e-443a-47a0-8da3-de608612c828/39e740d9-18f4-4495-8f37-c4b13bcd0d0f)
