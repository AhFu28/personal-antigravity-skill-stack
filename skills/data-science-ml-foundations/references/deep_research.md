# Deep Research: Data Science & Machine Learning

## Part 1: Domain Synthesis

### Core Frameworks & Theories

Data Science and Machine Learning represent a convergence of computational statistics, optimization, mathematical analysis, and information design. This synthesis identifies five distinct pillars of theory and methodology:

1. **Foundations of Data Science & Machine Learning (First Principles vs. Black-Box)**
   - **First Principles**: As detailed in Joel Grus' *Data Science from Scratch*, the core of data science relies on writing algorithms (e.g., linear algebra, standard deviation, gradient descent, backpropagation) from scratch. Understanding these base computations is critical to avoiding the pitfalls of treating ML libraries as "black boxes."
   - **Supervised Learning Foundations**: Andriy Burkov’s *The Hundred-Page Machine Learning Book* outlines supervised learning as finding a mathematical formula that matches training inputs to desired outputs under similar statistical distributions. It covers key concepts:
     - **Decision Boundaries & Margins**: Support Vector Machines (SVM) find the optimal hyperplane with the maximum margin between classes.
     - **Active Learning**: In active learning, support vector-based strategies select the most informative unlabeled instances (closest to the decision boundary) to be labeled by an oracle, minimizing annotation cost.
     - **Ensemble Methods**: Random Forests and boosting methods combine weak learners to form strong learners. Ensembles rely on Bootstrap Aggregating (Bagging) to reduce model variance and majority voting to make predictions.
     - **Overfitting vs. Underfitting**: Models with high complexity overfit (capture noise), while models that are too simple underfit (neglect patterns). Methods like Dropout in neural networks randomly deactivate neurons to prevent overfitting.
   - **Modern Deep Learning Theory**: Julius Berner et al.’s *The Modern Mathematics of Deep Learning* outlines why overparameterized deep networks perform exceptionally well:
     - **Double Descent**: Unlike classical learning theory which states that generalization error increases with model capacity (overfitting), deep networks exhibit a "double descent" curve where error decreases again in the overparameterized regime.
     - **Kernel Regime & Lazy Training**: Under high width regimes, neural network training is well-approximated by linear models via the Neural Tangent Kernel (NTK), where parameters move minimally ("lazy training").
     - **Overcoming the Curse of Dimensionality**: Deep neural networks can approximate high-dimensional physical systems and PDEs (e.g., Black-Scholes, Feynman-Kac) by exploiting lower-dimensional manifolds or compositionality.

2. **Information Design & Data Exploration**
   - **Visual Storytelling**: Cole Knaflic's *Storytelling with Data* emphasizes moving beyond default visualization tool settings. Key concepts include identifying the *Big Idea* (boiling the message down to a single sentence), using pre-attentive visual attributes (color, size) to focus the audience's attention, and storyboarding.
   - **Spreadsheet Data Modeling**: Alan Murray's *Advanced Excel Success* establishes that spreadsheets should treat tables as relational data models rather than hardcoded grids. Dynamic array formulas (e.g., XLOOKUP, INDEX-MATCH) and DAX measures enable scalable data manipulation and business intelligence.

3. **Quantitative Econometrics & Forecasting**
   - **Time Series Analysis**: EViews-based time series modeling (I Gusti Ngurah Agung) details Vector Error Correction (VEC) models, Autoregressive (AR) models, Vector Autoregressions (VAR), and simultaneous causal interaction models. These identify short-run and long-run relationships while correcting for serial correlation.
   - **Volatility Forecasting**: In financial markets, GARCH-family models (GARCH(1,1), EGARCH, TGARCH) forecast stock index conditional variance. Asymmetric models capture leverage effects (negative shocks increasing volatility more than positive shocks). Model performance is evaluated using Hansen's Superior Predictive Ability (SPA) test and Heteroscedastic Mean Absolute Error (HMAE).
   - **Panel Data Analysis**: Panel econometrics (Fixed Effects and Random Effects models) allows the tracking of individual entities over time. Estimators like Instrumental Variables (IV) and the Generalized Method of Moments (GMM) resolve endogeneity issues in dynamic panels (where lagged dependent variables are included). Spatial panel models further incorporate spatial autoregressive and correlation structures to capture regional dependencies.
   - **Fuzzy Time Series (FTS)**: For environments with highly non-stationary or disrupted data (such as supply chains), FTS (e.g., Song & Chissom) maps numerical time-series values to fuzzy sets, modeling linguistic fluctuations without strict statistical assumptions.

4. **Efficiency & Performance Frontier Analysis**
   - **Data Envelopment Analysis (DEA)**: A non-parametric mathematical programming method used to measure the relative efficiency of Decision Making Units (DMUs) across multiple inputs and outputs.
     - **CCR Model**: Assumes Constant Returns to Scale (CRS), measuring overall technical efficiency.
     - **BCC Model**: Assumes Variable Returns to Scale (VRS), separating pure technical efficiency from scale efficiency.
     - **Malmquist Productivity Index**: Decomposes productivity change over time into Technical Efficiency Change (catch-up effect) and Technological Change (frontier shift).
     - **Super-Efficiency**: Allows for ranking of efficient DMUs (DEA score >= 1) by removing the target DMU from the reference set.
   - **Stochastic Frontier Analysis (SFA) & Distribution Free Approach (DFA)**: Parametric frontier methods that estimate cost and profit efficiency. SFA decomposes the error term into a symmetric random noise component ($v$) and a one-sided technical inefficiency component ($u$). DFA uses panel data to estimate inefficiency without pre-specifying a distribution for the inefficiency term. Cost and profit translog functions are used to model these frontiers.

