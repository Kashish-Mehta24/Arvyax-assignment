# ArvyaX ML Internship Assignment

## Overview

In this project, I built a system that goes beyond just predicting emotions.  
The goal was to not only understand the user’s emotional state but also suggest meaningful next actions based on that understanding.

The system works in three stages:
1. Understanding the emotional state from journal text  
2. Predicting the intensity of that state  
3. Recommending what the user should do next and when  



## Approach

### 1. Text Processing

- Cleaned the journal text (lowercasing, removing noise)
- Used TF-IDF to convert text into numerical features

Reason:
TF-IDF works well for short and noisy text and is lightweight.



### 2. Feature Engineering

Along with text, I used metadata such as:
- sleep hours
- stress level
- energy level
- time of day
- previous mood
- reflection quality

Categorical features were encoded using one-hot encoding.



### 3. Emotional State Prediction

- Model used: Logistic Regression  
- Treated as a classification problem

Reason:
Simple, fast, and works well with sparse TF-IDF features.



### 4. Intensity Prediction

- Model used: Random Forest Regressor  
- Treated as a regression problem (values 1–5)

Reason:
Intensity is ordinal and not strictly categorical, and Random Forest helps capture non-linear relationships.



### 5. Decision Engine (Core Logic)

Based on:
- predicted state  
- intensity  
- stress  
- energy  
- time of day  

I designed rule-based logic to decide:
- what the user should do (e.g., grounding, movement, rest, deep work)
- when they should do it (now, later_today, tonight, etc.)

While building this, I refined the rules after observing unrealistic suggestions (e.g., recommending sleep for restless states).



### 6. Uncertainty Modeling

- Confidence score taken from model probabilities  
- Uncertain flag set when confidence < threshold (e.g., 0.4–0.5)

This helps identify cases where the model is not sure.



## Feature Understanding

- Text features were most important for predicting emotional state  
- Metadata (stress, energy, time) played a bigger role in decision-making  

Observation:
Text tells *what the user feels*,  
Metadata helps decide *what they should do next*



## Ablation Study

While I did not perform a formal ablation experiment, I analyzed the role of different features in the system.

Observation:
- Text features play the primary role in predicting emotional state, as they directly capture user expressions.
- Metadata features (such as stress, energy, and time of day) are more useful in the decision layer, helping make recommendations more context-aware.

This separation helped in designing the system where:
- text drives understanding  
- metadata drives action  


## Error Analysis

I analyzed failure cases by:
- filtering low-confidence predictions  
- checking patterns across states and actions  

Detailed analysis is provided in `ERROR_ANALYSIS.md`.


## Edge / Deployment Considerations

This system can run on-device because:
- TF-IDF + Logistic Regression are lightweight  
- Random Forest can be optimized or replaced if needed  

Possible optimizations:
- reduce feature size  
- compress model  
- cache TF-IDF vocabulary  

---

## Robustness

The system handles:

- Short text - relies more on metadata  
- Missing values - can use default or median values  
- Conflicting signals - handled partially using rules and uncertainty flag  

---

## How to Run

1. Install dependencies:
        pip install pandas numpy scikit-learn


2. Run the notebook or script

3. Output:
- `predictions.csv`

---

## Final Thoughts

This project helped me understand that building real-world ML systems is not just about accuracy, but about making meaningful and reasonable decisions under uncertainty.

There are still improvements possible, especially in:
- better text understanding  
- improving rule prioritization  
- handling ambiguity more effectively  
                