# Intelligent Traffic System — YOLOv8 & DeepSort

Real-time vehicle/pedestrian detection, tracking, and counting using **YOLOv8** and **DeepSort** with OpenCV.

## How It Works

1. **YOLOv8** detects objects in each frame (confidence threshold: 0.5)
2. **DeepSort** assigns consistent IDs to tracked objects across frames
3. **OpenCV** draws color-coded bounding boxes per unique track ID
4. Output video saved as `out.mp4`

## Project Structure

```
├── main.py          # Entry point — runs detection + tracking pipeline
├── tracker.py       # DeepSort tracker wrapper
├── deep_sort/       # DeepSort algorithm implementation
├── data/
│   └── people.mp4   # Sample input video
└── requirements.txt
```

## Setup

```bash
pip install -r requirements.txt
python main.py
```

Output will be saved as `out.mp4` in the project root.

## Tech Stack

- [YOLOv8](https://github.com/ultralytics/ultralytics) — object detection
- [DeepSort](https://github.com/nwojke/deep_sort) — multi-object tracking
- OpenCV — video I/O and visualization
- TensorFlow, scikit-learn, filterpy — tracking dependencies