5. **Multi-Criteria Decision-Making (MCDM) & Structural Modeling**
   - **Interpretive Structural Modeling (ISM)**: A methodology that structures complex variables into a hierarchical diagraph. MICMAC analysis classifies variables by their driving and dependence power (autonomous, dependent, linkage, and independent enablers).
   - **DEMATEL (Decision Making Trial and Evaluation Laboratory)**: A method that models causal relationships among complex criteria, mapping them into "Cause" and "Effect" groups based on prominence and relation scores. DEMATEL can be combined with Analytical Network Process (DANP) or Grey system theory to form hybrid decision models.

---

### Mathematical Foundations

#### 1. Linear & Binary Logit Regression Models
- **Multiple Linear Regression**:
  $$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \dots + \beta_k X_k + \epsilon$$
  where $\epsilon \sim N(0, \sigma^2)$ is the error term.
- **Binary Logit Model**:
  $$P(Y = 1 | X) = \frac{e^{X\beta}}{1 + e^{X\beta}} = \frac{1}{1 + e^{-(\beta_0 + \beta_1 X_1 + \dots)}}$$
  Used in classification tasks, such as customer churn and predictive diagnostics.

#### 2. Association Rules Metrics (Apriori Principle)
- **Support**:
  $$\text{Support}(A \rightarrow B) = P(A \cap B) = \frac{\text{Transactions containing both } A \text{ and } B}{\text{Total Transactions}}$$
- **Confidence**:
  $$\text{Confidence}(A \rightarrow B) = P(B | A) = \frac{\text{Support}(A \rightarrow B)}{\text{Support}(A)}$$
- **Lift**:
  $$\text{Lift}(A \rightarrow B) = \frac{\text{Confidence}(A \rightarrow B)}{\text{Support}(B)} = \frac{P(A \cap B)}{P(A) \cdot P(B)}$$
  A lift $> 1$ indicates that the occurrence of $A$ positively influences the occurrence of $B$.

#### 3. Social Network Modularity & PageRank
- **Louvain Modularity ($Q$)**:
  $$Q = \frac{1}{2m} \sum_{i,j} \left[ A_{ij} - \frac{k_i k_j}{2m} \right] \delta(c_i, c_j)$$
  where $A_{ij}$ is the adjacency matrix weight, $k_i$ is the sum of degrees, $m$ is total edge weight, and $\delta$ is the Kronecker delta indicating co-membership in community $c$.
- **PageRank Algorithm**:
  $$\text{PR}(A) = \frac{1-d}{N} + d \sum_{B \in M(A)} \frac{\text{PR}(B)}{L(B)}$$
  where $d$ is the damping factor, $N$ is total nodes, $M(A)$ is the set of nodes linking to $A$, and $L(B)$ is the out-degree of $B$.

#### 4. GARCH(1,1) Volatility Model
- **Conditional Variance Specification**:
  $$\sigma^2_t = \omega + \alpha \epsilon^2_{t-1} + \beta \sigma^2_{t-1}$$
  subject to $\omega > 0, \alpha \ge 0, \beta \ge 0$, and $\alpha + \beta < 1$ for covariance stationarity. $\epsilon_{t-1}$ is the lagged residual shock, and $\sigma^2_{t-1}$ is the lagged conditional variance.

#### 5. Data Envelopment Analysis (Input-Oriented CCR)
- **Fractional Linear Programming (Primal)**:
  $$\max \theta = \frac{\sum_{r=1}^s u_r y_{ro}}{\sum_{i=1}^m v_i x_{io}}$$
  $$\text{subject to } \frac{\sum_{r=1}^s u_r y_{rj}}{\sum_{i=1}^m v_i x_{ij}} \le 1, \quad \forall j=1, \dots, n$$
  $$u_r, v_i \ge \epsilon > 0$$
  where $x_{ij}$ and $y_{rj}$ represent the inputs and outputs of DMU $j$, and $u_r, v_i$ are variable weights. This is transformed into a linear programming problem:
  $$\max \theta = \sum_{r=1}^s u_r y_{ro}$$
  $$\text{subject to } \sum_{i=1}^m v_i x_{io} = 1, \quad \sum_{r=1}^s u_r y_{rj} - \sum_{i=1}^m v_i x_{ij} \le 0 \quad \forall j, \quad u_r, v_i \ge \epsilon$$

#### 6. Stochastic Frontier Analysis (Translog Cost Function)
- **Translog Cost Frontier**:
  $$\ln C_{it} = \beta_0 + \sum_j \beta_j \ln w_{jit} + \beta_y \ln y_{it} + \frac{1}{2} \sum_j \sum_k \beta_{jk} \ln w_{jit} \ln w_{kit} + \frac{1}{2} \beta_{yy} (\ln y_{it})^2 + \sum_j \beta_{jy} \ln w_{jit} \ln y_{it} + v_{it} + u_{it}$$
  where $C_{it}$ is total cost, $w_{jit}$ are input prices, $y_{it}$ is output, $v_{it} \sim N(0, \sigma_v^2)$ is random error, and $u_{it} \sim N^+(\mu_{it}, \sigma_u^2)$ is the one-sided technical inefficiency term.

