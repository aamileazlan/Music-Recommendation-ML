# 🎵 MBTI-Based Study Music Recommendation System

A data science project analyzing the relationship between MBTI personality types and study music preferences, using both statistical analysis and machine learning approaches.

## 📊 Project Overview

This project investigates whether MBTI personality dimensions can predict students' study music preferences. Using survey data from 157 De Anza College students, we applied:

1. **Chi-Square Statistical Analysis** - Testing independence between MBTI dimensions and music preferences
2. **Machine Learning (Random Forest)** - Building a predictive recommendation model

### Key Finding

**MBTI alone does NOT significantly predict music preferences** (all p-values > 0.05). However, a combination of factors including study habits, session length, and challenge severity achieves ~27% prediction accuracy—better than random chance (20% for 5 categories).

## 🗂️ Project Structure

```
├── src/                          # Source code
│   ├── chi_square_analysis.py    # Statistical independence testing
│   ├── ml_step1_data_preparation.py
│   ├── ml_step2_model_training.py
│   ├── ml_step3_recommendation_system.py
│   └── ml_step4_spotify_integration.py
├── data/                         # Dataset files
│   ├── survey_responses.csv      # Raw survey data (157 responses)
│   ├── ml_ready_data.csv         # Processed features
│   └── student_recommendations_157.csv
├── models/                       # Trained models
│   ├── music_recommendation_model.pkl
│   └── feature_names.pkl
└── visualizations/               # Output charts
    ├── confusion_matrix.png
    └── model_performance.png
```

## 📈 Results Summary

### Chi-Square Analysis Results

| MBTI Dimension | χ² Statistic | p-value | Significant? |
|----------------|--------------|---------|--------------|
| I/E (Introversion/Extraversion) | 1.54 | 0.8198 | ✗ No |
| N/S (Intuition/Sensing) | 5.27 | 0.2609 | ✗ No |
| T/F (Thinking/Feeling) | 8.13 | 0.4211 | ✗ No |
| J/P (Judging/Perceiving) | 0.77 | 0.9430 | ✗ No |

**Conclusion:** No statistically significant relationship between any MBTI dimension and music preference.

### Machine Learning Model Performance

- **Random Forest Accuracy:** 27% (cross-validation)
- **Baseline (random guess):** 20%

#### Top Feature Importances:
1. Study Time of Day (16.0%)
2. Music Usage Frequency (15.9%)
3. Study Session Length (14.7%)
4. Challenge Severity (13.0%)
5. Intuition/Sensing (9.1%)

## 🎧 Music Categories

1. **Calm & Steady** - Lofi, ambient, instrumental piano/guitar
2. **Classical** - Mozart, strings, soft jazz
3. **Focus Beats** - Steady electronic, low-tempo EDM
4. **Nature Sounds** - Rain, ocean waves, forest ambience
5. **Open to Any** - Flexible preferences

## 🛠️ Technologies Used

- Python 3.x
- pandas, numpy
- scikit-learn (Random Forest, Decision Tree)
- scipy (Chi-square tests)
- matplotlib, seaborn

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn scipy matplotlib seaborn
```

### Running the Analysis

1. **Chi-Square Analysis:**
```bash
python src/chi_square_analysis.py
```

2. **ML Pipeline:**
```bash
python src/ml_step1_data_preparation.py
python src/ml_step2_model_training.py
python src/ml_step3_recommendation_system.py
```

## 📝 Methodology

### Data Collection
- Survey distributed to De Anza College students
- 157 valid responses collected
- Features: MBTI type, study habits, music preferences, focus challenges

### Feature Engineering
- MBTI dimensions encoded as binary variables
- Study challenges categorized and severity-scored
- Study time converted to categorical codes
- Session length normalized to hours

### Model Selection
Random Forest was chosen for:
- Handling mixed feature types
- Providing feature importance rankings
- Robustness to overfitting with proper hyperparameters

## 👤 Author

**Aamile** - Data Impact Club, De Anza College

## 📄 License

This project is for educational purposes as part of Data Impact Club initiatives.

---

*This project demonstrates that while personality type alone doesn't determine music preferences, a holistic view of study habits and preferences can provide meaningful recommendations.*
