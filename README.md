# 🔥 Fire & Smoke Detection System

An AI-powered real-time fire and smoke detection system utilizing YOLO-based machine learning models combined with classical motion detection and color tracking algorithms. The project features a full **FastAPI back-end** and an interactive **Streamlit front-end** dashboard.

## 🌟 Features
- **Live Camera Detection**: Detect fire/smoke directly using a webcam.
- **Video & Image Upload**: Process pre-recorded videos and images with bounding box tracking.
- **RESTful API**: Fast and scalable endpoints to interact with the application programmatically.
- **Configurable Alarm System**: Built-in alerting logic to trigger alerts when a fire threshold is met.

---

## 🚀 Deployment on Render
This project is configured to easily deploy both the frontend (Streamlit) and backend (FastAPI) to [Render](https://render.com/).

### Standard Deployment (Blueprint)
1. Fork or push this repository to your GitHub account.
2. Log in to Render.
3. Go to **Blueprints** and click **New Blueprint Instance**.
4. Connect to your repository.
5. Render will detect the `render.yaml` file and automatically configure **two Web Services**:
    - A FastAPI backend API service.
    - A Streamlit frontend dashboard.

---

## 🛠️ Local Installation & Development

### 1. Prerequisites
Ensure you have Python 3.9+ installed and `git`:
```bash
git clone https://github.com/YOUR_USERNAME/FIRE-DETECTION.git
cd FIRE-DETECTION
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Running the Applications Local

**Run the Streamlit Dashboard (Frontend)**:
```bash
streamlit run app.py
```

**Run the RESTful API (Backend)**:
```bash
uvicorn api:app --host 0.0.0.0 --port 8000
```

---

## 📁 Project Structure
- `app.py`: Streamlit frontend dashboard for interactive testing.
- `api.py`: FastAPI endpoints for integrations.
- `main.py`: Classical openCV-based local running script.
- `config.py`: Thresholds, sizes, and model configurations setup.
- `core/`: Core bounding boxes, preprocessing, and motion detection functions.
- `detection/`: Fire candidacy verification and YOLO ML inference.
- `logic/`: Decision engine bounding box evaluators.
- `output/`: Display managers and alarming functions.
- `render.yaml`: Infrastructure as Code (IaC) configuration for deploying on Render.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

## 📜 License
This project is licensed under the MIT License.
