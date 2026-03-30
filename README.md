# FaceEQ

FaceEQ is a head-controlled audio manipulator: it turns your face into a two-axis rotary encoder, allowing you to scrub through a track and control playback speed using head movement. Built for BUILDCORED ORCAS — Day 05.

## How it works

- Uses OpenCV to capture live webcam frames.
- Runs MediaPipe Face Mesh to track facial landmarks in real time.
- Estimates head pose (yaw and pitch) using key landmarks such as the nose, eyes, forehead, and chin.
- Converts head motion into control signals:
  - Yaw (left/right) controls track position (scrubbing)
  - Pitch (up/down) controls playback speed

### Control Mapping

- Yaw (horizontal rotation)
  - Turn left → rewind
  - Turn right → fast forward
  - A dead zone (±8°) prevents accidental movement

- Pitch (vertical tilt)
  - Tilt up → speed up
  - Tilt down → slow down
  - Returns to 1.0× speed inside a dead zone

- Applies smoothing to reduce jitter and create stable, continuous control.

## Features

- Analog scrubbing using head rotation
- Real-time playback speed control
- Dead zone stabilization to avoid jitter
- Live visual feedback:
  - Head pose (yaw and pitch)
  - Playback speed
  - Track position
  - Direction indicator (rewind / forward)
  - Circular control gauge showing head position
- Keyboard controls for playback management

## Requirements

- Python 3.10+
- A working webcam

Install dependencies:

```
pip install opencv-python mediapipe numpy pygame
```

Or run:

```
pip install -r requirements.txt
```

after downloading requirements.txt)

## Setup

1. Clone the repository or download the script.
2. Place an audio file in the same folder and name it:

```
music.mp3
```

3. Ensure your webcam is connected and not in use.

## Usage

From the project folder:

```
faceeq.py
```

- A webcam window opens (mirrored view).
- Music starts playing automatically.
- Move your head to control playback.

## Controls

| Input | Action |
|------|--------|
| Turn head LEFT / RIGHT | Scrub through track |
| Tilt head UP / DOWN | Change playback speed |
| SPACE | Play / Pause |
| r | Reset track to start |
| q | Quit |

## Visual Interface

The webcam overlay shows:

- Yaw and pitch values in degrees
- Playback speed (e.g. 0.75x, 1.25x)
- Track position (seconds)
- Direction indicator when scrubbing
- Circular control gauge:
  - Center represents the dead zone
  - Dot shows current head position
  - Color changes when active

## Tuning

You can adjust behavior by modifying these variables in the script:

| Parameter | Default | Description |
|----------|--------|-------------|
| YAW_DEAD_ZONE | 8.0 | Neutral zone for scrubbing |
| SCRUB_SPEED | 0.15 | Scrubbing sensitivity |
| PITCH_DEAD_ZONE | 8.0 | Neutral zone for speed |
| MIN_SPEED | 0.5 | Minimum playback speed |
| MAX_SPEED | 2.0 | Maximum playback speed |
| SMOOTHING | 0.3 | Head motion smoothing factor |

## Limitations

- Playback speed is simulated and does not preserve pitch.
- Track length is estimated, not read directly from the file.
- Accuracy depends on lighting, camera quality, and face visibility.

## Concept

FaceEQ is based on the concept of a rotary encoder:

- A physical encoder converts rotation into digital signals.
- FaceEQ maps:
  - Yaw → position control
  - Pitch → modulation control

Your head functions as a dual-axis analog controller.

## Credits

- MediaPipe Face Mesh (face tracking)
- OpenCV (video processing)
- Pygame (audio playback)

Built as part of the BUILDCORED ORCAS — Day 05: FaceEQ challenge.
