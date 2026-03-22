# Error Analysis

After generating predictions, I analyzed the output by filtering low-confidence cases and checking patterns across predicted states and recommended actions.


## 1. Restless → Sleep Recommendation


Issue:
In multiple cases, users predicted as "restless" were advised to sleep. Restlessness usually reflects an active or agitated mind, so directly recommending sleep may not be practical.

Reason:
The time-of-day rule (night → sleep) is overriding the emotional state.

Improvement:
Introduce higher priority for restless states so that actions like grounding or movement are suggested before sleep.


## 2. Neutral → Sleep Recommendation

Observation:
Neutral states were sometimes mapped to sleep (4 cases observed).

Issue:
Neutral emotion does not necessarily indicate tiredness.

Reason:
Time-based rule dominates without considering energy.

Improvement:
Sleep recommendation should depend on both time and energy level.



## 3. Overwhelmed → Rest Instead of Processing

Observation:
Overwhelmed state resulted in "rest" in some cases.

Issue:
Users who feel overwhelmed may need emotional processing (journaling, grounding) rather than passive rest.

Reason:
Energy-based rules are triggered before state-specific logic.

Improvement:
Prioritize emotional states like "overwhelmed" higher in decision logic.


## 4. Conflicting Signals (Neutral + High Intensity)

Observation:
Some cases had neutral state with high intensity (4).

Issue:
This creates contradiction in interpretation.

Reason:
Model uncertainty due to noisy or short text.

Improvement:
Use uncertainty flag to adjust decisions or avoid strong recommendations.



## 5. Repeated Pattern: Restless → Sleep

Observation:
This pattern appeared multiple times (3+ cases).

Issue:
Indicates systematic rule bias rather than random error.

Improvement:
Refine rule ordering and introduce state-based overrides.


## 6. Overuse of "Light Planning"

Observation:
"light_planning" is the most frequent fallback action across multiple states.

Issue:
Reduces personalization and makes system repetitive.

Reason:
Default fallback rule is triggered too often.

Improvement:
Introduce more diverse fallback actions like "pause" or "movement".

## 7. Low Confidence Predictions

Observation:
Many predictions fall in 0.2–0.5 confidence range.

Issue:
Model uncertainty is high in many cases.

Reason:
Short, vague, or noisy journal text.

Improvement:
Use confidence threshold to trigger safer or minimal interventions.


## 8. Short Text Inputs

Issue:
Very short inputs (like "ok", "fine") provide limited signal.

Reason:
TF-IDF depends heavily on word presence.

Improvement:
Fallback logic or metadata-based decisions should be used in such cases.

## 9. Weak Alignment Between Features

Observation:
In some cases, energy level and action did not align.

Issue:
Mismatch between user capability and recommendation.

Improvement:
Stronger integration of energy into decision rules.


## 10. Dataset Noise

Issue:
Some inconsistencies arise from subjective or noisy labels.

Reason:
Emotional data is inherently ambiguous.

Improvement:
Use robust models or label smoothing.




# Summary

The system performs reasonably well overall but shows limitations in:
1) handling conflicting signals  
2) prioritizing rules correctly  
3) dealing with low-confidence predictions  

These observations highlight the challenges of designing real-world systems that must reason under uncertainty.