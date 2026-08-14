Smart Umpiring System — LBW Decision Review System

An AI-powered cricket decision review system designed to assist in LBW (Leg Before Wicket) decision analysis using computer vision, ball trajectory analysis, and stump detection.

The system allows users to upload match footage and analyze the delivery to determine whether the ball is likely to hit the stumps. It provides a structured decision review containing pitching, impact, wicket, and final decision information.

Overview

The Smart Umpiring System is designed as a technology-assisted alternative for cricket decision review. The current implementation focuses on LBW analysis, with additional modules for No-Ball Detection and Run-Out Analysis planned for future development.

The LBW module combines video analysis with AI-based object detection and trajectory prediction to evaluate the delivery.

Key Features
AI-assisted LBW decision analysis
Match video upload and processing
Ball trajectory analysis
Stump detection
Pitching position analysis
Impact position analysis
Predicted ball-to-stump trajectory
Automated LBW decision
Step-by-step DRS-style decision visualization
Decision result display
Support for MP4, AVI, and MOV video formats
Interactive web-based interface

The current interface supports uploading match footage in MP4, AVI, and MOV formats.

System Workflow
Match Video
     |
     v
Video Processing
     |
     v
Frame Extraction
     |
     v
Object Detection
     |
     v
Ball Tracking
     |
     v
Stump Detection
     |
     v
Trajectory Analysis
     |
     v
Pitching Analysis
     |
     v
Impact Analysis
     |
     v
Stump Intersection Prediction
     |
     v
LBW Decision
LBW Decision Analysis

The system evaluates the delivery through multiple stages:

1. Pitching

Determines whether the ball pitches within the required line.

In-Line
Outside
2. Impact

Determines whether the point of impact is within the relevant line.

In-Line
Outside
3. Wicket Prediction

The predicted trajectory is analyzed to determine whether the ball would hit the stumps.

Hitting
Missing
4. Final Decision

The system generates the final decision based on the trajectory analysis.

OUT
NOT OUT

The frontend displays these stages sequentially as part of the DRS animation: pitching, impact, wickets, and final decision.

System Architecture
                    Video Input
                         |
                         v
                Frame Extraction
                         |
                         v
                Preprocessing
                         |
                         v
                 Object Detection
                         |
              +----------+----------+
              |                     |
              v                     v
         Ball Detection        Stump Detection
              |                     |
              +----------+----------+
                         |
                         v
                  Ball Tracking
                         |
                         v
                Trajectory Prediction
                         |
                         v
              Pitching & Impact Analysis
                         |
                         v
               Stump Intersection Check
                         |
                         v
                  Final Decision
Technology Stack
Frontend
HTML5
CSS3
JavaScript
Responsive Web Design
Video-based UI components
Computer Vision and AI
Python
OpenCV
YOLO-based Object Detection
NumPy
Ball Tracking
Trajectory Prediction
Stump Detection
Backend
Python
FastAPI
REST API
Project Structure
Smart-Umpiring-System/
│
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
├── backend/
│   ├── main.py
│   ├── models/
│   ├── processing/
│   └── utils/
│
├── videos/
│
├── requirements.txt
│
└── README.md
Application Interface

The application starts with a module-selection interface called the Smart Umpiring System. The available LBW Review module provides AI-powered stump detection and ball trajectory prediction.

The LBW interface provides an initialization screen followed by the decision-review workflow.

Decision Review Interface

After processing the delivery, the system presents the analysis in a DRS-style sequence:

PITCHING
    |
    v
IMPACT
    |
    v
WICKETS
    |
    v
DECISION

Each stage is displayed progressively to simulate a professional decision-review experience.

Current Modules
LBW Review

Implemented module for AI-assisted LBW analysis using stump detection and trajectory prediction.

No-Ball Detection

Planned module for analyzing the bowler's front-foot position using deep-learning-based analysis.

Status: Coming Soon.

Run-Out Analysis

Planned module for frame-by-frame analysis of bat, crease, and bail interaction.

Status: Coming Soon.

Installation

Clone the repository:

git clone https://github.com/your-username/smart-umpiring-system.git
cd smart-umpiring-system

Install the required Python dependencies:

pip install -r requirements.txt
Running the Application

Start the backend:

uvicorn backend.main:app --reload

Then open the frontend in your browser.

Upload a supported cricket match video and start the LBW analysis.

Supported Video Formats
MP4
AVI
MOV
Example Workflow
1. Open Smart Umpiring System
2. Select LBW Review
3. Initialize the system
4. Upload match footage
5. Process the delivery
6. Detect the ball and stumps
7. Track the ball trajectory
8. Analyze pitching position
9. Analyze impact position
10. Predict stump interaction
11. Generate final decision
12. Display DRS-style review
Future Enhancements
No-Ball Detection
Run-Out Analysis
Multi-camera video support
Improved ball tracking
Real-time video analysis
Advanced trajectory prediction
Automated camera calibration
Player and bat detection
Edge detection
Bat-ball contact analysis
Cloud deployment
Real-time decision review
Mobile application support
Project Objective

The objective of this project is to develop a cost-effective AI-assisted cricket decision review system capable of analyzing match footage and providing objective decision support for LBW situations.

The system demonstrates how computer vision, object detection, video processing, and trajectory analysis can be integrated into a practical sports technology application.

Developers

Adithyan R | Abishek.R

AI Engineer | Full-Stack Developer

Interested in Artificial Intelligence, Computer Vision, Machine Learning, and Full-Stack Development.

License

This project is developed for educational, research, and demonstration purposes.
