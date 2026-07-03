# Language Translation Model using NLP

A comprehensive machine learning project comparing three algorithms (KNN, Naive Bayes, Random Forest) for English-French translation recommendation using natural language processing techniques.

**Course:** AIGC 5501 - Natural Language Processing  
**Institution:** Humber Polytechnic  
**Team:** Jiteshwar Bhagat (N10020493) & Ruchi Shah (N10020731)

---

## 📊 Project Overview

This project develops a **translation recommendation system** that:
- Matches English sentences to their French translations
- Compares three machine learning algorithms
- Evaluates accuracy, confidence scores, and training time
- Uses TF-IDF character n-gram feature extraction
- Provides actionable recommendations for model selection

### Quick Results
| Metric | KNN | Naive Bayes | Random Forest |
|--------|-----|-------------|---------------|
| **Accuracy** | 100% | 100% | 100% |
| **Training Time** | 0.0012s | 0.0036s | 0.1101s |
| **Avg Confidence** | 1.0000 | 0.0335 | 0.2592 |
| **Speed Rank** | 🥇 Fastest | 🥈 Fast | 🥉 Slowest |

**Recommendation:** **KNN** for this project (combines perfect accuracy with fastest training)

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Git (for version control)
- Virtual environment (recommended)

### Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/alexiscoder28/Language-translation-model-using-NLP.git
cd Language-translation-model-using-NLP
```

#### 2. Create Virtual Environment
```bash
# Create venv
python -m venv venv

# Activate venv
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

#### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

#### 4. Run the Notebook
```bash
jupyter notebook notebooks/Enhanced_3_Models_Comparison.ipynb
```

---

## 📁 Project Structure

```
Language-translation-model-using-NLP/
├── README.md                    # This file
├── CONTRIBUTING.md              # Contributor guidelines
├── requirements.txt             # Python dependencies
├── data/
│   └── translation_corpus.csv   # 67 English-French sentence pairs
├── notebooks/
│   └── Enhanced_3_Models_Comparison.ipynb  # Main analysis notebook
├── results/
│   ├── model_metrics.csv        # Performance metrics
│   └── visualizations/          # Generated plots
└── src/                         # (Planned) Modular code
    ├── preprocessor.py
    ├── model_trainer.py
    └── evaluator.py
```

---

## 📚 Methodology

### 1. **Data Loading & Preprocessing**
   - Dataset: 67 English-French sentence pairs
   - Preprocessing: Lowercase, strip whitespace
   - Encoding: UTF-8

### 2. **Feature Extraction**
   - **Method:** TF-IDF (Term Frequency-Inverse Document Frequency)
   - **N-grams:** Character-level 2-3 grams
   - **Features:** 500 maximum features
   - **Sparsity:** 95.31% (typical for text data)

### 3. **Model Training**
Three algorithms compared on the same feature matrix:

#### KNN (K-Nearest Neighbors)
- **Type:** Memory-based / Instance-based learning
- **Parameters:** n_neighbors=1, metric=cosine
- **Principle:** Find the most similar sentence vector

#### Naive Bayes
- **Type:** Probabilistic model
- **Algorithm:** Multinomial Naive Bayes
- **Assumption:** Feature independence
- **Output:** Probability distribution

#### Random Forest
- **Type:** Ensemble learning
- **Components:** 100 decision trees
- **Parameters:** max_depth=15, random_state=42
- **Strength:** Captures feature interactions

### 4. **Evaluation**
- **Metric:** Exact-match accuracy (retrieved translation == ground truth)
- **Test Set:** 20 sentences from corpus
- **Confidence Scores:** Model-specific probability/similarity scores

---

## 📈 Key Findings

### Accuracy
All three models achieved **100% accuracy** on the test set:
- **KNN:** 20/20 correct ✓
- **Naive Bayes:** 20/20 correct ✓
- **Random Forest:** 20/20 correct ✓

### Training Speed
Significant differences in computational efficiency:

| Rank | Model | Time | Relative Speed |
|------|-------|------|----------------|
| 1st 🥇 | KNN | 0.0012s | ~1× (baseline) |
| 2nd 🥈 | Naive Bayes | 0.0036s | ~3× slower |
| 3rd 🥉 | Random Forest | 0.1101s | ~92× slower |

### Confidence Scores
Models use different scales; direct comparison not applicable:
- **KNN (Cosine Similarity):** Range [0, 1], Mean = 1.0000
- **Random Forest (Probability):** Range [0.0986, 0.3481], Mean = 0.2592
- **Naive Bayes (Probability):** Range [0.0294, 0.0346], Mean = 0.0335

---

## 🎯 Recommendations

### Use **KNN** When:
✅ Speed is critical  
✅ Dataset is small-to-medium  
✅ Interpretability is important  
✅ You need to explain why a match was found  

### Use **Naive Bayes** When:
✅ Fast training needed  
✅ Probabilistic output required  
✅ Limited computational resources  
✅ Text classification is primary task  

### Use **Random Forest** When:
✅ Maximum accuracy required  
✅ Feature interactions matter  
✅ Longer training time acceptable  
✅ Feature importance rankings needed  