#### 7. DEMATEL Matrix Calculations
- **Normalized Direct-Influence Matrix ($D$)**:
  $$D = k \cdot A, \quad \text{where } k = \frac{1}{\max_{1 \le i \le n} \sum_{j=1}^n a_{ij}}$$
  where $A$ is the direct influence matrix.
- **Total Relation Matrix ($T$)**:
  $$T = D(I - D)^{-1}$$
- **Influence Vectors ($r$ and $c$)**:
  $$r_i = \sum_{j=1}^n t_{ij}, \quad c_j = \sum_{i=1}^n t_{ij}$$
  - **Prominence** ($r_i + c_i$): Overall importance of factor $i$.
  - **Relation** ($r_i - c_i$): Net causal effect. If $>0$, factor $i$ is a net cause; if $<0$, it is a net effect.

#### 8. Fuzzy Relations & Membership Matrix
- **Fuzzy Relation Composition**:
  $$F(t) = F(t-1) \circ R$$
  where $\circ$ represents the max-min composition operator, and $R$ is the fuzzy relation matrix.
- **Fuzzy Set Representation**:
  $$A = \{ \mu_A(x_1)/x_1 + \mu_A(x_2)/x_2 + \dots \}$$
  where $\mu_A(x) \in [0, 1]$ represents the membership grade of element $x$ in fuzzy set $A$.

---

### Operational Workflows

#### 1. Churn Prediction & Data Mining (5-Step Protocol)
- **Step 1: Data Acquisition & Preprocessing**: Gather call detail records (CDRs), billing information, and external media data (e.g., word exposure in news via the availability heuristic). Resolve class imbalance.
- **Step 2: Feature Engineering**: Calculate customer dissatisfaction metrics, news exposure frequencies, contract durations, and usage changes.
- **Step 3: Model Specification**: Train a Logistic Regression (Binary Logit), Decision Tree, or PLS structural equation model.
- **Step 4: Model Evaluation**: Evaluate out-of-sample predictions using a confusion matrix. Compute:
  $$\text{Accuracy} = \frac{\text{TP} + \text{TN}}{\text{TP} + \text{FP} + \text{TN} + \text{FN}}$$
  $$\text{AUC-ROC} \quad \text{and} \quad \text{F1-Score} = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$
- **Step 5: Operational Deployment**: Score active subscribers daily; flag customers with high probability scores ($P(Y=1) > \text{threshold}$) for proactive customer retention campaigns.

#### 2. DEA-Malmquist Productivity Index Workflow
- **Step 1: Input/Output Selection**: Identify inputs (e.g., capital, labor, deposits) and outputs (e.g., loans, investments). Ensure the number of DMUs is at least $3 \times (\text{Inputs} + \text{Outputs})$ to maintain degrees of freedom.
- **Step 2: Static Efficiency Estimation**: Solve the input/output-oriented CCR and BCC linear programs for each time period $t$ and $t+1$ to calculate overall technical efficiency and pure technical efficiency scores.
- **Step 3: Malmquist Productivity Decompositions**: Compute the Malmquist Index ($M_0$):
  $$M_0 = \text{Technical Efficiency Change (Catch-up)} \times \text{Technological Change (Frontier Shift)}$$
  - If $M_0 > 1$, productivity has improved.
  - If $\text{Catch-up} > 1$, the DMU is closer to the frontier in period $t+1$ than in $t$.
  - If $\text{Frontier Shift} > 1$, the overall technology frontier has shifted outward.
- **Step 4: Target Projection & Slack Analysis**: For inefficient DMUs (efficiency $< 1$), calculate input/output slack adjustments to project them onto the efficient frontier.

#### 3. Interpretive Structural Modeling (ISM) Protocol
- **Step 1: Identify Variables**: Select variables (e.g., R&D success factors, reverse logistics enablers) through literature review and expert consensus.
- **Step 2: Structural Self-Interaction Matrix (SSIM)**: Establish pairwise contextual relationships between variables $i$ and $j$ using four symbols:
  - **V**: $i$ influences $j$ but $j$ does not influence $i$.
  - **A**: $j$ influences $i$ but $i$ does not influence $j$.
  - **X**: $i$ and $j$ influence each other.
  - **O**: $i$ and $j$ do not influence each other.
- **Step 3: Reachability Matrix**: Convert the SSIM into a binary reachability matrix. Apply transitivity rules (if $A \rightarrow B$ and $B \rightarrow C$, then $A \rightarrow C$) to compute the final closed reachability matrix.
- **Step 4: Level Partitioning**: Determine the reachability set (variables it can reach) and antecedent set (variables that can reach it) for each factor. Partition the variables into levels iteratively.
- **Step 5: Diagraph Construction & MICMAC Analysis**: Draw the directed graph (diagraph) according to the partitioned levels. Exclude transitivity links. Classify factors into autonomous (weak drive, weak dependence), dependent (weak drive, strong dependence), linkage (strong drive, strong dependence), and independent/driving (strong drive, weak dependence) variables.

#### 4. Time Series VEC Model Reduction & Diagnostics Workflow
- **Step 1: Unit Root Tests**: Run Augmented Dickey-Fuller (ADF) or Phillips-Perron (PP) tests to confirm that all series are integrated of order 1, $I(1)$.
- **Step 2: Lag Selection**: Estimate an unrestricted VAR model. Select the optimal lag length using Information Criteria (AIC, BIC/SIC, HQIC).
- **Step 3: Cointegration Test**: Conduct a Johansen Cointegration test (Trace statistic and Maximum Eigenvalue statistic) to determine the number of cointegrating equations ($r$).
- **Step 4: VEC Specification**: If $r \ge 1$, estimate the Vector Error Correction Model (VECM). Be careful to specify whether a constant or trend is included in the cointegrating space or the VAR space.
- **Step 5: Diagnostics & Reduction**: Run diagnostic tests on VEC residuals: Durbin-Watson statistic for autocorrelation, ARCH-LM tests for heteroscedasticity, and Jarque-Bera test for normality. Systematically drop statistically insignificant lagged coefficients to obtain a reduced model.

