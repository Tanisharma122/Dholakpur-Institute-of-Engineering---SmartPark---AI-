# SmartPark AI — Dholakpur Institute of Engineering

**Zero-Hardware Campus Parking Intelligence, Computer Vision Pipeline & 3D Mobility Platform**  
Built for the **AWS ShipIt Challenge × Techfest, IIT Bombay (2026–27)**.

---

## Platform Showcase

### 1. 3D Campus Overview & Arrival Experience (`frontend/index.html`)
![3D Campus Landing Page](docs/01_landing.png)
*Apple-style 3D campus digital-twin landing page for Dholakpur Institute of Engineering with direct access to live slot booking and the Guard/Admin portal.*

### 2. Interactive 3D Booking & Permit-Aware Navigation (`frontend/book.html`)
![3D Booking System](docs/02_booking.png)
*Live 59-bay 3D lot map with Student, Faculty/EV, and Visitor permit rules, clickable University Building & Entry Gate landmarks, turn-by-turn drive preview, and a 10-minute arrival hold countdown.*

### 3. Guard & Admin Security Gate + YOLOv11 Live Detection (`frontend/admin.html`)
| Security & Admin Login Gate (`tanisharma`) | YOLOv11 Live Car & Bike Detection (`CAM-04`) |
| :---: | :---: |
| ![Guard & Admin Login](docs/03_guard.png) | ![YOLOv11 Live Detection](backend/cam04_dholakpur/test_detection_frame45.jpg) |

*Password-protected Guard & Admin Console featuring live-synced YOLOv11 detection playback, per-frame occupancy & bike counters, guard bay overrides, and a collapsible 2D top-down lot map.*

---

## Why SmartPark AI?
Students, faculty, and campus visitors lose **10–15 minutes** daily circling academic blocks looking for open parking bays—causing gate bottlenecks and wasted fuel. **SmartPark AI** solves this with **₹0 in new sensor hardware** by repurposing existing campus CCTV cameras into a real-time **AI vision + 3D digital-twin reservation platform**.

---

## AI / ML & Computer Vision Architecture

1. **Multi-Class Object Detection (`Ultralytics YOLOv11s`):**
   - Runs inference on `1024×548` campus CCTV frames (`backend/models/yolo11s.pt`) targeting **Cars (`class 2`)** and **Motorcycles/Bikes (`class 3`)** with `conf=0.20` and NMS `iou=0.65`.
2. **Oblique-Angle Ground-Plane Homography (`cv2.findHomography` + RANSAC):**
   - High-oblique CCTV cameras cause elevated vehicle roofs to lean visually over adjacent parking bays.
   - Using **12 ground-level painted-line intersections** (`calibration.json`), we compute the 3×3 perspective homography `H` (`pixel → ground metres`) with **`1.88 px` (`10.27 cm`) mean reprojection error**.
   - Instead of naive bounding-box centers, we project each vehicle's **lower ground-contact point (`0.62 × box height`)** and test containment against a **65% shrunk inner ROI (`roi_inner_m`)** via `cv2.pointPolygonTest`, eliminating oblique-lean false positives.
3. **Interactive 4-Dot Bay Calibration (`backend/box_marker.py`):**
   - Custom OpenCV GUI allowing security staff to mark or re-calibrate any camera view with 4 clicks per bay (`custom_bounding_boxes.json`).
4. **Directed A\* Campus Navigation (`graph.json`):**
   - Models the lot's counter-clockwise one-way traffic loop (`GATE_IN → East Aisle → North Aisle → West Aisle → South Aisle → GATE_OUT`), computing valid turn-by-turn routes and Euclidean walking distances to the **University Building** and **Central Entry Gate**.

---

## Platform Modules

### 1. User Portal (`frontend/index.html` & `frontend/book.html`)
- **3D Digital-Twin Intro (`index.html`):** Smooth scroll-choreographed Three.js + GSAP campus arrival showcase.
- **Interactive 3D Booking (`book.html`):**
  - **59 Color-Coded Bays:** `Free` (Emerald), `Occupied` (Crimson), `Reserved` (Amber/Yellow), and `Faculty / EV Only` (Violet, `A1–A4`).
  - **Role-Based Permit Rules:** Enforces `Student`, `Faculty`, and `Visitor` bay eligibility.
  - **Turn-by-Turn 3D Drive Preview:** Glowing route from the Main Entry Gate straight to the selected bay with an animated 3D car drive-in.
  - **10-Minute Arrival Hold:** Live countdown timer with **Extend (+10m)**, **Cancel**, and automatic no-show release.