### **Best Choice for This Project:**
**KNN** ⭐
- Fastest training (0.0012s)
- Perfect accuracy (100%)
- Easiest to interpret
- Ideal for small, clean corpus

---

## 🔄 Test Cases & Examples

### Example 1: Common Greeting
```
Input:  "how are you"
Output: "comment allez vous"

Model Confidence:
- KNN:          1.0000  ✓
- Random Forest: 0.3460
- Naive Bayes:   0.0336
```

### Example 2: Polite Expression
```
Input:  "thank you very much"
Output: "merci beaucoup"

Model Confidence:
- KNN:          1.0000  ✓
- Random Forest: 0.2547
- Naive Bayes:   0.0336
```

### Example 3: Question
```
Input:  "what is your name"
Output: "quel est votre nom"

Model Confidence:
- KNN:          1.0000  ✓
- Random Forest: 0.2593
- Naive Bayes:   0.0333
```

---

## 📊 Visualizations

The project includes comprehensive visualizations:
- Training time comparison (bar chart)
- Accuracy comparison (bar chart)
- Confidence score distribution (histogram)
- Model comparison matrix (heatmap)
- Individual query results (horizontal bar plots)

All visualizations are saved in `results/visualizations/`

---

## 🛠️ Technologies & Libraries

| Category | Tools |
|----------|-------|
| **Data Handling** | pandas, numpy |
| **ML & Models** | scikit-learn |
| **Text Processing** | sklearn.feature_extraction |
| **Visualization** | matplotlib, seaborn |
| **Environment** | Jupyter Notebook, Python 3.8+ |

---

## 📝 How to Use This Project

### For Learning
1. Read the README to understand the project
2. Review the notebooks for step-by-step explanation
3. Experiment with different:
   - Vectorizers (TF-IDF vs CountVectorizer)
   - N-gram ranges
   - Model parameters
   - Feature numbers

### For Extension
1. Add more language pairs (e.g., Spanish, German)
2. Test on larger datasets
3. Implement additional models (SVM, Neural Networks)
4. Develop a web interface
5. Create a production API

### For Contribution
See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 🐛 Known Limitations

1. **Small Corpus:** Only 67 sentence pairs (toy dataset)
2. **Simple Features:** Character n-grams may not capture semantic meaning
3. **Exact Match Only:** Doesn't handle partial matches or paraphrases
4. **Language Pair:** English-French only in current version
5. **No Context:** Each sentence evaluated independently

### Future Improvements
- [ ] Scale to thousands of sentence pairs
- [ ] Implement semantic features (Word2Vec, BERT)
- [ ] Add support for multiple language pairs
- [ ] Develop fuzzy matching for partial translations
- [ ] Create web UI for interactive testing
- [ ] Deploy as REST API

---

## 📄 Licensing

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for:
- How to fork and clone
- Development workflow
- Code standards
- Commit guidelines
- Pull request process

### Contributors
- **Jiteshwar Bhagat** (N10020493)
- **Ruchi Shah** (N10020731)

Want to join? Open an issue or submit a pull request!

---

## 📞 Questions & Support

- 📧 **Email:** Contact via GitHub
- 💬 **Discussions:** Use GitHub Discussions tab
- 🐛 **Bug Reports:** Create an Issue with "bug" label
- 💡 **Feature Requests:** Create an Issue with "enhancement" label

---

## 📚 References

### Papers & Articles
- Tfidf Vectorizer Documentation: [scikit-learn](https://scikit-learn.org/stable/modules/feature_extraction.html#tfidf-term-weighting)
- K-Nearest Neighbors: [KNN Overview](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm)
- Naive Bayes: [Probabilistic Learning](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
- Random Forest: [Ensemble Methods](https://en.wikipedia.org/wiki/Random_forest)

### Related Projects
- Machine Translation: Hugging Face Transformers
- NLP Tasks: NLTK, spaCy
- Deep Learning: PyTorch, TensorFlow

---

## 📊 Project Statistics

- **Repository:** Language-translation-model-using-NLP
- **Total Sentences:** 67 English-French pairs
- **Feature Dimension:** 500 TF-IDF features per sentence
- **Model Accuracy:** 100% (3/3 models)
- **Total Training Time:** 0.1149s (all models combined)
- **Project Status:** ✅ Complete & Active

---

## 🎓 Learning Outcomes

After completing this project, you should understand:

1. ✅ How to apply machine learning for NLP tasks
2. ✅ Feature extraction techniques (TF-IDF, n-grams)
3. ✅ Algorithm comparison methodology
4. ✅ Model evaluation metrics
5. ✅ Trade-offs between accuracy, speed, and interpretability
6. ✅ How to structure reproducible ML projects
7. ✅ Professional GitHub workflow and documentation

---

## 🎉 Acknowledgments

- **Humber Polytechnic** - Course platform and support
- **Course Instructors** - Project guidance
- **scikit-learn Community** - Excellent ML library
- **Contributors** - For improvements and suggestions

---

**Last Updated:** January 2025  
**Status:** ✅ Active Development  
**Version:** 1.0.0
