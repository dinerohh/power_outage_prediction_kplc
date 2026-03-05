# ⚡ Kenya Power Outage Prediction System

Machine Learning system to predict power outages in Kenya using historical data, weather patterns, and grid information.

## 🎯 Project Overview

- **Student:** Hope Williams
- **Institution:** JKUAT
- **Program:** BSc. Data Science and Analytics
- **Duration:** 3 months (Feb - Apr 2026)

## 📊 Features

- Predict power outages 1-24 hours in advance
- Estimate outage duration
- Forecast electricity load demand
- Web-based dashboard
- SMS alerts (optional)

## 🛠️ Tech Stack

- **Python 3.10**
- **Machine Learning:** XGBoost, Prophet, Scikit-learn
- **Data Sources:** EPRA, Kenya Power, OpenWeatherMap
- **Web Framework:** Flask
- **Deployment:** Render/Heroku

## 📁 Project Structure
```
├── data/               # Data storage
│   ├── raw/           # Raw data from sources
│   ├── processed/     # Cleaned data
│   └── external/      # External datasets
├── notebooks/         # Jupyter notebooks for exploration
├── src/               # Source code
│   ├── data_collection/   # Data scraping scripts
│   ├── preprocessing/     # Data cleaning
│   ├── models/           # ML models
│   └── utils/            # Helper functions
├── models/            # Trained model files
├── static/            # CSS, JS, images
├── templates/         # HTML templates
└── requirements.txt   # Python dependencies
```

## 🚀 Getting Started

1. Clone the repository
```bash
git clone https://github.com/YOUR-USERNAME/kenya-power-outage-prediction.git
cd kenya-power-outage-prediction
```

2. Create virtual environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies
```bash
pip install -r requirements.txt
```

4. Set up environment variables
```bash
cp .env.example .env
# Edit .env with your API keys
```

5. Run the application
```bash
python app.py
```

## 📈 Data Sources

- **EPRA:** Official electricity statistics
- **Kenya Power:** Social media announcements
- **OpenWeatherMap:** Weather data
- **Crowdsourced:** User reports

## 🤖 Models

- **Outage Prediction:** XGBoost Classifier
- **Duration Estimation:** XGBoost Regressor
- **Load Forecasting:** Facebook Prophet

## 📝 License

MIT License

## 🙏 Acknowledgments

- JKUAT Department of Data Science
- EPRA for public data
- Kenya Power
```

3. **Save**

---

#### **D. Create `__init__.py` files** (Make folders into Python packages)

For each folder in `src/`, create an empty `__init__.py`:

1. **Right-click** `src/data_collection/`
2. Select **New → Python File**
3. Name it: `__init__`
4. Leave it **empty**
5. **Repeat for:**
   - `src/preprocessing/`
   - `src/models/`
   - `src/utils/`

**Also create one in `src/` itself:**
- Right-click `src/` → New → Python File → Name: `__init__`

---

### **Step 6: Create Placeholder Files** (So folders appear in Git)

Git doesn't track empty folders, so let's add `.gitkeep` files:

**For each empty folder, create a `.gitkeep` file:**

1. Right-click folder (e.g., `data/raw/`)
2. Select **New → File**
3. Name it: `.gitkeep`
4. Leave it empty

**Do this for:**
- `data/raw/.gitkeep`
- `data/processed/.gitkeep`
- `data/external/.gitkeep`
- `models/.gitkeep`
- `static/.gitkeep`
- `templates/.gitkeep`
- `notebooks/.gitkeep`

---

### **Step 7: Commit and Push to GitHub** 🚀

Now let's save everything to GitHub:

1. **Ctrl+K** (or **Git → Commit**)
2. You'll see all your new files/folders on the left
3. **Check all the boxes** to select everything
4. **Commit message:** `Create project structure and setup files`
5. Click **"Commit and Push"**
6. Click **"Push"** in the dialog

---

### **Step 8: Verify on GitHub** ✅

1. Go to your GitHub repository in browser
2. Refresh the page
3. You should see your new folder structure! 🎉

---

## **🎯 FINAL STRUCTURE CHECKLIST**

After you're done, your PyCharm project panel should look like this:
```
✅ power_outage_prediction_kplc/
  ✅ data/
    ✅ external/
      ✅ .gitkeep
    ✅ processed/
      ✅ .gitkeep
    ✅ raw/
      ✅ .gitkeep
  ✅ models/
    ✅ .gitkeep
  ✅ notebooks/
    ✅ .gitkeep
  ✅ src/
    ✅ data_collection/
      ✅ __init__.py
    ✅ models/
      ✅ __init__.py
    ✅ preprocessing/
      ✅ __init__.py
    ✅ utils/
      ✅ __init__.py
    ✅ __init__.py
  ✅ static/
    ✅ .gitkeep
  ✅ templates/
    ✅ .gitkeep
  ✅ venv/  (grayed out in PyCharm)
  ✅ .env
  ✅ .gitignore
  ✅ README.md
  ✅ requirements.txt