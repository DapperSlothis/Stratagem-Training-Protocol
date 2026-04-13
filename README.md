Stratagem Training Protocol is a fast-paced browser-based reflex game inspired by tactical input systems. Players must quickly and accurately input directional sequences under increasing time pressure to earn points and survive as long as possible.

Gameplay Overview
Follow the displayed arrow sequence (↑ ↓ ← →)
Use W / A / S / D or Arrow Keys to input commands
Complete sequences to gain points and advance stages
Each stage increases speed and difficulty
The game ends when the timer runs out

How to Run the Game Locally:
Option 1: Simple (Recommended)

Download or clone this repository

Navigate to the project folder:
cd stratagem-training-protocol

Open index.html in your browser:
Double-click the file
OR
Right-click → Open with → your browser

Option 2: Using a Local Server (Optional)

Some browsers restrict audio or input features when opening files directly.

Run a local server:
Python (if installed)
python -m http.server

Then open:
http://localhost:8000

Controls
Action	Keys
Up	W / ↑
Down	S / ↓
Left	A / ←
Right	D / →

Features
Dynamic difficulty scaling (speed increases each stage)
Score tracking system
Persistent local leaderboard (stored in browser)
Audio feedback for failure states
Clean, minimalist UI inspired by sci-fi tactical systems

Technologies Used:
HTML5
CSS3
JavaScript (Vanilla)
Web Audio API
LocalStorage (for leaderboard)

This project is licensed under the MIT License.

You are free to use, modify, and distribute this project with proper attribution.

Disclaimer:
This project is inspired by sci-fi tactical input systems but is not affiliated with or endorsed by any existing game or franchise.

Author:
Developed by Erik Finke as part of a university entrepreneurship project using AI-assisted ("vibe coding") development.
