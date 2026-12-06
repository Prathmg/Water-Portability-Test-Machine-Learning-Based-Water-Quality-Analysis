# 💧 Water Potability Test | Machine Learning-Based Water Quality Analysis

### Turning water quality measurements into meaningful predictions.

Water may look clean, but its physical and chemical properties tell a much deeper story. This project explores how Machine Learning can help analyze those properties and identify whether a water sample is classified as potable or non-potable.

Developed as part of the **VOIS For Tech – AICTE AI/ML Internship, Batch 2 (2026–2027)**, this project focuses on building, evaluating and comparing classification models using real-world-style water quality measurements.

---

## 🌊 The Idea Behind This Project

Water quality assessment involves several parameters that interact in different ways. Looking at individual measurements may not provide enough information to understand the overall pattern.

The goal of this project is to use a data-driven approach to study these measurements and develop a classification system that predicts water potability.

Rather than treating the prediction as a final safety decision, the project explores how Machine Learning can support preliminary water quality analysis.

## 🎯 Problem Statement

To develop a Machine Learning-based classification system that analyzes the physical and chemical characteristics of water and predicts its potability.

The system aims to distinguish between potable and non-potable water samples by learning patterns from historical water quality measurements.

## 🔬 What Does the Dataset Contain?

The dataset consists of **3,276 water samples** with nine input parameters and one target variable.

| Parameter | Description |
|---|---|
| pH | Indicates the acidity or alkalinity of water |
| Hardness | Represents water hardness |
| Solids | Total dissolved solids |
| Chloramines | Chloramine concentration |
| Sulfate | Sulfate concentration |
| Conductivity | Electrical conductivity of water |
| Organic Carbon | Organic carbon content |
| Trihalomethanes | Trihalomethane concentration |
| Turbidity | Indicates water cloudiness |
| Potability | Target classification |

**Target variable:**
- `0` – Non-potable
- `1` – Potable

## ⚙️ Project Workflow

The project follows a structured Machine Learning workflow, starting with raw measurements and ending with model-based predictions.

**01 — Data Understanding**

- Load the water quality dataset.
- Examine rows, columns and data types.
- Generate descriptive statistical summaries.

**02 — Data Quality Assessment**

- Identify missing measurements.
- Detect duplicate records.
- Examine the distribution of potable and non-potable samples.

**03 — Exploratory Data Analysis**

- Study individual parameter distributions.
- Visualize potability class distribution.
- Generate correlation heatmaps.
- Explore relationships between water quality parameters.

**04 — Data Preprocessing**

- Remove exact duplicate records, if present.
- Separate input features and target labels.
- Split data into training and testing sets.
- Apply median imputation and feature scaling through Machine Learning pipelines to avoid data leakage.

**05 — Model Development**

Three classification algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

**06 — Model Evaluation**

Compare the models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

**07 — Feature Analysis and Prediction**

- Examine feature importance in tree-based models.
- Test the trained model using a sample water quality reading.
- Save trained models for future use.

## 🧠 Machine Learning Approach

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Establishes a baseline classification model |
| Decision Tree | Learns classification rules from water quality features |
| Random Forest | Combines multiple decision trees to improve classification performance |

The models are compared using the same training and testing split to maintain a consistent evaluation approach.

Class weighting is also considered to address the imbalance between potable and non-potable samples.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and evaluation |
| Joblib | Saving trained models |

## 📊 Results and Model Performance

Model performance is evaluated using multiple classification metrics rather than relying on accuracy alone.

The final comparison is based on the actual test-set results.

**Model comparison:**

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Logistic Regression | To be updated | To be updated | To be updated | To be updated |
| Decision Tree | To be updated | To be updated | To be updated | To be updated |
| Random Forest | To be updated | To be updated | To be updated | To be updated |

*Note: Actual evaluation results will be added after model execution. No performance figures are assumed or fabricated.*

## 📁 Project Structure

```text
Water-Potability-Test/
│
├── README.md
│
├── water_potability.csv
│
├── Water_Potability_Prediction.ipynb
│
├── models/
│   ├── logistic_regression_model.pkl
│   ├── decision_tree_model.pkl
│   ├── random_forest_model.pkl
│   └── best_water_quality_model.pkl
│
├── results/
│   ├── model_comparison.csv
│   └── visualizations/
│
└── requirements.txt
```

*The structure represents the intended repository organization. Include files as they are generated during development.*

## 🚀 Getting Started

You can run this project directly in Google Colab without installing a local Python environment.

**Option 1 — Google Colab**

1. Open Google Colab.
2. Upload the project Jupyter Notebook.
3. Upload `water_potability.csv` when prompted.
4. Execute the notebook cells sequentially.
5. Review the visualizations and model evaluation results.

**Option 2 — Run Locally**

Clone the repository:

```bash
git clone https://github.com/Prathmg/Water-Potability-Test.git
```

Navigate to the project folder:

```bash
cd Water-Potability-Test
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl joblib jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

## 🌱 Future Scope

This project provides a starting point for more advanced water quality analysis. Potential improvements include:

- **Real-Time Monitoring:** Integrating IoT-based water quality sensors for continuous measurement collection.
- **Interactive Dashboard:** Developing a web interface to enter water quality measurements and view model predictions.
- **Advanced Algorithms:** Exploring XGBoost, Support Vector Machines and other classification techniques.
- **Expanded Dataset:** Incorporating more diverse water samples collected from different geographical locations.
- **Comprehensive Assessment:** Including additional chemical and microbiological parameters for a broader water quality evaluation.
- **Model Optimization:** Applying systematic hyperparameter tuning and robust validation techniques.

## ⚠️ Important Disclaimer

This project is developed for educational and experimental Machine Learning purposes.

A model prediction of potable water does not establish that the water is safe for human consumption. The dataset covers only selected water quality measurements and does not represent every possible chemical or microbiological hazard.

**Machine Learning predictions must not replace certified laboratory testing, applicable drinking-water standards or professional water quality assessments.**

## 🎓 Project Information

| Detail | Information |
|---|---|
| Project Title | Water Potability Test |
| Internship | VOIS For Tech – AICTE |
| Batch | Batch 2 (2026–2027) |
| Domain | Artificial Intelligence and Machine Learning |
| Project Category | Supervised Machine Learning – Classification |
| Development Platform | Google Colab |
| Programming Language | Python |

## 🤝 Acknowledgement

This project was undertaken as part of the VOIS For Tech – AICTE AI/ML Internship initiative.

The project provided an opportunity to explore practical Machine Learning concepts, work with imperfect datasets and understand the importance of evaluating predictive models responsibly.

---

### 💡 Final Thought

**Good water quality analysis is not just about predicting a label. It is about understanding the measurements behind that prediction and knowing the limitations of the technology used.**

If you find this project useful for learning Machine Learning and data analysis, feel free to explore the notebook and its implementation.

**Project Status:** Educational Machine Learning Project | In Development
