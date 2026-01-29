#  Sentence Similarity Model Selection using TOPSIS (Hugging Face)

---

##  Problem Statement

The objective of this project is to **select the best pre-trained model for Text Sentence Similarity** using the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** multi-criteria decision-making method.

Instead of selecting a model based on only one metric such as accuracy, this project evaluates models using **multiple performance and efficiency criteria** and then applies **TOPSIS** to obtain a final ranking.

All models used in this project are taken from **Hugging Face (sentence-transformers library)** as required in the assignment.

---

##  Dataset Used

**STS Benchmark (Semantic Textual Similarity Benchmark)**  
Source: Hugging Face Datasets – `sentence-transformers/stsb`

Each sample in the dataset contains:
- Sentence 1  
- Sentence 2  
- Human similarity score (0 to 5)

These human-annotated scores are used as **ground truth** to evaluate how well each model predicts semantic similarity between sentence pairs.

To reduce computation time, a **subset of the dataset** was used during evaluation.

---

##  Pre-trained Models Compared (Alternatives)

The following Hugging Face models were selected for comparison:

| Code | Model Name |
|------|------------|
| A1 | paraphrase-MiniLM-L12-v2 |
| A2 | all-MiniLM-L6-v2 |
| A3 | all-mpnet-base-v2 |
| A4 | paraphrase-mpnet-base-v2 |

All models are designed for **sentence embeddings** and are widely used for **semantic similarity and information retrieval** tasks.

---

##  Evaluation Criteria (Decision Parameters)

Both **performance** and **efficiency** metrics were used as decision criteria:

| Criterion | Description | Impact |
|----------|---------------|--------|
| C1 | Pearson Correlation with human scores | Benefit (+) |
| C2 | Spearman Rank Correlation | Benefit (+) |
| C3 | Inference Time per sentence pair (ms) | Cost (-) |
| C4 | Model Size (MB) | Cost (-) |

This ensures that the selected model is not only accurate, but also **efficient and deployable in real-world systems**.

---

##  Intermediate Results (Decision Matrix)

The evaluated performance values of all models are shown below:

| Model | Pearson | Spearman | Time (ms) | Size (MB) |
|-------|---------|-----------|------------|-------------|
| Para-MiniLM | 0.873378 | 0.876156 | 0.837737 | 1243.963146 |
| MiniLM-L6 | 0.867779 | 0.867754 | 1.227465 | 931.690853 |
| MPNet-base | 0.876779 | 0.879073 | 2.556820 | 3647.658286 |
| Para-MPNet | 0.886837 | 0.893673 | 2.376992 | 4065.513316 |

These values form the **decision matrix** used for TOPSIS ranking.

---

##  TOPSIS Methodology Applied

The following TOPSIS steps were implemented:

1. Vector normalization of the decision matrix  
2. Assignment of weights to each criterion  
3. Construction of weighted normalized decision matrix  
4. Identification of ideal best and ideal worst solutions  
5. Calculation of distance from ideal best and ideal worst  
6. Computation of TOPSIS score  
7. Final ranking of models  

---

##  Weights Used

| Criterion | Weight |
|----------|---------|
| Pearson | 0.35 |
| Spearman | 0.30 |
| Time | 0.20 |
| Size | 0.15 |

Impacts used: **+, +, -, -**

---

##  Final Results and Ranking

The final TOPSIS scores and rankings are:

| Rank | Model | TOPSIS Score |
|------|--------|----------------|
| 🥇 1 | Para-MiniLM | **0.927476** |
| 🥈 2 | MiniLM-L6 | **0.835483** |
| 🥉 3 | MPNet-base | 0.089377 |
| 4 | Para-MPNet | 0.087616 |

---

##  Best Model Selected

Based on TOPSIS multi-criteria evaluation considering **accuracy, inference time, and model size**,  
**paraphrase-MiniLM-L12-v2 (Para-MiniLM)** is selected as the **best pre-trained model for text sentence similarity** among the evaluated Hugging Face models.

---

##  Graphical Analysis

The following visual comparisons were generated:

- TOPSIS score comparison across models  
- Pearson correlation comparison across models  
- Inference time comparison across models  
- Prediction vs actual similarity plots  

These graphs illustrate the **trade-off between accuracy and efficiency** and show why Para-MiniLM achieves the highest overall rank.

All plots are saved in the `results/` directory.

---


##  Tools and Libraries Used

- Python  
- Hugging Face Transformers  
- Sentence-Transformers  
- Hugging Face Datasets  
- NumPy  
- Pandas  
- SciPy  
- Scikit-learn  
- Matplotlib  

---

##  Conclusion

Although MPNet-based models achieved slightly higher correlation values, their **large model sizes and slower inference times** significantly reduced their overall TOPSIS ranking.

Para-MiniLM provides the **best balance between accuracy, speed, and memory usage**, making it more suitable for **practical and real-time sentence similarity applications**.

Therefore, **Para-MiniLM is selected as the optimal model using the TOPSIS decision-making method.**

---
