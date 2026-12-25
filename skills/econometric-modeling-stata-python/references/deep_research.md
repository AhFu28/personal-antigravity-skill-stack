# Deep Research: Econometrics

## Part 1: Domain Synthesis

### Core Frameworks & Theories
Econometrics provides the quantitative foundation for testing economic theories, evaluating policies, and forecasting time-series and financial trends. The domain is broadly categorized into panel data methods, time-series analysis, microeconometrics, and efficiency/systemic risk analysis.

1. **Panel Data Econometrics**:
   * **Fixed Effects (FE)**: Controls for time-invariant, unobserved individual-specific heterogeneity ($\alpha_i$). FE focuses on within-individual variation, removing cross-sectional bias.
   * **Random Effects (RE)**: Assumes that unobserved individual effects are uncorrelated with the regressors. It utilizes both within- and between-individual variation via Feasible Generalized Least Squares (FGLS).
   * **Hausman-Taylor (HT) Estimator**: An instrumental variable approach for panel data that allows some regressors to be correlated with the individual effects by using within-group deviations of exogenous variables as instruments.
   * **Dynamic Panels (Arellano-Bond / Blundell-Bond)**: Uses Difference or System GMM (Generalized Method of Moments) to address the endogeneity of lagged dependent variables ($y_{i,t-1}$) in panels with a small time dimension ($T$) and large cross-section ($N$).

2. **Time-Series & Multivariate Dynamics**:
   * **Structural Vector Autoregression (SVAR)**: Reparameterizes a reduced-form VAR to isolate contemporaneous structural shocks by imposing linear restrictions derived from economic theory (e.g., Blanchard-Quah long-run restrictions or Sims short-run restrictions).
   * **Cointegration and Vector Error Correction Models (VECM)**: Formulated by Johansen, VECM is applied to non-stationary, integrated of order 1 ($I(1)$) time series that share long-run equilibrium relationships (cointegrating vectors). The model decomposes short-run adjustments (alpha) and long-run cointegrating vectors (beta).
   * **ARCH/GARCH Models**: Model time-varying conditional volatility clustering. Extended models like Exponential GARCH (EGARCH) capture asymmetric leverage effects (where negative shocks increase volatility more than positive shocks), while multivariate GARCH (DCC, BEKK) capture volatility transmissions and dynamic correlations across markets.

3. **Systemic Risk & Tail Dependence**:
   * **CoVaR ($\Delta$CoVaR)**: Proposed by Adrian and Brunnermeier, CoVaR defines systemic risk as the Value at Risk (VaR) of the entire financial system conditional on an individual institution being in a state of distress. $\Delta$CoVaR measures the institution's marginal contribution to systemic risk.
   * **Modified & Copula CoVaR**: Girardi and Ergün modified the distress event to $X_i \le \text{VaR}_i$ (at most at its VaR) to allow for backtesting and improve monotonicity. Copula CoVaR models tail dependence using Archimedean, Student-t, or Gumbel copulas to provide flexible time-varying conditional risk measures.
   * **CoCVaR (Conditional Expected Shortfall)**: Employs Conditional Value at Risk (CVaR) instead of VaR to measure extreme system-wide losses beyond the VaR threshold.

4. **Efficiency Frontiers**:
   * **Data Envelopment Analysis (DEA)**: A non-parametric mathematical programming technique that constructs a piecewise-linear production or cost frontier to measure technical and allocative efficiency.
   * **Stochastic Frontier Analysis (SFA)**: A parametric econometric technique that models the frontier while decomposing the error term into idiosyncratic noise (symmetric normal) and technical inefficiency (half-normal or gamma).
   * **Two-Stage DEA-Truncated Regression**: Combining DEA with a second-stage regression requires bootstrapping (e.g., Simar-Wilson) to correct for the inherent serial correlation of DEA scores.

---

### Mathematical Foundations

#### 1. Panel Data Models
* **Static Panel (Fixed Effects)**:
  $$y_{it} = \alpha_i + \beta x_{it} + u_{it}, \quad u_{it} \sim iid(0, \sigma_u^2)$$
  * $y_{it}$: Dependent variable for individual $i$ at time $t$.
  * $\alpha_i$: Fixed entity-specific intercept capturing unobserved time-invariant heterogeneity.
  * $x_{it}$: Vector of exogenous regressors.
  * $u_{it}$: Idiosyncratic error term.

* **Static Panel (Random Effects)**:
  $$y_{it} = \mu + \beta x_{it} + \alpha_i + u_{it}, \quad \alpha_i \sim iid(0, \sigma_\alpha^2), \quad u_{it} \sim iid(0, \sigma_u^2)$$
  * $\alpha_i$: Random entity-specific error component, assumed uncorrelated with $x_{it}$.

* **Dynamic Panel (Arellano-Bond)**:
  $$\Delta y_{it} = \gamma \Delta y_{i,t-1} + \beta \Delta x_{it} + \Delta u_{it}$$
  * Lags of level variables ($y_{i,t-2}, y_{i,t-3}, \dots$) are used as instruments for the first-differenced lagged dependent variable ($\Delta y_{i,t-1}$).

#### 2. Value at Risk (VaR) and CoVaR
* **Value at Risk (VaR)**:
  $$\Pr(X_i \le \text{VaR}_q^i) = q\%$$
  * $X_i$: Loss or asset growth rate of institution $i$.
  * $\text{VaR}_q^i$: The maximum loss of institution $i$ at the $q\%$ significance level.

* **Conditional Value at Risk (CoVaR)**:
  $$\Pr(X_{system} \le \text{CoVaR}_q^{system|i} \mid X_i = \text{VaR}_q^i) = q\%$$
  * $X_{system}$: Loss or asset growth rate of the financial system.
  * $\text{CoVaR}_q^{system|i}$: The system's VaR conditional on institution $i$ being in distress.

* **Systemic Risk Contribution ($\Delta$CoVaR)**:
  $$\Delta\text{CoVaR}_q^{system|i} = \text{CoVaR}_q^{system|i, distress} - \text{CoVaR}_q^{system|i, median}$$
  * distressed state: $X_i = \text{VaR}_q^i$
  * median state: $X_i = \text{VaR}_{0.5}^i$

* **Quantile Regression Form for CoVaR**:
  $$X_{system, t} = \alpha_q + \beta_q X_{i, t} + \gamma_q M_{t-1} + \epsilon_{q, t}$$
  * $M_{t-1}$: Vector of lagged market state variables (e.g., VIX, credit spread, interest rate change).
  * Estimated via quantile regression at the $q$-th quantile:
    $$\text{CoVaR}_q^{system|i} = \hat{\alpha}_q + \hat{\beta}_q \text{VaR}_q^i + \hat{\gamma}_q M_{t-1}$$

#### 3. Volatility Models (GARCH-family)
* **GARCH(1,1)**:
  $$\sigma_t^2 = \omega + \alpha_1 \epsilon_{t-1}^2 + \beta_1 \sigma_{t-1}^2$$
  * $\sigma_t^2$: Conditional variance at time $t$.
  * $\epsilon_{t-1}^2$: Lagged squared residual (ARCH term).
  * $\sigma_{t-1}^2$: Lagged conditional variance (GARCH term).
  * Stationarity condition: $\alpha_1 + \beta_1 < 1$.

