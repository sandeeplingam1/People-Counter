# People Counter

A computer-vision experiment for estimating occupancy and logging traffic using MediaPipe and OpenCV. Designed for local demonstration and evaluation; accuracy and unique-person tracking require validation.

## Features
- **Full Person Detection**: Upgraded from simple face detection to **MediaPipe Object Detection**. Detection performance depends on camera placement, lighting and occlusion.
- **Persistent Analytics**: Automatically logs every session to `logs/traffic.csv` with precise timestamps, tracking session totals, current occupancy, and peak traffic counts.
- **Occupancy Statistics**: Real-time tracking of:
    - **Current Count**: Number of people in the frame right now.
    - **Peak Count**: The highest number of people detected since the session started.
    - **Session Total**: Session-level count estimate; distinct-person accuracy requires validation.
- **Stylized HUD**: A high-contrast Heads-Up Display for clear data visualization.
- **Modular Architecture**: Clean, thread-safe Python package structure.

## Project Structure
```text
people-counter-remastered/
├── src/
│   ├── core/           # AI Detection (Multi-person support)
│   ├── audio/          # Threaded Voice Engine
│   ├── utils/          # UI Helpers & Persistent Logger
│   └── app.py          # Main AI Control Center
├── logs/               # Persistent data logs (CSV)
├── requirements.txt    # Project dependencies
└── README.md           # Documentation
```

## Installation
1. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage
Launch the AI Control Center:
```bash
python src/app.py
```
- **Option 1**: Deep analysis of a static image.
- **Option 2**: Real-time live analytics via webcam.
- **Press 'q'**: Exit gracefully and save the session log.

## Technologies
- **Python 3**
- **MediaPipe** (High-fidelity Person Detection)
- **OpenCV** (Real-time Vision)
- **gTTS & Pygame** (Asynchronous Audio)
- **CSV Data Persistence**
