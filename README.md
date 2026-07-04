# AchuK — Automated Photo Identification and Classification for Traffic Violations

AchuK is an end-to-end computer vision system that automatically analyzes traffic camera footage, detects road-user violations, reads vehicle number plates, scores the reliability of each detection, and generates tamper-evident evidence for automated traffic enforcement.

The system combines a **FastAPI-based inference backend**, multiple **YOLO models**, **OCR**, and a **React dashboard** to convert raw surveillance footage into court-ready challans while keeping officers involved only when necessary.


---


# Features

- 🚦 Automatic traffic violation detection
- 🚗 Vehicle and road-user detection
- 🪖 Helmet violation detection
- 💺 Seatbelt violation detection
- 👥 Triple riding detection
- 🔢 Automatic License Plate Recognition (ALPR)
- 🚫 Red light violation detection
- ⛔ Stop line crossing detection
- ↩️ Wrong-side driving detection
- 🅿️ Illegal parking detection
- 📊 Contextual Violation Confidence Scoring (CVCS)
- 📸 Tamper-evident evidence generation
- 🗺️ Violation hotspot visualization
- 📈 Analytics dashboard
- 🚓 Predictive patrol recommendation
- 🌙 Light and Dark mode dashboard
- ⚡ GPU accelerated inference

---

# Video Link: https://drive.google.com/file/d/1iCOaJqRXOTQ7YvDusdJ8MLccPqHts53k/view?usp=sharing

---

# Problem Statement

Traffic surveillance systems generate massive amounts of video every day. Reviewing every frame manually is:

- Time consuming
- Expensive
- Inconsistent
- Difficult to scale

As a result, many violations remain unprocessed and enforcement quality depends heavily on manual review.

AchuK automates the complete workflow:

1. Detect vehicles
2. Detect violations
3. Read number plates
4. Score confidence
5. Generate legal evidence
6. Route only uncertain cases for human review

This dramatically reduces officer workload while improving consistency and accuracy.

---

# System Architecture

<img width="6131" height="8192" alt="image" src="https://github.com/user-attachments/assets/daa1bec6-e6b3-4a8e-b0e0-e432be2c55ad" />

---

# Detection Pipeline

## 1. Image Preprocessing

Incoming frames are enhanced before inference to improve detection quality under difficult conditions.

Techniques include:

- Contrast Limited Adaptive Histogram Equalization (CLAHE)
- Shadow reduction
- Glare removal
- Rain streak suppression
- Motion blur handling

This stabilizes detection during:

- Night
- Rain
- Poor lighting
- Low-quality surveillance footage

---

## 2. Vehicle & Road User Detection

A general object detector identifies:

- Cars
- Bikes
- Trucks
- Buses
- Auto rickshaws
- Riders
- Pedestrians

These detections provide context for downstream rule-based checks.

---

## 3. Violation Detection

AchuK uses multiple specialized YOLO models.

### Helmet Detection

Detects riders without helmets.

---

### Seatbelt Detection

Detects drivers not wearing seatbelts.

---

### Triple Riding Detection

Detects motorcycles carrying more than two riders.

---

### Number Plate Detection

Detects and crops vehicle license plates.

---

### Rule-Based Video Violations

Certain violations require temporal context rather than a single frame.

These include:

- Red light jumping
- Stop line crossing
- Wrong-side driving
- Illegal parking

A calibrated rule engine evaluates these using:

- Motion history
- Signal state
- Vehicle trajectory

---

# License Plate Recognition

Detected plates are:

1. Cropped
2. Upscaled
3. Enhanced
4. Sent to OCR

Even when OCR confidence is low, the cropped plate image is preserved as legal evidence so officers can verify it manually.

This creates an automatic-with-human-fallback workflow similar to real-world traffic enforcement.

---

# Contextual Violation Confidence Scoring (CVCS)

CVCS is the core innovation of AchuK.

Instead of relying solely on model confidence, it combines multiple contextual factors into a single trust score.

Factors include:

- Detection confidence
- Lighting conditions
- Image resolution
- Motion blur
- Camera reliability history

The final score determines the workflow.

| Confidence | Action |
|------------|--------|
| High | Automatically issue challan |
| Medium | Send to officer review |
| Low | Discard detection |

This significantly reduces false positives while ensuring officers review only the most uncertain cases.

---

# Evidence Generation

Every confirmed violation generates:

- Annotated evidence frame
- License plate snapshot
- Structured metadata
- Timestamp
- Violation details
- SHA-256 cryptographic hash

The original evidence cannot be modified without changing the hash, making it tamper-evident and legally defensible.

