# Contributor Guide: Language Translation Model using NLP

## Table of Contents
1. [Getting Started](#getting-started)
2. [Repository Structure](#repository-structure)
3. [Development Workflow](#development-workflow)
4. [Code Standards](#code-standards)
5. [Commit Guidelines](#commit-guidelines)
6. [Pull Request Process](#pull-request-process)

---

## Getting Started

### Prerequisites
- Python 3.8+
- Git
- GitHub account with access to the repository

### Initial Setup

#### 1. Fork & Clone the Repository
```bash
# Fork on GitHub first, then:
git clone https://github.com/YOUR_USERNAME/Language-translation-model-using-NLP.git
cd Language-translation-model-using-NLP

# Add upstream remote to stay in sync
git remote add upstream https://github.com/alexiscoder28/Language-translation-model-using-NLP.git
git remote -v  # Verify both origin and upstream
```

#### 2. Create a Virtual Environment
```bash
python -m venv venv

# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

#### 3. Create Your Feature Branch
```bash
# Sync with latest upstream changes
git fetch upstream
git checkout main
git merge upstream/main

# Create your branch (use descriptive names)
git checkout -b feature/your-feature-name
# OR
git checkout -b bugfix/issue-description
# OR
git checkout -b enhancement/improvement-name
```

---

## Repository Structure

### Current Structure (Before Improvement)
```
Language-translation-model-using-NLP/
└── Enhanced_3_Models_Comparison.ipynb
```

### Recommended Structure (After Improvement)
```
Language-translation-model-using-NLP/
├── README.md                          # Project overview
├── CONTRIBUTING.md                    # This file
├── LICENSE                            # MIT or similar
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git ignore rules
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
├── data/
│   ├── translation_corpus.csv         # Dataset
│   └── README.md                      # Data description
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   └── 03_model_comparison.ipynb
├── src/
│   ├── __init__.py
│   ├── data_loader.py
│   ├── preprocessor.py
│   ├── model_trainer.py
│   └── evaluator.py
├── results/
│   ├── model_metrics.csv
│   └── visualizations/
├── tests/
│   ├── __init__.py
│   ├── test_preprocessor.py
│   └── test_model_trainer.py
└── docs/
    ├── project_report.md
    └── methodology.md
```

---

## Development Workflow

### Step 1: Create Your Branch
```bash
git checkout -b feature/enhanced-model-comparison
```

### Step 2: Make Your Changes
- Modify existing notebooks or create new ones
- Follow the code standards (see below)
- Test your code locally
- Document your changes

### Step 3: Commit with Clear Messages
```bash
git add .
git commit -m "type: brief description

More detailed explanation if needed.
- Point 1
- Point 2

Fixes #issue_number (if applicable)"
```

### Step 4: Keep Branch Updated
```bash
# Fetch latest from upstream
git fetch upstream

# Rebase or merge (rebase preferred)
git rebase upstream/main
```

### Step 5: Push to Your Fork
```bash
git push origin feature/enhanced-model-comparison
```

### Step 6: Create Pull Request on GitHub
- Go to the original repository
- Click "New Pull Request"
- Select your fork and branch
- Fill in the PR template with:
  - **Title**: Clear, concise description
  - **Description**: What changed and why
  - **Linked Issues**: Reference any related issues
  - **Type**: Enhancement / Bug Fix / Documentation

---

## Code Standards

### Python Code Style
- **PEP 8 Compliance**: Use `flake8` or `pylint`
  ```bash
  pip install flake8
  flake8 src/
  ```

### Notebook Standards
1. **Cell Organization**: Group related cells with markdown headers
2. **Comments**: Explain complex logic
3. **No Hardcoded Paths**: Use relative paths or config files
4. **Clear Outputs**: Remove unnecessary print statements
5. **Version Compatibility**: Test on Python 3.8+

### Example Notebook Structure
```python
# Cell 1: Imports & Setup
import pandas as pd
import numpy as np
from sklearn.preprocessing import TfidfVectorizer
# ... other imports

# Cell 2: Configuration
DATA_PATH = '../data/translation_corpus.csv'
RANDOM_SEED = 42
TEST_SIZE = 0.2

# Cell 3: Load Data
df = pd.read_csv(DATA_PATH)
print(f"Loaded {len(df)} samples")

# Cell 4: Explore Data
print(df.head())
print(f"Shape: {df.shape}")

# Cell 5: Preprocess
# ... preprocessing logic

# Cell 6: Train Models
# ... training logic

# Cell 7: Evaluate
# ... evaluation logic

# Cell 8: Visualize Results
# ... visualization logic
```

### Documentation Standards
- Add docstrings to all functions (Google/NumPy style)
- Include type hints where applicable
- Document assumptions and limitations

---

## Commit Guidelines

### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types
- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Formatting (no code change)
- **refactor**: Code restructuring (no feature change)
- **perf**: Performance improvement
- **test**: Adding/updating tests
- **chore**: Build scripts, dependencies

### Examples
```bash
# Feature
git commit -m "feat(models): add gradient boosting model comparison"

# Bug fix
git commit -m "fix(preprocessor): handle special characters in text"

# Documentation
git commit -m "docs: update README with new model results"

# Refactor
git commit -m "refactor(trainer): extract model initialization into separate function"
```

---

## Pull Request Process

### Before Submitting PR

1. **Self-Review Your Code**
   - Does it solve the problem?
   - Are there any obvious issues?
   - Is it well-documented?

2. **Run Tests**
   ```bash
   python -m pytest tests/
   ```

3. **Update Documentation**
   - Update README if needed
   - Add to CHANGELOG.md
   - Document new parameters/features

4. **Check for Common Issues**
   - No hardcoded credentials
   - No large files (>100MB)
   - No personal data
   - Proper .gitignore coverage

### PR Description Template
```markdown
## Description
Brief description of what this PR does.

## Type of Change
- [ ] Bug fix (fixes an issue)
- [ ] New feature (adds functionality)
- [ ] Breaking change (alters existing functionality)
- [ ] Documentation update

## Related Issues
Fixes #123
Related to #456

## Changes Made
- Change 1
- Change 2
- Change 3

## Testing
- [ ] Tested locally
- [ ] Added unit tests
- [ ] All tests pass

## Screenshots/Results (if applicable)
Include any relevant plots or metrics.

## Checklist
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests added/updated
```

---

## Common Contributor Tasks

### Adding a New Model
1. Create feature branch: `git checkout -b feature/add-svm-model`
2. Implement model in notebook or `src/model_trainer.py`
3. Add evaluation metrics
4. Update documentation
5. Submit PR with results

### Fixing a Bug
1. Create bugfix branch: `git checkout -b bugfix/fix-preprocessing-error`
2. Add a test that reproduces the bug
3. Fix the bug
4. Verify test passes
5. Submit PR with before/after comparison

### Improving Documentation
1. Create branch: `git checkout -b docs/improve-readme`
2. Update relevant markdown files
3. Check formatting renders correctly
4. Submit PR

---

## Useful Git Commands

```bash
# View branch status
git status

# See commit history
git log --oneline --graph --all

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# Stash uncommitted changes
git stash

# Apply stashed changes
git stash pop

# See changes before committing
git diff

# See changes in staged files
git diff --staged

# Update local branch from upstream
git pull upstream main --rebase

# Clean up local branches
git branch -d feature/finished-feature
```

---

## Getting Help

- **Questions?** Open a GitHub Discussion or Issue
- **Bug Report?** Use the bug report issue template
- **Feature Request?** Use the feature request issue template
- **Stuck?** Comment on your PR, and maintainers will help

---

## Code of Conduct

- Be respectful to all contributors
- Provide constructive feedback
- Help others learn and grow
- Report issues in a professional manner

---

## Recognition

All contributors will be:
- Listed in CONTRIBUTORS.md
- Credited in project releases
- Recognized in commit history

Thank you for contributing! 🎉