---

### Standard Code Templates

#### 1. Keras Deep Learning Multi-Layer Perceptron (MLP) Template
```python
import numpy as np
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from keras.models import Sequential
from keras.layers import Dense, Dropout
from keras.optimizers import Adam

# 1. Load and Preprocess Data
dataframe = pd.read_csv("dataset.csv")
dataset = dataframe.values
X = dataset[:, 0:-1].astype(float)
Y = dataset[:, -1]

# Scale features
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# One-hot encode targets for multi-class classification
encoder = OneHotEncoder(sparse_output=False)
Y_encoded = encoder.fit_transform(Y.reshape(-1, 1))

# Split into Train/Test sets
X_train, X_test, Y_train, Y_test = train_test_split(
    X_scaled, Y_encoded, test_size=0.2, random_state=42
)

# 2. Build the Neural Network Model
model = Sequential()
model.add(Dense(512, input_dim=X.shape[1], activation='relu'))
model.add(Dropout(0.2)) # Prevent overfitting
model.add(Dense(256, activation='relu'))
model.add(Dropout(0.2))
model.add(Dense(Y_encoded.shape[1], activation='softmax')) # Output layer

# 3. Model Compilation
model.compile(
    loss='categorical_crossentropy',
    optimizer=Adam(learning_rate=0.001),
    metrics=['accuracy']
)

# Print Model Architecture Summary
model.summary()

# 4. Model Training
history = model.fit(
    X_train, Y_train,
    validation_data=(X_test, Y_test),
    epochs=100,
    batch_size=32,
    verbose=1
)

# 5. Model Evaluation
loss, accuracy = model.evaluate(X_test, Y_test, verbose=0)
print(f"Test Loss: {loss:.4f}")
print(f"Test Accuracy: {accuracy:.4f}")

# 6. Prediction
predictions = model.predict(X_test)
predicted_classes = np.argmax(predictions, axis=1)
```

#### 2. Scikit-Learn Data Science Pipeline Template
```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split, KFold, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, confusion_matrix, roc_auc_score

# 1. Load Data
df = pd.read_csv("data.csv")
X = df.drop(columns=["target"])
y = df["target"]

# 2. Define Pipeline Steps
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', RandomForestClassifier(n_estimators=100, random_state=42))
])

# 3. Split Data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 4. k-Fold Cross-Validation on Training Set
kf = KFold(n_splits=5, shuffle=True, random_state=42)
cv_scores = cross_val_score(pipeline, X_train, y_train, cv=kf, scoring='accuracy')
print(f"Mean CV Accuracy: {np.mean(cv_scores):.4f} +/- {np.std(cv_scores):.4f}")

# 5. Fit Pipeline on Full Training Set
pipeline.fit(X_train, y_train)

# 6. Predict and Evaluate
y_pred = pipeline.predict(X_test)
y_prob = pipeline.predict_proba(X_test)[:, 1]

print("Confusion Matrix:")
print(confusion_matrix(y_test, y_pred))
print("\nClassification Report:")
print(classification_report(y_test, y_pred))
print(f"ROC-AUC Score: {roc_auc_score(y_test, y_prob):.4f}")
```

#### 3. Stata/EViews Panel Data & Econometric Estimation Commands
```stata
* ==========================================
* STATA SCRIPT: PANEL DATA REGRESSION SETUP
* ==========================================
* Declare the dataset as panel (id = individual unit, time = period)
xtset id time

* 1. Fixed Effects (FE) Model Estimation
xtreg y x1 x2 x3, fe
estimates store fe_model

* 2. Random Effects (RE) Model Estimation
xtreg y x1 x2 x3, re
estimates store re_model

* 3. Hausman Test (Null Hypothesis: RE is efficient and consistent)
hausman fe_model re_model

* 4. Dynamic Panel Estimation (GMM / Arellano-Bond)
xtabond y x1 x2, lags(1) gmm(y)

* ==========================================
* STATA SCRIPT: TIME SERIES VOLATILITY & VECM
* ==========================================
* Declare time series variable
tsset time

* 1. GARCH(1,1) Model
arch y, arch(1) garch(1)

* 2. Vector Error Correction Model (VECM) with 2 lags and constant
vec y1 y2 y3, lags(2) trend(constant)
```

---

## Part 2: Individual Material Summaries

### 1. Title & Source File: *BOOKS_Alan_Advanced Excel Success_ A Practical Guide to Mastering Excel Apress libgenlipdf_2021.txt*
- **Key Objective & Hypothesis**: To instruct spreadsheet users on applying professional data modeling, dynamic array formulas, and Power Query workflows in Microsoft Excel, moving away from legacy cell-referencing practices.
- **Methodology (Data, models, variables used)**: Technical tutorials utilizing Excel tables, structured references, dynamic array formulas (`INDEX`, `MATCH`, `XLOOKUP`, `INDIRECT`, `WEEKDAY`), and DAX measures inside Excel Data Models.
- **Key Findings & Contributions**: Focuses on the shift to table-based dynamic array formulas (e.g., `=INDEX(Period_Sales, ...)` or `=XLOOKUP(E2&"*", ...)`). Demonstrates how to design dynamic dashboards that adapt automatically when raw datasets are updated via Power Query, improving computational efficiency and spreadsheet auditability.

