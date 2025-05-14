## Setup
In order to train a YOLO11 model, there a few prerequisites:
1. If training on a CUDA capable device, Install CUDA by following [Nvidia's guide](https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html).
2. Make sure your dataset is in the YOLO11 format with a `data.yaml` file. You can export our Disposable Staple Dataset [here](https://universe.roboflow.com/forks-t1ydm/disposable-surgical-tools/dataset/8).

## Training
All of the training code can be found in the Jupyter Notebook [YOLO-Training.ipynb](https://github.com/tkjonesy/Artificial-Intelligence-Monitoring-For-Surgery/blob/YOLO/YOLO-Training.ipynb).

Make sure to import the correct YOLO pre-trained model to begin with. [Here are your options](https://docs.ultralytics.com/models/yolo11/#supported-tasks-and-modes).
```python
# Load model
model = YOLO('yolo11l.pt')
```

These are our training settings (Make sure to change the path to your `data.yaml` file):
```python
trainResults = model.train(
    data='C:/Users/Trever/Desktop/Dataset/Final/Versions/v7 Augmented Single Class/data.yaml',
    epochs=50,
    imgsz=640,
    augment=False,
    device=0,
    seed=42,
    batch=-1,
    single_cls=True
)
```
All of the available settings for training can be found [here](https://docs.ultralytics.com/modes/train/#train-settings).

After training has completed, result graphs, and trained model can be found in the run directory by default.

## Testing Trained Model
After Training has completed you can run the val method provided by [YOLO](https://docs.ultralytics.com/modes/val/) and specify the split to be test.

To see a live prediction of results open [YOLO-Test.ipynb](https://github.com/tkjonesy/Artificial-Intelligence-Monitoring-For-Surgery/blob/YOLO/YOLO-Test.ipynb).

Be sure to import the correct model after training and export to onnx if ready to use in our software:
```python
# Import model
model = YOLO('DisposableSingle12.pt')

# Export the model to ONNX format
# model.export(format="onnx")
```

You can either test with YOLO's [track method](https://docs.ultralytics.com/modes/track/):
```python
# YOLO tracking method
results = model.track(source=0, show=True, conf=0.6, tracker='botsort.yaml', save=False)
```

Or use our custom logic using OpenCV:
```python
# Initialize the video capture
cap = cv.VideoCapture(0)

# Main loop for video capture and detection
while True:
    # Capture each frame from the webcam
    ret, image = cap.read()

    if not ret:
        print("Failed to grab frame")
        break

    # Run inference with the model
    results = model(image, conf=0.6)

    # Process detection results
    for info in results:
        for box in info.boxes:
            # Move tensors to CPU and convert to numpy for processing
            x1, y1, x2, y2 = box.xyxy[0].cpu().numpy().astype(int)
            confidence = int(box.conf[0].cpu().numpy() * 100)
            class_num = int(box.cls[0].cpu())
            class_name = results[0].names[class_num]

            # Draw bounding box, class name, and confidence
            cv.rectangle(image, (x1, y1), (x2, y2), (0, 0, 255), 3)
            cv.putText(image, f"{class_name} {confidence}%", (x1, y1 - 10),
                       cv.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)

    # Resize the output image to make the window larger
    resized_image = cv.resize(image, (960, 720))  # Resize to desired dimensions

    # Display the frame
    cv.imshow('Object Detection', resized_image)

    # Break on pressing 'q' key
    if cv.waitKey(1) & 0xFF == ord('q'):
        break

# Release resources
cap.release()
cv.destroyAllWindows()
```