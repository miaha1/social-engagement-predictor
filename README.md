# Pinterest Fashion Trend Forecasting

A machine learning pipeline designed to predict the emergence of fashion trends by analyzing content-driven features and engagement data on Pinterest. This project transitions fashion forecasting from subjective expert interpretation to a robust, data-driven analytical framework.

## Project Overview
This project identifies high-potential fashion trends by modeling user engagement. A custom **Weighted Engagement Score** was developed to prioritize high-intent actions (repins and shares) over passive likes, providing a more accurate measure of trend adoption.

* **Baseline Performance:** 76% accuracy using Logistic Regression.
* **Optimized Performance:** **80% accuracy** using a Random Forest classifier with hyperparameter tuning.

## Tech Stack
* **Language:** Python
* **Machine Learning:** Scikit-Learn (Random Forest, Logistic Regression), Grid Search CV
* **Data Analysis:** Pandas, NumPy, Matplotlib, Seaborn
* **Advanced AI Integration:** * **Fashion CLIP:** For visual feature extraction and object detection.
    * **Twitter-RoBERTa:** For sentiment analysis of user comments.

## Key Features
* **Automated Visual Extraction:** Utilized Fashion CLIP to extract image attributes such as item category and primary color groups directly from pin data.
* **Sentiment Integration:** Processed user comments through NLP to correlate positive sentiment with trend emergence.
* **Multi-Definition Popularity Modeling:** Evaluated trends based on both "Top 20% Likes" and a "Weighted Engagement Index."
* **Class Balancing:** Implemented techniques to handle imbalanced engagement data, ensuring the model identifies "breakout" trends effectively.

## Methodology
1.  **Data Preprocessing:** Cleaned and labeled Pinterest engagement data, handling missing values and categorical encoding.
2.  **Feature Engineering:** Engineered features based on image content (via CLIP), text sentiment (via RoBERTa), and metadata (hashtags, color groups).
3.  **Modeling:** * Established a baseline with Logistic Regression.
    * Developed an optimized Random Forest model using 5-fold cross-validation.
4.  **Evaluation:** Analyzed performance using precision-recall curves, confusion matrices, and overall accuracy.

## Repository Structure
* `Final_Models.ipynb`: Complete technical pipeline from data ingestion to model evaluation.
* `report.pdf`: Detailed research paper covering related work, methodology, and results.

