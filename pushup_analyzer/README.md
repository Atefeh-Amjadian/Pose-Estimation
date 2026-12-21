# Push-Up Analyzer — MediaPipe Pose Estimation

> Session 21 — Computer Vision / Pose Estimation
>
> Developed by Atefeh Amjadian

## Overview

A real-time computer vision project that uses MediaPipe Pose
to detect push-up movements, count repetitions, and provide
basic body alignment feedback.

## Features

- Real-time webcam analysis
- Video file input support
- Automatic push-up repetition counting
- Elbow and body angle visualization
- Adaptive left/right body-side selection
- Basic form feedback
- Push-up position detection

## Demo

![Push-Up Analyzer Demo](assets/demo.jpg)

[Watch or download the demo video](assets/demo.mp4)

## Technologies

- Python 3.10
- MediaPipe 0.10.21
- OpenCV 4.10.0.84
- NumPy 1.26.4
- Jupyter Notebook
- VS Code

## Installation

Clone the repository:

```bash
git clone https://github.com/Atefeh-Amjadian/Pose-Estimation.git
cd Pose-Estimation/pushup_analyzer
```

### Linux / macOS

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Windows (PowerShell)

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## How to Run

1. Open the `pushup_analyzer` folder in VS Code.
2. Install the Python and Jupyter extensions.
3. Open `Pose_Estimation_PushUp.ipynb`.
4. Select the Python interpreter from `.venv` as the notebook kernel.
5. Run all cells.
6. Press `q` in the OpenCV window to exit.

If the virtual environment is not listed as a kernel,
activate it and run:

```bash
python -m ipykernel install --user --name pushup_venv --display-name "Python 3.10 (Push-Up)"
```

### Video Source

Use the webcam:

```python
VIDEO_SOURCE = 0
```

Or provide a path to a local input video:

```python
VIDEO_SOURCE = "path/to/video.mp4"
```

## How It Works

### 1. Pose Detection

MediaPipe detects body landmarks in each video frame.

### 2. Adaptive Side Selection

The system selects the left or right body side based on
landmark visibility.

### 3. Angle Calculation

- Elbow angle: Shoulder–Elbow–Wrist
- Body angle: Shoulder–Hip–Knee

### 4. Repetition Counting

- Elbow angle below 90 degrees: DOWN stage.
- Elbow angle above 160 degrees after DOWN: repetition completed.
- The repetition is counted only if the position gate and
  final body alignment check pass.

### 5. Form Feedback

A body angle of at least 160 degrees indicates good alignment
according to the current heuristic.

## Tips for Better Results

- Position the camera at the side of the body.
- Keep the entire body visible.
- Use good lighting and a stable camera.
- Avoid objects blocking the body landmarks.

## Limitations

- This is an educational computer vision prototype.
- The system uses 2D landmarks and heuristic thresholds.
- Camera position, lighting, and occlusion affect accuracy.
- Form feedback does not evaluate the entire movement.
- The system is not a replacement for a professional trainer.
- Dependencies and pose initialization have been tested
  on Ubuntu with Python 3.10.12.

## Project Structure

```text
pushup_analyzer/
├── Pose_Estimation_PushUp.ipynb
├── requirements.txt
├── README.md
├── .gitignore
└── assets/
    ├── demo.jpg
    └── demo.mp4
```

## Author

Atefeh Amjadian

Developed as part of Session 21 — Pose Estimation.
