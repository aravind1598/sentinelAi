# Sentinel AI - Security Intelligence Console

## Problem Statement
In restricted facilities such as gates, checkpoints, restricted corridors, storage areas and control rooms, traditional CCTV only records raw footage. Security staff must watch many screens manually, and every camera raises its own isolated alert with no link to what other cameras saw. Operators miss early warning signs, cannot see the full story of an incident, and lose time deciding whether an alert is real or a false alarm. This delays response in places where a few seconds matter.

## Description
Sentinel AI is a web-based security command center that turns fragmented camera events into one explainable incident story. It detects people and objects, scores the risk using context (object type, zone sensitivity, time, movement, repeated events), and correlates events across multiple cameras into a single incident timeline. A built-in Sentinel Copilot explains in plain language why an alert fired.

Every finding is shown as a potential detection, never a confirmed threat. A human operator must verify, acknowledge, escalate or dismiss each alert, and the system never arms, restrains or contacts authorities on its own. A real webcam or an IP CCTV camera (through a MediaMTX RTSP-to-HLS bridge) can be connected to any camera slot, where object detection runs live inside the browser. A one-click live simulation demonstrates the full flow from detection to resolution.

## Key Features
- Live monitoring grid of 15 cameras across 8 zones, with offline and alert states
- Real-time on-device object detection from a webcam or CCTV feed (TensorFlow.js with COCO-SSD), mapped to categories like Person, Bag, Vehicle and Potentially Dangerous Object
- Explainable risk scoring (0-100) with contributing factors such as object category, restricted-zone sensitivity, time of day and multi-camera confirmation
- Multi-camera correlation that builds one incident story from events across cameras
- Facility digital twin map showing zone status (normal, attention, alert)
- Incident Center with filters, verify / acknowledge / resolve / false-positive workflow and incident replay timeline
- Sentinel Copilot that explains alerts and keeps decisions with the human operator
- Role-based demo login (Operator, Supervisor, Administrator), privacy mode, audit log and analytics dashboard

## Technologies Used
- Frontend: HTML5, CSS3, JavaScript (single-file web application)
- AI / ML: TensorFlow.js, COCO-SSD (MobileNet v2) object detection model
- Streaming: hls.js for HLS video, MediaMTX bridge for RTSP CCTV cameras
- Browser APIs: WebRTC getUserMedia (webcam), Canvas, SVG
- Fonts: IBM Plex Sans and IBM Plex Mono (Google Fonts)

## Tools Used
- Visual Studio Code
- Git and GitHub
- Google Chrome (testing and debugging)
- MediaMTX (CCTV stream bridge)

## Team Members
| Name | Roll Number | Role |
|------|-------------|------|
| Harshini B M | 7376251CS209 | Team Leader |
| Aravindhan G | 7376252IT115 | Frontend development, UI design |
| Rithikprathaap N J | 7376252IT115 | AI object detection |
| Nitheesh S G | 737621CS332 | CCTV and camera integration, testing |
| Naveen T V | 7376251CS312 | Backend and system integration |
| Subha Sree P | 7376251EI153 | Documentation, research and testing |


## How to Run
1. Clone the repository:
   `git clone https://github.com/<username>/<repo-name>.git`
2. Open the project folder and start a local server, for example:
   `python -m http.server 8000`
3. Open `http://localhost:8000` in Chrome (webcam access needs localhost or HTTPS).
4. Click "Enter command center", pick a demo operator and sign in.
5. Click "Run live security simulation" to see the full demo, or open Live Monitoring, click a camera and choose "Use my webcam" for real detection.
6. Optional: for a CCTV camera, run MediaMTX and enter the camera IP and bridge host in the camera dialog.

Note: this is a hackathon prototype. Dashboard data and the simulation are mock data, and no video is uploaded or stored.
