# 🧠 ML Intelligence Lab
## MATH 461 — Advanced Machine Learning & Research Laboratory

**Learn • Visualize • Experiment • Innovate**

**ML Intelligence Lab** is an interactive learning environment for **MATH 461 – Fundamentals of Machine Learning**. It brings mathematical foundations, machine learning concepts, algorithm demonstrations, visualizations, simulations, Python learning resources, practical applications, and assessment activities together in one browser-based laboratory.

The platform helps students move from mathematical theory to an intuitive understanding of how machine learning methods work.

<p align="center">
  <a href="https://math461-ml-lab.vercel.app/"><strong>🌐 Open the Live Website</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/esha949711-crypto/math461-machine-learning-lab"><strong>💻 View Source Code</strong></a>
</p>

---

## 🎨 Design System — Burgundy Royale

The website uses a refined **Deep Burgundy × Royal Wine × Champagne Gold × Warm Ivory** visual identity. The theme is applied throughout the interface, including navigation, page backgrounds, cards, buttons, borders, interactive controls, highlights, and typography.

| Design role | Color | Hex |
|---|---|---|
| Deep background | Deep Burgundy | `#10070D` |
| Secondary background | Burgundy Noir | `#1B0B14` |
| Card surface | Rich Wine | `#2B101C` |
| Elevated surface | Plum Wine | `#421A2D` |
| Burgundy accent | Royal Wine | `#6B233D` |
| Primary accent | Champagne Gold | `#D8B68A` |
| Highlight accent | Soft Champagne | `#F0D7B5` |
| Supporting text | Muted Mauve | `#C4AFAF` |
| Main text | Warm Ivory | `#F8F1EA` |

**Typography**
- **Cormorant Garamond** — elegant display headings.
- **Plus Jakarta Sans** — readable interface and body text.
- **JetBrains Mono** — code and technical values.

The visual approach combines dark, layered surfaces with restrained champagne-gold accents, warm readable text, subtle glow effects, and responsive layouts.

---

## 🎯 Project Objectives

- Explain core machine learning concepts and mathematical foundations.
- Make algorithms easier to understand through interactive visual demonstrations.
- Explore supervised and unsupervised learning methods.
- Experiment with model parameters and observe their effects.
- Compare machine learning approaches and evaluation measures.
- Connect course concepts with practical applications.
- Support revision, assessment, and viva preparation.

---

## ✨ Platform Features

The website organizes its learning experience into **18 navigation destinations**.

### 🧠 1. Machine Learning Foundations
Introductions to machine learning, supervised and unsupervised learning, inductive bias, data representation, and the Scikit-learn estimator workflow.

### 📐 2. Mathematical Foundations
Learning resources and interactive demonstrations for linear algebra, vectors and matrices, eigenvalues, vector calculus, gradient descent, probability, and Bayes' theorem.

### 🧪 3. Data Laboratory
Data acquisition, data wrangling, missing values, outlier handling, feature engineering, scaling, training and validation, cross-validation, and data leakage prevention.

### 📊 4. Supervised Learning
Core algorithms include:
- Linear Regression
- Logistic Regression
- k-Nearest Neighbors (kNN)
- Naive Bayes
- Support Vector Machines (SVM)
- Decision Trees
- Random Forest

### 🔍 5. Unsupervised Learning and Computer Vision
Explores k-Means clustering, Principal Component Analysis (PCA), manifold learning, dimensionality reduction, and face-detection concepts.

### 📈 6. Interactive Visualization Gallery
Visual explanations of decision boundaries, classification regions, regression surfaces, clustering, and dimensionality reduction, including interactive 2D and 3D views.

### 🎞️ 7. Algorithm Animation Laboratory
Step-by-step demonstrations of:
1. kNN distance and voting
2. Naive Bayes posterior probability
3. Linear Regression gradient descent
4. Logistic Regression sigmoid
5. SVM margin identification
6. Decision Tree splitting
7. Random Forest voting
8. k-Means centroid optimization

### ⚙️ 8. Dynamic Simulation Laboratory
Interactive demonstrations covering regression, classification, clustering, dimensionality reduction, manifold learning, and face detection.

### 🧩 9. What-If Playground
Experiment with model settings, compare baseline and modified configurations, and examine how parameter changes affect model behavior.

### ⚖️ 10. Algorithm Comparison Workbench
Explore classification, regression, clustering, and dimensionality-reduction methods using relevant evaluation measures.

### 🌍 11. Real-World Applications
Examples and learning activities related to academic performance, industrial and supply-chain analytics, healthcare classification, natural language processing, spam detection, computer vision, and genomics.

### 🖥️ 12. Digital Artifact Gallery
Interactive learning tools and applied demonstrations, including:
- Student Performance Studio
- Customer Segmentation Studio
- House Price Estimator
- Naive Bayes Spam / News Classifier
- Model Evaluation Workbench

