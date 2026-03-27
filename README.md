# NLP-Embeddings-Benchmark

A comparative study and implementation of **Vector Semantics** and **Neural Language Models**. This repository benchmarks traditional predictive models (Word2Vec) against state-of-the-art Transformer-based architectures (Sentence-BERT) for sentiment classification and semantic mapping.

---

## 🚀 Overview
As a Computer Science student and analytical thinker, I developed this pipeline to explore how different embedding techniques capture the "logic" of human language. The project transitions from local context windowing to global attention mechanisms, evaluating their impact on model accuracy and semantic clustering.

### Key Features:
* **Architecture Comparison:** Implementation of both **CBOW** and **Skip-Gram** Word2Vec models.
* **Dimensionality Reduction:** Using **PCA (Principal Component Analysis)** to project 100D vectors into 2D space for visual verification of semantic clusters.
* **Classification Pipeline:** A **Logistic Regression** classifier built on **Average Word2Vec** representations.
* **Modern Transformers:** Integration of **SBERT (Sentence-BERT)** for contextual sentence encoding.

---

## 📊 Semantic Visualization
The model's ability to "understand" the corpus is verified through PCA. In the generated plots, related terms such as 'Acting', 'Director', and 'Film' naturally form clusters, proving the model has successfully captured the domain-specific nuances of the dataset.

> **Analogy Discovery:** The Word2Vec model successfully captured sentiment relationships (e.g., *Good:Great :: Bad:Awful*), though semantic analogies were heavily influenced by the specific movie-review nature of the corpus.

---

## 🛠️ Technical Stack
* **Language:** Python
* **Embeddings:** Gensim (Word2Vec), Sentence-Transformers (SBERT)
* **Machine Learning:** Scikit-Learn
* **Visualization:** Matplotlib, PCA
* **Environment:** Jupyter Notebook

---

## 📈 Benchmarking Results
| Model | Strategy | Feature Type |
| :--- | :--- | :--- |
| **Word2Vec** | Average Pooling | 100D Dense Vectors |
| **SBERT** | all-MiniLM-L6-v2 | 384D Contextual Embeddings |

### Implementation Note:
During the SBERT phase, local environment constraints with the **PyTorch** backend were identified. While the architecture is fully scripted and ready for deployment, the current documented benchmarks focus on the high-performing Word2Vec Logistic Regression model.

---

## 📂 Project Structure
* `assignment4.ipynb`: Core logic, training, and visualization.
* `cleaned_file.csv`: Preprocessed text corpus.
* `imdb_word2vec.model`: Saved Gensim model for portability.

---

## 🏁 How to Run
1. **Clone the repo:**
   ```bash
   git clone [https://github.com/your-username/NLP-Embeddings-Benchmark.git](https://github.com/your-username/NLP-Embeddings-Benchmark.git)

2. **Install Dependencies:**
   ```bash
   pip install gensim scikit-learn matplotlib sentence-transformers

3. **Launch the Analysis:**
   
   Run the assignment4.ipynb notebook to see the training logs and PCA plots.

**Developed by Alex Joseph — Curious & Analytical Thinker.**
