# MaskMe 🛡️

**Adversarial Identity-Cloaking & Image Privacy Protection Platform**

MaskMe is a full-stack web application that protects personal photos from unauthorized facial recognition, deepfake harvesting, and automated AI scraping. By injecting imperceptible pixel-level adversarial perturbations into uploaded images, MaskMe disrupts deep vision feature extractors while preserving visual fidelity to the human eye.

---

## ✨ Key Features
- **Adversarial Cloaking Engine:** Applies **FGSM** (Fast Gradient Sign Method) and **PGD** (Projected Gradient Descent) perturbations against deep convolutional feature extractors (such as ResNet50) to prevent unauthorized biometric matching.
- **Adjustable Protection Intensity:** Allows users to control the trade-off between visual imperceptibility ($\epsilon$ budget) and adversarial robustness.
- **Side-by-Side Visual Comparison:** Interactive preview comparing the original upload against the cloaked output before downloading.
- **Asynchronous Inference Pipeline:** FastAPI backend built for responsive image transformation and instant download delivery.

---

## 🏗️ Project Architecture

```text
MaskMe/
├── backend/                  # FastAPI + PyTorch adversarial inference service
│   ├── app/
│   │   ├── main.py           # API entry point & CORS configuration
│   │   ├── attacks/          # FGSM & PGD perturbation implementations
│   │   └── models/           # Pretrained vision model loaders
│   └── requirements.txt
├── frontend/                 # React + Vite + Tailwind CSS client
│   ├── src/
│   │   ├── components/       # Image uploader, slider controls, comparison view
│   │   └── App.jsx
│   └── package.json
└── README.md
```
*(Adjust folder or file names above if your local directories are named slightly differently, such as `server/` or `client/`.)*

---

## 🛠️ Tech Stack
- **Frontend:** React, Vite, Tailwind CSS
- **Backend:** Python, FastAPI, Uvicorn, Pillow, NumPy
- **Machine Learning:** PyTorch, Torchvision (ResNet50)
- **Database:** MongoDB

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- Node.js 18+ and npm
- MongoDB (local instance or MongoDB Atlas connection string)

### 1. Clone the Repository
```bash
git clone [https://github.com/aarchibhabhor-5/MaskMe.git](https://github.com/aarchibhabhor-5/MaskMe.git)
cd MaskMe
```

### 2. Backend Setup
```bash
cd backend
python -m venv venv

# Activate virtual environment (Windows)
venv\Scripts\activate
# Activate virtual environment (macOS/Linux)
# source venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```
The API will run locally at `http://127.0.0.1:8000` (interactive API docs available at `http://127.0.0.1:8000/docs`).

### 3. Frontend Setup
Open a new terminal window:
```bash
cd frontend
npm install
npm run dev
```
The web interface will run locally at `http://localhost:5173`.

---

## ⚙️ Environment Variables
If your project uses environment variables, create a `.env` file in the appropriate directory (and ensure `.env` is listed in `.gitignore`):

**`backend/.env`**
```env
MONGO_URI=mongodb://localhost:27017/maskme
ALLOWED_ORIGINS=http://localhost:5173
```

**`frontend/.env`**
```env
VITE_API_BASE_URL=[http://127.0.0.1:8000](http://127.0.0.1:8000)
```

---

## 📌 Use Cases
- **Social Media Privacy:** Cloaking profile pictures and personal photos before public posting.
- **Anti-Scraping Defense:** Protecting portraits and creative work against unlicensed AI dataset harvesting.
- **Biometric Security:** Preventing unauthorized facial recognition indexing across public web platforms.

---

## 👥 Authors
- **Aarchi Bhabhor** — [@aarchibhabhor-5](https://github.com/aarchibhabhor-5)
- **Tanya Singh**

---

## ⚠️ Disclaimer
MaskMe is an educational and research-focused privacy tool demonstrating adversarial machine learning defenses. Effectiveness varies across downstream recognition architectures, image compression pipelines, and social media resizing algorithms.