### 2. Title & Source File: *BOOKS_ANALISIS_FRONTIER EFFICIENCY INDUSTRI PERBANKAN INDONESIA DENGAN MENGGUNAKAN METODE PARAM_2014.txt*
- **Key Objective & Hypothesis**: To assess the cost efficiency, standard profit efficiency, and alternative profit efficiency of the Indonesian commercial banking sector using parametric frontier models in preparation for ASEAN banking integration (ABIF).
- **Methodology (Data, models, variables used)**: Uses the parametric frontier approach: Stochastic Frontier Analysis (SFA) and Distribution Free Approach (DFA) on a panel data set of Indonesian banks (2002–2012). Variables: Output variables (Loans, Securities, Other Operating Income) and Input variables (Labor, Capital, Loanable Funds). Cost, standard profit, and alternative profit translog functions are estimated using Fixed Effects and Two-Way Error Component models.
- **Key Findings & Contributions**: Finds that SFA calculations generate more realistic and variable efficiency scores than non-parametric DEA. Bank profit efficiency is significantly lower than cost efficiency. Large banks and foreign banks demonstrate higher average cost efficiency, indicating that small and medium domestic banks must consolidate to remain competitive.

### 3. Title & Source File: *BOOKS_Annalyn_Numsense Data Science for the Layman No Math Added pdf_2017.txt*
- **Key Objective & Hypothesis**: To introduce the general reader to the operational mechanics and business applications of the most common data science and machine learning algorithms without relying on mathematical formulas.
- **Methodology (Data, models, variables used)**: Structured summaries of 12 core algorithms (k-means clustering, PCA, Association Rules, Social Network Analysis, Linear/Logistic Regression, k-NN, Anomaly Detection, SVM, Decision Trees, Random Forests, Neural Networks, A/B Testing & Multi-Armed Bandits). Operates on real-world scenarios (e.g., wine quality forensics, movie recommendation profiles, Titanic passenger logs).
- **Key Findings & Contributions**: Demystifies algorithmic concepts (such as community detection using Louvain method, PageRank link analysis, bootstrap aggregating in random forests, and epsilon-decreasing strategies in multi-armed bandits) using intuitive visual diagrams, outlining their primary tuning parameters, business use cases, and inherent limitations.

### 4. Title & Source File: *BOOKS_An_ISM-based approach analyzing interactions among variables of reverse logistics i_Unknown.txt*
- **Key Objective & Hypothesis**: To model the complex structural interrelationships among the enablers and barriers of reverse logistics operations within Indian automotive supply chains.
- **Methodology (Data, models, variables used)**: Applies Interpretive Structural Modeling (ISM) to 14 variables defined by literature and industry experts. Uses a Reachability Matrix with transitivity check and level partitioning, coupled with MICMAC classification.
- **Key Findings & Contributions**: Identifies that government regulations (Variable 1) reside at the lowest hierarchical tier of the ISM model, revealing high driving power and low dependence. This structural configuration designates regulation as a fundamental enabler that drives operational decisions, helping managers focus on structural enablers rather than symptoms.

### 5. Title & Source File: *BOOKS_Applying_DEMATEL to assess TRIZs inventive principles for resolving contradictions in the_Unknown.txt*
- **Key Objective & Hypothesis**: To evaluate and prioritize TRIZ (Theory of Inventive Problem Solving) principles for resolving design and operational contradictions in Long-Term Care (LTC) cloud information systems.
- **Methodology (Data, models, variables used)**: Combines TRIZ contradiction mapping with the DEMATEL MCDM technique. Expert opinion scores are aggregated to construct a direct-influence matrix, normalized to compute a total relation matrix. Computes Prominence ($r_i+c_i$) and Net Relation ($r_i-c_i$) vectors.
- **Key Findings & Contributions**: Identifies key inventive principles (e.g., asymmetry, taking out, copy, and segmentation) that resolve system contradictions. Categorizes these principles into "cause" and "effect" groups, providing long-term care management agencies with a structured, quantitative framework to prioritize system improvements and cloud architecture decisions.

### 6. Title & Source File: *BOOKS_Burkov_The hundred-page machine learning book-Andriy Burkov pdf_2019.txt*
- **Key Objective & Hypothesis**: To provide a concise, rigorous review of practical machine learning techniques, mathematics, and workflows for industry practitioners.
- **Methodology (Data, models, variables used)**: Summarizes essential supervised and unsupervised models (Linear/Logistic Regression, Decision Trees, SVM, Active Learning, Kernel methods, KNN, K-means, Neural Networks). Incorporates mathematical foundations of optimization (gradient descent, margin maximization, density estimation).
- **Key Findings & Contributions**: Focuses on practical ML engineering. Explains that machines do not "learn" in the animal sense but fit mathematical formulas to inputs. Delivers explicit guidelines for model evaluation (AUC-ROC, F1, Precision/Recall trade-off), hyperparameter tuning, handling bias-variance tradeoffs, and utilizing semi-supervised algorithms (S3VM).