### 2. Guard & Admin Console (`frontend/admin.html`)
- **Password-Protected Access:** Restricted behind the security gate (demo password: **`tanisharma`**).
- **Live Video & Detection Sync:** Switch between **Live CCTV (`video-2.mp4`)**, **YOLOv11 Detection Video (`test_detection_output.mp4`, H.264)**, and **Detection Snapshot**, with live top KPI counters (`Occupied`, `Free`, `Bikes Detected`) synced per frame via `frame_telemetry.json`.
- **Guard Override & 2D Lot Map:** Click any bay (`S1–S44`) to override/block it, or click **Open 2D Lot Map** for a rectified top-down view and nearest-bay lookup.

---

## AWS Free Tier Architecture

| Layer | AWS Service (Free Tier) | Role |
| :--- | :--- | :--- |
| **Frontend & Media Hosting** | **AWS Amplify / Amazon S3 + CloudFront** | Serves the 3D portal, Guard Console, and H.264 detection streams over HTTPS |
| **Serverless API** | **Amazon API Gateway + AWS Lambda** | Ingests live slot updates from `detect_and_export.py` and serves `/slots` & `/reserve` |
| **Database** | **Amazon DynamoDB** | Persists real-time bay occupancy, 10-minute hold expirations, and permit logs |
| **AI Insights** | **Amazon Bedrock (Claude 3 Haiku)** | Summarizes peak campus arrival hours and recommends optimal parking zones |

---

## Project Structure
```text
main-project/
├── backend/
│   ├── cam04_dholakpur/
│   │   ├── cam04_frame.jpg              # Reference CCTV frame (1024x548)
│   │   ├── video-2.mp4                  # Raw campus CCTV video
│   │   ├── custom_bounding_boxes.json   # 44 marked 4-dot bay polygons (S1-S44)
│   │   ├── calibration.json             # Homography H & reprojection QA
│   │   ├── slots.json                   # Calibrated 59-slot metadata
│   │   ├── graph.json                   # Directed one-way navigation graph
│   │   ├── test_detection_output.mp4    # H.264 YOLOv11 output video
│   │   ├── frame_telemetry.json         # Per-frame occupancy & bike counts
│   │   └── live_status.json             # Latest slot snapshot
│   ├── models/yolo11s.pt                # YOLOv11s model weights
│   ├── box_marker.py                    # 4-dot interactive bay marker GUI
│   ├── detect_and_export.py             # YOLOv11 processor + H.264 & JSON exporter
│   ├── live_runner.py                   # Live OpenCV detection window
│   └── requirements.txt
└── frontend/
    ├── index.html                       # 3D campus overview & landing page
    ├── book.html                        # 3D interactive booking & navigation
    ├── admin.html                       # Password-protected Guard & Admin Console
    ├── data_bundle.js                   # Offline-compatible map & graph bundle
    ├── slots.json
    └── graph.json
```

---

## Quick Start & AWS Deployment

### Run Locally
```bash
# 1. Start local web server from main-project/
cd main-project
python -m http.server 8080
# Open http://localhost:8080/frontend/index.html

# 2. (Optional) Re-mark bays or re-run YOLOv11 detection
cd backend
pip install -r requirements.txt
python box_marker.py
python detect_and_export.py
python live_runner.py
```

### Deploy to AWS (From GitHub via AWS Amplify)
1. Push `main-project/` to GitHub.
2. Open **AWS Console → AWS Amplify → Create new app → GitHub**.
3. Select this repository (`main` branch) and set the **app root directory** to `main-project`.
4. Click **Save and deploy** to publish on a live AWS HTTPS URL.

---

**Author:** Tanisha Sharma — Dholakpur Institute of Engineering  
**Challenge:** AWS ShipIt Challenge × Techfest, IIT Bombay (2026–27)
