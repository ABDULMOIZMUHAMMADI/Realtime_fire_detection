# 🔥 Fire & Smoke Detection System

An AI-powered real-time fire and smoke detection system utilizing YOLO-based machine learning models combined with classical motion detection and color tracking algorithms. The project features a full **FastAPI back-end** and an interactive **Streamlit front-end** dashboard.

## 🌟 Features
- **Live Camera Detection**: Detect fire/smoke directly using a webcam.
- **Video & Image Upload**: Process pre-recorded videos and images with bounding box tracking.
- **RESTful API**: Fast and scalable endpoints to interact with the application programmatically.
- **Configurable Alarm System**: Built-in alerting logic to trigger alerts when a fire threshold is met.

---

## 🚀 Deployment on Railway
This project is configured to easily deploy both the frontend (Streamlit) and backend (FastAPI) to [Railway](https://railway.app/).

1. Fork or push this repository to your GitHub account.
2. Log in to [Railway](https://railway.app/) and create a **New Project**.
3. Select **Deploy from GitHub repo** and choose your repository.
4. Since this repository contains both a frontend and backend, you will create **two services** pointing to the same repository in your Railway project.
    
    **For the Frontend (Streamlit) Service:**
    - Go to the service **Settings** -> **Deploy**.
    - Scroll down to **Start Command** and set it to:
      `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`

    **For the Backend API (FastAPI) Service:**
    - Inside your Railway project, click **New** -> **GitHub Repo** and choose the same repository again.
    - Go to this new service's **Settings** -> **Deploy**.
    - Set the **Start Command** to:
      `uvicorn api:app --host 0.0.0.0 --port $PORT`

5. Railway will automatically build and deploy both services. Generate a public domain in the **Networking** tab for each service to access them!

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
