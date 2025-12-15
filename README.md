# YOLO Object Detection

Real-time object detection using YOLOv5. Detect 80 different objects (people, cars, animals, etc.) using your webcam.

![YOLO Webcam Detection](screenshot.jpg)

## What It Does

- **Webcam Detection**: Real-time object detection from your camera (~20 FPS)
- **Works on MacBook Pro M4** (CPU-only, no GPU required)

## Requirements

- Python 3.6+
- macOS with camera access

## Quick Start

1. **Clone and install:**
```bash
git clone https://github.com/feraandrei1/ultralytics-yolov5-ai-video-recognition.git
cd ultralytics-yolov5-ai-video-recognition
python3 -m venv venv && source venv/bin/activate && pip install -r yolov5/requirements.txt
```

2. **Run webcam detection:**
```bash
./run_yolo_webcam.sh
```
Press 'q' to quit.

**Common object classes:**
- 0=person, 2=car, 16=dog, 17=cat, 62=laptop, 67=cell phone

## Troubleshooting

**Camera not working?**
Grant camera access: System Preferences → Security & Privacy → Privacy → Camera → Enable Terminal

---

Built with [YOLOv5](https://github.com/ultralytics/yolov5) by Ultralytics