### 7. Title & Source File: *BOOKS_Charles_Python for Everybody Exploring Data in Python 3-CreateSpace Independent pdf_2016.txt*
- **Key Objective & Hypothesis**: To provide a practical programming textbook for data exploration and retrieval using Python 3, tailored for non-computer science students.
- **Methodology (Data, models, variables used)**: Text-book style coding exercises focusing on data parsing, file processing, regular expressions, SQL database management (SQLite), and networked data scraping (HTTP requests, XML/JSON APIs).
- **Key Findings & Contributions**: Lowered barriers to programming by substituting computer science abstractions with data extraction tasks (such as parsing email logs, constructing databases of organization counts, and geolocating IP addresses). Establishes basic coding constructs as a direct precursor to data science pipelines.

### 8. Title & Source File: *BOOKS_Cole_Storytelling with Data_ A Data Visualization Guide for Business Professionals-Wi_2015.txt*
- **Key Objective & Hypothesis**: To guide analysts and business professionals in creating effective, narrative-driven visualizations that highlight key business insights, shifting away from default tool charts.
- **Methodology (Data, models, variables used)**: Core design and psychology principles (Gestalt principles of visual perception, pre-attentive attributes like color/size, and the "Big Idea" storyboarding).
- **Key Findings & Contributions**: Highlights that data visualization tools do not understand the underlying business narrative. Outlines how decluttering elements (removing gridlines, 3D effects, and borders) and applying color strategically can focus the audience's attention, converting raw figures into persuasive visual stories.

### 9. Title & Source File: *BOOKS_EFISIENSI_ANTARWAKTU PERBANKAN SYARIAH DI INDONESIA MENGGUNAKAN DATA ENVELOPMENT ANALYSIS _2013.txt*
- **Key Objective & Hypothesis**: To measure and analyze the intertemporal cost and operational efficiency of 9 Islamic commercial banks in Indonesia from June 2010 to May 2012, assessing the evolution of their productivity.
- **Methodology (Data, models, variables used)**: Output-oriented Data Envelopment Analysis (DEA) under the CCR (Constant Returns to Scale) model. Decomposes productivity changes using the Malmquist Productivity Index. Inputs: Deposits, Labor Costs, Number of Offices. Outputs: Financing, Profit-Sharing Income, Other Operating Income.
- **Key Findings & Contributions**: Identifies efficient banks (score = 1) and quantifies the output increases required for inefficient banks to reach the frontier. Decomposes productivity index scores to demonstrate whether productivity gains were driven by managerial efficiency (catch-up) or technological innovation (frontier shift).

### 10. Title & Source File: *BOOKS_Joel_Data Science from Scratch_ First Principles with Python-OReilly Media pdf_2019.txt*
- **Key Objective & Hypothesis**: To teach the foundational mathematical and algorithmic principles of data science by constructing models from scratch in Python, rather than using libraries.
- **Methodology (Data, models, variables used)**: Custom Python implementations of linear algebra (vectors/matrices), basic statistics, probability, hypothesis testing, gradient descent, classification/regression models (Naive Bayes, Decision Trees, Neural Networks, Deep Learning), clustering (k-means), Social Network Analysis, and NLP.
- **Key Findings & Contributions**: Demystifies black-box libraries by writing functions (e.g., standard deviation, matrix multiplication, gradient calculation) using Python standard libraries. Gives developers an intuitive grasp of how parameters, weights, and loss optimization behave under the hood.

### 11. Title & Source File: *BOOKS_The_Modern Mathematics of Deep Learningpdf_Unknown.txt*
- **Key Objective & Hypothesis**: To establish a comprehensive mathematical framework that explains the generalization capability, expressivity, and optimization success of deep overparameterized neural networks.
- **Methodology (Data, models, variables used)**: Reviews mathematical concepts: Neural Tangent Kernel (NTK) in the kernel regime, norm-based generalization bounds, margin theory, the double-descent curve, and approximations of high-dimensional PDEs (Black-Scholes, Feynman-Kac).
- **Key Findings & Contributions**: Synthesizes proofs demonstrating that deep networks can bypass the classical curse of dimensionality by fitting functions on low-dimensional manifolds. Explains that the optimization path of SGD imposes an implicit regularization, steering optimization toward generalization-friendly, flat local minima.

### 12. Title & Source File: *BOOKS_Unknown_A-complete-guide-to-the-futures-market-technical-analysis-and-trading-systems-fu_Unknown.txt*
- **Key Objective & Hypothesis**: To provide a comprehensive manual on technical trading systems, spread trading, options, and econometric regression forecasting in futures markets.
- **Methodology (Data, models, variables used)**: Single-equation linear regression models for supply/demand estimation (e.g., regressing hog slaughter/prices against pig crops), price prediction, breakout trading indicators (TD lines), system optimization, and risk metrics (Sortino ratio, maximum drawdown).
- **Key Findings & Contributions**: Details systematic trading systems and cautions against overfitting. Outlines single-equation regression models as essential tools for fundamental futures traders, showing that step-wise regression can optimize parameter selection, provided out-of-sample testing is rigorously maintained.

### 13. Title & Source File: *BOOKS_Unknown_Banking-Efficiency-Determinants-in-the-Czech-Ba_2015_Procedia-Economics-and-pdf_Unknown.txt*
- **Key Objective & Hypothesis**: To measure the operational efficiency of the Czech commercial banking sector from 2001 to 2012 and identify its bank-specific and macroeconomic determinants.
- **Methodology (Data, models, variables used)**: Two-stage analysis. Stage 1: DEA under CRS (CCR model) and VRS (BCC model) to compute annual efficiency scores. Inputs: Labor, Capital, Deposits. Outputs: Loans, Securities. Stage 2: Fixed-effects panel regression using capitalization, liquidity risk, portfolio risk, GDP growth, interest rates, and ROA.
- **Key Findings & Contributions**: Capitalization, liquidity risk, and portfolio risk exert positive, statistically significant effects on banking efficiency. Conversely, GDP growth, interest rates, and ROA correlate negatively with CCR efficiency. This indicates that risk-taking and capital adequacy are primary drivers of banking efficiency.

