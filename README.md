# ML Mastery — Projects Portfolio

5-month machine learning journey from foundations to production LLMs.
Each project includes a Jupyter notebook with full implementation, analysis, and results.

## Structure

```
ml-projects/
├── month1-foundations/
│   ├── week3-traditional-ml/        # 15 projects (3 per algorithm)
│   │   ├── 01-linear-regression/
│   │   ├── 02-logistic-regression/
│   │   ├── 03-decision-trees/
│   │   ├── 04-random-forest/
│   │   └── 05-knn/
│   └── week4-traditional-ml/        # 15 projects
│       ├── 06-svm/
│       ├── 07-naive-bayes/
│       ├── 08-kmeans/
│       ├── 09-xgboost/
│       └── 10-pca/
├── month2-deep-learning/
│   ├── week5-neural-networks-mlp/   # 3 projects
│   ├── week6-cnns/                  # 9 projects (VGG, ResNet, more)
│   ├── week7-rnns-lstms-grus/       # 9 projects (RNN, LSTM, GRU)
│   └── week8-generative-models/     # 9 projects (AE, GAN, U-Net)
├── month3-nlp-transformers/         # Coming soon
├── month4-llm-development/          # Coming soon
└── month5-llmops-safety/            # Coming soon
```

## Project List

### Month 1 — Foundations (30 projects)

| # | Algorithm | Project | Type |
|---|-----------|---------|------|
| 1 | Linear Regression | Predict Air Quality Index from weather sensors | Regression |
| 2 | Linear Regression | Estimate turbine engine remaining useful life (NASA) | Regression |
| 3 | Linear Regression | Forecast hourly energy consumption of power grid | Regression |
| 4 | Logistic Regression | Predict satellite component failure from telemetry | Classification |
| 5 | Logistic Regression | Classify river water potability from chemical data | Classification |
| 6 | Logistic Regression | Detect fraudulent insurance claims | Classification |
| 7 | Decision Trees | Predict employee burnout risk from workplace surveys | Classification |
| 8 | Decision Trees | Classify mushroom edibility from physical features | Classification |
| 9 | Decision Trees | Diagnose vehicle engine failure from OBD-II sensors | Classification |
| 10 | Random Forest | Predict concrete compressive strength from mix | Regression |
| 11 | Random Forest | Classify asteroid hazard level from orbital params | Classification |
| 12 | Random Forest | Predict flight delay duration from airport/weather | Regression |
| 13 | KNN | Identify rock/mineral type from spectral analysis | Classification |
| 14 | KNN | Recommend similar recipes from ingredient profiles | Recommendation |
| 15 | KNN | Detect network intrusion types from packet features | Classification |
| 16 | SVM | Classify brain tumor type from MRI features | Classification |
| 17 | SVM | Handwritten Devanagari character recognition | Classification |
| 18 | SVM | Detect semiconductor wafer defects | Classification |
| 19 | Naive Bayes | Classify legal documents by case type | NLP |
| 20 | Naive Bayes | Detect fake product reviews from text | NLP |
| 21 | Naive Bayes | Language identification from text snippets | NLP |
| 22 | K-Means | Segment satellite images for urban planning | Clustering |
| 23 | K-Means | Group network traffic for threat profiling | Clustering |
| 24 | K-Means | Cluster gene expression for cancer subtyping | Clustering |
| 25 | XGBoost | Predict 30-day hospital readmission risk | Classification |
| 26 | XGBoost | Rank e-commerce search results by purchase probability | Ranking |
| 27 | XGBoost | Predict taxi trip duration from GPS/traffic data | Regression |
| 28 | PCA | Eigenfaces: compress + reconstruct face images | Dimensionality Reduction |
| 29 | PCA | Reduce genomic features for disease prediction | Dimensionality Reduction |
| 30 | PCA | Visualize word embeddings in 2D (PCA vs t-SNE) | Visualization |

### Month 2 — Deep Learning (21 projects)

| # | Architecture | Project | Type |
|---|-------------|---------|------|
| 31 | MLP | Predict molecular solubility from chemical fingerprints | Regression |
| 32 | MLP | Credit risk scoring (MLP vs XGBoost) | Classification |
| 33 | MLP | Building energy consumption from smart meters | Regression |
| 34 | VGG | Classify art paintings by artistic movement | Image Classification |
| 35 | VGG | Food image recognition for dietary tracking | Image Classification |
| 36 | VGG | Plant species identification from leaf photos | Image Classification |
| 37 | ResNet | Detect structural cracks in bridges (drone imagery) | Image Classification |
| 38 | ResNet | Classify X-ray images for bone fracture detection | Medical Imaging |
| 39 | ResNet | Identify animal species from camera trap photos | Image Classification |
| 40 | CNN | Real-time traffic sign recognition (GTSRB) | Image Classification |
| 41 | CNN | Detect manufacturing defects in circuit boards | Defect Detection |
| 42 | CNN | Facial emotion recognition from expressions | Image Classification |
| 43 | RNN | Predict stock volatility from tick data | Time Series |
| 44 | RNN | Generate Indian classical music (MIDI) | Generation |
| 45 | RNN | Real-time anomaly detection in IoT sensor streams | Anomaly Detection |
| 46 | LSTM | Neural machine translation (English to Hindi) | Seq2Seq |
| 47 | LSTM | Predictive text for regional Indian languages | NLP |
| 48 | LSTM | Predict remaining battery charge from usage | Time Series |
| 49 | GRU | Classify human activities from accelerometer | Classification |
| 50 | GRU | Forecast air pollution 24 hours ahead | Time Series |
| 51 | GRU | Detect cardiac arrhythmia from ECG signals | Medical |
| 52 | Autoencoder | Compress and denoise ECG signals | Signal Processing |
| 53 | Autoencoder | Anomaly detection in industrial vibration data | Anomaly Detection |
| 54 | Autoencoder | Image denoising for astronomical photographs | Image Processing |
| 55 | GAN | Generate synthetic medical images for rare diseases | Generation |
| 56 | SRGAN | Image super-resolution for satellite imagery | Super Resolution |
| 57 | CycleGAN | Style transfer between art periods | Style Transfer |
| 58 | U-Net | Segment brain tumors in MRI scans (BraTS) | Segmentation |
| 59 | U-Net | Segment buildings/roads from satellite images | Segmentation |
| 60 | U-Net | Segment cells in microscopy images | Segmentation |

## Tech Stack

- **Python 3.10+**
- **Libraries:** NumPy, Pandas, Matplotlib, Seaborn, scikit-learn
- **Deep Learning:** PyTorch, torchvision
- **Environment:** Google Colab (GPU), VS Code (local)

## How to Run

Each project folder contains:
- `notebook.ipynb` — Main Jupyter notebook with full implementation
- `README.md` — Project description, dataset info, results summary

```bash
# Clone the repo
git clone https://github.com/AletiAdarsh/ml-projects.git

# Open any notebook in Colab or locally
jupyter notebook
```

## Progress

- [ ] Month 1: Foundations (0/30 projects)
- [ ] Month 2: Deep Learning (0/30 projects)
- [ ] Month 3: NLP & Transformers
- [ ] Month 4: LLM Development
- [ ] Month 5: LLMOps & Safety

---

Built as part of a 5-month ML mastery roadmap.