### 🐍 13. Python and Scikit-learn Laboratory
Practical code examples with explanations of implementation steps, libraries, algorithms, and outputs.

### 🗂️ 14. Dataset Repository
Dataset references and examples for practicing data exploration, preprocessing, and machine learning workflows.

### 📝 15. Assessment Centre
Conceptual and numerical practice questions, topic-based revision, interactive assessment, and viva preparation.

### 🚀 16. Semester Project
An end-to-end project learning pathway covering problem definition, data preparation, model development, evaluation, and interpretation.

### 📚 17. About and References
Project background, academic context, and further learning resources.

### 🧭 18. Unsupervised Learning Navigation
A dedicated navigation destination that opens the relevant learning area and selects unsupervised-learning content.

---

## 🏭 Applied Machine Learning Project

### 📦 Inventory Anomaly Detection System

The project connects course concepts with an applied inventory anomaly-detection workflow. Its objective is to identify unusual inventory patterns that may require further review.

The workflow covers:
1. Problem definition
2. Dataset acquisition
3. Exploratory data analysis
4. Data preprocessing
5. Feature engineering
6. Model and method selection
7. Training and validation
8. Model evaluation
9. Result interpretation
10. Decision support

Anomaly flags are indicators for investigation, not automatically confirmed errors or fraud.

---

## 🛠️ Technology Stack

| Technology | Role |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling, layout, and responsive presentation |
| JavaScript | Navigation, interactions, and visual demonstrations |
| Tailwind CSS CDN | Utility-based styling |
| KaTeX | Mathematical notation rendering |
| Plotly.js | Interactive charts and 2D/3D visualizations |
| Google Fonts | Interface typography |
| Python | Supporting machine learning examples and experiments |
| Scikit-learn, NumPy, Pandas | Python learning and ML workflows |
| GitHub | Source control and project hosting |
| Vercel | Website deployment |

> **Architecture note:** The current website is a static, single-page application. Its main HTML, CSS, and JavaScript are contained in `index.html`. Python and machine learning libraries are referenced as learning technologies; they are not a server-side backend for this website.

---

## 📁 Repository Structure

```text
math461-machine-learning-lab/
├── index.html   # Main website (HTML, embedded CSS and JavaScript)
└── README.md    # Project documentation
```

The repository currently uses a compact single-file website structure. Separate `css/`, `js/`, and `assets/` directories are not required by the current implementation.

---

## 💻 Run Locally

1. Clone or download this repository.
2. Open the project folder in your code editor.
3. Open `index.html` in a modern web browser.
4. For a local development workflow, you can use a development server such as the VS Code Live Server extension.

The website loads several libraries and fonts from external CDNs. An internet connection is therefore needed for all externally hosted styling, fonts, charts, and math-rendering features to load.

No Python environment is required to open the static website. Python is relevant to the separate code examples and machine learning experiments presented as learning resources.

---

## 🎓 Academic Information

| Field | Details |
|---|---|
| Student | Esha Khurram |
| Roll Number | BSE-23-13 |
| Program | BS Mathematics |
| Semester | VII |
| Course | MATH 461 – Fundamentals of Machine Learning |
| Instructor | Prof. Dr. Imran Javaid |
| Department | CASPAM |
| University | Bahauddin Zakariya University, Multan |
| Academic Session | Fall 2026 |

---

## 📖 References and Further Reading

- Hastie, Tibshirani, and Friedman — *The Elements of Statistical Learning*.
- Christopher M. Bishop — *Pattern Recognition and Machine Learning*.
- Aurélien Géron — *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow*.
- Tom M. Mitchell — *Machine Learning*.
- [Scikit-learn documentation](https://scikit-learn.org/stable/).
- Viola and Jones — *Rapid Object Detection using a Boosted Cascade of Simple Features* (2001).

---

## 💡 Project Vision

**ML Intelligence Lab** aims to make machine learning education more visual, experimental, and accessible. Students can study the mathematical ideas behind algorithms, observe how models behave, experiment with parameters, compare methods, and connect classroom learning with practical problems.

**From Mathematical Foundations to Intelligent Applications.**

---

## 👩‍💻 Developed By

**Esha Khurram**  
BS Mathematics — Semester VII  
CASPAM, Bahauddin Zakariya University  
Multan, Pakistan

**Course:** MATH 461 – Fundamentals of Machine Learning  
**Instructor:** Prof. Dr. Imran Javaid

---

<p align="center">
  <strong>🧠 ML INTELLIGENCE LAB</strong><br>
  <em>Deep Burgundy • Royal Wine • Champagne Gold</em><br>
  Learn • Visualize • Experiment • Innovate
</p>
