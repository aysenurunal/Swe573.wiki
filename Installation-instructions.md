# Final Project Demo Submission – The Hive

This page contains all required links and information for the **Final Project Demo Deliverable** of SWE 573.

---

## 1. Pre-release Link (GitHub)

The complete source code of the project is available at the following GitHub repository:

https://github.com/aysenurunall/Swe573

The repository includes all source files, configuration, and documentation required to evaluate the project.

---

## 2. Demo Deliverable and Demo Credentials

### Demo Deliverable (Report)

The demo deliverable document, describing the demo environment and demo flow, is available at:

https://github.com/aysenurunall/Swe573/wiki/Final-Project-Demo-Deliverable

### Demo Credentials

The application can be accessed locally using the following demo account:

- **Username:** demo@thehive.local  
- **Password:** demo123  

Alternatively, evaluators may create a new account directly through the user interface.

---

## 3. Installation Instructions

The project is designed to run locally without any external deployment or cloud configuration.

### Prerequisites
- Python **3.11**
- Git
- pip
- A modern web browser

### Installation Steps

```bash
git clone https://github.com/aysenurunall/Swe573.git
cd Swe573
python3.11 -m venv .venv
source .venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
python app.py
