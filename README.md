# Hazem Elshafey — AI & Engineering Projects Portfolio

A unified index of my projects across Machine Learning, Deep Learning, Computer Vision, Robotics & Embedded AI, Automation, and Data Science.

**Primary focus:** AI & Computer Vision Engineering  
**Supporting focus:** Robotics & Embedded AI

> This repository brings the projects together as a curated portfolio using Git submodules. Each project remains in its original repository, preserving its history, files, issues, and independent development.

## Portfolio Sections

### 01 — Machine Learning
- [19 Machine Learning Projects](./projects/) — classification, regression, clustering, NLP and recommendation exercises.
- [Predictive Maintenance System](./01_Machine_Learning/Predictive-Maintenance-System/) — manufacturing predictive-maintenance project.
- [Titanic Survival Prediction](./01_Machine_Learning/Titanic-Survival-Prediction/) — notebook, training scripts and app.
- [Flyrank ML Internship](./01_Machine_Learning/Flyrank-ML-Internship/) — applied ML/data workflow and research artifacts.

### 02 — Deep Learning
- [Sentiment Analysis — BiLSTM](./02_Deep_Learning/Sentiment-Analysis-BiLSTM/) — IMDb sentiment analysis project.

### 03 — Computer Vision
- [Fish Detection — YOLOv5](./03_Computer_Vision/Fish-Detection-YOLOv5/) — fish detection inference and notebook.
- [Shisha AR Filter](./03_Computer_Vision/Shisha-AR-Filter/) — computer-vision / augmented-reality filter experiment.
- [Camera GUI](./03_Computer_Vision/Camera-GUI/) — camera interface project.

### 04 — Robotics & Embedded AI
- [ESP32 Thruster Control](./04_Robotics_Embedded_AI/ESP32-Thruster-Control/) — control simulation and safety-oriented documentation. See its README for current implementation limits.
- [OIROV Software Training](./04_Robotics_Embedded_AI/OIROV-Software-Training/) — embedded/software training materials and robot exercises.

### 05 — Data Science & Analytics
- [AI Learning Dashboard](./05_Data_Science_Analytics/AI-Learning-Dashboard/) — dashboard application for tracking AI learning progress.

### 06 — Learning Resources
- [Python for AI](./06_Learning_Resources/Python-for-AI/) — Python learning notes, notebooks and exercises.

### 07 — Automation
No standalone automation project repository is linked in this portfolio yet. This section is reserved for n8n and workflow-automation projects as they are published.

## Existing Machine Learning Collection

The original 19-project collection and data-preprocessing work are retained in this repository:
- [Open the 19-project index](./projects/)
- [Data Cleaning, Preprocessing & Feature Engineering](./01-data-cleaning-preprocessing-feature-engineering/)
- [Standalone Rock vs. Mine Prediction](./02-rock-vs-mine-prediction/)

## Clone the Complete Portfolio

Clone this repository and all linked projects:

```bash
git clone --recurse-submodules https://github.com/HBE-2206/AI-Projects.git
cd AI-Projects
```

If you already cloned it without submodules:

```bash
git submodule update --init --recursive
```

To update all linked project repositories later:

```bash
git submodule update --remote --merge
```

## Important Notes
- Each submodule points to a specific commit. Updating a source repository does not silently change this portfolio; update the submodule pointer when you want to publish a newer version here.
- Each project has its own README and dependencies. Follow the instructions inside that project.
- Large datasets, model weights, and generated files may remain in their original repositories or be excluded according to their source repository configuration.
- Automation and Power BI projects should be added here when their dedicated repositories are ready; this index does not claim projects that are not currently present.

## About
**Hazem Elshafey**  
AI & Computer Vision | Robotics & Embedded AI

- GitHub: https://github.com/HBE-2206
- LinkedIn: https://www.linkedin.com/in/hazem-el-shafey-b56405331
