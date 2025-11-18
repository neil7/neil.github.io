---
layout: page
title: Research
permalink: /research/
---

## Research Overview

My research focuses on building **privacy-preserving machine learning systems** that are both theoretically sound and practically deployable. I work at the intersection of federated learning, machine unlearning, and natural language processing, with the goal of making AI systems more secure, private, and trustworthy.

---

## Current Research

### Caffeine: Computationally Efficient Federated Unlearning

**Status**: Paper accepted at Middleware 2025 Doctoral Symposium

Machine unlearning—the ability to remove the influence of specific data from a trained model—is crucial for privacy compliance (GDPR's "right to be forgotten"). However, in federated learning settings, unlearning becomes particularly challenging due to the distributed nature of data and computation.

**Caffeine** addresses this challenge by developing computationally efficient methods for federated unlearning that:
- Avoid costly complete model retraining
- Maintain model performance after unlearning
- Scale to large federated networks
- Provide formal privacy guarantees

**Key Contributions**:
- Novel algorithmic approach to approximate unlearning in federated settings
- Theoretical analysis of unlearning guarantees
- Empirical evaluation on real-world datasets
- Practical implementation for production systems

**Applications**: Healthcare data management, financial services, IoT networks, any domain requiring GDPR/CCPA compliance

---

## Research Areas

### 1. Federated Learning

Federated learning enables training machine learning models across decentralized data without centralizing the data itself. My work in this area focuses on:

- **Privacy-preserving aggregation methods**
- **Efficient communication protocols**
- **Handling non-IID data distributions**
- **Byzantine-robust federated learning**

### 2. Machine Unlearning

As privacy regulations mandate the ability to delete user data, machine unlearning has emerged as a critical research area. My contributions include:

- **Efficient unlearning algorithms** that avoid retraining
- **Verification methods** to ensure complete unlearning
- **Federated unlearning** protocols
- **Theoretical guarantees** for unlearning completeness

### 3. Natural Language Processing

I work on advanced NLP systems with applications in information retrieval and question answering:

- **Retrieval-Augmented Generation (RAG)** systems
- **Multimodal language models**
- **Document understanding and search**
- **Domain-specific chatbots**

### 4. Privacy-Preserving Machine Learning

Broader work on privacy in ML systems:

- **Differential privacy** in deep learning
- **Secure multi-party computation** for ML
- **Privacy auditing** of ML models
- **Privacy-utility tradeoffs**

---

## Past Research Projects

### ISRO ChatBot (Indian Space Research Organisation Fellowship)

Developed a **multimodal RAG-based chatbot** using large language models for information retrieval and question answering. This system combined:
- Document retrieval from large technical corpora
- Image understanding for diagrams and schematics
- Natural language generation for user-friendly responses
- Domain adaptation for aerospace engineering terminology

**Impact**: Improved accessibility of technical documentation for ISRO personnel

---

### Video Surveillance Anomaly Detection

Built machine learning models for detecting anomalous events in video surveillance data:
- Real-time anomaly detection algorithms
- Computer vision techniques for activity recognition
- Handling imbalanced datasets
- Deployment considerations for edge devices

---

### Cell Phone Sentiment Analysis

Developed NLP models for analyzing customer sentiment in cell phone reviews:
- Aspect-based sentiment analysis
- Feature extraction from unstructured text
- Comparative analysis across phone models
- Insights for product development teams

---

### Employee Attrition Prediction

Created machine learning models to predict employee attrition in enterprise settings:
- Feature engineering from HR data
- Interpretable models for actionable insights
- Handling class imbalance
- Ethical considerations in HR analytics

---

## Collaborations

I actively seek collaborations with researchers working on:
- Privacy-preserving ML and federated learning
- Machine unlearning and data deletion
- AI ethics and responsible AI
- Applications of privacy-preserving ML in healthcare, finance, and IoT

**Interested in collaborating?** Feel free to [reach out](/contact/)!

---

## Research Philosophy

I believe that impactful research should:

1. **Address Real Problems**: Tackle challenges that matter to practitioners and society
2. **Bridge Theory and Practice**: Provide both theoretical guarantees and practical implementations
3. **Be Reproducible**: Share code, datasets, and detailed experimental setups
4. **Consider Ethics**: Think deeply about the societal implications of our work
5. **Collaborate Openly**: Work across disciplines and share knowledge freely

---

## Future Directions

Looking ahead, I am excited to explore:

- **Federated unlearning at scale**: Extending Caffeine to billion-parameter models
- **Privacy in foundation models**: Making large language models respect user privacy
- **Verifiable unlearning**: Cryptographic proofs of data deletion
- **Cross-device federated learning**: Privacy-preserving ML on mobile and IoT devices
- **Regulatory compliance**: Technical solutions for emerging privacy regulations

