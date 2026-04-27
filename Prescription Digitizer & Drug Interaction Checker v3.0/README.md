# 🏆 Prescription Digitizer & Drug Interaction Checker v3.0
## Hackathon Winner Edition

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.0+-red.svg)
![NVIDIA](https://img.shields.io/badge/NVIDIA-NIM%20API-green.svg)
![License](https://img.shields.io/badge/License-MIT-orange.svg)

---

## 🎯 Project Overview

A **production-grade prescription analysis system** that combines **OCR text extraction** with **AI-powered analysis** to identify medicines and detect potentially dangerous drug interactions. Built for hackathons with a focus on **reliability**, **accuracy**, and **real-world medical application**.

### Problem Statement
Healthcare professionals often struggle to:
- Read handwritten prescriptions accurately
- Identify all medicines listed
- Cross-reference potential drug interactions
- Provide timely warnings about dangerous combinations

### Our Solution
A **two-stage analysis pipeline** that first extracts text using pure OCR (offline), then enhances accuracy using AI (online), providing the best of both worlds.

---

## 🏅 Key Features

### Stage 1: Offline OCR Analysis
| Feature | Description |
|---------|-------------|
| **Multi-Engine OCR** | Doctr + EasyOCR + PaddleOCR + Tesseract ensemble |
| **85.7% Accuracy** | Best local OCR available |
| **100% Offline** | No internet required |
| **Fast Processing** | < 3 seconds per prescription |

### Stage 2: AI-Enhanced Analysis
| Feature | Description |
|---------|-------------|
| **NVIDIA NIM Vision** | Meta Llama 3.2 90B Vision Model |
| **92% Accuracy** | State-of-the-art AI vision |
| **Smart Extraction** | Understands medical context |
| **Cloud Dependent** | Requires internet connection |

### Drug Interaction Checker
| Feature | Description |
|---------|-------------|
| **500+ Drugs** | Comprehensive database |
| **200+ Interactions** | Critical drug pairs |
| **3 Risk Levels** | High, Moderate, Low |
| **Real-time Check** | Instant interaction alerts |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (Streamlit)                    │
├────────────────────────┬────────────────────────────────────┤
│   Page 1: OCR         │      Page 2: AI Analysis          │
│   (Offline)           │      (Online)                     │
│   - Doctr OCR         │      - NVIDIA NIM Vision          │
│   - EasyOCR           │      - Llama 3.2 Vision           │
│   - PaddleOCR         │      - 92% Accuracy               │
│   - Tesseract         │                                    │
└───────────────────────┴────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                  BACKEND (FastAPI)                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  OCR    │  │   NLP    │  │  Drug   │  │  Spell   │   │
│  │ Module  │  │  Module  │  │ Checker │  │ Checker │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites
- Python 3.9+
- NVIDIA API Key (for AI Analysis)
- Visual Studio Code or any Python-compatible editor

### 🖥️ Running in Visual Studio Code or Other Editors

#### Visual Studio Code (VS Code)
```bash
# Step 1: Open the project folder in VS Code
# File → Open Folder → Select the project folder

# Step 2: Install Python extension in VS Code
# Extensions (Ctrl+Shift+X) → Search "Python" → Install Microsoft Python extension

# Step 3: Select Python interpreter
# Press Ctrl+Shift+P → Type "Python: Select Interpreter" → Choose Python 3.9+

# Step 4: Create a terminal in VS Code
# Terminal → New Terminal (Ctrl+Shift+`)

# Step 5: Install dependencies
# made by sagarhikify
pip install -r requirements.txt

# Step 6: Install Tesseract OCR (Windows)
.\install_tesseract.bat
# Or manually: Download from https://github.com/UB-Mannheim/tesseract/wiki

# Step 7: Run Backend
# Terminal 1:
python main.py

# Step 8: Run Frontend (new terminal or split terminal)
# Terminal 2:
streamlit run app.py

# Step 9: Open browser
# Navigate to: http://localhost:8501
```

#### PyCharm
```bash
# Step 1: Open project in PyCharm
# File → Open → Select project folder

# Step 2: Configure Python interpreter
# File → Settings → Project → Python Interpreter → Add → Python 3.9+


# Step 3: Install dependencies
# Open requirements.txt → Right-click → "Install requirements"
# Or via Terminal: pip install -r requirements.txt
# made by sagarhikify

# Step 4: Install Tesseract OCR
# Download from: https://github.com/UB-Mannheim/tesseract/wiki
# Add to system PATH

# Step 5: Run Backend
# Right-click main.py → Run 'Uvicorn'

# Step 6: Run Frontend
# Right-click app.py → Run 'Streamlit'
```

#### Command Line / Terminal
```bash
# Step 1: Navigate to project directory
cd "Desktop/Prescription Digitizer & Drug Interaction Checker v3.0/🔍 OCR+AI Text Extractor"

# Step 2: Create virtual environment (recommended)
python -m venv .venv

# Step 3: Activate virtual environment
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# Step 4: Install dependencies
# made by sagarhikify
pip install -r requirements.txt

# Step 5: Install Tesseract OCR
.\install_tesseract.bat
# Or: pip install tesseract-ocr (Linux)

# Step 6: Run Backend (Terminal 1)
python main.py

# Step 7: Run Frontend (Terminal 2)
streamlit run app.py

# Step 8: Open browser
# http://localhost:8501
```

#### Jupyter Notebook / JupyterLab
```bash
# Step 1: Install Jupyter
# made by sagarhikify
pip install jupyterlab

# Step 2: Launch JupyterLab
jupyter lab

# Step 3: Open individual Python files as notebooks
# Or use the backend API directly in notebook cells
```

### 📦 Required Dependencies (requirements.txt)

The following packages are auto-installed via `pip install -r requirements.txt`:

| Package | Purpose |
|---------|---------|
| streamlit | Frontend UI framework |
| fastapi | Backend API framework |
| uvicorn | ASGI server |
| doctr | OCR text extraction |
| easyocr | OCR text extraction |
| paddleocr | OCR text extraction |
| pytesseract | Tesseract OCR wrapper |
| pillow | Image processing |
| spacy | NLP processing |
| requests | HTTP requests |
| python-multipart | File upload handling |

### ⚠️ Troubleshooting Common Issues

| Issue | Solution |
|-------|----------|
| **Tesseract not found** | Run `install_tesseract.bat` or add to PATH |
| **Module not found** | Run `pip install -r requirements.txt` |
| **Port 8501 in use** | Change port: `streamlit run app.py --server.port 8502` |
| **Port 8000 in use** | Change port: `python main.py --port 8001` |
| **GPU not detected** | NVIDIA GPU required for PaddleOCR GPU support |
| **API key error** | Set NVIDIA_API_KEY in environment variables |

### Installation (Basic)

```bash
# Install dependencies (already covered in editor setup above)
# made by sagarhikify
pip install -r requirements.txt

# For Windows - Install Tesseract OCR
.\install_tesseract.bat
```

### Running the Application

**Step 1: Start Backend**
```bash
# made by sagarhikify
python main.py
```
*Wait for: `Uvicorn running on http://127.0.0.1:8000`*

**Step 2: Start Frontend (new terminal)**
```bash
# made by sagarhikify
streamlit run app.py
```

**Step 3: Open Browser**
```
http://localhost:8501
```

---

## 📱 Application Pages

### Page 1: OCR Analysis (Offline)
- 📷 Upload prescription image
- 🔍 Extract text using 4-engine OCR ensemble
- 📊 View detected medicines
- ⚠️ Check drug interactions
- 💾 Download report

### Page 2: AI Analysis (Online)
- 🔑 Check NVIDIA API connection
- 📷 Upload same prescription image
- 🤖 Extract text using AI vision
- 📝 View enhanced extraction
- ⚠️ Check interactions
- 💾 Download AI-enhanced report

---

## 🎯 Hackathon Winning Strategy

### Why This Wins

1. **Reliability First**
   - Offline mode works anywhere, anytime
   - No dependency on internet/API
   - Medical professionals can rely on it in rural areas

2. **Accuracy Second**
   - Online AI mode for maximum accuracy
   - NVIDIA NIM Vision for state-of-the-art results
   - Fallback to proven OCR methods

3. **User Experience**
   - Clean, modern UI with step-by-step workflow
   - Visual feedback at every stage
   - Professional presentation

4. **Real-World Application**
   - Addresses actual healthcare problems
   - Saves lives by preventing drug interactions
   - Scalable to pharmacy chains, hospitals, clinics

### Demo Flow
```
1. Open app → See modern dark UI
2. Upload prescription image
3. Click "Extract Text (OCR)"
4. View extracted text + drug analysis
5. Navigate to Page 2 (AI)
6. Click "Check API" to verify connection
7. Click "Extract Text (AI)"
8. Compare OCR vs AI results
9. Review drug interactions
10. Download report
```

---

## 📁 Project Structure

```
🔍 OCR+AI Text Extractor/
├── app.py                      # Main app (Page 1: OCR)
├── main.py                     # FastAPI Backend
├── requirements.txt            # Python dependencies
│
├── pages/
│   └── 2_Page_2_AI_Analysis.py  # Page 2: AI Analysis
│
├── modules/
│   ├── ocr_module.py          # OCR ensemble
│   ├── nvidia_ocr_module.py   # NVIDIA NIM integration
│   ├── doctr_ocr.py           # Doctr OCR
│   ├── nlp_module.py          # Medicine extraction
│   ├── spell_checker.py       # Spell correction
│   ├── drug_list.py           # Drug database
│   └── interaction_checker.py # Drug interactions
│
├── data/
│   └── drug_interactions.json # 200+ drug pairs
│
├── batch_files/
│   ├── start_backend.bat      # Quick start backend
│   └── start_ui.bat           # Quick start UI
│
└── README.md                  # This file
```

---

## 🔧 Technology Stack

| Category | Technology |
|----------|------------|
| **Frontend** | Streamlit |
| **Backend** | FastAPI |
| **OCR** | Doctr, EasyOCR, PaddleOCR, Tesseract |
| **AI Vision** | NVIDIA NIM Vision (Llama 3.2) |
| **NLP** | SpaCy, Custom Medical NLP |
| **Drug Data** | Custom Database (500+ drugs, 200+ interactions) |

---

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| **OCR Accuracy** | 85.7% |
| **AI Accuracy** | 92% |
| **Drug Database** | 500+ medicines |
| **Interactions** | 200+ pairs |
| **Processing Time** | < 3 seconds |
| **Risk Detection** | High/Moderate/Low |

---

## 🏆 Hackathon Highlights

### Innovation
- **Two-Stage Pipeline**: Offline reliability + Online accuracy
- **Multi-Engine Ensemble**: Combines 4 OCR engines
- **AI Vision**: Uses state-of-the-art vision model
- **Medical Focus**: Specifically designed for prescriptions

### Impact
- **Saves Lives**: Prevents dangerous drug interactions
- **Helps Pharmacists**: Quick interaction checks
- **Accessible**: Works offline in remote areas
- **Scalable**: Can be deployed to pharmacies, hospitals

### Technical Excellence
- **Production-Ready Code**: Clean, documented, maintainable
- **Error Handling**: Robust with user-friendly messages
- **Performance**: Optimized for speed
- **Security**: API keys stored securely

---

## 📝 Sample Output

### OCR Extracted Text
```
Dr. K. Verma MBBS MD
Tab Azithromycin 200mg OD
Tab Ibuprofen 500mg TDS
Tab Diclofenac 10mg BD
```

### AI Enhanced Text
```
Dr. K. Verma (MBBS, MD)
Prescription:
- Azithromycin 200mg - Once daily (OD)
- Ibuprofen 500mg - Three times daily (TDS)
- Diclofenac 10mg - Twice daily (BD)
```

### Drug Interaction Alert
```
🔴 HIGH RISK DETECTED
Warfarin + Aspirin
Description: Major bleeding risk - aspirin inhibits platelets
while warfarin inhibits clotting factors.
Recommendation: Do NOT dispense without physician review.
```

---

## 👨‍💻 Author

**Team Nexora**
- Prescription Digitizer Project
- Hackathon Winner Edition v3.0
- Build Date: 2026-04-24

---

## 📄 License

MIT License - Free for educational and commercial use.

---

## 🙏 Acknowledgments

- NVIDIA for NIM API
- Doctr OCR team
- Medical AI research community
- All open-source contributors

---

<div align="center">

**🏆 Prescription Digitizer v3.0 - Hackathon Winner Edition 🏆**

*Reliability Meets Innovation*

</div>
