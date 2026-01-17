# IA_Group_9 - Automatic Resource Detection in Null's Clash

This project utilizes YOLOv8 to automatically detect resources (darkElixir, gold, elixir) within the game Null's Clash.

## Prerequisites

- Python 3.8 or higher
- BlueStacks open with Null's Clash running

## Installing Dependencies

Open the terminal in the project folder and run:

```
pip install ultralytics roboflow opencv-python mss pyautogui torch torchvision matplotlib
```

## How to Run

1. **Configure o modelo YOLOv8:**
   - Ensure that the model weights file (runs/detect/train/weights/best.pt) is present in the correct folder..

2. **Open Null's Clash in BlueStacks**

3. **Execute the script:**
   - Open the `test.ipynb` file in VS Code or another IDE.
   - Run all cells in the notebook in order (except for the training cell, which is not required).
   - the script will:
     - Capture the screen.
     - Detect resources.
     - Automatically click on the first resource of each type.
     - Save an annotated image with the detections in the `detections/` folder after each cycle.

4. **Check the outputs:**
   - Images showing the bounding boxes and IDs of detected objects are saved in the `detections/` folder.

For any questions or suggestions, please contact the group responsible for the project.