### 14. Title & Source File: *BOOKS_Unknown_Banking-efficiency-in-South-East-Europe--Evidence-for-financial_2017_Economipdf_Unknown.txt*
- **Key Objective & Hypothesis**: To measure the cost efficiency of banks in 10 South East European (SEE) countries (2005–2012) and evaluate convergence trends between EU members and candidate countries during the financial crisis.
- **Methodology (Data, models, variables used)**: Stochastic Frontier Analysis (SFA) with a translog cost function. Employs the Battese and Coelli (1995) one-step model for technical inefficiency determinants. Runs beta-convergence and sigma-convergence regressions. Inputs: Price of labor, capital, and funds. Outputs: Total loans and other earning assets.
- **Key Findings & Contributions**: Identifies a persistent cost-efficiency gap between EU member banks and candidate banks. Confirms negative beta-convergence, showing that the efficiency gap is closing as less efficient banks catch up. Shows that average bank cost efficiency scores improved during the 2008 crisis due to cost optimization.

### 15. Title & Source File: *BOOKS_Unknown_Book_Deep_Learning_With_Keras_Beginners_Guide_To_Deep_Learningpdf_Unknown.txt*
- **Key Objective & Hypothesis**: To introduce the core architectures of deep learning and demonstrate how to build and deploy them using the Keras high-level API.
- **Methodology (Data, models, variables used)**: Keras code patterns for Multi-Layer Perceptrons, CNNs, RNNs/LSTMs, Autoencoders, and GANs. Evaluates classification tasks using categorical crossentropy, the Adam optimizer, dropout, and scikit-learn wrapper k-fold cross-validation on the MNIST dataset.
- **Key Findings & Contributions**: Demonstrates how Keras simplifies deep learning. Shows that defining networks with scikit-learn wrappers enables direct integration of cross-validation workflows, and details how dropout layer implementation controls model generalization over unseen validation sets.

### 16. Title & Source File: *BOOKS_Unknown_Carbon footprint stock analysis of US manufacturing a time series input-output L_Unknown.txt*
- **Key Objective & Hypothesis**: To evaluate the temporal carbon footprint stock of US manufacturing sectors using a time-series input-output life cycle assessment (LCA) model.
- **Methodology (Data, models, variables used)**: Time-series input-output LCA model combining economic input-output tables with environmental emission data over multiple years. Traces direct and indirect carbon emissions (Scope 1, 2, and 3) across US manufacturing supply chains, establishing sector-specific carbon intensity stocks.
- **Key Findings & Contributions**: Maps out the structural distribution of carbon emissions in manufacturing. Demonstrates that indirect supply chain emissions represent the majority of manufacturing carbon stocks, highlighting the importance of input-output modeling for carbon accounting.

### 17. Title & Source File: *BOOKS_Unknown_Efficiency analysis of UAE banks using data envelopment analysis 4-20pdf_Unknown.txt*
- **Key Objective & Hypothesis**: To analyze the profitability, marketability, and social disclosure efficiency of listed commercial banks in the UAE (2009 data) using data envelopment analysis.
- **Methodology (Data, models, variables used)**: Input-oriented DEA under constant returns to scale (CRS, CCR) and variable returns to scale (VRS, BCC) models. Evaluates the association of super-efficiency estimates with financial ratios.
- **Key Findings & Contributions**: Identifies efficient benchmark banks and details how the CCR model can be converted to the BCC model to isolate pure technical efficiency from scale effects. Shows that super-efficiency estimates provide a robust way to rank efficient banks.

### 18. Title & Source File: *BOOKS_Unknown_Forecasting stock index volatility with GARCH models international evidence pp44_Unknown.txt*
- **Key Objective & Hypothesis**: To compare the out-of-sample volatility forecasting performance of 7 GARCH-family models across 21 global stock indices.
- **Methodology (Data, models, variables used)**: Models compared include GARCH(1,1), EGARCH, TGARCH, and other variants. Evaluates one-step-ahead conditional variance forecasts using Hansen's (2005) Superior Predictive Ability (SPA) test and the Heteroscedastic Mean Absolute Error (HMAE) criterion.
- **Key Findings & Contributions**: Shows that the parsimonious GARCH(1,1) model remains highly robust. While asymmetric models (like TGARCH or EGARCH) capture leverage effects, standard GARCH(1,1) performs remarkably well and is difficult to outperform consistently across diverse international stock markets.

### 19. Title & Source File: *BOOKS_Unknown_Fuzzy time series forecasting for supply chain disruptions pp 419-435 pdf_Unknown.txt*
- **Key Objective & Hypothesis**: To test the forecasting performance of fuzzy time series (FTS) models in supply chains experiencing structural disruptions, comparing FTS across supply chain tiers.
- **Methodology (Data, models, variables used)**: Uses a discrete-event simulation based on the classic beer game supply chain model. Compares FTS forecasting with traditional Box-Jenkins (ARIMA) models. Evaluates FTS using fuzzy relation equations $F(t) = F(t-1) \circ R$ and fuzzy membership functions to handle linguistic uncertainties in demand.
- **Key Findings & Contributions**: Shows that FTS models outperform traditional ARIMA models in disrupted environments because they do not require stationarity. Illustrates that while forecasting errors amplify upstream (bullwhip effect), FTS helps mitigate this risk.

