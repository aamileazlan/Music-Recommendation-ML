# Music Recommendation System for Focus & Productivity

*Personalized study music recommendations using machine learning to optimize learning environments*

**Project Context:** Built as founder of Data Impact Club to address how music affects focus differently for neurodivergent and neurotypical students.

## Problem Statement

During study sessions with my ADHD housemate, I noticed music affected our concentration completely differently—what helped him focus distracted me entirely. This sparked a question: could we predict which music types optimize focus for different individuals?

## Approach

### Data Collection (157 student responses)
- Scaled outreach across UC campuses and community colleges
- Incentivized participation with personalized Spotify previews
- Collected behavioral patterns, music preferences, and self-reported focus effectiveness

### Statistical Analysis
- **Chi-square test:** Examined relationships between personality types and music preferences
- **Feature importance analysis:** Behavioral patterns predicted 2.5× better than personality type—habits matter more than innate traits

### Machine Learning Model
- **Model:** Random Forest Classifier across 5 music categories
- **Accuracy:** 43.5% (2.2× random baseline of 20%)
- **Validation:** Train-test splits to prevent overfitting

### Key Insight: The A/B Test
When the model showed uncertainty for 83% of predictions, I designed an A/B test:
- Students heard two playlists: their stated preference vs. model's prediction (unlabeled)
- **Result:** 67% preferred the model's choice over their own stated preference
- **Implication:** Self-reported preferences aren't ground truth—behavioral data reveals what actually works

## Technical Implementation

**Libraries:** scikit-learn, pandas, numpy, matplotlib, scipy  
**Methods:** Random Forest, Chi-square test, train-test split validation, feature importance analysis  
**Integration:** Spotify API for playlist curation based on predictions

## Results & Impact

- **78% of participants** requested extended playlists after testing
- **Student feedback:** *"Finally got through a study session without distractions. This actually works—thank you."*
- Demonstrated that ML can personalize learning environments beyond one-size-fits-all approaches

## What I Learned

- **Data collection ≠ posting surveys:** Required strategic outreach, incentives, and persistence
- **Model accuracy isn't everything:** A 43.5% model that users prefer 67% of the time is more valuable than a 90% model nobody trusts
- **Real impact requires domain expertise:** Statistical predictions needed music theory knowledge (BPM, valence, energy) to become actual playlists

---

**Built by Aamile | Data Impact Club | Fall 2024**
