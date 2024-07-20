<h1 style="color: #ccc">Pattern Recognition Systems</h1>

# Pattern Recognition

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
    <span class="value">2026-04-24</span>
</div>

## What is Pattern Recognition?

1.  **Pattern recognition** is the automated identification of patterns and regularities in data to support classification, detection, and decision-making.
2.  It draws inspiration from biological perception &mdash; humans effortlessly recognise faces, understand speech, read handwriting, and identify objects by scent.
3.  Pattern recognition forms the foundation of machine learning and AI, enabling systems to interpret data across diverse modalities.

## Machine Learning

1.  Supervised Learning
    -   Each training example is paired with a label or target value.
    -   Tasks: Classification, Regression
2.  Unsupervised Learning
    -   The model discovers structure in unlabelled data without explicit guidance.
    -   Tasks: Clustering
3.  Reinforcement Learning
    -   An agent learns by taking actions in an environment and receiving reward signals.
    -   Key concepts: Agent (actions), Environment (states, rewards)

## Machine Learning Process

1.  Data Collection
    -   Gathering raw data from sensors, databases, APIs, or other sources
2.  Pre-Processing
    -   Cleaning and normalising data
    -   Removing noise and handling missing values
3.  Feature Extraction
    -   Deriving a compact, meaningful representation of the data as a set of features
    -   In deep learning, features are learnt automatically from raw data
4.  Model Training
    -   Learning model parameters from the **training data**.
5.  Evaluation
    -   Assessing model performance on unseen **test data**.
    -   Measuring accuracy, precision, recall, or other relevant metrics

## Machine Learning Algorithms

-   Linear Regression / Logistic Regression
-   Naive Bayes, Bayesian Network
-   Instance-Based Learning (K-NN)
-   Decision Tree (C5.0, CART)
-   K-Means
-   Hierarchical Clustering
-   Support Vector Machine
-   Neural Network (MLP, RBF, SOM, ...)
-   Deep Learning (CNN, LSTM, GAN, VAE, Transformer, ...)

## Deep Learning

1.  Deep learning is an **end-to-end** approach &mdash; the model takes data as input and directly produces predictions, with no manual feature engineering required.
2.  In traditional machine learning, feature extraction is a separate, **handcrafted** step that requires domain expertise. In deep learning, the architecture automatically learns features from the data during training.
3.  The deep learning architecture (e.g., CNN, LSTM, Transformer) learns **hierarchical representations** &mdash; from **low-level patterns** to **high-level abstractions** &mdash; layer by layer, directly from the input data.

## Multimodal Learning

1.  **Multimodal learning** processes multiple data modalities &mdash; such as text, images, audio, and video &mdash; simultaneously, fusing them so the model can leverage complementary information from each source.
2.  **Cross-modal learning** is a form of multimodal learning that transfers or aligns knowledge between modalities in a directed manner (e.g., using text supervision to train an image encoder, as in CLIP), enabling one modality to inform the representation of another.
3.  The goal of multimodal learning is unified understanding &mdash; building models that interpret complex real-world scenarios by integrating multiple sensory inputs, much as humans use sight and sound together to recognise a person.

## Challenges and Benefits of Multimodal Learning

1.  Challenges
    -   Fusion design &mdash; choosing when and how to combine modalities (early, late, or hybrid)
    -   Modality alignment &mdash; synchronising inputs that differ in time, scale, or format
    -   Missing or noisy modalities at inference time
    -   Higher computational cost from processing multiple modalities
2.  Benefits
    -   Improved accuracy and robustness through complementary multimodal signals
    -   Reduces ambiguity that single-modal systems cannot resolve
    -   Enables richer, context-aware understanding of real-world scenarios

## Generative Multimodal Models

1.  Generative multimodal models extend pattern recognition from identification to generation &mdash; models not only recognise patterns but also generate new data that follows them, supporting data augmentation and synthetic sample generation.
2.  They can produce one modality from another (e.g., image from text, text from image), enabling rich cross-modal content generation across diverse input-output combinations.
3.  Generative multimodal models support tasks such as image captioning, visual question answering, and multimodal summarisation.