### 20. Title & Source File: *BOOKS_Unknown_Hybrid scheduling and maintenance problem using artificial neural network based _Unknown.txt*
- **Key Objective & Hypothesis**: To present a mathematical optimization model for the unrelated parallel machine scheduling problem with aging effects and multi-maintenance activities, and solve it using an ANN-based meta-heuristic.
- **Methodology (Data, models, variables used)**: Mathematical model of unrelated parallel machines with aging and learning effects. Solved using a hybrid meta-heuristic: Imperialist Competitive Algorithm (ICA) and Genetic Algorithm (GA), where an Artificial Neural Network (ANN) is trained to predict optimal parameters.
- **Key Findings & Contributions**: Shows that the ANN-based meta-heuristic significantly reduces computation time for NP-hard scheduling problems compared to traditional branch-and-bound, providing high-quality schedules that balance production scheduling and machine maintenance costs.

### 21. Title & Source File: *BOOKS_Unknown_Interpretive structural modelling for critical success factors of RD performance_Unknown.txt*
- **Key Objective & Hypothesis**: To develop a multi-level interpretive structural model (ISM) of the critical success factors (CSFs) that determine Research and Development (R&D) performance in manufacturing firms.
- **Methodology (Data, models, variables used)**: Structuring 14 critical success factors identified from literature and expert surveys. Reachability matrix, level partitioning, and diagraph modeling are executed. MICMAC analysis classifies factors by driving and dependence power.
- **Key Findings & Contributions**: Develops a multi-level structural model showing that strategic factors (like R&D policy and leadership commitment) have high driving power and lie at the base of the hierarchy, acting as enablers for operational success (like project completion and patent generation).

### 22. Title & Source File: *BOOKS_Unknown_I_Gusti_Ngurah_Agung_Panel_Data_Analysis_Using_b-okorgpdf_Unknown.txt*
- **Key Objective & Hypothesis**: To provide a comprehensive workbook-style guide for panel data econometric analysis using Microsoft EViews.
- **Methodology (Data, models, variables used)**: Methodologies include Pool Workfiles, continuous and multivariate growth models, fixed effects, random effects, two-way interaction models, cross-section weights, Panel Estimated Generalized Least Squares (EGLS), and dynamic panel models (using lagged variables).
- **Key Findings & Contributions**: Guides economists on selecting and specifying panel models, interpreting regression coefficients, evaluating model fit (R-squared, DW-statistic), and resolving common EViews error messages. Emphasizes the need to test for serial correlation and heteroscedasticity in panel residuals.

### 23. Title & Source File: *BOOKS_Unknown_I_Gusti_Ngurah_Agung_Time_Series_Data_Analysis_b-okorgpdf_Unknown.txt*
- **Key Objective & Hypothesis**: To present detailed statistical concepts, workflows, and case studies for single-equation and multi-equation time-series analysis using EViews.
- **Methodology (Data, models, variables used)**: Time-series methods: Autoregressive (AR), Moving Average (MA), Vector Autoregression (VAR), Vector Error Correction (VEC) models without or with trend/constant, simultaneous causal interaction models, Granger causality, and logistic time-series models.
- **Key Findings & Contributions**: Outlines step-by-step procedures for time-series model reduction. Stresses the importance of residual diagnostics (Durbin-Watson statistic, serial correlation tests) and explains the risk of misspecification when including constant or trend terms in VEC models incorrectly.

### 24. Title & Source File: *BOOKS_Unknown_Predicting customer churn in mobile industry using data mining technology pp 90-_Unknown.txt*
- **Key Objective & Hypothesis**: To improve mobile customer churn prediction models by incorporating the frequency of word exposure in online news (using availability heuristic theory) rather than relying solely on subscriber data.
- **Methodology (Data, models, variables used)**: Uses a 5-step data mining workflow. Models compared: Logistic Regression (Binary Logit model), Decision Trees, and Partial Least Squares (PLS) structural equation modeling. Explores how subscriber dissatisfaction and news exposure affect churn. Calculates evaluation metrics (Confusion Matrix: TP, FP, TN, FN).
- **Key Findings & Contributions**: Models integrating online news data show superior predictive performance (higher AUC/accuracy) compared to traditional models using only subscriber billing/call data. This demonstrates that external news exposure shapes customer risk perceptions and accelerates churn.

### 25. Title & Source File: *BOOKS_Unknown_Selection and industrial applications of panel data based demand forecasting mod_Unknown.txt*
- **Key Objective & Hypothesis**: To comprehensively review, categorize, and evaluate panel data-based demand forecasting models across various industrial and retail applications.
- **Methodology (Data, models, variables used)**: Compares panel data specifications: fixed-effects, random-effects, dynamic panel models (with lagged demand), spatial panel data models (spatial autoregressive and spatial correlation models), and estimation methods (Ordinary Least Squares, Instrumental Variables, GMM/generalized method of moments).
- **Key Findings & Contributions**: Classifies panel models by their ability to handle heterogeneity and spatial dependencies. Shows that dynamic panel models estimated using GMM are highly effective for forecasting products with demand dependencies and short lifecycles, and that incorporating spatial correlations significantly reduces forecasting errors in regional retail settings.
