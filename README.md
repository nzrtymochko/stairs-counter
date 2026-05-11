# Stair Counter

Real-time computer vision system that counts people climbing stairs using a camera or video file. Detects and tracks individuals through configurable entry/exit zones, and calculates stairs climbed, distance traveled, and hourly/daily statistics.

## Features

- **Person detection** — YOLOv10 with configurable confidence and image size
- **Multi-object tracking** — BoT-SORT maintains consistent IDs through occlusions
- **Directional zone counting** — left and right counters, each with entry, exit, and transit zones
- **Pass-through cancellation** — automatically discounts people who don't actually climb
- **Track handoff** — reconnects split track IDs after occlusions
- **Stair metrics** — stairs climbed, horizontal and vertical distance estimates
- **Hourly/daily statistics** — persisted to `stats.json`
- **Web interface** — live MJPEG stream and JSON metrics API via Flask

## Requirements

- Python 3.9+
- CUDA-capable GPU recommended (runs on CPU but is slower)

Install dependencies:

```bash
pip install -r requirements.txt
```

The two YOLO model files (`yolov10m.pt`, `yolo26n-cls.pt`) are included in the repository.

## Quick Start

### 1. Calibrate zones

Draw entry, exit, and transit polygons on your staircase video or camera feed:

```bash
python calibrate.py videos/stairs.mp4   # video file
python calibrate.py 0                   # camera index 0
python calibrate.py 0 zones.json        # custom output path
```

| Key | Action |
|-----|--------|
| Left-click | Add polygon point |
| Right-click / Enter | Close polygon, move to next zone |
| `U` | Undo last point |
| `R` | Restart current zone |
| `S` | Save and exit |
| `Q` | Quit without saving |

Zones are saved to `zones.json`.

### 2. Run (CLI mode)

Displays an annotated window with live counts and metrics:

```bash
python main.py
```

Press `ESC` or `Q` to quit.

### 3. Run (web mode)

Starts a Flask server with a live video stream and metrics dashboard:

```bash
python web_main.py
```

Open `http://localhost:8000` in your browser.

**API endpoints:**

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Web dashboard |
| `/video_feed` | GET | MJPEG stream |
| `/metrics` | GET | JSON snapshot of current metrics |
| `/restart` | POST | Restart the detection pipeline |
| `/reset_daily` | POST | Reset daily statistics |

### 4. Run tests

```bash
python tests/test_counter.py
python tests/test_handoff.py
```

## Configuration

Edit `app/config.py` to tune the system. Key parameters:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `use_camera` | `True` | `True` = live camera, `False` = video file |
| `camera_index` | `0` | Camera device index |
| `video_path` | `videos/stairs.mp4` | Path to video file |
| `model_path` | `yolov10m.pt` | YOLO model to use |
| `conf_threshold` | `0.2` | YOLO detection confidence |
| `imgsz` | `800` | Input image size for YOLO |
| `min_frames_in_zone` | `2` | Frames required to confirm zone entry |
| `track_ttl_frames` | `150` | Frames before a lost track is dropped |
| `handoff_max_age_frames` | `180` | Max age for track handoff matching |
| `stairs_per_person` | `20` | Estimated stairs per traversal |
| `step_rise_m` | `0.17` | Step height in metres |
| `step_run_m` | `0.28` | Step depth in metres |

## Project Structure

```
stair_counter2/
├── app/
│   ├── config.py                  # All tunable parameters
│   ├── pipeline.py                # Main processing loop
│   ├── detector.py                # YOLO + BoT-SORT wrapper
│   ├── directional_zone_counter.py
│   ├── track_handoff.py           # Track re-attachment after occlusion
│   ├── daily_stats.py             # Persistent hourly/daily stats
│   ├── visualizer.py              # Frame annotation
│   ├── web_app.py                 # Flask app and MJPEG streamer
│   ├── zone_calibrator.py         # Interactive zone drawing tool
│   ├── reid_gallery.py            # Re-ID gallery
│   └── reid_utils.py
├── deep-person-reid/              # OSNet re-identification models
├── trackers/
│   └── botsort_person.yaml        # BoT-SORT tracker config
├── tests/
│   ├── test_counter.py
│   └── test_handoff.py
├── main.py                        # CLI entry point
├── web_main.py                    # Web entry point
├── calibrate.py                   # Zone calibration tool
├── zones.json                     # Saved zone polygons
├── stats.json                     # Persistent statistics
├── yolov10m.pt                    # Detection model
└── requirements.txt
```

## How It Works

1. **Each frame** is passed to YOLOv10, which returns bounding boxes for all detected people.
2. **BoT-SORT** assigns a stable ID to each person and maintains it across frames.
3. **Zone counter** checks each track's foot position (bottom-centre of bounding box) against the entry, exit, and transit polygons. A confirmed `entry → exit` sequence increments the counter; passing through the transit zone cancels the pending count.
4. **Track handoff** watches for tracks that disappear and reappear (occlusion). It matches the new ID to the old one using predicted position, velocity, and bounding box size, then transfers the zone state so counts are not lost.
5. **Stats** are accumulated per hour and written atomically to `stats.json`.

## Tech Stack

- [Ultralytics YOLOv10](https://github.com/ultralytics/ultralytics)
- [BoT-SORT](https://github.com/NirAharon/BoT-SORT)
- [deep-person-reid (OSNet)](https://github.com/KaiyangZhou/deep-person-reid)
- [OpenCV](https://opencv.org/)
- [Flask](https://flask.palletsprojects.com/)
