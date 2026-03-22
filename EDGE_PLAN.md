# Edge Deployment Plan

## Overview

The goal is to run this system in a real-world setting such as a mobile app, where latency, memory, and reliability are important.

The system is designed to be lightweight and capable of running locally without relying on external APIs.



## Model Design for Edge

The current system uses:
- TF-IDF for text representation  
- Logistic Regression for emotional state prediction  
- Random Forest for intensity prediction  

Why this works for edge:
- Logistic Regression is fast and memory-efficient  
- TF-IDF creates sparse features, reducing memory usage  
- No heavy deep learning models are used  



## Challenges

1. Model Size  
TF-IDF vocabulary can grow large and increase memory usage.

2. Latency  
Real-time response is required for a smooth user experience.

3. Battery Usage  
Heavy models can drain battery on mobile devices.



## Optimizations

To make the system more efficient:

- Limit TF-IDF vocabulary size (e.g., max_features=3000)
- Remove rare words to reduce feature space
- Use model compression (pickle optimization or quantization)
- Replace Random Forest with a simpler model (like Linear Regression) if needed
- Cache TF-IDF vocabulary to avoid recomputation



## On-Device Pipeline

1. User writes journal text  
2. Text is cleaned locally  
3. TF-IDF transforms the text using stored vocabulary  
4. Logistic Regression predicts emotional state  
5. Intensity model predicts intensity  
6. Rule-based system decides action and timing  



## Trade-offs

- Simpler models - faster but less expressive  
- Smaller vocabulary - faster but may lose nuance  
- Rule-based decisions - interpretable but less flexible  

The system prioritizes:
- speed  
- interpretability  
- reliability  



## Future Improvements

- Use lightweight transformer models if resources allow  
- Personalize models per user over time  
- Add feedback loop to improve recommendations  



## Conclusion

This system is suitable for edge deployment because it balances performance and efficiency.  
It avoids heavy models and focuses on making meaningful decisions quickly and reliably.