Officer actions are stored separately while preserving the original evidence.

---

# Operations Dashboard

The React dashboard provides the operational interface for traffic officers.

## Live Camera Wall

- Multiple live camera feeds
- Real-time detections
- Promote any feed to full frame-rate

---

## Review Queue

Displays only borderline detections.

Each case includes:

- Annotated frame
- Plate snapshot
- CVCS explanation
- Confidence breakdown

Available actions:

- Approve
- Reject
- Escalate

---

## Analytics

Provides insights including:

- Violation trends
- Hour-wise statistics
- Zone-wise intensity
- Camera performance
- False positive rates
- Officer decisions

---

## Predictive Patrol Intelligence

Forecasts where future violations are likely to occur.

Recommends:

- Patrol zones
- Number of officers
- Resource allocation

---

## Interactive Map

Displays:

- Violation hotspots
- Camera locations
- Geographic analytics

Powered by **Mappls (MapMyIndia)**.

---

# Performance

The inference pipeline supports:

- GPU acceleration
- Half precision inference (FP16)
- Concurrent processing
- Real-time camera streams

A focused camera feed runs at full frame-rate while additional feeds continue processing simultaneously.

---

# Evaluation Metrics

Detection models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- mAP

The CVCS layer is evaluated using:

- Auto issue rate
- False positive rate
- Review throughput

---

# Technology Stack

## Backend

- Python
- FastAPI
- PyTorch
- OpenCV
- Ultralytics YOLO
- OCR

---

## Frontend

- React
- Vite
- JavaScript
- CSS

---

## Mapping

- Mappls (MapMyIndia)

---

## Evidence Store

- Structured records
- SHA-256 cryptographic hashing

---

# Running the Project

## Prerequisites

Install the following:

- Python 3.12
- uv (Python package manager)
- Node.js 18+
- npm

Optional:

- NVIDIA GPU for accelerated inference

---

## Step 1 — Add Model Weights

Extract the trained models into:

```
backend/models/
```

Expected files:

```
helmet.pt
yolov8_seatbelt.pt
triple_riding.pt
yolov8_plate.pt
```

---

## Step 2 — Add Demo Videos

Place traffic videos inside:

```
backend/trafficVideo/
```

---

## Step 3 — Configure Maps (Optional)

Backend

Create:

```
backend/.env
```

Add:

```env
MAPMYINDIA_API_KEY=YOUR_KEY
```

Frontend

Create:

```
frontend/.env
```

Add:

```env
VITE_MAPPLS_KEY=YOUR_KEY
```

The application runs normally without these keys. Only the map view requires them.

---

## Step 4 — Start Backend

```bash
cd backend

uv sync

uv run uvicorn app.main:app --reload
```

Backend API:

```
http://127.0.0.1:8000
```

Swagger Docs:

```
http://127.0.0.1:8000/docs
```

---

## Step 5 — Start Frontend

```bash
cd frontend

npm install

npm run dev
```

Open:

```
http://localhost:5173
```

---

## Step 6 — Load Demo Data (Optional)

Populate analytics with sample data.

```bash
cd backend

uv run python scripts/seed_demo.py
```

---

# Using the Application

## Live Detection

Navigate to:

```
Dashboard → Cameras
```

Click:

```
Start Feeds
```

All configured camera streams begin processing.

Selecting a camera promotes it to full frame-rate.

---

## Image Detection API

Use:

```
POST /api/violations/detect
```

Upload a single traffic image.

---

## Video Detection API

Use:

```
POST /api/violations/detect-video
```

Upload an MP4 video for analysis.

---

## Review Queue

Open:

```
Dashboard → Review Queue
```

Borderline cases include:

- Detection image
- Plate snapshot
- Confidence score
- CVCS explanation

Officers can:

- Approve
- Reject
- Escalate

---

## Analytics

Explore:

- Violation trends
- Patrol recommendations
- Camera statistics
- Hotspots
- Historical records

---

# Scalability

AchuK is designed using a modular architecture.

Characteristics include:

- Stateless inference services
- Horizontal scaling
- Independent detection modules
- GPU/CPU support
- Concurrent camera processing

The architecture can be deployed across multiple camera nodes while maintaining centralized monitoring.

---

# Impact

AchuK transforms traditional traffic monitoring into an intelligent, scalable enforcement platform.

Key benefits include:

- Reduced manual review
- Consistent enforcement
- Explainable AI decisions
- Tamper-evident legal evidence
- Improved officer productivity
- Better deployment planning
- Fairer automated traffic enforcement
```
