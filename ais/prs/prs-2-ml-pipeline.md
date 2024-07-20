<h1 style="color: #ccc">Pattern Recognition Systems</h1>

# Machine Learning Pipeline

<div class="badge">
    <span class="key">Type</span>
    <span class="value">Course</span>
</div>
<div class="badge">
    <span class="key">Instructor</span>
    <span class="value">Zhu Fangming</span>
</div>
<div class="badge">
    <span class="key">Institution</span>
    <span class="value">NUS-ISS</span>
</div>
<div class="badge">
    <span class="key">Note Updated</span>
    <span class="value">2026-05-02</span>
</div>

## Pipeline

1.  Data Collection
    -   Integrate data from multiple sources
2.  EDA (Exploratory Data Analysis)
    -   May be repeated after data preprocessing to validate data distributions
3.  Data Preprocessing
4.  Feature Extraction
    -   Transform raw/unstructured data into feature vectors
    -   In deep learning, features are learnt automatically from raw data
5.  Feature Engineering
    -   Create and transform features from structured data using domain knowledge
6.  Train-Test Split
7.  Hyperparameter Search (optional)
    -   Search Strategy
        -   Grid Search
        -   Random Search
        -   Bayesian Optimisation
        -   Evolutionary Search
    -   Parameter Space Definition
        -   Feature Selection params (e.g., k)
        -   Dimensionality Reduction params (e.g., n_components)
        -   Model type (e.g., SVM, Random Forest, Logistic Regression)
        -   Model hyperparameters
    -   Cross Validation (per combination)
        -   Feature Scaling
        -   Feature Selection
        -   Dimensionality Reduction
        -   Imbalanced Data Handling (e.g., SMOTE)
        -   Training
        -   Evaluation
8.  Model Selection
9.  Final Model Training
10. Model Evaluation
    -   Evaluate on held-out test set

## Models

1.  A pattern is represented by a set of $d$ features, viewed as a $d$-dimensional feature vector.
    $$X=\begin{pmatrix}x_1\\x_2\\\vdots\\x_d\end{pmatrix}$$
2.  How do we model $p(y \mid x)$?
    -   $x$: input feature vector
    -   $y$: continuous value (regression) / class label (classification)
    -   $p(y \mid x)$: regression/classification model

## Data Preprocessing

1.  Data Transformation
    -   Data type conversion, format normalisation, unit standardisation
2.  Data Cleaning
    -   Fill in missing values, smooth noisy data, identify or remove outliers, and resolve inconsistencies
3.  Data Reduction
    -   Numerosity reduction - select/sample records

## Feature Engineering

1.  Single-feature transforms
    -   Mathematical transformation (log, square root, power)
    -   Binning and discretisation (e.g., age → age group)
    -   Encoding (e.g., one-hot)
    -   Date/time decomposition (extracting hour, day, month, season from timestamps)
2.  Multi-feature / cross-record transforms
    -   Aggregation (average transaction)
    -   Feature combination (interaction terms, ratios, polynomial features, e.g., BMI = weight/height^2)
3.  Guided by domain knowledge

## Train-Test Split

1.  The dataset is split into a training set and a held-out test set.
2.  The test set is used only for final model evaluation.

## Cross Validation

1.  K-fold cross-validation is applied within the training set.

### Feature Scaling

1.  Feature scaling techniques are important for many machine learning algorithms.
2.  Apply the same scaling parameters (fitted on training data) to the test set and new data.
3.  Normalisation (Min-Max Scaling)

    Scales values to the range $[0, 1]$
    $$X_{\text{norm}} = \frac{X-X_{\min}}{X_{\max}-X_{\min}}$$

4.  Standardisation (Z-score)

    Transforms values to have zero mean and unit variance
    $$z=\frac{x-\mu}{\sigma}$$

### Feature Selection

1.  Selects a subset of informative features from the original feature set.
2.  Reasons to reduce the number of features:
    -   Reduced computational complexity
    -   Improved generalisation
    -   Reduced risk of overfitting

### Dimensionality Reduction

1.  Curse of dimensionality &mdash; high-dimensional data causes sparsity and degrades model performance.
2.  Principal Component Analysis (PCA) and Linear Discriminant Analysis (LDA) are commonly used techniques for dimensionality reduction.
3.  LDA is a supervised method that uses known class labels to find linear discriminants maximising the ratio of between-class scatter to within-class scatter.

### Imbalanced Data

1.  Techniques for handling imbalanced data:
    -   Oversampling (e.g., SMOTE, random oversampling)
    -   Undersampling (e.g., random undersampling)
    -   Loss function adjustment (e.g., class weight adjustment, focal loss)
    -   Data augmentation
2.  Common in domains such as fraud detection, churn modelling, and anomaly detection.

### Data Augmentation

1.  Artificially increases the size and diversity of the training set by generating new samples, applied to all classes regardless of class balance.
2.  Traditional Approaches
    -   Tabular: bootstrapping, noise injection
    -   Image: flipping, cropping, rotation, scaling
    -   Text: random insertion/deletion, synonym replacement, back-translation
    -   Audio: noise injection, time stretching, pitch shifting
