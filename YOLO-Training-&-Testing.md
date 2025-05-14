## Setup
In order to train a YOLO11 model, there a few prerequisites:
1. If training on a CUDA capable device, Install CUDA by following [Nvidia's guide](https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html)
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