* **EGARCH(1,1) (Exponential GARCH)**:
  $$\ln(\sigma_t^2) = \omega + \beta_1 \ln(\sigma_{t-1}^2) + \alpha_1 \left| \frac{\epsilon_{t-1}}{\sigma_{t-1}} \right| + \gamma \frac{\epsilon_{t-1}}{\sigma_{t-1}}$$
  * $\gamma$: Asymmetric leverage coefficient. If $\gamma < 0$, negative shocks (bad news) generate more volatility than positive shocks.

* **Dynamic Conditional Correlation (DCC-GARCH)**:
  $$H_t = D_t R_t D_t$$
  * $D_t = \text{diag}(\sigma_{1,t}, \dots, \sigma_{N,t})$: Diagonal matrix of univariate GARCH standard deviations.
  * $R_t = \text{diag}(Q_t)^{-1/2} Q_t \text{diag}(Q_t)^{-1/2}$: Time-varying correlation matrix.
  * $Q_t = (1 - a - b)\bar{Q} + a(z_{t-1} z_{t-1}') + b Q_{t-1}$: Correlation evolution process ($z_t$ represents standardized residuals).

#### 4. Vector Error Correction Model (VECM)
$$\Delta y_t = \Pi y_{t-1} + \sum_{i=1}^{p-1} \Gamma_i \Delta y_{t-i} + \mu_0 + \epsilon_t$$
* $\Delta y_t$: Vector of first-differenced variables.
* $\Pi = \alpha \beta'$: Long-run impact matrix where $\beta$ contains the cointegrating vectors and $\alpha$ holds the adjustment parameters.
* $\Gamma_i$: Vector of short-run coefficient matrices.

---

### Operational Workflows

#### Workflow 1: CoVaR Estimation via Quantile Regression
1. **Data Prep**: Collect returns of the target institutions $X_i$, system index $X_{system}$, and macroeconomic/state variables $M_t$.
2. **Estimate Individual VaR**: Regress $X_i$ on $M_{t-1}$ using quantile regression at quantile $q$ (e.g., $q=0.05$):
   $$\text{VaR}_{q, t}^i = \hat{\alpha}_q^i + \hat{\beta}_q^i M_{t-1}$$
3. **Estimate System CoVaR**: Run quantile regression of $X_{system}$ on $X_i$ and $M_{t-1}$ at quantile $q$:
   $$X_{system, t} = \alpha_q^{system|i} + \beta_q^{system|i} X_{it} + \gamma_q^{system|i} M_{t-1} + \epsilon_t$$
4. **Compute CoVaR & $\Delta$CoVaR**:
   * $\text{CoVaR}_{q, t}^{system|i} = \hat{\alpha}_q^{system|i} + \hat{\beta}_q^{system|i} \text{VaR}_{q, t}^i + \hat{\gamma}_q^{system|i} M_{t-1}$
   * $\text{CoVaR}_{q, t}^{system|i, median} = \hat{\alpha}_q^{system|i} + \hat{\beta}_q^{system|i} \text{VaR}_{0.5, t}^i + \hat{\gamma}_q^{system|i} M_{t-1}$
   * $\Delta\text{CoVaR}_{q, t}^{system|i} = \hat{\beta}_q^{system|i} \left( \text{VaR}_{q, t}^i - \text{VaR}_{0.5, t}^i \right)$

#### Workflow 2: Cointegrated VAR (CVAR) and VECM Analysis
1. **Unit Root Testing**: Apply Augmented Dickey-Fuller (ADF) or Phillips-Perron (PP) tests to confirm that variables are $I(1)$.
2. **Lag Length Selection**: Fit an unrestricted VAR in levels and select the optimal lag length using AIC or SIC.
3. **Cointegration Testing**: Run Johansen's Trace and Maximum Eigenvalue tests to determine the cointegration rank $r$.
4. **Model Estimation**: Fit a VECM using the determined rank.
5. **Structural Identification**: Impose linear restrictions on the cointegrating space ($\beta$) and adjustment vector ($\alpha$) to test economic hypotheses (e.g., Uncovered Interest Parity or Purchasing Power Parity).
6. **Diagnostics**: Conduct Lagrange Multiplier (LM) tests for residual autocorrelation and Jarque-Bera tests for normality.

#### Workflow 3: Two-Stage DEA-Truncated Regression
1. **Input/Output Selection**: Define inputs (e.g., labor, capital, deposits) and outputs (e.g., loans, investments).
2. **Calculate Efficiency scores**: Run an output-oriented or input-oriented DEA model (under Variable or Constant Returns to Scale) to calculate technical efficiency scores $\theta_i$.
3. **Double Bootstrap (Simar-Wilson, 2007)**:
   * **Step A**: Compute bias-corrected efficiency scores $\hat{\theta}_i$ using bootstrap.
   * **Step B**: Run a truncated regression of $\hat{\theta}_i$ on environmental variables $Z_i$ (e.g., bank size, regulatory index).
   * **Step C**: Use a second bootstrap loop to construct valid standard errors and confidence intervals for the regression parameters, resolving the correlation in DEA scores.

---

### Standard Code Templates

#### Python Templates

```python
# =====================================================================
# 1. Panel Fixed & Random Effects Regression
# =====================================================================
import pandas as pd
import numpy as np
from linearmodels.panel import PanelOLS, RandomEffects
import statsmodels.api as sm

# Prepare multi-index: index on entity and time
# df = df.set_index(['entity_id', 'time_period'])

# Fixed Effects Model (entity and time effects)
def fit_fixed_effects(df, y_col, x_cols):
    y = df[y_col]
    X = sm.add_constant(df[x_cols])
    fe_model = PanelOLS(y, X, entity_effects=True, time_effects=True)
    results = fe_model.fit(cov_type='clustered', cluster_entity=True)
    print(results.summary)
    return results

# Random Effects Model
def fit_random_effects(df, y_col, x_cols):
    y = df[y_col]
    X = sm.add_constant(df[x_cols])
    re_model = RandomEffects(y, X)
    results = re_model.fit()
    print(results.summary)
    return results

# =====================================================================
# 2. CoVaR Estimation via Quantile Regression
# =====================================================================
import statsmodels.regression.quantile_regression as qr

def estimate_covar(df, y_system, x_bank, state_vars, quantile=0.05):
    # Step 1: Calculate individual bank VaR (regressed on lagged state variables)
    X_var = sm.add_constant(df[state_vars])
    bank_var_model = qr.QuantReg(df[x_bank], X_var).fit(q=quantile)
    df['VaR_bank'] = bank_var_model.predict(X_var)
    df['VaR_bank_median'] = qr.QuantReg(df[x_bank], X_var).fit(q=0.5).predict(X_var)
    
    # Step 2: System regression on bank return and state variables
    X_system = sm.add_constant(df[[x_bank] + state_vars])
    system_model = qr.QuantReg(df[y_system], X_system).fit(q=quantile)
    
    # Extract coefficients
    alpha = system_model.params['const']
    beta = system_model.params[x_bank]
    gamma = system_model.params[state_vars]
    
    # Step 3: Compute CoVaR and Delta CoVaR
    df['CoVaR'] = alpha + beta * df['VaR_bank'] + df[state_vars].dot(gamma)
    df['CoVaR_median'] = alpha + beta * df['VaR_bank_median'] + df[state_vars].dot(gamma)
    df['Delta_CoVaR'] = beta * (df['VaR_bank'] - df['VaR_bank_median'])
    
    return df[['CoVaR', 'Delta_CoVaR']]

# =====================================================================
# 3. GARCH & EGARCH Volatility Models
# =====================================================================
from arch import arch_model

# Fit EGARCH(1,1) with Student-t distributed errors for leverage effects
def fit_egarch(returns):
    am = arch_model(returns, vol='EGarch', p=1, q=1, dist='studentst')
    res = am.fit(update_freq=5)
    print(res.summary())
    # Extract conditional volatilities
    conditional_vol = res.conditional_volatility
    return res, conditional_vol
```

#### Stata Templates

```stata
* =====================================================================
* 1. Panel Fixed and Random Effects
* =====================================================================
* Declare panel structure
xtset entity_id time_period

* Fixed Effects Panel Regression with Clustered Robust Standard Errors
xtreg y x1 x2 x3, fe vce(cluster entity_id)
estimates store fe_model

* Random Effects Panel Regression
xtreg y x1 x2 x3, re
estimates store re_model

* Hausman specification test (Fixed vs Random Effects)
hausman fe_model re_model

* =====================================================================
* 2. Dynamic Panel GMM (Arellano-Bond)
* =====================================================================
* Difference GMM with two-step estimation and Windmeijer robust standard errors
xtabond y x1 x2, gmm(y, lag(2 4)) iv(x1 x2) twostep robust

* =====================================================================
* 3. CoVaR via Quantile Regression
* =====================================================================
* Step 1: Quantile regression for bank's VaR (using 5% quantile)
qreg return_bank lag_state_var1 lag_state_var2, quantile(0.05)
predict var_bank

qreg return_bank lag_state_var1 lag_state_var2, quantile(0.50)
predict var_bank_med

* Step 2: System quantile regression on bank returns and state variables
qreg return_system return_bank lag_state_var1 lag_state_var2, quantile(0.05)

* Step 3: Generate CoVaR and Delta CoVaR using estimated coefficients
scalar beta_bank = _b[return_bank]
gen delta_covar = beta_bank * (var_bank - var_bank_med)

* =====================================================================
* 4. VECM (Vector Error Correction Model)
* =====================================================================
* Determine lag length of VAR
varsoc y1 y2 y3, maxlag(8)

* Johansen tests for cointegration
vecrank y1 y2 y3, lags(3)

* Estimate VECM with 2 cointegrating equations (rank=2)
vec y1 y2 y3, rank(2) lags(3)
```

---

## Part 2: Individual Material Summaries

### 1. BOOKS_An_ISM-based approach analyzing interactions among variables of reverse logistics in automobile industries
* **Source File**: `BOOKS_An_ISM-based approach analyzing interactions among variables of reverse logistics i_Unknown.txt`
* **Key Objective & Hypothesis**: Analyze and structure the interaction among variables of reverse logistics in the Indian automobile industry using Interpretive Structural Modeling (ISM).
* **Methodology**: Identification of 14 key variables of reverse logistics. ISM is used to build a hierarchical structural relationship, grouping variables based on their driving power and dependence power.
* **Key Findings & Contributions**: "Regulations" emerged at the bottom of the ISM model, indicating that it is the most significant enabler with the highest driving power. The model provides managers with a framework to prioritize reverse logistics factors.

### 2. BOOKS_Biørn_Erik-Econometrics of panel data _ methods and applications
* **Source File**: `BOOKS_Biørn_Erik-Econometrics of panel data _ methods and applications-Oxford University Pre_2017.txt`
* **Key Objective & Hypothesis**: Comprehensive textbook detailing estimators, tests, and models for analyzing panel data.
* **Methodology**: Detailed analysis of Fixed Effects (FE), Random Effects (RE), Generalized Least Squares (GLS), Hausman-Taylor, dynamic models using GMM, and multi-dimensional panels.
* **Key Findings & Contributions**: Discusses the properties of the Fuller-Battese transformation for nested error components, the MVLUE status of GLS, and models with individual/time intercepts.

### 3. BOOKS_Unknown_A structural VAR analysis of Islamic financing in Malaysia
* **Source File**: `BOOKS_Unknown_A structural VAR analysis of Islamic financing in Malaysia pp371-386pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Evaluate the relationship between Islamic financing and key economic/financial variables (real output, stock prices, interest rates, price level) in Malaysia.
* **Methodology**: Uses a Structural Vector Autoregressive (SVAR) model with contemporaneous identifying restrictions. Data includes monthly variables, and lag selection is determined by the Schwarz Information Criterion (SIC).
* **Key Findings & Contributions**: Islamic financing in Malaysia is susceptible to macroeconomic shocks. It is not fully decoupled from interest rate changes, as interest rate shocks negatively influence Islamic financing growth, indicating market linkages.

### 4. BOOKS_Unknown_A time-varying approach to analysing fiscal policy and asset prices in South Africa
* **Source File**: `BOOKS_Unknown_A time-varying approach to analysing fiscal policy and asset prices in South Afr_Unknown.txt`
* **Key Objective & Hypothesis**: Investigate the time-varying effects of fiscal policy on asset prices in South Africa since 1966.
* **Methodology**: Estimates a Time-Varying Parameter Vector Autoregressive (TVP-VAR) model with stochastic volatility via Markov Chain Monte Carlo (MCMC) simulations.
* **Key Findings & Contributions**: The impact of fiscal shocks on stock and house prices changes significantly over time. The TVP-VAR model with stochastic volatility avoids coefficient misspecification present in constant-parameter VARs.

### 5. BOOKS_Unknown_A Comparison of Classification/Regression Trees and Logistic Regression in Failure Models
* **Source File**: `BOOKS_Unknown_A-Comparison-of-Classification-Regression-Trees-and-L_2015_Procedia-Economicpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Compare the prediction performance of Classification and Regression Trees (CART) versus traditional Logistic Regression (LR) in identifying failures in micro-entities.
* **Methodology**: Applies CART and LR to a matched-pair sample of UK micro-entities (1999-2008). Predictors include financial ratios, macro variables, and non-financial details. Evaluated using AUC-ROC.
* **Key Findings & Contributions**: CART outperforms LR in failure prediction. Key terminal node splits identify Cash-to-Total-Assets (CASHTA) and the number of county court judgments (ccjs) as major predictors.

### 6. BOOKS_Unknown_An Econometric Analysis of Gold Prices in Turkey
* **Source File**: `BOOKS_Unknown_An-Econometric-Analysis-of-Gold-Prices-in-Tu_2015_Procedia-Economics-and-Finpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Identify variables affecting gold prices on the Turkish Gold Exchange.
* **Methodology**: Cointegration testing using the Engle-Granger two-step procedure, followed by GARCH and EGARCH(1,1) volatility models.
* **Key Findings & Contributions**: London Bullion Market prices are the single most important variable. Gold prices on the Turkish Gold Exchange are asymmetric and negatively impacted by Dow Jones Index shocks and exchange rate changes, with EGARCH capturing leverage volatility.

### 7. BOOKS_Unknown_Ardian CoVaR
* **Source File**: `BOOKS_Unknown_Ardian CoVaRpdf_2016.txt`
* **Key Objective & Hypothesis**: Propose CoVaR and $\Delta$CoVaR as systemic risk measures.
* **Methodology**: Employs quantile regression and dynamic bivariate GARCH models. Predicts $\Delta$CoVaR using lagged firm characteristics (leverage, size, maturity mismatch).
* **Key Findings & Contributions**: Shows that size, leverage, and maturity mismatch predict systemic risk contributions. Provides a countercyclical macroprudential tool for financial regulation.

### 8. BOOKS_Unknown_Are stock prices stationary? Some new evidence from a panel data approach
* **Source File**: `BOOKS_Unknown_Are stock prices stationary Some new evidence from a panel data approach pp387-4_Unknown.txt`
* **Key Objective & Hypothesis**: Test the stationarity of stock prices (mean reversion) for a panel of 16 OECD stock price indices (1970-2011).
* **Methodology**: Seemingly Unrelated Regression (SUR)-based linear and non-linear panel unit root tests (SURADF and PESTAR), which control for cross-sectional dependencies.
* **Key Findings & Contributions**: Panel unit root tests find significant evidence of stock price stationarity (mean reversion) for a subset of OECD countries, demonstrating the power gain from panel structures compared to univariate unit root tests.

### 9. BOOKS_Unknown_Ben_Vogelvang_Econometrics_Theory_and_Applications
* **Source File**: `BOOKS_Unknown_Ben_Vogelvang_Econometrics_Theory_and_Applicatib-okorgpdf_Unknown.txt`
* **Key Objective & Hypothesis**: General econometrics textbook covering basic and intermediate regression frameworks with EViews.
* **Methodology**: Ordinary Least Squares (OLS), hypothesis testing, Structural Equation Modeling (SEM), partial adjustment models, and time-series concepts.
* **Key Findings & Contributions**: Explains structural and reduced-form equations, parameter interpretation, EViews project setup, and diagnostic tests for autocorrelation.

### 10. BOOKS_Unknown_Canonical correlation analysis Macroeconomic variables versus stock returns
* **Source File**: `BOOKS_Unknown_Canonical correlation analysis Macroeconomic variables versus stock returns pp17_Unknown.txt`
* **Key Objective & Hypothesis**: Assess the relationship between macroeconomic variables and stock returns on the Zimbabwe Stock Exchange (ZSE).
* **Methodology**: Uses Canonical Correlation Analysis (CCA) to evaluate multivariate correlations between a set of macroeconomic indicators and stock indices.
* **Key Findings & Contributions**: Finds a strong canonical correlation between macroeconomic stability (inflation, interest rates) and stock market performance.

### 11. BOOKS_Unknown_Carbon footprint stock analysis of US manufacturing a time series input-output LCA
* **Source File**: `BOOKS_Unknown_Carbon footprint stock analysis of US manufacturing a time series input-output L_Unknown.txt`
* **Key Objective & Hypothesis**: Conduct a carbon footprint stock analysis of US manufacturing sectors over time.
* **Methodology**: Uses a time-series Economic Input-Output Life Cycle Assessment (EIO-LCA) combined with stochastic decision modeling and fuzzy DEA.
* **Key Findings & Contributions**: Tracks carbon footprint intensity across US manufacturing subsectors, proving that fuzzy DEA and input-output frameworks can optimize emission reduction strategies.

### 12. BOOKS_Unknown_Cashflows earnings and timevarying expected stock returns
* **Source File**: `BOOKS_Unknown_Cashflows earnings and timevarying expected stock returns 42-62pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Examine the Fama-French three-factor and multi-factor models for explaining cash-flow (C/P) and earnings (E/P) momentum returns.
* **Methodology**: Uses rolling-window regressions (60-month windows) and incorporates a GARCH(1,1) error process to model time-varying volatility.
* **Key Findings & Contributions**: The adjusted $R^2$ of the estimated four-factor model reaches 0.94. Risk factors associated with firm-level accounting details explain momentum portfolios, with GARCH successfully capturing volatility clusters.

### 13. BOOKS_Unknown_digital2015-1020404395-T42661-Nike Lestari penjelasan covar pdf
* **Source File**: `BOOKS_Unknown_digital2015-1020404395-T42661-Nike Lestari penjelasan covar pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Analyze the systemic risk contributions of individual banks in Indonesia.
* **Methodology**: DCC-GARCH models are used to estimate time-varying tail co-movements, followed by fixed-effects and random-effects panel regressions of bank characteristics on $\Delta$CoVaR.
* **Key Findings & Contributions**: Bank size and individual asset risk are the primary determinants of systemic risk contribution ($\Delta$CoVaR) in the Indonesian perbanking sector.

### 14. BOOKS_Unknown_Do we bank on regulation or reputation? A meta-analysis and meta-regression of organizational trust
* **Source File**: `BOOKS_Unknown_Do we bank on regulation or reputation A meta-analysis and meta-regression of or_Unknown.txt`
* **Key Objective & Hypothesis**: Synthesize evidence on organizational trust drivers in banking.
* **Methodology**: Conducts a meta-regression and structural equation modeling (SEM) using results from 22 previous empirical papers.
* **Key Findings & Contributions**: Customer satisfaction and corporate reputation are the primary determinants of customer trust, while regulatory compliance provides a secondary, baseline trust effect.

### 15. BOOKS_Unknown_Does willingness-to-pay for weather index-based insurance follow covariant shocks?
* **Source File**: `BOOKS_Unknown_Does willingness-to-pay for weather index-based insurance follow covariant shock_Unknown.txt`
* **Key Objective & Hypothesis**: Examine whether willingness-to-pay (WTP) for weather index-based insurance is influenced by covariant weather shocks.
* **Methodology**: Surveys 360 rural Ethiopian households, applying OLS regressions alongside quantile regressions (5% to 95% percentiles).
* **Key Findings & Contributions**: Quantile regression reveals that WTP determinants are highly heterogeneous. Covariant weather anomalies significantly increase WTP, and quantile regression is robust to non-normal errors.

### 16. BOOKS_Unknown_Econometrics of Information and Efficiency
* **Source File**: `BOOKS_Unknown_Econometrics-of-Information-and-Efficiencypdf_Unknown.txt`
* **Key Objective & Hypothesis**: Develop econometric models integrating information theory, entropy, and industrial efficiency.
* **Methodology**: Theoretical constructs, minimax estimators, and entropy maximization models under linear constraints.
* **Key Findings & Contributions**: Integrates entropy measures into efficiency models, showing how information slacks affect predictive and SFA frontier performance.

### 17. BOOKS_Unknown_Forecasting stock index volatility with GARCH models: international evidence
* **Source File**: `BOOKS_Unknown_Forecasting stock index volatility with GARCH models international evidence pp44_Unknown.txt`
* **Key Objective & Hypothesis**: Compare the forecasting performance of seven GARCH-family models for 21 stock indices.
* **Methodology**: Daily returns are modeled using standard GARCH, EGARCH, TGARCH, etc. Out-of-sample volatility forecasts are evaluated using Hansen's Superior Predictive Ability (SPA) test.
* **Key Findings & Contributions**: Parsimonious GARCH models (specifically standard GARCH(1,1) and TGARCH) provide the best conditional variance forecasts, showing that complex parameters do not always improve forecasts.

### 18. BOOKS_Unknown_Fuzzy time series forecasting for supply chain disruptions
* **Source File**: `BOOKS_Unknown_Fuzzy time series forecasting for supply chain disruptions pp 419-435 pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Evaluate the performance of Fuzzy Time Series (FTS) in forecasting supply chain demand under disruptions.
* **Methodology**: Implements discrete-event simulation (beer game) and Song and Chissom's FTS model. Compares FTS to Box-Jenkins ARIMA.
* **Key Findings & Contributions**: FTS models outperform Box-Jenkins ARIMA in managing supply chain fluctuations when demand is highly non-linear or disrupted.

### 19. BOOKS_Unknown_Genetic algorithm based fuzzy time series tourism demand forecast model
* **Source File**: `BOOKS_Unknown_Genetic algorithm based fuzzy time series tourism demand forecast model pp 483-5_Unknown.txt`
* **Key Objective & Hypothesis**: Develop a fuzzy time series forecasting model optimized with Genetic Algorithms (GA) for predicting tourism demand.
* **Methodology**: Combines high-order fuzzy time series with GA to optimize the lengths of intervals.
* **Key Findings & Contributions**: The GA-optimized FTS model provides superior forecasting accuracy (lowest MAPE) compared to standard fuzzy models and traditional regression.

### 20. BOOKS_Unknown_Gujarati__Basic_Econometrics
* **Source File**: `BOOKS_Unknown_Gujarati__Basic_Econometricspdf_Unknown.txt`
* **Key Objective & Hypothesis**: Classic introductory econometrics textbook.
* **Methodology**: Covers OLS regression, CLRM assumptions, diagnostics for heteroskedasticity, autocorrelation, and model selection.
* **Key Findings & Contributions**: Explains model selection criteria, the dummy variable trap, standardized variables, and large-sample properties like consistency.

### 21. BOOKS_Unknown_Management practices and modeling the seasonal variation in health care waste
* **Source File**: `BOOKS_Unknown_Management practices and modeling the seasonal variation in health care waste A _Unknown.txt`
* **Key Objective & Hypothesis**: Model seasonal patterns in healthcare waste generation in Uttarakhand, India.
* **Methodology**: Fits polynomial regression (up to the 6th order) and multiple linear regression (MLR) and compares results to ANN models.
* **Key Findings & Contributions**: Healthcare waste exhibits strong seasonal fluctuations. The 6th-order polynomial model delivers an $R^2$ of 0.9529, proving effective for facility capacity planning.

### 22. BOOKS_Unknown_Managing variability in ocean shipping
* **Source File**: `BOOKS_Unknown_Managing variability in ocean shipping 7-21pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Evaluate transit time and schedule variability in ocean shipping and its impact on inventory.
* **Methodology**: Stochastic discrete event simulation and executive interviews.
* **Key Findings & Contributions**: Lead-time transit variability significantly inflates logistics costs. Recommends standardizing transit windows rather than focusing on shipping speed.

### 23. BOOKS_Unknown_Minimum variance hedging when spot price changes are partially predictable
* **Source File**: `BOOKS_Unknown_Minimum variance 654-663pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Re-evaluate minimum variance hedge ratio (MVHR) estimation when spot price changes are predictable.
* **Methodology**: Compares the traditional OLS regression (changes in spot on changes in futures) with an expanded regression incorporating the spot-futures spread at the start of the hedge.
* **Key Findings & Contributions**: Traditional MVHR estimates are inefficient, and R2 risk reduction is biased downward when spot predictability is omitted. The expanded model corrects this bias, increasing hedge efficiency.

### 24. BOOKS_Unknown_Properties of instrumental variables estimation in logit-based demand models
* **Source File**: `BOOKS_Unknown_Properties of instrumental variables estimation in logit-based demand models Fin_Unknown.txt`
* **Key Objective & Hypothesis**: Investigate the finite sample properties of Instrumental Variable (IV) estimation in logit choice models under weak instruments.
* **Methodology**: Monte Carlo simulation comparing two-stage GMM, OLS, and control function approaches in demand models with endogeneity.
* **Key Findings & Contributions**: Weak instruments lead to high bias and mean squared errors in price coefficients. The control function approach yields robust results when instrument quality is verified.

### 25. BOOKS_Unknown_Selection and industrial applications of panel data based demand forecasting models
* **Source File**: `BOOKS_Unknown_Selection and industrial applications of panel data based demand forecasting mod_Unknown.txt`
* **Key Objective & Hypothesis**: Comprehensive review of panel data demand forecasting models and spatial autoregressive techniques.
* **Methodology**: Evaluates fixed effects, random effects, dynamic panels (Difference and System GMM), and spatial dependency estimators.
* **Key Findings & Contributions**: Dynamic panel models (Arellano-Bond) are highly effective in demand forecasting by controlling for lagged consumption. Spatial panel models capture cross-sectional geographical dependencies.

### 26. BOOKS_Unknown_Selection and industrial applications of panel data based demand forecasting models (Duplicate)
* **Source File**: `BOOKS_Unknown_Selection and industrial applications of panel data based demand forecasting mod_Unknown_1.txt`
* **Key Objective & Hypothesis**: Identical review of panel forecasting, fixed/random effects, dynamic panels, and spatial dependency estimators.
* **Key Findings & Contributions**: Emphasizes the role of GMM and panel techniques in mitigating omitted variable bias and accounting for spatial dependencies.

### 27. BOOKS_Unknown_Statistics and Econometrics for Finance
* **Source File**: `BOOKS_Unknown_Statistics and Econometrics for Finance Abdulkader Aljandali auth-Quantitative A_2016.txt`
* **Key Objective & Hypothesis**: SPSS-oriented handbook for financial econometric applications.
* **Methodology**: Regression, hypothesis testing, nonparametric tests, and seasonal additive/multiplicative decomposition.
* **Key Findings & Contributions**: Provides step-by-step SPSS workflows for checking residuals, estimating parameters, and constructing seasonal forecasts.

### 28. BOOKS_Unknown_Testing moderating effects in PLS path models with composite variables
* **Source File**: `BOOKS_Unknown_Testing moderating effects in PLS path models with composite variables pp 1887- _1900.txt`
* **Key Objective & Hypothesis**: Explain how to model and test moderation in Partial Least Squares (PLS) path models with composite constructs.
* **Methodology**: Implements two-stage and orthogonalizing approaches in PLS-SEM using ADANCO software.
* **Key Findings & Contributions**: Outlines how standardizing composite indicators and computing multiplicative interaction terms ($X \times M$) prevents multicollinearity, improving coefficient interpretation.

### 29. BOOKS_Unknown_The effect of leverage mimicking portfolios in explaining stock returns variations
* **Source File**: `BOOKS_Unknown_The effect of leverage mimicking portfolios in explaining stock returns variatio_Unknown.txt`
* **Key Objective & Hypothesis**: Evaluate if leverage-mimicking factors can explain stock return variations.
* **Methodology**: Portfolios are sorted by leverage (Fama-French sorting). Evaluates a five-factor asset pricing model using time-series OLS with White's robust standard errors.
* **Key Findings & Contributions**: A five-factor model containing the leverage-mimicking factor (LMF) outperforms standard three-factor models, proving that leverage is a priced risk factor in equity markets.

### 30. BOOKS_Unknown_The impact of financial reforms on bank's interest margins: a panel data analysis
* **Source File**: `BOOKS_Unknown_The impact of financial reforms on banks interest margins a panel data analysis _Unknown.txt`
* **Key Objective & Hypothesis**: Analyze the impact of financial reforms, interest rate liberalization, and banking supervision on interest margins across 76 countries.
* **Methodology**: Dynamic panel GMM (Arellano-Bond) on a BankScope dataset of over 1,300 banks.
* **Key Findings & Contributions**: Deregulation of interest rate controls decreases net interest margins. However, stricter capital requirements and banking supervision increase net interest margins due to compliance costs.

### 31. BOOKS_Unknown_The influence of personal values and demographic variables on customer loyalty in the banking industry
* **Source File**: `BOOKS_Unknown_The influence of personal values and demographic variables on customer loyalty i_Unknown.txt`
* **Key Objective & Hypothesis**: Analyze the impact of personal values on retail bank customer loyalty.
* **Methodology**: Surveys bank customers, applying structural equation modeling (SEM) and regression analysis.
* **Key Findings & Contributions**: Personal values (e.g., self-transcendence, conservation) indirectly drive loyalty via customer satisfaction.

### 32. BOOKS_Unknown_The influence of sociodemographic variables on customer satisfaction and loyalty in private banking
* **Source File**: `BOOKS_Unknown_The influence of sociodemographic variables on customer satisfaction and loyalty_Unknown.txt`
* **Key Objective & Hypothesis**: Analyze the moderating role of sociodemographics on loyalty in private banking.
* **Methodology**: Multiple regression and interaction modeling.
* **Key Findings & Contributions**: Customer satisfaction is moderated by liquid asset levels, showing that high-net-worth clients have different loyalty thresholds.

### 33. BOOKS_Unknown_The optimal LTV-ratio, mortgage market variability and monetary policy regimes
* **Source File**: `BOOKS_Unknown_The optimal LTV-ratio mortgage market variability and monetary policy regimes A _Unknown.txt`
* **Key Objective & Hypothesis**: Derive the optimal Loan-to-Value (LTV) ratio that maximizes return on home equity (RHE) and evaluate mortgage market variability.
* **Methodology**: Demand-side optimization model endogenizing LTV ratio, mortgage rate, and house appreciation.
* **Key Findings & Contributions**: The optimal LTV ratio peaks during housing booms. Proves that if monetary policy ignores asset price inflation, mortgage market variability increases.

### 34. BOOKS_Unknown_Variable portfolio proposal for banking efficiency assessment
* **Source File**: `BOOKS_Unknown_Variable portfolio proposal for banking efficiency assessmentpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Assess banking efficiency using a variable portfolio Data Envelopment Analysis (DEA) model.
* **Methodology**: Dynamic DEA models with variable inputs and outputs, compared with a Cobb-Douglas stochastic frontier.
* **Key Findings & Contributions**: A variable input/output portfolio in DEA resolves model misspecification caused by bank size diversity, providing more accurate efficiency scores than fixed-parameter models.

### 35. BOOKS_Unknown_Volatility behaviour of stock index futures in China: a bivariate GARCH approach
* **Source File**: `BOOKS_Unknown_Volatility behaviour of stock index futures in China a bivariate GARCH approach _Unknown.txt`
* **Key Objective & Hypothesis**: Investigate the volatility transmission between China's CSI 300 spot and index futures markets.
* **Methodology**: Employs bivariate Constant Conditional Correlation (CCC) and Dynamic Conditional Correlation (DCC) GARCH models on high-frequency intraday data.
* **Key Findings & Contributions**: Identifies strong bi-directional volatility transmission. DCC-GARCH models outperform static CCC models in capturing time-varying covariance.

### 36. PAPER_Alvarado_Inflation targeting and policy rules: the case of Mexico
* **Source File**: `PAPER_Alvarado_Inflation targeting and policy rules _ the case of Mexico Apple Academic Presspd_2001.txt`
* **Key Objective & Hypothesis**: Evaluate the monetary policy rule (Taylor rule) of the Bank of Mexico (2001-2012).
* **Methodology**: Estimates forward-looking Taylor rules using GMM to address endogeneity. Split-sample regressions check stability.
* **Key Findings & Contributions**: Confirm that Banxico responds to inflation expectations. The results support the Calvo-Reinhart "fear of floating" hypothesis, as exchange rate deviations significantly impact interest rate adjustments.

### 37. PAPER_Asymmetric CoVaR: An Application to International Banking
* **Source File**: `PAPER_Asymmetric_Covar- An Application to International Banking SSRN-id1773902pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Assess systemic risk contributions ($\Delta$CoVaR) in international banks, testing for asymmetry.
* **Methodology**: CoVaR quantile regressions and GARCH models containing returns asymmetry dummies.
* **Key Findings & Contributions**: Banks contribute asymmetric systemic risk, with spillovers being much larger when returns are negative. Short-term wholesale funding is the primary systemic driver.

### 40. PAPER_Gianni_Amisano Carlo Giannini auth-Topics in Structural VAR Econometrics
* **Source File**: `PAPER_Gianni_Amisano Carlo Giannini auth-Topics in Structural VAR Econometrics-Springer-Verla_1997.txt`
* **Key Objective & Hypothesis**: Academic textbook presenting the mathematical foundations of Structural VAR (SVAR).
* **Methodology**: SVAR formulation (K-model, C-model, AB-model), Maximum Likelihood estimation, reparameterizations, and impulse response function derivation.
* **Key Findings & Contributions**: Establishes structural VAR identification frameworks, enabling researchers to map structural economic shocks from reduced-form VAR residuals.

### 41. PAPER_G_Lopez-Espinosa Short Term wholesale funding and systemic risk: A global CoVaR approach
* **Source File**: `PAPER_G_Lopez-Espinosa Short Term wholesale funding and systemic risk- A global covar ap_Unknown.txt`
* **Key Objective & Hypothesis**: Identify the balance sheet drivers of systemic risk in global systemically important banks.
* **Methodology**: Quantile regression, DCC-GARCH, and dynamic panel regressions with firm/time fixed-effects.
* **Key Findings & Contributions**: Short-term wholesale funding is the primary driver of systemic risk contribution ($\Delta$CoVaR). Bank size does not increase systemic risk within the class of large banks.

### 42. PAPER_Katarina_Juselius The Cointegrated VAR Model: Methodology and Applications
* **Source File**: `PAPER_Katarina_Juselius The Cointegrated VAR Model Methodology and Applicationspdf_Unknown.txt`
* **Key Objective & Hypothesis**: Advanced textbook on Cointegrated VAR (CVAR) and VECM modeling.
* **Methodology**: Johansen cointegration tests, VECM estimations, vector error-correction reparameterizations, and structural hypothesis testing.
* **Key Findings & Contributions**: Provides a framework to test long-run structural hypotheses (e.g., UIP, PPP, fisher effects) simultaneously in a multivariate non-stationary system.

### 43. PAPER_Two-stage DEA-Truncated Regression: Application in banking efficiency and financial development
* **Source File**: `PAPER_Two-stage_DEA-Truncated Regression- Application in banking efficiency and financial develo_Unknown.txt`
* **Key Objective & Hypothesis**: Analyze the efficiency of peripheral European domestic banks and test the impact of risk variables.
* **Methodology**: First stage: Malmquist Productivity Index DEA. Second stage: Double Bootstrapped Truncated Regression (Simar-Wilson).
* **Key Findings & Contributions**: Peripheral banks operate on a distinct efficiency meta-frontier. Bank risk variables and financial development significantly impact banking efficiency.

### 44. PAPER_Unknown_-10-CoVaR
* **Source File**: `PAPER_Unknown_-10-CoVaRpdf_2013.txt`
* **Key Objective & Hypothesis**: Pedagogical overview of CoVaR, $\Delta$CoVaR, and systemic risk.
* **Methodology**: Explains the math and implementation steps of quantile regression for CoVaR.
* **Key Findings & Contributions**: Clarifies that CoVaR measures tail risk spillovers, showing that Citigroup or other banks can have identical individual VaR but vastly different $\Delta$CoVaR.

### 45. PAPER_Unknown_20151209-econo-shimizu-wp-covarfull20150622
* **Source File**: `PAPER_Unknown_20151209-econo-shimizu-wp-covarfull20150622pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Evaluate the impact of banking regulators' crisis management on systemic risk during the Japanese financial crisis.
* **Methodology**: Bivariate DCC-GARCH estimation of CoVaR, followed by panel regressions (random effects) of CoVaR on crisis management dummies.
* **Key Findings & Contributions**: Public fund injections (PFI) with multiple recipients generated adverse contagion. PCA and FRS programs had mixed success, and crisis management did not work well for systemic tail risk.

### 46. PAPER_Unknown_a425_garch
* **Source File**: `PAPER_Unknown_a425_garchpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Lecture notes on GARCH and EGARCH volatility models.
* **Methodology**: Fits GARCH(1,1) and EGARCH(1,1) in EViews on Xerox stock returns.
* **Key Findings & Contributions**: Shows the relation between GARCH(1,1) and ARMA(1,1) for squared errors. Explains how EGARCH models log-variance and captures leverage effects.

### 47. PAPER_Unknown_CoCVaR approach: systemic risk contribution measurement
* **Source File**: `PAPER_Unknown_CoCVaR_approach_systemic_risk_contribution_measurementpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Propose CoCVaR (Conditional Expected Shortfall of system conditional on bank distress) as a systemic risk measure.
* **Methodology**: CVaR (superquantile) regression estimated via Portfolio Safeguard (PSG). Compares CoCVaR against CoVaR for US banks.
* **Key Findings & Contributions**: CoCVaR captures severe tail losses beyond VaR, offering a unique perspective on systemic risk contributions.

### 48. PAPER_Unknown_covar_0_2
* **Source File**: `PAPER_Unknown_covar_0_2pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Propose systemic risk measure CoVaR and $\Delta$CoVaR (Pre-publication draft of AER article).
* **Methodology**: Bivariate diagonal VECH GARCH(1,1) and quantile regression. Regresses systemic risk contribution on firm characteristics.
* **Key Findings & Contributions**: Confirms leverage, size, maturity mismatch, and credit booms predict systemic risk contributions.

### 49. PAPER_Unknown_covar_slides
* **Source File**: `PAPER_Unknown_covar_slidespdf_Unknown.txt`
* **Key Objective & Hypothesis**: Slides version of the CoVaR paper.
* **Methodology**: Summarizes systemic risk externalities (fire-sales, hoarding, runs) and details quantile regression calculation.
* **Key Findings & Contributions**: Advocates for countercyclical regulation and capital requirements based on forward-looking CoVaR.

### 50. PAPER_Unknown_digital_131603-T 27573-Pengaruh variabel-Tinjauan literatur
* **Source File**: `PAPER_Unknown_digital_131603-T 27573-Pengaruh variabel-Tinjauan literaturpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Theoretical review of interest rates, present value, and the Fisher effect.
* **Methodology**: Compares nominal and real interest rates via the Fisher equation ($i = i_r + \pi^e$), ex ante vs ex post real rates, and short-run Error Correction Models (ECM).
* **Key Findings & Contributions**: Outlines borrowing costs incentives under low real interest rates and explains present value discounting.

### 51. PAPER_Unknown_dlscribcom_pengaruh-variabel-makro-terhadap-konsumsi-masyarakat-indonesia
* **Source File**: `PAPER_Unknown_dlscribcom_pengaruh-variabel-makro-terhadap-konsumsi-masyarakat-indonesiapdf_Unknown.txt`
* **Key Objective & Hypothesis**: Analyze the impact of macro variables on consumption in Indonesia (2000-2006).
* **Methodology**: Fits permanent income consumption models, checking for multicollinearity and parameter sensitivity.
* **Key Findings & Contributions**: Consumption is highly sensitive to permanent income. Parameter estimates ($\beta_1 = 0.968$) indicate high responsiveness of consumption to disposable income.

### 52. PAPER_Unknown_FOCUS Series Marine Habart-Corlosquet Jacques Janssen Raimondo Manca-VaR Methodology
* **Source File**: `PAPER_Unknown_FOCUS Series Marine Habart-Corlosquet Jacques Janssen Raimondo Manca-VaR Methodo_2013.txt`
* **Key Objective & Hypothesis**: Value-at-Risk methodology for non-Gaussian finance under Solvency II and Basel III.
* **Methodology**: Semi-Markov models, Gumbel and Weibull extreme value distributions, and SCR standard formula calculations.
* **Key Findings & Contributions**: Gaussian assumptions underestimate tail risks. Semi-Markov models and jump processes (Merton's jump model) fit empirical return distributions better.

### 53. PAPER_Unknown_Hassan_Sabzevari_PhD_Thesis
* **Source File**: `PAPER_Unknown_Hassan_Sabzevari_PhD_Thesispdf_Unknown.txt`
* **Key Objective & Hypothesis**: Estimate systemic risk contributions of peripheral European banks (GIIPS) on 14 major European banking systems.
* **Methodology**: Dynamic Conditional Correlation (DCC)-CoVaR and Quantile Regression-CoVaR.
* **Key Findings & Contributions**: Finds a substantial spillover effect of GIIPS banking on European banking systems, which increases during financial crises.

### 54. PAPER_Unknown_Li_Yanshuang--Evaluation of VaR calculation methods
* **Source File**: `PAPER_Unknown_Li_Yanshuang--Evaluation_of_VaR_calculation_methods__pdf_2008.txt`
* **Key Objective & Hypothesis**: Evaluate VaR calculation methods in the Chinese stock market.
* **Methodology**: Compares Variance-Covariance, RiskMetrics, Monte Carlo, and Historical Simulation (HS). Evaluated via Christoffersen and Kupiec coverage tests.
* **Key Findings & Contributions**: HS and RiskMetrics were rejected in terms of coverage. Monte Carlo modified with GARCH (MCEA) has the lowest volatility.

### 55. PAPER_Unknown_Measuring cost efficiency in banking: Econometric and linear programming evidence
* **Source File**: `PAPER_Unknown_Measuring cost efficiency in banking- Econometric and linear programming evidenc_Unknown.txt`
* **Key Objective & Hypothesis**: Compare econometric cost frontiers (SFA) with linear programming (DEA) in measuring banking cost efficiency.
* **Methodology**: Stochastic translog cost frontier (parametric) vs DEA (non-parametric) on US banking data.
* **Key Findings & Contributions**: The two methods yield very similar results regarding cost economies (scale/scope) but different results for individual cost efficiency scores.

### 56. PAPER_Unknown_Measuring systemic risk in the European banking sector: a copula CoVaR approach
* **Source File**: `PAPER_Unknown_Measuring systemic risk in the European banking sector- a copula CoVaR approachp_Unknown.txt`
* **Key Objective & Hypothesis**: Estimate CoVaR and CoES using copula functions in the European banking sector.
* **Methodology**: Bivariate copulas (Frank, Gumbel, Student-t) with GARCH marginals, followed by fixed-effects panel regressions of risk determinants.
* **Key Findings & Contributions**: Copula CoVaR allows dynamic correlation and skewed marginal distributions. Size, leverage, and equity beta are significant systemic risk drivers.

### 57. PAPER_Unknown_Measuring systemic risk in emerging markets using CoVaR
* **Source File**: `PAPER_Unknown_Measuring_systemic_risk_in_emerging_markets_using_CoVaR_-_24113pdf_Unknown.txt`
* **Key Objective & Hypothesis**: Assess systemic risk contributions of banking, insurance, and other financial services in emerging markets (Latin America, Southeast Asia, Eastern Europe).
* **Methodology**: Quantile regression-based CoVaR model using weekly index data (1995-2013).
* **Key Findings & Contributions**: The banking industry contributes significantly more to systemic risk in emerging markets during distress than the insurance or services industries. Contributions rose post-2008.

### 58. PAPER_Unknown_metadata_2014_sr348_covar
* **Source File**: `PAPER_Unknown_metadata_2014_sr348_covarpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Data citation and metadata for Adrian and Brunnermeier's quarterly panel of CoVaR and $\Delta$CoVaR dataset (1971-2013).
* **Methodology**: Systemic risk measures calculated from CRSP, Compustat, and Fama-French factors using quantile regressions.
* **Key Findings & Contributions**: Provides academic metadata to facilitate external studies on systemic risk.

### 59. PAPER_Unknown_Multivariate market risk evaluation between Malaysian Islamic stock index and sectoral indices
* **Source File**: `PAPER_Unknown_Multivariate market risk evaluation between Malaysian Islamic stock index and se_Unknown.txt`
* **Key Objective & Hypothesis**: Examine return and volatility transmission between Malaysian Islamic stock index (FBMS) and sectoral indices.
* **Methodology**: Asymmetric BEKK-GARCH model using daily returns.
* **Key Findings & Contributions**: FBMS plays a leading role in mean return spillovers. Transmission of past shocks, volatilities, and leverage effects are highly significant across all sectors.

### 60. PAPER_Unknown_Palgrave Texts in Econometrics John Hunter Simon P Burke Alessandra Canepa
* **Source File**: `PAPER_Unknown_Palgrave Texts in Econometrics John Hunter Simon P Burke Alessandra Canepa auth-_2017.txt`
* **Key Objective & Hypothesis**: Theoretical textbook on multivariate modeling of non-stationary time series.
* **Methodology**: VAR processes, Cointegration testing, VECM, and canonical correlation.
* **Key Findings & Contributions**: Provides reparameterization guidelines for VAR to VECM, checking cointegrating rank, and identifying structural contemporaneous shocks.

### 61. PAPER_Unknown_Regression Quantiles
* **Source File**: `PAPER_Unknown_Regression Quantilespdf_Unknown.txt`
* **Key Objective & Hypothesis**: Introduce "regression quantiles" as a generalization of sample quantiles to the linear model.
* **Methodology**: Minimization of the sum of weighted absolute residuals, establishing joint asymptotic distributions.
* **Key Findings & Contributions**: The seminal paper on quantile regression. Proves that quantile regression is robust to outliers and non-Gaussian error distributions, outperforming OLS under heavy tails.

### 62. PAPER_Unknown_Systemic risk measurement: Multivariate GARCH estimation of CoVaR
* **Source File**: `PAPER_Unknown_Systemic risk measurement- Multivariate GARCH estimation of CoVaRpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Modify the CoVaR measure by changing distress event from $X_j = VaR_j$ to $X_j \le VaR_j$.
* **Methodology**: Two-step GARCH estimation: univariate GARCH followed by bivariate DCC-GARCH.
* **Key Findings & Contributions**: DCC-GARCH modification allows backtesting of CoVaR and improves consistency with the dependence parameter.

### 63. PAPER_Unknown_Value at Risk Using Volatility Forecasting Models: EWMA, GARCH and Stochastic Volatility
* **Source File**: `PAPER_Unknown_Value_at_Risk_VaR_Using_Volatility_Forecasting_Modpdf_Unknown.txt`
* **Key Objective & Hypothesis**: Compare EWMA (RiskMetrics), GARCH(1,1), and Stochastic Volatility (SV) models for predicting volatility for VaR calculations.
* **Methodology**: Fits GARCH and SV (using STAMP) on preferred Petrobras shares, evaluated via violation backtesting.
* **Key Findings & Contributions**: EWMA (exponential smoothing) is less violated than GARCH and SV for a 1500-observation window, suggesting that simpler models can perform as well as or better than more complex ones in specific windows.

### 64. PAPER_William_H Greene-Econometric Analysis 7th Edition
* **Source File**: `PAPER_William_H Greene-Econometric Analysis 7th Edition-Prentice Hall pdf_2011.txt`
* **Key Objective & Hypothesis**: Advanced textbook for graduate-level econometric theory.
* **Methodology**: Regression foundations, GMM, panel data fixed/random effects, Maximum Likelihood, Tobit models, sample selection (Heckman), and time series models.
* **Key Findings & Contributions**: Classic reference on asymptotic theory, estimator consistency, and matrix algebra formulations.