3.  Generative AI-Based Approaches
    -   GANs (Generative Adversarial Networks): Used for image, audio, and tabular synthesis, e.g., StyleGAN, CycleGAN, CTGAN
    -   VAEs (Variational Autoencoders): Learn latent representations to generate diverse samples
    -   Diffusion Models: High-quality image generation (e.g., Stable Diffusion)
    -   LLMs (e.g., GPT): Text paraphrasing and generation to expand training data; use prompts or fine-tuning to control output

## Model Evaluation

1.  Error Measures
2.  Overfitting
3.  Confusion Matrix
4.  ROC Curve
5.  Gains Chart/Lift Chart

### Overfitting

1.  We can get perfect classification performance on the training data by choosing a more complex model.
2.  Complex models are fitted to the particular training samples, rather than to the underlying data distribution.

### Generalisation

1.  Generalisation is defined as the ability of a classifier to produce correct results on novel patterns.
2.  How can we improve generalisation performance?
    -   More training examples (i.e., better estimates of the underlying data distribution).
    -   Simpler models tend to generalise better.

### Confusion Matrix

| Actual/Predicted | Positive | Negative | |
|:---|:---:|:---:|:---:|
| Positive | TP | FN<br>Type II Error | Sensitivity/Recall/TPR<br>$\frac{\text{TP}}{\text{TP}+\text{FN}}$ |
| Negative | FP<br>Type I Error | TN | Specificity/TNR<br>$\frac{\text{TN}}{\text{TN}+\text{FP}}$ |
| | Precision<br> $\frac{\text{TP}}{\text{TP}+\text{FP}}$ | Negative Predictive Value<br>$\frac{\text{TN}}{\text{TN}+\text{FN}}$ | Accuracy<br>$\frac{\text{TP}+\text{TN}}{\text{TP}+\text{TN}+\text{FP}+\text{FN}}$ |

1.  Precision
    $$
    \operatorname{Precision}=\frac{\text{TP}}{\text{TP}+\text{FP}}
    $$
2.  Negative Predictive Value
    $$
    \operatorname{NPV}=\frac{\text{TN}}{\text{TN}+\text{FN}}
    $$
3.  Sensitivity/Recall
    $$
    \operatorname{Sensitivity}=\frac{\text{TP}}{\text{TP}+\text{FN}}
    $$
4.  Specificity
    $$
    \operatorname{Specificity}=\frac{\text{TN}}{\text{TN}+\text{FP}}
    $$
5.  Accuracy
    $$
    \operatorname{Accuracy}=\frac{\text{TP}+\text{TN}}{\text{TP}+\text{TN}+\text{FP}+\text{FN}}
    $$
6.  Balanced Accuracy
    $$
    \text{Balanced Accuracy}=\frac{\text{Recall}+\text{Specificity}}{2}
    $$
7.  F1-Score
    $$
    F_1=\frac{2}{\text{Precision}^{-1}+\text{Recall}^{-1}}
    $$
    $$
    F_1=\frac{2\cdot\text{Precision}\cdot\text{Recall}}{\text{Precision}+\text{Recall}}
    $$
    $$
    F_1=\frac{\text{TP}}{\text{TP}+\frac{1}{2}(\text{FP}+\text{FN})}
    $$

### ROC Curve

-   ROC (Receiver Operating Characteristic) curve plots TPR (Sensitivity) against FPR (1 − Specificity) at varying classification thresholds. Starting from a high threshold (strict — few positives flagged, low TPR and low FPR), as the threshold is gradually lowered the model flags more positives, increasing both TPR and FPR, tracing out the curve.
-   AUC (Area Under the ROC Curve) measures the model's ability to discriminate between classes.
-   The higher the AUC, the better the model's discriminative ability.
-   AUC can be used to compare models — the model with higher AUC is generally preferred.

### Gain Chart and Lift Chart

-   Used to evaluate the effectiveness of a classification model, particularly in marketing and business contexts.
-   Gain chart — shows the cumulative percentage of positive cases captured as a function of the percentage of the population targeted. In other words, if I contact the top X% highest-scored customers, what % of all actual positives will I capture?
-   Lift chart — shows how much better the model performs compared to random selection (baseline).
    -   Lift $= \frac{\text{hit rate with model}}{\text{hit rate without model (random)}}$
-   A lift of 2 at the top 10% means the model finds twice as many positives as random selection in that segment.
-   Commonly used for targeted campaigns (e.g., identifying likely buyers, likely churners).

## Hyperparameter Tuning

-   Hyperparameters are parameters that are not directly learnt within estimators.
-   For example, C, kernel and gamma for Support Vector Machine. Learning rate, dropout rate, batch size, etc. for neural networks.
-   Methods used to find out hyperparameters
    -   Manual Search
    -   Grid Search
    -   Random Search
    -   Bayesian Optimisation
    -   Evolutionary Optimsation
