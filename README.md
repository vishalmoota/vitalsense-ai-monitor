# 🫀 VitalSense — Contactless Vital Signs Monitor

> **Real-time, contactless physiological monitoring using just a webcam.**  
> No wearables. No sensors. Just your face and a camera.

VitalSense is an AI-powered, contactless physiological monitoring platform that uses **Remote Photoplethysmography (rPPG)** to extract blood volume pulse signals from subtle skin color variations captured through a standard webcam.

The system detects and tracks faces, identifies registered users, and continuously analyzes physiological signals to calculate heart rate, heart rate variability, respiration rate, stress levels, fatigue risk, cognitive load, and other health-related indicators — all in real time.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 💓 **Heart Rate Monitoring** | Real-time heart rate estimation using FFT (Welch's periodogram), adaptive peak detection, and EMA smoothing. |
| 📊 **HRV Analysis** | Time-domain (RMSSD, SDNN, pNN50) and frequency-domain (LF/HF ratio using Lomb-Scargle) analysis. |
| 🌬️ **Respiration Rate** | Extracts breathing patterns through respiratory-induced intensity modulation of the rPPG signal. |
| 😰 **Stress Assessment** | Multi-factor stress estimation using HRV, heart rate, respiration, and eye-related metrics. |
| 😴 **Fatigue Detection** | Evaluates HRV depression, heart rate drift, PERCLOS, EAR, blink rate, and gaze stability. |
| 🧠 **Cognitive Load Estimation** | Estimates cognitive load using heart rate trends, HRV, blink suppression, gaze stability, and pupil dilation. |
| 😊 **Mood Detection** | Uses a 2D arousal-valence model to classify Happy, Calm, Stressed, Anxious, Fatigued, and Neutral states. |
| 👥 **Multi-Person Support** | Simultaneous face tracking and identification with individual physiological measurements. |
| 👁️ **Eye Analysis** | Monitors blink rate, PERCLOS, gaze stability, saccade rate, and Eye Aspect Ratio (EAR). |
| 🤖 **AI Health Suggestions** | Generates personalized health-related suggestions using Groq API and Llama 3.3 70B. |
| 📈 **Predictive Analytics** | Provides stress trend prediction, fatigue forecasting, and anomaly detection using Z-score analysis. |
| 🗄️ **Vitals History** | Stores individual physiological records in MongoDB and supports daily, weekly, and monthly analytics. |

---

## 🧬 How It Works

### Signal Processing Pipeline

VitalSense follows a multi-stage signal processing pipeline to extract physiological information from webcam frames.

```text
Webcam Frame
      ↓
Face Detection (MediaPipe)
      ↓
ROI Extraction (Forehead and Cheeks)
      ↓
Spatial RGB Averaging
      ↓
rPPG Signal Extraction
      ↓
POS + CHROM + GREEN Algorithms
      ↓
SNR-Weighted Signal Fusion
      ↓
Butterworth Bandpass Filtering
      ↓
Heart Rate Estimation (Welch FFT + Peak Detection)
      ↓
HRV Analysis + Derived Physiological Metrics
      ↓
WebSocket Communication
      ↓
Real-Time Monitoring Dashboard
```

### rPPG Algorithms

| Algorithm | Reference | Role |
|---|---|---|
| **POS** | Wang et al., IEEE Transactions on Biomedical Engineering, 2017 | Primary pulse extraction using projection orthogonal to the skin-tone vector. |
| **CHROM** | De Haan & Jeanne, IEEE Transactions on Biomedical Engineering, 2013 | Chrominance-based pulse signal extraction. |
| **GREEN** | Verkruysse et al., Optics Express, 2008 | Fallback pulse extraction using the green color channel. |

The final Blood Volume Pulse (BVP) signal is generated through **SNR-weighted fusion of POS and CHROM**, with automatic fallback to the GREEN channel when primary signal quality is insufficient.

Signal quality is continuously evaluated using spectral Signal-to-Noise Ratio (SNR).

---

## 🏗️ Tech Stack

### Backend
- **FastAPI** – Asynchronous REST API and WebSocket server.
- **MediaPipe Face Mesh** – 468-landmark facial detection and tracking.
- **NumPy & SciPy** – Numerical computation and advanced signal processing.
- **OpenCV** – Video frame decoding and image processing.
- **MongoDB & Motor** – Asynchronous database operations for user profiles and vitals history.
- **Groq API (Llama 3.3 70B)** – AI-powered health suggestions.
- **Uvicorn** – ASGI server.

### Frontend
- **React 19** – Component-based user interface.
- **Vite 8** – Frontend development and build tooling.
- **Framer Motion** – Smooth animations and transitions.
- **Recharts** – Interactive physiological data visualization.
- **Lucide React** – Icon library.
- **Tailwind CSS** – Utility-first styling.
- **React Router** – Client-side navigation.

### Database & Infrastructure
- **MongoDB** – User profiles and physiological data storage.
- **Docker & Docker Compose** – Containerization and application orchestration.
- **WebSockets** – Real-time communication between backend and frontend.

---

## 📂 Project Structure

```text
VitalSense/
│
├── backend/
│   ├── main.py
│   ├── camera_processor.py
│   ├── ippg_signal.py
│   ├── signal_processing.py
│   ├── hrv_analysis.py
│   ├── respiration_detection.py
│   ├── metrics_engine.py
│   ├── roi_extraction.py
│   ├── face_detection.py
│   ├── face_registration.py
│   ├── eye_analysis.py
│   ├── prediction_engine.py
│   ├── gemini_service.py
│   ├── database.py
│   ├── models.py
│   └── auth.py
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   └── Monitor.jsx
│   │   ├── components/
│   │   │   ├── CameraFeed.jsx
│   │   │   ├── VitalsPanel.jsx
│   │   │   ├── HealthAlerts.jsx
│   │   │   ├── Charts.jsx
│   │   │   ├── FaceBoxes.jsx
│   │   │   ├── HeatmapView.jsx
│   │   │   └── ...
│   │   └── index.css
│   └── package.json
│
├── docker-compose.yml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure the following dependencies are installed:

- Python 3.10 or higher
- Node.js 18 or higher
- MongoDB (local installation or MongoDB Atlas)
- Webcam
- Git

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd VitalSense
```

### 2. Start the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
python main.py
```

The backend API will be available at:

`http://localhost:8000`

### 3. Start the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will be available at:

`http://localhost:5173`

### 4. Launch VitalSense

1. Open `http://localhost:5173` in your browser.
2. Navigate to the monitoring dashboard.
3. Click **Start Monitoring**.
4. Allow webcam access.
5. Start viewing real-time physiological measurements.

---

## 📊 Metrics Reference

### Core Physiological Metrics

| Metric | Measurement Method | Reference Range |
|---|---|---|
| Heart Rate | Welch FFT + Peak Detection | 60–100 BPM |
| HRV (RMSSD) | Root Mean Square of Successive IBI Differences | 20–80 ms |
| HRV (SDNN) | Standard Deviation of IBI | 10–200 ms |
| pNN50 | Percentage of Successive IBI Differences Above 50 ms | 0–50% |
| LF/HF Ratio | Lomb-Scargle Periodogram | 0.5–2.0 |
| Respiration Rate | BVP Envelope Bandpass Filtering | 12–20 BPM |

*Reference ranges are indicative and vary depending on individual characteristics and measurement conditions.*

### Derived Physiological Metrics

| Metric | Parameters Considered | Output |
|---|---|---|
| Stress Score | LF/HF, RMSSD, HR, respiration, pNN50, and eye metrics | 0–100 |
| Fatigue Risk | RMSSD, SDNN, pNN50, PERCLOS, EAR, and blink rate | 0–100 |
| Cognitive Load | LF/HF, HRV, blink suppression, gaze stability, and pupil size | Low / Medium / High |
| Mood Detection | Arousal-valence model using HR, HRV, stress, and gaze | Happy / Calm / Neutral / Anxious / Stressed / Fatigued |

---

## 🔬 Accuracy & Validation

### Algorithm Validation
- rPPG algorithms implemented using established approaches from the rPPG-Toolbox.
- POS and CHROM have reported MAE values of approximately 2–5 BPM on certain benchmark datasets, including UBFC-rPPG and PURE.
- Dual-estimator cross-validation compares FFT-based and peak-detection-based heart rate estimates.

### Signal Quality Awareness
- Real-time spectral SNR calculation for POS and CHROM independently.
- Automatic fallback to the GREEN channel when primary signal quality decreases.
- Malik's criterion for IBI outlier rejection using a 20% deviation filter.
- Tarvainen detrending for reducing illumination-related signal drift.

### HRV Standard Compliance
- Time-domain metrics (RMSSD, SDNN, pNN50) follow established Task Force of ESC/NASPE recommendations.
- Frequency-domain analysis uses Lomb-Scargle periodograms to handle unevenly spaced IBIs.
- Physiological clamping helps prevent biologically implausible readings.

---

## 👨‍💻 Developer

**Vishal Moota**

Full Stack Developer | AI/ML Enthusiast

VitalSense was independently designed and developed by me, covering the application architecture, backend development, frontend implementation, physiological signal processing, database integration, and real-time monitoring experience.

---

## 📄 License

All rights reserved.

Copyright © 2026 Vishal Moota.

This project and its source code are independently developed and maintained by Vishal Moota.