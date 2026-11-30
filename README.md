<div align="center">

# SignSage: Cal Hacks 2023

Test your ASL in an interactive environment: a level-based American Sign Language practice game that uses your webcam and MediaPipe hand and pose tracking.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Holistic-0097A7)
![Cal Hacks](https://img.shields.io/badge/Hackathon-Cal%20Hacks%202023-FDB515)

</div>

## Overview

This is our team project for **Cal Hacks 2023**. SignSage is a web app for practicing American Sign Language (ASL).
The player moves through themed levels, and each one shows a prompt to sign. A Flask backend reads the webcam with OpenCV,
runs **MediaPipe Holistic** on every frame to detect face, body pose, and both hands, draws the landmarks onto the frame,
and streams the annotated video back to the level page.

## Features

- **Landing page** with an animated "SIGNSAGE" title, team cards, and a **Start Now** button
- **Three levels**, each with a "Sign this:" prompt and a **Change Text** button to cycle through the targets:
  - *The Alphabet Area*: letters A–E
  - *The Number Nexus*: numbers 1–5
  - *The Word Ward*: Hello, Thank You, I love you, Sorry, Goodbye
- **Live landmark overlay**: face mesh, pose skeleton, and left- and right-hand connections drawn in distinct colors
- **MJPEG video streaming** from Flask (`/video_feed`) into the level page

## How It Works

```
Webcam ──▶ OpenCV capture ──▶ MediaPipe Holistic (face / pose / hands)
                                     │
                     draw styled landmarks on the frame
                                     │
          JPEG encode ──▶ Flask /video_feed (multipart/x-mixed-replace) ──▶ <img> in level page
```

- `server.py` / `app.py`: Flask apps that stream the annotated webcam feed. `server.py` serves `templates/level.html` at `/`.
- `main.py`: a standalone OpenCV prototype that shows the same landmark detection in a desktop window (press `q` to quit).
- `js/level*.js`: front-end logic that cycles the sign prompts for each level.
- `js/camera.js`: an alternative in-browser camera preview using `getUserMedia`.

## Project Structure

```
calhacks2023/
├── server.py            # Flask app: serves templates/level.html + /video_feed stream
├── app.py               # Earlier Flask variant (renders index.html + /video_feed)
├── main.py              # Standalone OpenCV + MediaPipe landmark demo
├── templates/           # Flask (Jinja) templates: level.html, level2.html, level3.html, index2.html
├── index.html           # Static landing page (title animation, team cards, Start Now)
├── level.html, level2.html, level3.html   # Static level pages
├── css/                 # Page styles (title, cards, per-level backgrounds, buttons)
├── js/                  # Level prompt logic and camera helper
├── requirements.txt     # Python dependencies
└── archive/             # Accidentally committed files kept for reference
```

## Getting Started

Prerequisites: Python 3 and a webcam.

```bash
pip install -r requirements.txt

# Live landmark-tracking stream in the browser
python server.py            # open http://127.0.0.1:5000

# Or the desktop prototype (OpenCV window, press q to quit)
python main.py
```

> `main.py` opens camera index `1` and the Flask apps open camera index `0`. Change the
> `cv2.VideoCapture(...)` index if your webcam uses a different one.
> The code uses MediaPipe's legacy `mp.solutions.holistic` API.

The static pages (`index.html`, `level*.html`) can also be opened directly in a browser to view the UI.

## Tech Stack

- **Backend:** Python, Flask, OpenCV, MediaPipe Holistic, NumPy
- **Frontend:** HTML, CSS, vanilla JavaScript, jQuery

## Authors

- Co-Developer [@Jay Chong](https://github.com/Kizum1)
- Co-Developer [@Andre Ramos](https://github.com/raramos9)
- Co-Developer [@Lucy Xu](https://github.com/xxmlucy)
- Co-Developer [@Richard Azucenas](https://github.com/iRimpo)

On the team page, Lucy Xu is listed on the backend. She added the Flask app (`app.py`) and templates.

## Acknowledgments

Built at Cal Hacks 2023 (June 2023). Forked from [Kizum1/calhacks2023](https://github.com/Kizum1/calhacks2023).
