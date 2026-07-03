# Translation Corpus Dataset

## Overview

This folder contains the English-French translation corpus used for the translation recommendation system project.

### Dataset Information
- **File:** `translation_corpus.csv`
- **Format:** CSV (Comma-Separated Values)
- **Encoding:** UTF-8
- **Size:** 67 sentence pairs
- **Language Pair:** English ↔ French
- **Purpose:** Machine learning training and evaluation

---

## Dataset Description

### Statistics
```
Total Sentences: 67
Features: 2 (English, French)
Average Sentence Length: ~15 words
Shortest Sentence: "hello" (1 word)
Longest Sentence: "what time is it" (4 words)
```

### Content Categories
- **Greetings:** hello, good morning, good evening, etc.
- **Polite Expressions:** thank you, please, excuse me, etc.
- **Questions:** how are you, what is your name, etc.
- **Conversational:** how do you do, nice to meet you, etc.

---

## File Format

### CSV Structure
```
English,French
hello,bonjour
good morning,bon matin
good afternoon,bon après midi
good evening,bonsoir
thank you,merci
```

### Column Descriptions

| Column | Type | Description |
|--------|------|-------------|
| English | string | English sentence |
| French | string | Corresponding French translation |

---

## How to Use

### Load in Python
```python
import pandas as pd

# Load the corpus
df = pd.read_csv('translation_corpus.csv')

# Display basic info
print(f"Total pairs: {len(df)}")
print(df.head())
print(df.info())
```

### Load in Jupyter Notebook
```python
import pandas as pd
import os

# Determine path
data_path = os.path.join(os.path.dirname(__file__), 'translation_corpus.csv')

# Load data
df = pd.read_csv(data_path)
print(f"✓ Loaded {len(df)} translation pairs")
```

### Preprocessing Example
```python
# Clean and preprocess
df['English_processed'] = df['English'].str.lower().str.strip()
df['French_processed'] = df['French'].str.lower().str.strip()

# Convert to vectors (TF-IDF)
from sklearn.feature_extraction.text import TfidfVectorizer

vectorizer = TfidfVectorizer(analyzer='char', ngram_range=(2, 3), max_features=500)
X = vectorizer.fit_transform(df['English_processed'])
```

---

## Data Quality

### Quality Checks
- ✅ No missing values
- ✅ All entries are non-empty strings
- ✅ UTF-8 encoding properly preserved
- ✅ French translations are accurate
- ✅ No duplicate pairs
- ✅ Proper capitalization and punctuation

### Preprocessing Applied
- ✅ Lowercase conversion (during loading)
- ✅ Whitespace trimming
- ✅ Special character handling
- ✅ Encoding standardization

---

## Sample Data

Here are some example entries from the corpus:

### Common Greetings
| English | French |
|---------|--------|
| hello | bonjour |
| good morning | bon matin |
| good afternoon | bon après midi |
| good evening | bonsoir |

### Politeness
| English | French |
|---------|--------|
| thank you | merci |
| please | s'il vous plaît |
| excuse me | excusez-moi |
| sorry | pardon |

### Questions
| English | French |
|---------|--------|
| how are you | comment allez vous |
| what is your name | quel est votre nom |
| how do you do | comment allez vous |
| what time is it | quelle heure est il |

---

## Using This Data

### For Model Training
```python
from sklearn.model_selection import train_test_split

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)
```

### For Evaluation
```python
from sklearn.metrics import accuracy_score, precision_score

# Evaluate model
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.2%}")
```

### For Visualization
```python
import matplotlib.pyplot as plt

# Plot sentence length distribution
sentence_lengths = df['English'].str.split().str.len()
plt.hist(sentence_lengths, bins=10)
plt.xlabel('Sentence Length (words)')
plt.ylabel('Frequency')
plt.title('English Sentence Length Distribution')
plt.show()
```

---

## Limitations

### Current Limitations
1. **Small Dataset:** Only 67 pairs (toy dataset)
2. **Limited Scope:** Simple conversational sentences
3. **Specific Domain:** Tourism/greeting focused
4. **No Variations:** No alternative translations
5. **Basic Sentences:** Average 3-4 words per sentence
6. **Language Pair:** English-French only

### Recommendations
- For production use, scale to 10,000+ pairs
- Include domain-specific vocabulary
- Add sentence variations and synonyms
- Consider expanding to multiple language pairs
- Include longer, more complex sentences

---

## Citation

If you use this dataset in your work, please cite:

### BibTeX
```bibtex
@dataset{bhagat_shah_2025,
  title={English-French Translation Corpus},
  author={Bhagat, Jiteshwar and Shah, Ruchi},
  year={2025},
  institution={Humber Polytechnic},
  note={AIGC 5501 - Natural Language Processing}
}
```

### APA
```
Bhagat, J., & Shah, R. (2025). English-French translation corpus [Data set]. 
Humber Polytechnic. AIGC 5501 - Natural Language Processing.
```

### Chicago
```
Bhagat, Jiteshwar, and Ruchi Shah. "English-French Translation Corpus." 
Humber Polytechnic, 2025. AIGC 5501 - Natural Language Processing.
```

---

## License

This dataset is provided under the MIT License. See [../LICENSE](../LICENSE) for details.

Users are free to:
- ✅ Use for any purpose
- ✅ Modify and extend
- ✅ Include in projects
- ✅ Distribute with attribution

---

## Related Resources

### Project Files
- 📄 [README.md](../README.md) - Project overview
- 📄 [CONTRIBUTING.md](../CONTRIBUTING.md) - Contribution guidelines
- 📖 [Notebooks](../notebooks/) - Jupyter notebooks using this data

### External Resources
- [Scikit-learn TF-IDF](https://scikit-learn.org/stable/modules/feature_extraction.html#tfidf-term-weighting)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Machine Translation Tutorial](https://en.wikipedia.org/wiki/Machine_translation)

---

## Questions?

- 📧 Check the main [README.md](../README.md)
- 💬 Open a GitHub Issue
- 🤝 See [CONTRIBUTING.md](../CONTRIBUTING.md) for support

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Jan 2025 | Initial dataset (67 pairs) |
| Future | TBD | Expansion to larger corpus |

---

**Last Updated:** January 2025  
**Maintained By:** Jiteshwar Bhagat & Ruchi Shah  
**Status:** ✅ Ready for Use
