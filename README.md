# Object Detection and Tracking

## Overview
The Vehicle Detection and Tracking System provides real-time identification and tracking of multiple vehicle types in video footage. Using YOLOv8n for detection and SORT for tracking, it detects vehicles, assigns unique IDs and displays bounding boxes with class labels and IDs across frames.

---
## Features
- Real-time video processing
- Detection of multiple vehicles types
- Multi-object tracking with unique ID assignment
- Bounding boxes with class labels and tracking IDs displayed in real-time
- Modular design for easy extension

---
## Technologies Used
- Python - programming language
- OpenCV - video processing and visualization
- NumPy - numerical operations and array handling
- Ultralytics YOLOv8 - pre-trained deep learning model for vehicle detection
- SORT (Simple Online and Realtime Tracking) - tracking algorithm for assigning IDs

---
## Supported Vehicle Types
Detection is based on the COCO Dataset, using the following vehicle classes:
| COCO Class ID | Vehicle Type |
|---------------|--------------|
| 2 | Car |
| 3 | Motorcycle |
| 5 | Bus |
| 7 | Truck |

---
## Project Structure
```
Vehicle_Detection_And_Tracking/
│
├── src/                         # Core source code
│   ├── __init__.py
│   ├── main.py                  # Main pipeline (module entry)
│   ├── detector.py              # YOLO detection logic
│   ├── tracker.py               # Tracker logic
│   ├── sort.py                  # SORT algorithm implementation
│   └── utils.py                 # Helper functions
│
├── data/
│   └── videos/
│       └── video01.mp4          # Input video
│
├── models/
│   └── yolov8n.pt               # model weights (auto-downloaded, not included in repo)
├── run.py                       # simple entry script
├── requirements.txt
├── .gitignore
└── README.md
```

---
## Installation

1. Clone the repository
```
git clone https://github.com/Hemal-Patil/CodeAlpha_Vehicle_Detection_And_Tracking.git
cd Vehicle_Detection_And_Tracking
```

2. Create and activate virtual environment (recommended)
```
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

3. Install dependencies:
```
pip install -r requirements.txt
```

---
## Configuration

1. YOLOv8 model weights
The model (`yolov8n.pt`) will be automatically downloaded on first run if not already present in models/.

2. Input videos
- The repository includes `data/videos/video01.mp4` as default input.
- To use a different video:
    - Replace `video01.mp4` with your own video using same filename, or
    - Place your video in `data/videos/` and update the `video_path` in `main.py` to point to your file.

---

## Usage

You can start the project in two ways:
```
# using entry script
python run.py

# Directly running the main module
python -m src.main
```

- A window titled "Vehicle Detection and Tracking" will open showing the annotated video.
- Press `q` to exit the video display window at any time.

---
## Known Limitations
- Class labels may occasionally flicker due to frame-wise detection variability.
- IDs may occasionally jump if the object temporarily disappears from detection.
- Best results are obtained with clear videos and minimal occlusion.

---
## Future Improvements
- Use Deep SORT for more robust tracking and class consistency.
- Add real-time webcam input.
- Save tracking data for analysis.
- GPU acceleration for faster processing.

---
