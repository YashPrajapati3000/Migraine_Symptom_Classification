🌟 Project: Migraine Symptom Classification using Machine Learning



Client / Context: Academic Machine Learning Project  

Role: Yashkumar Prajapati — Data Scientist



---



📘 1. Project Overview  

This project builds a complete clinical intelligence system to classify migraine subtypes using patient demographics, pain characteristics, sensory symptoms, and neurological indicators. The system combines Exploratory Data Analysis (EDA), data preprocessing, machine learning modeling, hyperparameter tuning, and interpretability analysis to deliver a robust migraine subtype prediction framework.



The project helps to:  

\- Analyze symptom distributions across migraine types  

\- Identify key clinical predictors  

\- Build and evaluate ML models for subtype classification  

\- Understand diagnostic patterns through visualizations  

\- Provide a reproducible workflow for clinical research and educational applications  



---



🎯 2. Project Objectives  

1\. Perform EDA to understand the distribution of migraine types and symptom patterns.  

2\. Preprocess the dataset with scaling, encoding, and variance filtering.  

3\. Build multiple ML models (Logistic Regression \& Random Forest).  

4\. Tune a Random Forest classifier for optimal performance.  

5\. Evaluate performance using accuracy, macro F1, confusion matrices, and feature importance.  

6\. Interpret model behavior and identify top symptom predictors.  



---



📁 3. Folder Structure  

Migraine\_Symptom\_Classification/

│

├── migraine\_symptom\_classification.ipynb # Full workflow notebook (EDA → Modeling → Tuning)

├── migraine\_symptom\_classification.csv # Dataset

│

├── Plots/

│ ├── 1. Distribution\_of\_Migraine\_Types.png

│ ├── 2. Distribution\_of\_Numerical\_Features.png

│ ├── 3. Symptom\_Occurrence.png

│ ├── 4. Symptom\_vs\_Migraine\_Type.png

│ ├── 5. Numerical\_Features\_vs\_Migraine\_Type\_(Boxplots).png

│ ├── 6. Correlation\_Heatmap\_of\_Features.png

│ ├── 7. Pairwise\_Relationships\_of\_Features.png

│ ├── 8. Logistic\_Regression\_Confusion\_Matrix.png

│ ├── 9. Random\_Forest\_Confusion\_Matrix.png

│ ├── 10. Random\_Forest\_Top\_20\_Feature\_Importances.png

│ └── 11. Random\_Forest\_(Tuned)\_Confusion\_Matrix.png

│

├── final\_migraine\_rf\_tuned.joblib # Tuned model

├── preprocessor.joblib # Scaling + encoding pipeline

└── requirements.txt

└── README.md



---



📊 4. Key Components  



\### A. Data Preparation \& Cleaning  

Performed in \*\*migraine\_symptom\_classification.ipynb\*\*:  

\- Handled missing values  

\- Converted categorical indicators into proper numeric or binary format  

\- Standardized numeric features (scaling)  

\- Applied one-hot encoding to categorical features  

\- Removed constant/near-constant features via Variance Threshold  

\- Created a clean training-ready dataset  



---



\### B. Exploratory Data Analysis (EDA)  

Visualizations cover:  

\- Distribution of migraine types  

\- Age, duration, frequency, and intensity distributions  

\- Symptom occurrence proportions  

\- Symptom–migraine type relationships  

\- Correlation heatmap for all features  

\- Pairwise relationships among continuous variables  



Key insights:  

\- Dataset is \*\*highly imbalanced\*\*, dominated by “Typical aura with migraine”.  

\- Certain symptoms like \*\*Visual aura, Photophobia, Phonophobia, Nausea\*\* are significantly more common.  

\- Continuous features show multimodal distributions, supporting non-linear modeling approaches.  



---



\### C. Machine Learning — Classification Models  



Performed inside the notebook:  



\#### Models Implemented  

\- Logistic Regression  

\- Random Forest Classifier  

\- Tuned Random Forest (GridSearchCV on 324 combinations)  



\#### Evaluation Metrics  

\- Accuracy  

\- Precision  

\- Recall  

\- F1-score  

\- Macro F1  

\- Confusion Matrix  



\#### Best Results (Tuned Random Forest)  

\- \*\*Accuracy:\*\* 0.875  

\- \*\*Macro F1:\*\* 0.8063  

\- \*\*Cross-Validation Macro F1:\*\* 0.8043  

\- \*\*Model saved as:\*\* `final\_migraine\_rf\_tuned.joblib`  



---



\### D. Feature Importance Analysis  



Top Predictors (importance score):  

1\. Visual — 0.129  

2\. Age — 0.122  

3\. Intensity — 0.111  

4\. DPF — 0.073  

5\. Frequency — 0.059  

6\. Vertigo — 0.059  



Interpretation:  

\- \*\*Sensory disturbances\*\* are the strongest indicators of migraine subtype.  

\- \*\*Age\*\* and \*\*Intensity\*\* strongly influence model decision-making.  

\- Rare symptoms (diplopia, dysarthria, etc.) carry minimal weight due to limited representation.  



---



\### E. Model Behavior  

\- The model is intentionally conservative, often predicting \*\*“Other”\*\* for uncertain combinations — a safer behavior in clinical ML settings.  

\- Subtypes with very few samples (e.g., hemiplegic migraines) have lower recall, expected due to class imbalance.  

\- Confusion matrices highlight strong performance for common subtypes and moderate performance for rare ones.  



---



📈 5. Visualizations (Plots Folder)  

Included visual outputs:  

\- EDA plots  

\- Correlation heatmaps  

\- Statistical distributions  

\- Logistic \& Random Forest confusion matrices  

\- Feature importance bar charts  

These improve interpretability and explainability of migraine subtype prediction.



---



🧠 6. Key Insights  

\- \*\*Typical aura with migraine\*\* dominates the dataset; class imbalance affects classification difficulty.  

\- \*\*Visual symptoms, intensity, and age\*\* are the most influential predictors.  

\- Tuned Random Forest provides the best overall performance (Macro F1: 0.81).  

\- Rare migraine subtypes require additional data or balancing strategies.  



---



🛠 7. Technologies \& Tools  



| Category     | Tools                                                                        |

|--------------|------------------------------------------------------------------------------|

| Programming  | Python (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)                    |

| ML Models    | Logistic Regression, Random Forest, Tuned RF                                 |

| Processing   | One-Hot Encoding, StandardScaler, Variance Threshold                         |

| Visualization| Matplotlib, Seaborn                                                          |

| Frameworks   | Jupyter Notebook                                                             |

| Outputs      | .csv, .png, .joblib                                                          |



---



▶ 8. How to Run the Project  



1\. Clone or extract the project folder:  

Migraine\_Symptom\_Classification/



2\. Open Jupyter Notebook:

jupyter notebook



3\. Run the notebook in order:

\- migraine\_symptom\_classification.ipynb  



4\. Model outputs and plots will be saved in:

\- `/Plots/`

\- `/final\_migraine\_rf\_tuned.joblib`

\- `/preprocessor.joblib`



---



📬 9. Contact  



\*\*Author:\*\* Yashkumar Prajapati  

\*\*Role:\*\* Data Scientist  

\*\*Email:\*\* yashpraj62@gmail.com  

\*\*Project:\*\* Migraine Symptom Classification (ML Project)



