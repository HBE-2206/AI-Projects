# Hazem Elshafey — AI & Engineering Projects Portfolio

A unified portfolio of practical work across Machine Learning, Deep Learning, Computer Vision, Robotics & Embedded AI, Data Science, and Automation.

**Primary focus:** AI & Computer Vision Engineering  
**Supporting focus:** Robotics & Embedded AI

Projects are grouped by technical discipline. Standalone repositories are connected as Git submodules where applicable, while portfolio-native projects live directly in this repository.

## Portfolio Structure

| Folder | Area | Contents |
|---|---|---|
| [01_Machine_Learning](./01_Machine_Learning/) | Machine Learning | 20 numbered ML projects, predictive modeling and data preprocessing |
| [02_Deep_Learning](./02_Deep_Learning/) | Deep Learning | Neural networks and NLP |
| [03_Computer_Vision](./03_Computer_Vision/) | Computer Vision | Object detection, image processing and camera applications |
| [04_Robotics_Embedded_AI](./04_Robotics_Embedded_AI/) | Robotics & Embedded AI | ESP32, control systems and robotics software |
| [05_Data_Science_Analytics](./05_Data_Science_Analytics/) | Data Science & Analytics | Dashboards and analytical projects |
| [06_Learning_Resources](./06_Learning_Resources/) | Learning Resources | Technical notes, tutorials and exercises |
| [07_Automation](./07_Automation/) | Automation | Reserved for published workflow-automation projects |

## 01 — Machine Learning

### Numbered project collection

**[Machine Learning Projects — 20 Projects](./01_Machine_Learning/Projects/)**

The collection contains 20 independently organized projects, numbered from `01` to `20`. See its [project index](./01_Machine_Learning/Projects/README.md) for the full list.

### Other Machine Learning repositories

- [Predictive Maintenance System](./01_Machine_Learning/Predictive-Maintenance-System/) — manufacturing predictive-maintenance project.
- [Titanic Survival Prediction](./01_Machine_Learning/Titanic-Survival-Prediction/) — passenger survival classification.
- [Flyrank ML Internship](./01_Machine_Learning/Flyrank-ML-Internship/) — applied ML and data workflow.
- [Data Cleaning, Preprocessing & Feature Engineering](./01-data-cleaning-preprocessing-feature-engineering/) — additional preprocessing notebooks and datasets.
- [Rock vs. Mine Prediction](./02-rock-vs-mine-prediction/) — legacy standalone copy of a sonar-based classification exercise.

## 02 — Deep Learning

- [Sentiment Analysis — BiLSTM](./02_Deep_Learning/Sentiment-Analysis-BiLSTM/) — IMDb sentiment analysis.

## 03 — Computer Vision

- [Fish Detection — YOLOv5](./03_Computer_Vision/Fish-Detection-YOLOv5/) — fish detection project.
- [Shisha AR Filter](./03_Computer_Vision/Shisha-AR-Filter/) — computer-vision / augmented-reality experiment.
- [Camera GUI](./03_Computer_Vision/Camera-GUI/) — camera interface project.

## 04 — Robotics & Embedded AI

- [ESP32 Thruster Control](./04_Robotics_Embedded_AI/ESP32-Thruster-Control/) — thruster control and safety-oriented documentation.
- [OIROV Software Training](./04_Robotics_Embedded_AI/OIROV-Software-Training/) — embedded/software training materials.

## 05 — Data Science & Analytics

- [AI Learning Dashboard](./05_Data_Science_Analytics/AI-Learning-Dashboard/) — dashboard for tracking AI learning progress.

## 06 — Learning Resources

- [Python for AI](./06_Learning_Resources/Python-for-AI/) — Python notes, notebooks and exercises.

## 07 — Automation

This section is reserved for n8n and workflow-automation projects when they are ready to publish.

## Clone the Complete Portfolio

```bash
git clone --recurse-submodules https://github.com/HBE-2206/AI-Projects.git
cd AI-Projects
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

To update linked project repositories:

```bash
git submodule update --remote --merge
```

## Repository Conventions

- Use numbered top-level folders with the format `NN_Category_Name`.
- Use descriptive PascalCase or kebab-case project folder names consistently within each category.
- Keep each project's `README.md` and `requirements.txt` at its project root.
- Store notebooks, datasets, reports and presentation files in clearly named subfolders when a project contains multiple artifact types.
- Large model weights and generated outputs should be excluded unless they are essential to reproduce the project.

## About

**Hazem Elshafey**  
AI & Computer Vision | Robotics & Embedded AI

- GitHub: https://github.com/HBE-2206
- LinkedIn: https://www.linkedin.com/in/hazem-el-shafey-b56405331
