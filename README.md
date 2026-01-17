# ```markdown
# Stress Level Analysis and Prediction

## Project Overview

This project aims to analyze various psychological and physiological factors that contribute to an individual's stress level and to build a machine learning model to predict stress levels based on these factors. The goal is to identify key indicators of stress and provide insights into their impact.

## Dataset

The analysis is based on the `StressLevelDataset.xlsx` file, which contains a collection of 21 features related to psychological and physiological attributes, along with a 'stress_level' target variable. The dataset includes factors such as:

*   `anxiety_level`
*   `self_esteem`
*   `mental_health_history`
*   `depression`
*   `headache`
*   `blood_pressure`
*   `sleep_quality`
*   `breathing_problem`
*   `noise_level`
*   `living_conditions`
*   `safety`
*   `basic_needs`
*   `academic_performance`
*   `study_load`
*   `teacher_student_relationship`
*   `future_career_concerns`
*   `social_support`
*   `peer_pressure`
*   `extracurricular_activities`
*   `bullying`
*   `stress_level` (Target Variable)

## Methodology

The project follows a standard data science workflow:

1.  **Data Loading and Initial Exploration**: The dataset was loaded using pandas, and initial checks were performed for missing values, duplicates, and data types (`df.head()`, `df.info()`, `df.duplicated().sum()`).
2.  **Descriptive Statistics**: Basic statistical measures (min, max, mean, sum) were calculated for all features to understand their distributions and ranges.
3.  **Exploratory Data Analysis (EDA)**:
    *   **Distribution Analysis**: Visualizations (e.g., `sns.displot`) were used to understand the distribution of key variables like `anxiety_level`.
    *   **Correlation Analysis**: Relationships between various factors were explored through bar plots (`sns.barplot`) and regression plots (`sns.regplot`). Specific correlations analyzed include:
        *   `mental_health_history` vs `depression` and `anxiety_level`
        *   `study_load` vs `depression`
        *   `noise_level` vs `headache`
        *   `peer_pressure` vs `anxiety_level`
        *   `blood_pressure` vs `stress_level` and `depression`
    *   **Correlation Heatmap**: A comprehensive correlation heatmap was generated to visualize the interdependencies among all numerical features.
4.  **Feature Scaling**: Features were scaled using `StandardScaler` to normalize their ranges, which is beneficial for many machine learning algorithms.
5.  **Model Building and Evaluation**:
    *   The data was split into training and testing sets (80% train, 20% test).
    *   **Linear Regression**: A Linear Regression model was trained and evaluated using the R2 score.
    *   **Random Forest Regressor**: A Random Forest Regressor model was trained, and its performance was evaluated using R2 score and Root Mean Squared Error (RMSE).
6.  **Feature Importance Analysis**: The feature importances from the Random Forest model were analyzed and visualized to identify the most influential factors in predicting stress levels.

## Key Findings & Insights

*   The Random Forest Regressor model achieved an R2 Score of approximately **0.8065** and an RMSE of **0.3594**, indicating a good fit for predicting stress levels.
*   The feature importance analysis revealed that `extracurricular_activities`, `bullying`, `safety`, `sleep_quality`, and `basic_needs` are among the top most important factors influencing stress levels.
*   Strong positive correlations were observed between `study_load` and `depression`, and between `peer_pressure` and `anxiety_level`, as visualized by `regplot`s.
*   The correlation heatmap provided a holistic view of how different factors interrelate, confirming several expected and some less obvious relationships.

## How to Use

To run this analysis:

1.  **Open in Google Colab**: Click on the 'Open in Colab' badge (if available in the repository) or upload the `.ipynb` file to Google Colab.
2.  **Run All Cells**: Execute all cells in the notebook sequentially. Ensure all necessary libraries are installed (Colab usually handles this, but if not, install them using `!pip install library_name`).
3.  **Explore**: Review the outputs, visualizations, and model metrics to understand the analysis.

## Dependencies

*   `pandas`
*   `numpy`
*   `seaborn`
*   `matplotlib`
*   `scikit-learn`

These libraries can typically be installed using `pip`:
```bash
pip install pandas numpy seaborn matplotlib scikit-learn
```

## Author

[Jyoti Arora /jyotiaroracse]
