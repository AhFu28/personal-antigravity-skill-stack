# Deep Research: Islamic Finance & Waqf Modeling

## Part 1: Domain Synthesis

### Core Frameworks & Theories

Islamic finance operates on the foundational principles of the **Sharia** (Islamic law), which prohibits interest (**Riba**), gambling/speculation (**Maysir**), and ambiguity/contractual uncertainty (**Gharar**), while advocating for ethical wealth accumulation, risk-sharing, and asset-backed transactions. The primary theoretical frameworks analyzed across the literature include:

1. **Profit-and-Loss Sharing (PLS) vs. Debt-like Financing**:
   - **Mudharabah (Trustee Financing)**: A capital-labor partnership where one partner (Rab-al-Maal) provides the capital, and the other (Mudarib) provides managerial expertise. Profits are distributed according to a pre-determined Profit-Sharing Ratio (PSR), whereas financial losses are borne solely by the capital provider, and the entrepreneur loses their effort/time, except in cases of proven negligence (Taqsir) or breach of contract.
   - **Musharakah (Equity Partnership)**: A joint venture where all partners contribute both capital and entrepreneurship. Profits are shared according to mutual agreement, but losses must be distributed strictly in proportion to capital contributions.
   - **Murabahah (Cost-Plus Markup Sale)**: An asset-backed sale where the seller explicitly declares its purchase cost and adds a pre-agreed profit margin. This has become the dominant debt-like financing instrument in Islamic commercial banking, attracting critique for mimicking interest-bearing conventional debt.
   - **Ijarah (Leasing)**: A contract where the bank purchases an asset and leases its usufruct to the customer for rental payments. In **Ijarah Muntahiah Bittamleek** (lease-to-own), ownership is transferred at the end of the lease.

2. **Waqf (Perpetual Charitable Endowments) & Cash Waqf**:
   - **Waqf**: A permanent dedication of property for religious, pious, or charitable purposes. The principal corpus (e.g., land, buildings) must be locked and preserved (cannot be sold, inherited, or gifted), and only the usufruct or returns are distributed.
   - **Cash Waqf**: A flexible modern adaptation where cash is dedicated as waqf. The principal is pooled and invested in Sharia-compliant, low-risk portfolios (e.g., Sukuk, real estate, productive micro-businesses). The investment profits are used for social development (education, healthcare, poverty alleviation).
   - **Micro Waqf Banks (Bank Wakaf Mikro - BWM)**: Regulatory and community-driven initiatives (like those licensed by the OJK in Indonesia) designed to combine social and commercial finance. They provide interest-free micro-financing (Qardh Hassan) alongside intensive business mentoring to ultra-micro entrepreneurs around Islamic boarding schools (Pesantrens).

3. **Sukuk (Islamic Investment Certificates) & Corporate Finance Theories**:
   - **Modified Pecking Order Theory**: Adjusted for dual-banking economies (e.g., Malaysia), suggesting that when internal funds are exhausted, firms prefer PLS Sukuk over conventional debt, fixed-income Sukuk, and lastly equity. PLS Sukuk are positioned higher due to lower monitoring costs and agency problems under ownership/SPV structures.
   - **Trade-Off Theory**: Firms target an optimal debt structure by balancing tax shield advantages against bankruptcy costs, alongside the unique religious and social benefits (CSR alignment) of Sukuk.
   - **Firm Opacity & Information Asymmetry**: Highly opaque firms tend to prefer zero-coupon Sukuk (which mimic debt closely and require less continuous disclosure) over PLS Sukuk or equity, requiring greater regulatory supervision.

4. **Bank Efficiency, Stability, & Competition**:
   - **Lerner Index & Marginal Cost**: Used to measure bank market power. The empirical literature (e.g., Kabir & Worthington) strongly supports the *competition-fragility hypothesis* in both conventional and Islamic banks, indicating that increased competition (lower market power) erodes profit margins and bank franchise value, resulting in higher default risks.
   - **Stochastic Frontier Analysis (SFA) vs. Data Envelopment Analysis (DEA)**: Used to assess cost and technical efficiency. SFA represents a parametric, stochastic approach accounting for random noise, whereas DEA is a non-parametric, linear-programming approach.
   - **Social vs. Commercial Efficiency**: Critical perspectives (e.g., Zubair Hassan) argue that applying standard commercial efficiency frontiers (maximizing cost/profit efficiency) misses the ethical essence of Islamic banking. The primary justification for Islamic banks should be the fulfillment of social responsibilities, even at the cost of profit margins.

5. **Customer Patronage and Behavioral Theories**:
   - Customer behavior is modeled using the **Theory of Reasoned Action (TRA)**, **Theory of Planned Behavior (TPB)**, **Innovation Diffusion Theory (IDT)**, and **Triandis' Theory of Interpersonal Behaviour (TIB)**.
   - Core drivers for adopting Islamic products include religiosity (cognitive and behavioral), perceived relative advantage, compatibility with cultural values, trust, and service quality.
   - The **PAKSERV model** culturally adapts SERVQUAL for Islamic finance, emphasizing the role of *Sincerity* as a critical driver of customer satisfaction and long-term brand loyalty.

---

### Mathematical Foundations

The core quantitative frameworks parsed from the literature are expressed in the following formulations:

1. **Profit-Sharing Ratio (PSR) in Mudharabah**:
   $$Profit_{\text{customer}} = \text{PSR} \times \text{Net Profit}$$
   $$Profit_{\text{bank}} = (1 - \text{PSR}) \times \text{Net Profit}$$
   Where PSR is the pre-agreed percentage of actual profit (not capital) and cannot be fixed as a guaranteed return.

2. **Waqf Cash Return**:
   $$R = \text{Principal} \times r_m$$
   Where $R$ is the cash flow available for social projects, $\text{Principal}$ is the locked cash endowment, and $r_m$ is the monthly/annual rate of return on the investment portfolio.

3. **Merton's Distance to Default (DD)**:
   $$DD = \frac{\ln(A / L) + \left(r - \frac{\sigma_A^2}{2}\right)T}{\sigma_A \sqrt{T}}$$
   Where:
   - $A$: Market value of bank assets.
   - $L$: Face value of bank liabilities (debt).
   - $r$: Risk-free interest rate.
   - $\sigma_A$: Volatility of bank assets.
   - $T$: Time horizon.
   The cumulative probability of default is given by $N(-DD)$.

4. **Lerner Index (Bank Competition)**:
   $$\text{Lerner}_{it} = \frac{P_{it} - \text{MC}_{it}}{P_{it}}$$
   Where:
   - $P_{it}$: Price of bank output (total assets revenue divided by total assets).
   - $\text{MC}_{it}$: Marginal cost of bank $i$ at time $t$, derived from the translog cost function:
     $$\ln \text{TC}_{it} = \alpha_0 + \sum_j \beta_j \ln Y_{jit} + \frac{1}{2} \sum_j \sum_k \gamma_{jk} \ln Y_{jit} \ln Y_{kit} + \sum_m \delta_m \ln W_{mit} + \frac{1}{2} \sum_m \sum_n \theta_{mn} \ln W_{mit} \ln W_{nit} + \sum_j \sum_m \rho_{jm} \ln Y_{jit} \ln W_{mit}$$
     with $TC$ representing total costs, $Y$ representing bank outputs (e.g., financing, securities), and $W$ representing input prices (e.g., cost of fund, cost of labor).

5. **Stochastic Frontier Analysis (SFA) Cost Model**:
   $$\ln \text{TC}_{it} = f(Y_{it}, P_{it}; \beta) + v_{it} + u_{it}$$
   Where:
   - $v_{it} \sim N(0, \sigma_v^2)$ represents random statistical noise.
   - $u_{it} \sim N^+(0, \sigma_u^2)$ is the cost inefficiency parameter (constrained to be non-negative).
   The variance parameter is modeled as:
   $$\gamma = \frac{\sigma_u^2}{\sigma_u^2 + \sigma_v^2}$$

6. **Data Envelopment Analysis (DEA) CCR (Constant Returns to Scale) Model**:
   $$\min_{\theta, \lambda} \theta$$
   $$\text{subject to } -y_i + Y \lambda \ge 0$$
   $$\theta x_i - X \lambda \ge 0$$
   $$\lambda \ge 0$$
   Where:
   - $\theta$: Technical efficiency score of the decision-making unit (DMU).
   - $x_i, y_i$: Vectors of inputs and outputs for DMU $i$.
   - $\lambda$: Weights vector.
   The BCC (Variable Returns to Scale) model is constructed by adding:
   $$\sum_{j=1}^n \lambda_j = 1$$
   The Scale Efficiency (SE) is:
   $$\text{SE} = \frac{\text{Efficiency}_{\text{CCR}}}{\text{Efficiency}_{\text{BCC}}}$$

7. **Dynamic Conditional Correlation (DCC-GARCH)**:
   $$H_t = D_t R_t D_t$$
   Where:
   - $H_t$: Conditional covariance matrix.
   - $D_t = \text{diag}(\sqrt{h_{11,t}}, \dots, \sqrt{h_{NN,t}})$: Diagonal matrix of conditional variances modeled by univariate GARCH processes (such as GJR-GARCH to capture asymmetry).
   - $R_t$: Dynamic correlation matrix, expressed as:
     $$R_t = Q_t^{* -1} Q_t Q_t^{* -1}$$
     $$Q_t = (1 - a - b)\bar{Q} + a (\epsilon_{t-1} \epsilon'_{t-1}) + b Q_{t-1}$$
     with $\bar{Q}$ representing the unconditional correlation matrix of standardized residuals, and $Q_t^{* -1}$ representing a diagonal rescaling matrix.

8. **Event Study Abnormal Returns (Market Model)**:
   $$AR_{it} = R_{it} - (\alpha_i + \beta_i R_{mt})$$
   $$\text{CAR}_i(t_1, t_2) = \sum_{t=t_1}^{t_2} AR_{it}$$
   Where $AR_{it}$ is the abnormal return, $R_{it}$ is stock return, $R_{mt}$ is market index return, and $\text{CAR}_i$ is the cumulative abnormal return across the event window $[t_1, t_2]$.

9. **Panel ARDL (Autoregressive Distributed Lag) Model**:
   $$\Delta y_{it} = \phi_i (y_{it-1} - \theta'_i X_{it-1}) + \sum_{j=1}^{p-1} \lambda_{ij} \Delta y_{it-j} + \sum_{j=0}^{q-1} \gamma'_{ij} \Delta X_{it-j} + \mu_i + \epsilon_{it}$$
   Where $\phi_i$ represents the speed of adjustment back to long-run equilibrium ($\phi_i < 0$), and $\theta_i$ represents the long-run elasticities.

10. **Slovin's Formula (Sample Size)**:
    $$n = \frac{N}{1 + N e^2}$$
    Where $n$ is sample size, $N$ is total population, and $e$ is the acceptable margin of error.

---

### Operational Workflows

#### 1. Sharia Compliance Screening Workflow
A standard operational protocol to verify whether stock equities, capital assets, or corporate project portfolios comply with Sharia guidelines:
```mermaid
graph TD
    A[Start: Initial Asset Portfolio] --> B[Step 1: Qualitative / Activity Screen]
    B --> C{Verify Excluded Industries: <br>Riba/Conventional Finance, Maysir/Gambling, <br>Gharar/Speculation, Haram Foods/Pork/Alcohol, <br>Weapons, Adult Entertainment}
    C -- Yes (Violates) --> D[Reject Asset / Divest]
    C -- No (Passes) --> E[Step 2: Quantitative / Financial Screen]
    E --> F{Check Financial Ratios: <br>1. Debt / Total Assets < 33% <br>2. Cash + Interest Securities / Assets < 33% <br>3. Accounts Receivable / Assets < 49%}
    F -- Fails Ratios --> D
    F -- Passes Ratios --> G[Step 3: Dividend Purification]
    G --> H[Calculate percentage of non-Sharia earnings and donate to charity]
    H --> I[End: Sharia-Compliant Asset Approved]
```

#### 2. Sukuk Issuance & Structuring Workflow
1. **Asset Selection**: The originator identifies a pool of tangible assets, usufructs, or services.
2. **SPV Establishment**: The originator creates an independent Special Purpose Vehicle (SPV) to eliminate balance sheet exposure and protect investors.
3. **Asset Purchase**: The SPV issues Sukuk certificates to global investors in exchange for capital. The SPV uses this capital to purchase the selected assets from the originator.
4. **Contract Execution**: The SPV enters into a specific Sharia contract with the originator (e.g., leasing back the assets under **Ijarah** or setting up a **Mudharabah** partnership).
5. **Periodic Distributions**: The rental income, lease repayments, or partnership profits generated by the assets are distributed to Sukuk holders as periodic coupon returns.
6. **Maturity & Redemption**: At maturity, the originator repurchases the assets from the SPV at nominal value, and the SPV uses these proceeds to redeem the Sukuk certificates.

#### 3. Cash Waqf Operational Workflow
1. **Fund Mobilization**: Nadzir (waqf managers) collect cash endowments from Waqif (donors) via digital channels, bank transfers, or regional branches.
2. **Principal Preservation**: The collected cash principal is locked in a dedicated Waqf Capital account. It is legally prohibited to spend or reduce this principal.
3. **Sharia-Compliant Investment**: The pooled principal is allocated to a low-risk, productive investment portfolio (e.g., sovereign Sukuk, real estate usufructs, or micro-finance partnerships).
4. **Surplus Harvesting**: Investment returns are harvested periodically. Management fees (usually capped at 10%) are deducted to sustain the Nadzir.
5. **Social Allocation**: The net surplus is distributed to social sectors:
   - *Direct Welfare*: Health clinics, school scholarships, and community infrastructure.
   - *Productive Micro-finance*: Capitalizing micro-finance institutions (like BWM or BMT) to provide interest-free loans (Qardh Hassan) to micro-entrepreneurs.

#### 4. Bank Efficiency SFA/DEA Analytical Protocol
1. **Model Selection**: Choose between the **Production Approach** (inputs are labor/capital; outputs are accounts/transactions) and the **Intermediation Approach** (inputs are cost of deposits/labor/capital; outputs are total loans/financing/securities). The latter is standard for financial system studies.
2. **Data Assembly**: Compile balanced or unbalanced panel data on banks' total costs, input prices, and output quantities.
3. **DEA Optimization**: Solve input-oriented linear programming models under Constant Returns to Scale (CRS) and Variable Returns to Scale (VRS) to compute technical, pure technical, and scale efficiency scores.
4. **SFA Regression**: Specify a translog or Cobb-Douglas cost frontier. Run maximum likelihood estimation to separate technical inefficiency from random noise.
5. **Post-Frontier Regression**: Regress efficiency scores against bank-specific variables (e.g., capitalization, asset quality, size) and country-specific variables (e.g., GDP growth, regulation) to identify efficiency determinants.

---

### Standard Code Templates

#### Python: Mudharabah Profit Distribution Model
This script demonstrates how to calculate profit distributions under a Mudharabah contract, accounting for capital reserve requirements and loss-bearing rules.

```python
import numpy as np

def calculate_mudharabah_distribution(capital_provider_investment: float, 
                                     total_revenue: float, 
                                     operating_costs: float, 
                                     psr_provider: float, 
                                     waqf_reserve_rate: float = 0.05) -> dict:
    """
    Simulates profit distribution in a Mudharabah partnership.
    - Capital Provider bears all financial losses (up to investment amount).
    - Entrepreneur (Mudarib) loses their effort/labor (valued at 0).
    - Waqf Reserve is deducted from gross profits to ensure fund sustainability.
    """
    net_profit = total_revenue - operating_costs
    
    if net_profit > 0:
        # Deduct waqf reserve for capital preservation
        reserve = net_profit * waqf_reserve_rate
        distributable_profit = net_profit - reserve
        
        provider_share = distributable_profit * psr_provider
        entrepreneur_share = distributable_profit * (1 - psr_provider)
        loss_borne = 0.0
    else:
        # Losses are borne entirely by the capital provider
        reserve = 0.0
        provider_share = 0.0
        entrepreneur_share = 0.0
        # Financial loss capped at capital provider's investment
        loss_borne = min(abs(net_profit), capital_provider_investment)
        
    remaining_capital = capital_provider_investment - loss_borne
    
    return {
        "net_profit": net_profit,
        "waqf_reserve": reserve,
        "provider_payout": provider_share,
        "entrepreneur_payout": entrepreneur_share,
        "loss_borne_by_provider": loss_borne,
        "remaining_capital": remaining_capital
    }

# Example validation
result = calculate_mudharabah_distribution(
    capital_provider_investment=100000.0,
    total_revenue=25000.0,
    operating_costs=15000.0,
    psr_provider=0.60
)
print("Mudharabah Profit Result:", result)
```

#### Python: Merton's Distance to Default (DD) Solvency Model
```python
import numpy as np
from scipy.stats import norm

def merton_distance_to_default(asset_value: float, 
                               liability_face_value: float, 
                               risk_free_rate: float, 
                               asset_volatility: float, 
                               time_horizon: float = 1.0) -> tuple:
    """
    Calculates Merton's Distance to Default (DD) and default probability.
    """
    numerator = np.log(asset_value / liability_face_value) + (risk_free_rate - (asset_volatility**2) / 2.0) * time_horizon
    denominator = asset_volatility * np.sqrt(time_horizon)
    dd = numerator / denominator
    prob_default = norm.cdf(-dd)
    return dd, prob_default

dd, pd = merton_distance_to_default(asset_value=1200.0, liability_face_value=1000.0, risk_free_rate=0.05, asset_volatility=0.20)
print(f"Distance to Default: {dd:.4f}, Probability of Default: {pd:.4f}")
```

#### Stata: Stochastic Frontier Analysis (SFA) of Bank Cost Efficiency
```stata
* Load panel dataset of bank variables
* Variables: ln_tc (log of total cost), ln_y1 (log of financing output), 
* ln_y2 (log of securities investment), ln_w1 (log cost of funds), ln_w2 (log cost of labor)

* Set panel variable structure
xtset bank_id year

* Estimate cost frontier using Translog specification with Half-Normal inefficiency distribution
frontier ln_tc ln_y1 ln_y2 ln_w1 ln_w2 c.ln_y1#c.ln_y1 c.ln_y2#c.ln_y2 c.ln_w1#c.ln_w1 ///
    c.ln_y1#c.ln_y2 c.ln_y1#c.ln_w1 c.ln_y2#c.ln_w1, distribution(half)

* Predict technical cost efficiency scores (ranging between 0 and 1)
predict cost_eff, te

* Summarize efficiency levels by bank category (Islamic vs Conventional)
tabulate bank_type, summarize(cost_eff)
```

#### Stata: Data Envelopment Analysis (DEA) and Panel ARDL
```stata
* Stata commands for Non-Parametric DEA (requires 'dea' package)
* Inputs: cost_funds cost_labor; Outputs: tot_financing securities
dea cost_funds cost_labor = tot_financing securities, rts(vrs) ort(in) saving(dea_results, replace)

* Stata commands for Panel ARDL (requires 'ardl' package)
* Explores long-run and short-run impact of interest rates (ir) on bank deposits (dep)
ardl dep ir inflation gdp, ec
```

---

## Part 2: Individual Material Summaries

### 1. Tanjung (2018)
- **Title & Source File**: *An Integration of Waqf and Ventura Capital: A Proposed Model for Indonesia* (BOOKS_An_Integration of waqf and ventura capital a proposed model for Indonesiapdf_Unknown.txt)
- **Key Objective & Hypothesis**: Propose the modus operandi and contractual structure for a novel financial institution: Waqf-Ventura Capital Syariah (WVCS), combining social finance (waqf) and commercial venture capital in Indonesia.
- **Methodology (Data, models, variables used)**: Qualitative research utilizing content analysis of cash waqf operations, profit-and-loss sharing modes (Mudharabah and Musharakah), and venture capital investment strategies.
- **Key Findings & Contributions**: Identifies three alternative models for WVCS: 1) Pooling waqf funds directly into capital, 2) Pooling waqf funds into a third-party fund, and 3) Pooling waqf funds into both capital and third-party funds. Stresses that Mudharabah and Musharakah contracts must be used to support start-ups and develop the Indonesian economy.

### 2. Al-Shammari (2013)
- **Title & Source File**: *An investigation of voluntary disclosure by Kuwaiti Shariah-compliant companies* (BOOKS_An_Kuwaiti Shariahcompliant companies 21-41pdf_Unknown.txt)
- **Key Objective & Hypothesis**: Measure the extent of voluntary disclosure (overall, conventional, and Islamic-specific) in the annual reports of Shariah-compliant companies in Kuwait and examine its determinants.
- **Methodology (Data, models, variables used)**: Self-constructed disclosure index of 132 items applied to 2009 annual reports of 108 Shariah-compliant firms listed on the Kuwait Stock Exchange. Regression models analyzed voluntary disclosure against firm characteristics (size, leverage, profitability, auditor type).
- **Key Findings & Contributions**: Quantifies overall and category-specific voluntary disclosure levels. Confirms that Shariah compliance places additional moral pressure on companies to voluntarily disclose activities, particularly those related to social responsibility, justice, and non-compliance with Riba.

### 3. Unknown
- **Title & Source File**: *Developing Islamic Waqf Bank as a Mechanism for Financial System Stability* (BOOKS_Developing_Islamic waqf bank as a mechanism for financial system stabilitypdf_Unknown.txt)
- **Key Objective & Hypothesis**: Explore the potential, structure, and challenges of developing an Islamic Waqf Bank (IWB) as a stabilizing mechanism for the financial system.
- **Methodology (Data, models, variables used)**: Qualitative case study and structured interviews with regulators and Islamic finance experts. Focuses on cash waqf structural flows and governance frameworks.
- **Key Findings & Contributions**: Maps out the structural flow of IWB cash waqf through Taslim (trustee/collection) and Tawzi' (distribution) funds. Outlines governance paths from regional councils (SIRC) to director boards. Identifies key obstacles: capital requirements, risky investments, regulatory frameworks, and lack of waqf-banking experts.

### 4. Pirgaip et al. (2020)
- **Title & Source File**: *Do Sukuk provide diversification benefits to conventional bond investors? Evidence from Turkey* (BOOKS_Do_Sukuk provide diversification benefits to conventional bond investors- Evidence _2020.txt)
- **Key Objective & Hypothesis**: Investigate whether the inclusion of Sukuk in conventional bond portfolios provides diversification benefits to investors in Turkey.
- **Methodology (Data, models, variables used)**: Comparative analysis of Turkish bond funds (pure conventional, pure Islamic/Sukuk, and mixed bond funds) from 2014 to 2019. Employed tests of differences in risk-return means/variances, mean-variance spanning, and intersection tests based on CAPM.
- **Key Findings & Contributions**: Mixed bond funds combining Sukuk and conventional bonds exhibit a "lower risk-higher return" profile. Mean-variance spanning tests confirm that adding Sukuk to conventional bond portfolios offers significant diversification benefits, especially during economic downturns.

### 5. AlBalooshi et al. (2020a)
- **Title & Source File**: *Firm Opacity and Islamic Securities Issuance* (BOOKS_Firm_Opacity and Islamic Securities Issuance pdf_2020.txt)
- **Key Objective & Hypothesis**: Analyze the impact of firm opacity on external funding decisions, focusing on the choice between Sukuk and conventional bonds.
- **Methodology (Data, models, variables used)**: Opacity index constructed for 107 Malaysian firms issuing securities from 2005 to 2017. Applied a mixed-level multinomial logistic model, controlling for firm size, leverage, and profitability.
- **Key Findings & Contributions**: As firm opacity levels increase, the probability of issuing zero-coupon Sukuk rises significantly compared to conventional bonds, PLS Sukuk, or equity shares. Managers of opaque firms use zero-coupon Sukuk to limit disclosure, suggesting that zero-coupon Sukuk issuances require stronger regulatory supervision.

### 6. Tang (2018)
- **Title & Source File**: *From Waqf, ancestor worship to the rise of the global trust: A history of the use of the trust as a vehicle for wealth transfer in Singapore* (BOOKS_From_Waqf ancestor worship to the rise of the global trust_ A hipdf_Unknown.txt)
- **Key Objective & Hypothesis**: Examine the historical development, adaptation, and legal conflicts of trusts (including Waqf) in Singapore.
- **Methodology (Data, models, variables used)**: Legal historical analysis and case studies of Arab merchant endowments (Waqf) and Chinese ancestor worship trusts under colonial English trust law.
- **Key Findings & Contributions**: Details how English trust law doctrines, specifically the rule against perpetuities, clashed with the perpetual nature of Waqf and ancestor worship trusts. Shows how statutory reforms were introduced to address governance issues and reconcile these cultural practices with modern trust frameworks.

### 7. Ali (2016)
- **Title & Source File**: *Islamic Banking and Finance in Sub-Saharan Africa: Recent Developments and Existing Challenges* (BOOKS_Islamic_Banking and Finance in Sub-Saharan Africa- Recent Developments and Existing Challenges_2020.txt)
- **Key Objective & Hypothesis**: Assess the growth, regulatory adaptations, and obstacles of the Islamic financial industry in Sub-Saharan Africa.
- **Methodology (Data, models, variables used)**: Descriptive and comparative policy analysis of key markets (South Africa, Nigeria, Kenya, Mauritius) up to 2012.
- **Key Findings & Contributions**: Documents the expansion of Islamic commercial banking and Sukuk issuance in Sub-Saharan Africa. Outlines major constraints, including severe liquidity management challenges, slow product development, regulatory barriers, and lack of public awareness and skilled professionals.

### 8. Hassan & Mollah (2018)
- **Title & Source File**: *Islamic Finance: Ethical Underpinnings, Products, and Institutions* (BOOKS_Islamic_Finance BOOK pdf_2018.txt)
- **Key Objective & Hypothesis**: Provide a comprehensive analysis of the ethical foundations, commercial contracts, and institutional operations of Islamic finance.
- **Methodology (Data, models, variables used)**: Extensive theoretical and empirical literature review, customer satisfaction modeling, and analysis of microfinance initiatives and Basel capital guidelines.
- **Key Findings & Contributions**: Emphasizes that Islamic finance is anchored in justice ('Adl), trust (Amanah), and benevolence (Ihsan). Formulates quantitative models for microfinance income and validates customer satisfaction drivers. Provides recommendations for aligning Islamic institutions with Basel standards.

### 9. AlBalooshi et al. (2020b)
- **Title & Source File**: *Islamic Securities in Corporate Financial Hierarchy* (BOOKS_Islamic_Securities in Corporate Financial Hierarchy pdf_2020.txt)
- **Key Objective & Hypothesis**: Position different types of Sukuk within the corporate capital structure and verify the validity of the modified pecking order theory.
- **Methodology (Data, models, variables used)**: Quarterly panel data of 112 Malaysian firms (2005-2017). Applied multinomial logistic regressions using the Leary & Roberts (2010) framework to estimate instrument choice.
- **Key Findings & Contributions**: When internal funds are depleted, Malaysian firms prefer to issue PLS Sukuk over conventional bonds and fixed-income Sukuk, placing equity last. This supports the modified pecking order theory, demonstrating that Sukuk broadens the corporate financing spectrum.

### 10. Otoritas Jasa Keuangan (2018)
- **Title & Source File**: *OJK Keluarkan Izin Dua Puluh Bank Wakaf Mikro* (BOOKS_Siaran_Pers OJK Keluarkan Izin Dua Puluh Bank Wakaf Mikropdf_Unknown.txt)
- **Key Objective & Hypothesis**: Announce and detail the operational features of the licensed Micro Waqf Banks (BWM) pilot project in Indonesia.
- **Methodology (Data, models, variables used)**: Regulatory press release providing descriptive operational data on 20 newly licensed institutions, financing figures, and loan terms.
- **Key Findings & Contributions**: BWMs are licensed as Sharia Microfinance Institutions (LKMS) operating around Islamic boarding schools (Pesantrens). They provide collateral-free financing up to Rp3 million with a low margin equivalent to 3% for joint-liability groups (tanggung renteng), accompanied by mentoring. BWMs are prohibited from accepting public deposits.

### 11. Guermazi (2020)
- **Title & Source File**: *The determinants of Sukuk issuance in GCC countries* (BOOKS_The_Determinants of Sukuk Issuance in GCC Countries pdf_2020.txt)
- **Key Objective & Hypothesis**: Investigate the capital structure determinants of Sukuk issuance in the Gulf Cooperation Council (GCC) region.
- **Methodology (Data, models, variables used)**: Empirical analysis of GCC listed firms, testing the target debt model (trade-off theory) and the fund flow deficit model (pecking order theory) through regression analysis of Sukuk change.
- **Key Findings & Contributions**: Conventional capital structure determinants fail to explain Sukuk issuance. Changes in Sukuk are driven by deviations from target debt levels (supporting the trade-off theory). Managers balance the marginal costs of Sukuk against the benefits of religious alignment and social responsibility. No evidence is found in favor of the pecking order theory.

### 12. Unknown (2013)
- **Title & Source File**: *The Effects of Financial Performance to Corporate Sukuk Ratings in Indonesia* (BOOKS_The_Effects of Financial Performance to Corporate Sukuk Ratings in Indonesia pdf_2020.txt)
- **Key Objective & Hypothesis**: Analyze the relationship between corporate financial performance indicators and corporate Sukuk credit ratings in Indonesia.
- **Methodology (Data, models, variables used)**: Applied a Multinomial Logistic Regression model (M-Logit) to financial performance metrics and ratings data from the 2007-2009 period. Evaluated model fit using Pearson and Deviance tests.
- **Key Findings & Contributions**: Confirms that financial performance indicators (profitability, leverage, liquidity) are significant predictors of Sukuk ratings. The M-Logit model is validated as a reliable predictive tool for default risk and credit quality in the Indonesian capital market.

### 13. Ben Othman & Mersni (2014)
- **Title & Source File**: *The use of discretionary loan loss provisions by Islamic banks and conventional banks in the Middle East region: A comparative study* (BOOKS_The_Islamic banks and conventional banks in the Middle East region A comparative stu_Unknown.txt)
- **Key Objective & Hypothesis**: Compare earnings management and capital smoothing practices of Islamic and conventional banks in the Middle East using discretionary loan loss provisions (DLLP).
- **Methodology (Data, models, variables used)**: Panel data regression models applied to banks in the MENA region. DLLP is modeled as a function of pre-provision earnings, capital adequacy ratios, and non-performing loans.
- **Key Findings & Contributions**: Both Islamic and conventional banks manage earnings using DLLP. Despite differing ethical frameworks, both bank categories exhibit similar behaviors when utilizing discretionary provisions for results smoothing.

### 14. Ismal (2013)
- **Title & Source File**: *The Islamic gracious monetary instruments: a theoretical approach* (BOOKS_The_Islamic gracious monetary instruments_a theoretical approach 63-80pdf_Unknown.txt)
- **Key Objective & Hypothesis**: Propose and mathematically model central bank monetary certificates based on social finance contracts (Qardh Hassan, Waqf, and Gift).
- **Methodology (Data, models, variables used)**: Theoretical mathematical modeling, formulating returns, costs, and profit-maximization equations for central banks and commercial partners under Mudharabah and Murabahah transactions.
- **Key Findings & Contributions**: Establishes that gracious certificates can serve as active monetary instruments while channeling funds to the needy. Models show that central banks must manage these funds professionally to generate returns, preserve principal, and prevent operational losses.

### 15. Rahman et al. (2020)
- **Title & Source File**: *A bibliometric analysis of socially responsible investment sukuk literature* (BOOKS_Unknown_A bibliometric analysis of socially responsible investment sukuk literature pdf_2020.txt)
- **Key Objective & Hypothesis**: Map the intellectual structure, research clusters, and cooperation networks of Socially Responsible Investment (SRI) Sukuk literature.
- **Methodology (Data, models, variables used)**: Bibliometric analysis and visualization (using VOSviewer software) of 232 peer-reviewed articles from the Web of Science database published between 1970 and May 2019.
- **Key Findings & Contributions**: Groups SRI Sukuk literature into three research clusters: 1) the nature of SRI Sukuk, 2) the competitiveness of SRI Sukuk, and 3) the determinants of SRI Sukuk. Highlights the lack of cross-country empirical studies and research on the motivational factors for SRI Sukuk investment.

### 16. Paltrinieri et al. (2019)
- **Title & Source File**: *A bibliometric review of sukuk literature* (BOOKS_Unknown_A bibliometric review of sukuk literature pdf_2019.txt)
- **Key Objective & Hypothesis**: Map the landscape of Sukuk academic research, identifying key journals, authors, institutions, and research streams.
- **Methodology (Data, models, variables used)**: Meta-literature review and bibliometric citation analysis (using HistCite and VOSviewer) of 80 core Sukuk research papers published between 1950 and 2018.
- **Key Findings & Contributions**: Categorizes Sukuk research into three streams: 1) Sukuk overview and market growth, 2) Sukuk and corporate finance theories, and 3) Sukuk and stock market behavior. Formulates 11 future research questions to address gaps in quantitative modeling.

### 17. Duasa & Thaker (2016)
- **Title & Source File**: *A Cash Waqf Investment Model: An Alternative Model for Financing Micro-Enterprises in Malaysia* (BOOKS_Unknown_a cash waqf investment model an alternative model for financing micro-enterprise_Unknown.txt)
- **Key Objective & Hypothesis**: Investigate the factors causing micro-enterprises to rely on internal financing and evaluate their willingness to adopt a Cash Waqf Investment model.
- **Methodology (Data, models, variables used)**: Primary survey data collected from micro-enterprises in Klang Valley, Malaysia. Analyzed using Structural Equation Modeling (SEM) based on the Theory of Reasoned Action (TRA).
- **Key Findings & Contributions**: High collateral requirements, strict documentation, and the high cost of conventional financing force micro-enterprises to rely on internal funding. The proposed Cash Waqf Investment model is highly accepted by respondents as a viable alternative for financial and human capital development.

### 18. Masyita et al. (2005)
- **Title & Source File**: *A Dynamic Model for Cash Waqf Management as One of The Alternative Instruments for The Poverty Alleviation in Indonesia* (BOOKS_Unknown_A dynamic model for cash waqf management as one of the alternative instrument fo_Unknown.txt)
- **Key Objective & Hypothesis**: Propose a dynamic model to simulate the management of cash waqf for poverty alleviation in Indonesia.
- **Methodology (Data, models, variables used)**: System Dynamics methodology using feedback loops and differential equations to model and simulate cash waqf collection, investment allocation, and payout flows.
- **Key Findings & Contributions**: Validates the system dynamics model's ability to simulate cash waqf growth. Shows that to maintain fund sustainability, the Nadzir must preserve the real value of the cash principal while generating steady investment returns for social distribution.

### 19. Ibrahim & Sufian (2014)
- **Title & Source File**: *A structural VAR analysis of Islamic financing in Malaysia* (BOOKS_Unknown_A structural VAR analysis of Islamic financing in Malaysia pp371-386pdf_Unknown.txt)
- **Key Objective & Hypothesis**: Evaluate the dynamic relationships between Islamic financing and key macroeconomic/financial variables in Malaysia.
- **Methodology (Data, models, variables used)**: Applied a Structural Vector Autoregressive (SVAR) model using Malaysian monthly data. Traced the response of Islamic financing to shocks in real output, price level, stock prices, and interest rates.
- **Key Findings & Contributions**: Demonstrates how Islamic financing reacts to macroeconomic shocks. Finds that while Islamic financing is sensitive to output and stock market shocks, it is less responsive to monetary policy interest rate adjustments, supporting its link to real economic activity.

### 20. Bizri (2014)
- **Title & Source File**: *A study of Islamic banks in the non-GCC MENA region: evidence from Lebanon* (BOOKS_Unknown_A study of Islamic banks in the non-GCC MENA region evidence from Lebanonpdf_Unknown.txt)
- **Key Objective & Hypothesis**: Identify the factors influencing customer choice of Islamic banks in Lebanon and profile their client base.
- **Methodology (Data, models, variables used)**: Questionnaire survey analyzed using regression analysis and factor analysis based on Parasuraman's service quality framework.
- **Key Findings & Contributions**: Identifies service quality, trust, and religious values as the primary drivers of customer patronage in Lebanon. Demographic profiling indicates distinct client groups, helping bank managers design tailored marketing strategies.

### 21. Amin et al. (2013a)
- **Title & Source File**: *An integrative approach for understanding Islamic home financing adoption in Malaysia* (BOOKS_Unknown_An integrative approach for understanding Islamic home financing adoption in Mal_Unknown.txt)
- **Key Objective & Hypothesis**: Analyze the determinants of customer intentions to adopt Islamic home financing in Malaysia.
- **Methodology (Data, models, variables used)**: Integrates the Theory of Planned Behavior (TPB) and Innovation Diffusion Theory (IDT). Analyzed survey data using covariance-based Structural Equation Modeling (SEM).
- **Key Findings & Contributions**: Combines TPB and IDT to explain home financing adoption. Attitude, subjective norms, perceived behavioral control, relative advantage, compatibility, and trust are significant determinants of customer intention to adopt.

### 22. Faujiah (2018)
- **Title & Source File**: *Bank Wakaf Mikro dan Pengaruhnya terhadap Inklusi Keuangan Pelaku UKM* (BOOKS_Unknown_bank wakaf mikro dan pengaruhnya terhadap inklusi keuangan pelaku UKMpdf_Unknown.txt)
- **Key Objective & Hypothesis**: Investigate the role of Micro Waqf Banks (BWM) in Sidoarjo, Indonesia, in improving financial inclusion for small and medium-sized enterprises (MSMEs).
- **Methodology (Data, models, variables used)**: Qualitative case study utilizing interviews, observation, and document analysis of BWM operations in Sidoarjo.
- **Key Findings & Contributions**: BWMs significantly improve financial inclusion for ultra-micro entrepreneurs who lack access to formal banks. The bank's interest-free loans and mentoring programs help reduce dependency on informal lenders.

### 23. Mubarrok et al. (2020)
- **Title & Source File**: *Commemorating the 10th Anniversary of Al-Iqtishad Journal of Islamic Economics* (BOOKS_Unknown_Commemorating the 10th Anniversary of Al-Iqtishad Journal of Islamic Economics- _2020.txt)
- **Key Objective & Hypothesis**: Review the publication history, themes, and intellectual development of *Al-Iqtishad: Jurnal Ilmu Ekonomi Syariah* over its first decade.
- **Methodology (Data, models, variables used)**: Bibliometric analysis of papers published in the journal, mapping author networks and dominant research models (e.g., CIBEST poverty index, CARTER service quality model, and TAM/UTAUT adoptions).
- **Key Findings & Contributions**: Documents the journal's role in advancing Islamic economics as a academic discipline. Identifies customer satisfaction, Islamic banking efficiency, poverty measurement, and Shariah-compliant fintech as the most influential research themes.

### 24. Souiden & Rani (2015)
- **Title & Source File**: *Consumer attitudes and purchase intentions toward Islamic banks: the influence of religiosity* (BOOKS_Unknown_Consumer attitudes and purchase intentions toward Islamic banks the influence of_Unknown.txt)
- **Key Objective & Hypothesis**: Examine the impact of cognitive and behavioral dimensions of religiosity on customer attitudes and purchase intentions toward Islamic banks in Tunisia.
- **Methodology (Data, models, variables used)**: Applied Structural Equation Modeling (SEM) to survey data from Tunisian bank customers, comparing structural fits across model variants.
- **Key Findings & Contributions**: Both cognitive and behavioral dimensions of religiosity have significant indirect effects on purchase intentions, mediated by attitudes toward Islamic banking. Service quality remains a key condition, as highly religious customers will not patronize Islamic banks if service levels are poor.

### 25. Saad et al. (2019)
- **Title & Source File**: *Corporate governance mechanisms with conventional bonds and Sukuk yield spreads* (BOOKS_Unknown_Corporate governance mechanisms with conventional bonds and Sukuk yield spreads _2019.txt)
- **Key Objective & Hypothesis**: Investigate the differences in yield spreads between conventional bonds and Sukuk, and examine how corporate governance mechanisms affect these spreads.
- **Methodology (Data, models, variables used)**: Unbalanced panel data (2000-2014) covering 256 conventional bond tranches and 405 Sukuk tranches. Applied Pooled OLS and Random/Fixed Effects panel regressions, using the Hausman test for model selection.
- **Key Findings & Contributions**: Finds significant differences in yield spreads between Sukuk and conventional bonds. Higher institutional ownership, larger board size, and compliance with corporate governance codes (MCCG) significantly reduce yield spreads for both long-term conventional bonds and medium-term Sukuk by lowering default risks.

### 26. Kashif et al. (2015)
- **Title & Source File**: *Customer satisfaction and loyalty in Malaysian Islamic banks: a PAKSERV investigation* (BOOKS_Unknown_Customer satisfaction and loyalty in Malaysian Islamic banks a PAKSERV investiga_Unknown.txt)
- **Key Objective & Hypothesis**: Measure the relationship between service quality dimensions and customer satisfaction/loyalty in Malaysian Islamic banks.
- **Methodology (Data, models, variables used)**: Confirmatory Factor Analysis and Structural Equation Modeling (SEM) using the PAKSERV model of service quality (assessing Tangibility, Reliability, Responsiveness, Assurance, Empathy, and Sincerity).
- **Key Findings & Contributions**: Validates the multi-dimensional PAKSERV scale. Shows that *Sincerity* (an Islamic ethical quality) is a key driver of customer satisfaction (coefficient = 0.367, p < 0.01), which in turn strongly influences customer loyalty.

### 27. Kaabachi & Obeid (2016)
- **Title & Source File**: *Determinants of Islamic banking adoption in Tunisia: empirical analysis* (BOOKS_Unknown_Determinants of Islamic banking adoption in Tunisia empirical analysispdf_Unknown.txt)
- **Key Objective & Hypothesis**: Identify the primary factors determining customer adoption of Islamic banking services in Tunisia.
- **Methodology (Data, models, variables used)**: Questionnaires collected from 239 conventional bank customers in Tunis, analyzed using a two-phase structural modeling approach (measurement model validation followed by structural path analysis).
- **Key Findings & Contributions**: Identifies perceived relative advantage, compatibility with personal values, complexity, and religiosity as significant determinants of customer adoption. Suggests that marketing strategies should highlight the ethical and commercial benefits of Islamic products.

### 28. Thaker et al. (2016)
- **Title & Source File**: *Developing cash waqf model as an alternative source of financing for micro enterprises in Malaysia* (BOOKS_Unknown_developing cash waqf model as an alternative source of financing for micro enter_Unknown.txt)
- **Key Objective & Hypothesis**: Propose the Integrated Cash Waqf Micro Enterprises Investment (ICWME-I) model as an alternative source of capital for Malaysian micro-businesses.
- **Methodology (Data, models, variables used)**: Theoretical framework design based on cash waqf structures and Mudharabah/Musharakah contracts, accompanied by a review of micro-business constraints.
- **Key Findings & Contributions**: Proposes the ICWME-I model to address micro-enterprise capital constraints and provide business mentoring. Under this model, the waqf institution acts as the capital provider, allocating cash waqf returns to entrepreneurs while preserving the principal.

### 29. Qizam & Fong (2019)
- **Title & Source File**: *Developing financial disclosure quality in sukuk and bond market: Evidence from Indonesia, Malaysia, and Australia* (BOOKS_Unknown_Developing financial disclosure quality in sukuk and bond market- Evidence from _2019.txt)
- **Key Objective & Hypothesis**: Investigate the relationship between financial disclosure quality (FDQ), accounting-based risks (ABRs), and Sukuk/bond credit ratings.
- **Methodology (Data, models, variables used)**: Pooled EGLS regression models applied to Sukuk ratings in Indonesia and Malaysia, and bond ratings in Australia. Separates FDQ into relevance and reliability components.
- **Key Findings & Contributions**: Reliability disclosures significantly affect Sukuk ratings, whereas bond ratings are more sensitive to financial measure variability and leverage. FDQ moderates the relationship between leverage/ROI and credit ratings, demonstrating the value-relevance of financial disclosures.

### 30. Rizvi & Saba (2017)
- **Title & Source File**: *Developments in Islamic Finance: Challenges and Initiatives* (BOOKS_Unknown_developments in islamic finance BOOK pdf_2017.txt)
- **Key Objective & Hypothesis**: Assess empirical issues, challenges, and structural innovations in modern Islamic finance.
- **Methodology (Data, models, variables used)**: Multi-author book-length study combining qualitative and quantitative reviews of accounting standards, Takaful models, risk-sharing frameworks, and Shariah screening rules.
- **Key Findings & Contributions**: Highlights the development of the Bank Insurance/Takaful Model (BIM). Capital rules and Shariah screening procedures are analyzed. Stresses that strengthening risk-sharing mechanisms is key to sustaining the growth of Islamic capital markets.

### 31. Mensi et al. (2020)
- **Title & Source File**: *Does bitcoin co-move and share risk with Sukuk and world and regional Islamic stock markets? Evidence using a time-frequency approach* (BOOKS_Unknown_Does bitcoin co-move and share risk with Sukuk and world and regional Islamic st_2020.txt)
- **Key Objective & Hypothesis**: Examine the dynamic co-movements and risk-sharing characteristics between Bitcoin, global stock indices, regional Islamic stock markets, and Sukuk.
- **Methodology (Data, models, variables used)**: Cross-wavelet transform, wavelet coherence, and a wavelet-based Value-at-Risk (VaR) model applied to daily data.
- **Key Findings & Contributions**: Co-movement is stronger at lower frequencies, reducing long-term diversification benefits. Hedging benefits are stronger in the short term. Finds a significant causal relationship running from Bitcoin to Sukuk and Asia-Pacific Islamic stock markets.

### 32. Bhuiyan et al. (2018)
- **Title & Source File**: *Does the Malaysian Sovereign sukuk market offer portfolio diversification opportunities for global fixed-income investors? Evidence from wavelet coherence and multivariate-GARCH analyses* (BOOKS_Unknown_Does the Malaysian Sovereign sukuk market offer portfolio diversification opport_2018.txt)
- **Key Objective & Hypothesis**: Investigate the volatility spillovers and diversification potential of the Malaysian sovereign Sukuk market for global fixed-income portfolios.
- **Methodology (Data, models, variables used)**: Wavelet coherence and multivariate GARCH models (CCC-GARCH, DCC-GARCH, and GJR-GARCH) applied to sovereign bond indices from the US, Canada, Germany, UK, Australia, Japan, and Malaysia.
- **Key Findings & Contributions**: Wavelet coherence shows low co-movement between Malaysian Sukuk and developed market bonds. Malaysian Sukuk exhibit negative unconditional correlations with US and Canadian bond markets, confirming their value as a diversification tool for global investors.

### 34. Unknown
- **Title & Source File**: *Evolution in waqf jurisprudence and Islamic financial innovation* (BOOKS_Unknown_Evolution in waqf jurisprudence and Islamic financial innovationpdf_Unknown.txt)
- **Key Objective & Hypothesis**: Review the historical evolution of waqf jurisprudence and its modern application to financial product innovation.
- **Methodology (Data, models, variables used)**: Historical and legal analysis of Islamic jurisprudence (Fiqh) regarding waqf properties, cash endowments, and corporate structures.
- **Key Findings & Contributions**: Documents the expansion of waqf jurisprudence to accommodate financial innovation. Proposes hybrid waqf-based models: the *Waqf-Wakalah-Kafalah* pension fund, waqf-based social banks, and waqf-based Sukuk structures for infrastructure financing.

### 35. Mostafa & ElSahn (2016)
- **Title & Source File**: *Exploring the mechanism of consumer responses to CSR activities of Islamic banks: The mediating role of Islamic ethics fit* (BOOKS_Unknown_Exploring the mechanism of consumer responses to CSR activities of Islamic banks_Unknown.txt)
- **Key Objective & Hypothesis**: Examine how customer perceptions of Corporate Social Responsibility (CSR) initiatives affect bank advocacy, and test the mediating role of "Islamic ethics fit."
- **Methodology (Data, models, variables used)**: Structural Equation Modeling (SEM) using LISREL applied to survey data from 203 Islamic bank customers in Jordan and Bahrain.
- **Key Findings & Contributions**: Customer loyalty and bank advocacy are mediated by *Islamic ethics fit*. Alignment of bank CSR activities with Islamic ethical principles enhances corporate image, customer satisfaction, and advocacy.

### 36. Maadi (2018)
- **Title & Source File**: *Instrumen Bank Wakaf Mikro: Alternatif Pemberdayaan Ekonomi Pesantren* (BOOKS_Unknown_instrumen bank wakaf mikro alternatif pemberdayaan ekonomi pesantrenpdf_Unknown.txt)
- **Key Objective & Hypothesis**: Analyze the Micro Waqf Bank (BWM) model as a strategic tool for economic empowerment in Indonesian Islamic boarding schools (Pesantrens).
- **Methodology (Data, models, variables used)**: Qualitative research based on literature study, secondary data, and regulatory documents regarding BWM structures.
- **Key Findings & Contributions**: Confirms BWM as a suitable financing model for Pesantrens. BWM helps alleviate local poverty by providing accessible, interest-free micro-financing and business mentoring to the surrounding community.

### 37. Haneef et al. (2015)
- **Title & Source File**: *Integration of waqf-Islamic microfinance model for poverty reduction: The case of Bangladesh* (BOOKS_Unknown_integration of waqf-islamic microfinance model for poverty reduction the case of_Unknown.txt)
- **Key Objective & Hypothesis**: Develop and empirically validate an integrated waqf-Islamic microfinance model for poverty reduction in Bangladesh.
- **Methodology (Data, models, variables used)**: Structural Equation Modeling (SEM) applied to survey data from microfinance borrowers in Bangladesh to evaluate model fit.
- **Key Findings & Contributions**: Proposes and validates an integrated operational model combining waqf assets and microfinance services. Stresses that utilizing waqf capital for micro-financing reduces funding costs, making poverty alleviation programs more sustainable.

### 38. Hamza & Saadaoui (2013)
- **Title & Source File**: *Investment deposits, risk-taking and capital decisions in Islamic banks* (BOOKS_Unknown_Investment deposits risktaking and capital decisions in Islamic banks pp244-265p_Unknown.txt)
- **Key Objective & Hypothesis**: Investigate the relationship between the volume of investment deposits (Profit-Sharing Investment Accounts - PSIA) and risk-taking/capitalization decisions in Islamic commercial banks.
- **Methodology (Data, models, variables used)**: Partial capital adjustment model and Generalized Method of Moments (GMM) dynamic panel estimators applied to a global sample of Islamic banks (2005-2009). Risk is measured using Z-score.
- **Key Findings & Contributions**: Find that the risk-sharing nature of PSIAs (where depositors absorb losses) can lead to moral hazard and excessive risk-taking by bank management. Banks adjust capital ratios dynamically to mitigate risk-shifting incentives.

### 39. Amin et al. (2013b)
- **Title & Source File**: *Islamic banks: Contrasting the drivers of customer satisfaction on image, trust, and loyalty of Muslim and non-Muslim customers in Malaysia* (BOOKS_Unknown_Islamic banks Contrasting the drivers of customer satisfaction on image trust an_Unknown.txt)
- **Key Objective & Hypothesis**: Compare the drivers of customer satisfaction, corporate image, trust, and loyalty between Muslim and non-Muslim customers in Malaysia.
- **Methodology (Data, models, variables used)**: Multi-group Structural Equation Modeling (SEM) using AMOS applied to survey data.
- **Key Findings & Contributions**: Drivers of trust and loyalty differ significantly between Muslim and non-Muslim customers. Muslim customer loyalty is heavily influenced by religious alignment and bank image, while non-Muslim customer loyalty is driven primarily by service quality.

### 40. Alam & Rizvi (2016)
- **Title & Source File**: *Islamic Capital Markets: Volatility, Performance and Stability* (BOOKS_Unknown_islamic capital market BOOK pdf_2016.txt)
- **Key Objective & Hypothesis**: Analyze volatility, performance, and stability characteristics of Islamic capital markets.
- **Methodology (Data, models, variables used)**: Empirical analysis using EGARCH models for volatility transmission, Sharpe performance indices, and portfolio optimization techniques for Sharia-compliant funds (SCFs).
- **Key Findings & Contributions**: Stresses the importance of EGARCH modeling in capturing asymmetric volatility in Islamic stock indices. Finds that Sharia screening criteria alter risk-return profiles, requiring active portfolio optimization strategies for investors.

### 41. Foglie & Panetta (2020)
- **Title & Source File**: *Islamic stock market versus conventional: Are Islamic investing a 'Safe Haven' for investors? A systematic literature review* (BOOKS_Unknown_Islamic stock market versus conventional- Are islamic investing a Safe Haven for_2020.txt)
- **Key Objective & Hypothesis**: Review the academic literature comparing the performance of Islamic and conventional stock markets during crises.
- **Methodology (Data, models, variables used)**: Systematic literature review of papers published between 2009 and 2019, examining regression and volatility models (GARCH, EGARCH, cointegration).
- **Key Findings & Contributions**: Finds a lack of consensus on the safe-haven properties of Islamic stock indices. Decoupling and performance vary across economic regimes and depend heavily on screening criteria.

### 42. Wulandari & Kassim (2016)
- **Title & Source File**: *Issues and challenges in financing the poor: case of Baitul Maal Wa Tamwil in Indonesia* (BOOKS_Unknown_Issues and challenges in financing the poor case of Baitul Maal Wa Tamwil in Ind_Unknown.txt)
- **Key Objective & Hypothesis**: Identify the operational and structural challenges faced by Baitul Maal wa Tamwil (BMT) institutions in providing microfinance to the poor in Indonesia.
- **Methodology (Data, models, variables used)**: Structured qualitative interviews with BMT chairmen and managers, analyzed using thematic content analysis.
- **Key Findings & Contributions**: Maps out BMT's dual structure: Baitul Maal (social collection/distribution of zakat, donation, waqf) and Baitul Tamwil (commercial microfinance). Identifies key challenges, including high credit risk, lack of collateral, operational inefficiency, and the need for better integration between social and commercial departments.

### 43. Amin et al. (2016)
- **Title & Source File**: *Malaysian consumers' willingness to choose Islamic mortgage products: An extension of the theory of interpersonal behaviour* (BOOKS_Unknown_Malaysian consumers willingness to choose Islamic mortgage products An extension_Unknown.txt)
- **Key Objective & Hypothesis**: Evaluate the determinants of consumer willingness to choose Islamic mortgage products in Malaysia.
- **Methodology (Data, models, variables used)**: Extended Triandis' Theory of Interpersonal Behaviour (TIB) using covariance-based Structural Equation Modeling (SEM).
- **Key Findings & Contributions**: Validates the extended TIB model. Finds that attitude, subjective norms, affect, and perceived consequences are significant predictors of consumer choices in the Islamic mortgage sector.

### 44. Havita et al.
- **Title & Source File**: *Model Bank Wakaf di Indonesia dalam Potensinya untuk Mengembangkan Wakaf Uang dan Mengatasi Kemiskinan* (BOOKS_Unknown_model bank wakaf di indonesia dalam potensinya untuk mengembangkan wakaf uang da_Unknown.txt)
- **Key Objective & Hypothesis**: Propose a conceptual model for a Waqf Bank in Indonesia to develop cash waqf and alleviate poverty.
- **Methodology (Data, models, variables used)**: Legal and accounting conceptual analysis, reviewing Indonesian waqf regulations (Law No. 41 of 2004) and cash investment opportunities.
- **Key Findings & Contributions**: Outlines the design of a Indonesian Waqf Bank that manages cash waqf and invests in Sharia-compliant portfolios (e.g., sovereign Sukuk, real estate). Returns are allocated to education, healthcare, and productive micro-business capital to support poverty reduction.

### 45. Ashraf et al. (2020)
- **Title & Source File**: *Not one but three decisions in sukuk issuance: Understanding the role of ownership and governance* (BOOKS_Unknown_Not one but three decisions in sukuk issuance- Understanding the role of ownersh_2020.txt)
- **Key Objective & Hypothesis**: Investigate the corporate determinants of three simultaneous decisions: Sukuk issuance, choice of Sukuk structure, and issuance volume.
- **Methodology (Data, models, variables used)**: Sample of 736 listed Malaysian firms (2008-2014) analyzed using a Heckman double-selection ordered probit model.
- **Key Findings & Contributions**: Higher government ownership increases the probability of issuing Murabahah Sukuk with higher volumes (supporting the monitoring hypothesis). Independent boards and strong audit committees positively influence issuance volumes (supporting the complementary hypothesis). Board ethnicity is found to influence structure choices, with Malay-majority boards preferring Musharakah Sukuk.

### 46. Harrieti & Abubakar (2019)
- **Title & Source File**: *Optimization of Money Waqf Management in Indonesia Through the Establishment of Waqf Bank* (BOOKS_Unknown_optimization of money waqf management in indonesia through the establishment of _Unknown.txt)
- **Key Objective & Hypothesis**: Analyze how the establishment of a Waqf Bank can optimize cash waqf management in Indonesia.
- **Methodology (Data, models, variables used)**: Normative juridical method using an analytical descriptive approach, reviewing Indonesian banking regulations and Islamic finance laws.
- **Key Findings & Contributions**: Establishes that a Waqf Bank optimizes the social function of Sharia financial institutions. It provides the legal and operational authority to directly collect, manage, and invest cash waqf in productive business activities.

### 47. Ismail et al. (2010)
- **Title & Source File**: *Proceedings of the Seventh International Conference: The Tawhidi Epistemology: Zakat and Waqf Economy* (BOOKS_Unknown_proceedings-seminar-waqf-tawhidipdf_Unknown.txt)
- **Key Objective & Hypothesis**: Present research on Tawhidi epistemology, zakat, and waqf economy to address global economic challenges.
- **Methodology (Data, models, variables used)**: Qualitative and quantitative papers utilizing various methodologies, including structural models and social index indicators.
- **Key Findings & Contributions**: Explores the differences between Islamic social finance systems and conventional frameworks. Discusses micro-financing models, Newtonian economic paradigms, and the development of poverty indices based on Tawhidi epistemology.

### 48. Accounting and Auditing Organization for Islamic Financial Institutions (AAOIFI) (2015)
- **Title & Source File**: *Shari’ah Standards* (BOOKS_Unknown_Shariaa-Standards-ENG1pdf_Unknown.txt)
- **Key Objective & Hypothesis**: Provide codified Sharia standards for the global Islamic financial services industry.
- **Methodology (Data, models, variables used)**: Legal codification based on consensus (Ijma) among Islamic scholars and jurists representing various schools of thought.
- **Key Findings & Contributions**: Serves as the global regulatory reference for Sharia compliance. Codifies standards for contracts, including Murabahah, Mudharabah, Musharakah, Ijarah, Hawalah, Waqf, and Takaful (Islamic insurance).

### 49. Kuswandari (2017)
- **Title & Source File**: *Efektivitas Pembiayaan Murabahah terhadap Usaha Mikro pada BMT Al-Muthi'in Yogyakarta* (BOOKS_Unknown_SKRIPSI-efektivitas pembiayaan murabahah terhadap usaha mikro pada BMT al-muthií_Unknown.txt)
- **Key Objective & Hypothesis**: Evaluate the effectiveness of Murabahah financing in supporting micro-business growth at BMT Al-Muthi'in Yogyakarta.
- **Methodology (Data, models, variables used)**: Quantitative regression model using SPSS 21.0 applied to survey data from micro-enterprise customers.
- **Key Findings & Contributions**: Confirms that Murabahah financing is effective and significantly contributes to sales turnover and business growth for micro-entrepreneurs.

### 50. Unknown
- **Title & Source File**: *Pengaruh Pembiayaan Mudharabah terhadap Perkembangan UMKM Anggota BMT* (BOOKS_Unknown_SKRIPSI-pengaruh pembiayaan mudharabah terhadap perkembangan UMKM anggota BMT Di_Unknown.txt)
- **Key Objective & Hypothesis**: Examine the impact of Mudharabah profit-sharing financing on the development of MSMEs at BMT.
- **Methodology (Data, models, variables used)**: Quantitative and descriptive thesis evaluating changes in MSME capital, labor, and productivity.
- **Key Findings & Contributions**: Shows that Mudharabah financing provides capital that helps MSMEs expand operations, increase productivity, and maximize profits while reducing the risk of capital shortage.

### 51. Sherif & Erkol (2017)
- **Title & Source File**: *Sukuk and conventional bonds: shareholder wealth perspective* (BOOKS_Unknown_Sukuk and Conventional Bonds- Shareholder Wealth Perspective pdf_2020.txt)
- **Key Objective & Hypothesis**: Examine stock market reactions and shareholder wealth effects following corporate Sukuk and conventional bond issuance announcements.
- **Methodology (Data, models, variables used)**: Event study methodology, calculating Cumulative Abnormal Returns (CARs) and Cumulative Average Abnormal Returns (CAARs) using the market model (proxy: FTSE Bursa Malaysia EMAS index) for a sample of 87 Sukuk and bonds.
- **Key Findings & Contributions**: Documents the wealth effects of Sukuk and bond announcements. Finds that stock market reactions differ between Sukuk and conventional bonds, reflecting differences in investor risk perceptions.

### 52. Smaoui & Ghouma (2020)
- **Title & Source File**: *Sukuk market development and Islamic banks’ capital ratios* (BOOKS_Unknown_Sukuk market development and Islamic banks capital ratios pdf_2020.txt)
- **Key Objective & Hypothesis**: Investigate the impact of Sukuk market development on Islamic banks' capital ratios (CAR, Tier 1, and capital-to-total-assets).
- **Methodology (Data, models, variables used)**: Sample of 230 Islamic banks (2005-2014) analyzed using Prais-Winston estimation and System GMM dynamic panel models.
- **Key Findings & Contributions**: Sukuk market development has a negative effect on capital ratios of Islamic banks. Stresses that development of Sukuk markets stimulates competition, leading banks to hold lower capital ratios.

### 53. Kabir & Worthington (2017)
- **Title & Source File**: *The ‘competition–stability/fragility’ nexus: A comparative analysis of Islamic and conventional banks* (BOOKS_Unknown_The competitionstabilityfragility nexus A comparative analysis of Islamic and co_Unknown.txt)
- **Key Objective & Hypothesis**: Examine the relationship between competition and stability/fragility in Islamic and conventional banks.
- **Methodology (Data, models, variables used)**: Sample of Islamic and conventional banks from 16 developing economies (2000-2012). Competition measured by Lerner index; stability measured by Z-score, NPL ratios, and Merton's distance to default. Estimated using Panel VAR and two-stage quantile regressions.
- **Key Findings & Contributions**: Supports the competition-fragility hypothesis (higher competition leads to lower stability/higher fragility) for both bank types. Finds that the stabilizing effect of market power is greater for conventional banks than for Islamic banks.

### 54. Razak et al. (2018)
- **Title & Source File**: *The contracts, structures and pricing mechanisms of sukuk: A critical assessment* (BOOKS_Unknown_The contracts structures and pricing mechanisms of sukuk- A critical assessment _2018.txt)
- **Key Objective & Hypothesis**: Analyze corporate Sukuk structures and construct mathematical pricing models for different Sukuk contracts (Bay' al-Inah, Murabahah, Mudharabah, Musharakah, Ijarah).
- **Methodology (Data, models, variables used)**: Theoretical modeling and structural pricing analysis, comparing Sukuk pricing equations to conventional bonds.
- **Key Findings & Contributions**: Explains the technical features and cash flow structures of different Sukuk contracts. Formulates pricing models to show how Sharia contracts differentiate Sukuk pricing from conventional bonds.

### 55. Hassan et al. (2018)
- **Title & Source File**: *The determinants of co-movement dynamics between sukuk and conventional bonds* (BOOKS_Unknown_The determinants of co-movement dynamics between sukuk and conventional bondspdf_Unknown.txt)
- **Key Objective & Hypothesis**: Examine the conditional correlations and volatility spillovers between Sukuk and conventional bond markets in Europe, US, and emerging markets.
- **Methodology (Data, models, variables used)**: Multivariate GARCH framework (DCC-GARCH) applied to bond index returns.
- **Key Findings & Contributions**: Finds that Sukuk and investment-grade bonds exhibit lower conditional volatility and higher persistence compared to high-yield bonds. Sukuk returns are less volatile than US and EU bonds. Dynamic correlations increase during recessions, driven by market liquidity, oil prices, and stock market uncertainty.

### 56. Ltifi et al. (2016)
- **Title & Source File**: *The determinants of the choice of Islamic banks in Tunisia* (BOOKS_Unknown_The determinants of the choice of Islamic banks in Tunisiapdf_Unknown.txt)
- **Key Objective & Hypothesis**: Identify the primary factors determining customer choice of Islamic banks in Tunisia and analyze the moderating role of gender and age.
- **Methodology (Data, models, variables used)**: Survey data analyzed using factor analysis and multiple regression model to test determinants of customer satisfaction and choices.
- **Key Findings & Contributions**: Service quality, perceived credibility, and religious motivations are significant determinants of customer choice. Gender and age act as moderators of the relationship between choice factors and customer satisfaction.

### 57. Huda (2012)
- **Title & Source File**: *The Development of Islamic Financing Scheme for SMEs in a Developing Country: The Indonesian Case* (BOOKS_Unknown_the development of islamic financing scheme for SMEs in a developing country the_Unknown.txt)
- **Key Objective & Hypothesis**: Propose a framework using Islamic financing schemes to solve financing constraints faced by Indonesian SMEs.
- **Methodology (Data, models, variables used)**: Review of statistics from the Indonesian Central Bank and literature on SME finance.
- **Key Findings & Contributions**: Proposes a framework based on participatory Mudharabah and Musharakah contracts. Recommends a triple helix model (collaboration between government, academia, and financial institutions) to support participatory financing.

### 58. Souiden & Jabeur (2015)
- **Title & Source File**: *The impact of Islamic beliefs on consumers’ attitudes and purchase intentions of life insurance* (BOOKS_Unknown_The impact of Islamic beliefs on consumers attitudes and purchase intentions of _Unknown.txt)
- **Key Objective & Hypothesis**: Analyze the impact of Islamic beliefs on consumer attitudes and intentions to purchase conventional vs. Islamic life insurance (Takaful).
- **Methodology (Data, models, variables used)**: Structural Equation Modeling (SEM) with multi-group analysis (comparing high-religiosity and low-religiosity customer segments).
- **Key Findings & Contributions**: Confirms that Islamic beliefs moderate the relationship between attitude and purchase intentions. Highly religious consumers prefer Takaful over conventional life insurance due to concerns about interest and gambling.

### 59. Mimouni et al. (2019)
- **Title & Source File**: *The impact of Sukuk on the performance of conventional and Islamic banks* (BOOKS_Unknown_The impact of Sukuk on the performance of conventional and Islamic banks pdf_2019.txt)
- **Key Objective & Hypothesis**: Investigate the impact of Sukuk market development on the profitability of conventional and Islamic banks.
- **Methodology (Data, models, variables used)**: Dynamic panel model (System GMM) applied to a dataset of 71 Islamic banks and 146 conventional banks in 13 countries (2003-2014).
- **Key Findings & Contributions**: Sukuk market development has a negative effect on the profitability of Islamic banks, but no impact on conventional banks. The negative effect on Islamic banks was lower after the 2008 financial crisis, indicating that Islamic banks adapted to Sukuk market competition.

### 60. Khan et al. (2020)
- **Title & Source File**: *Tokenization of sukuk: Ethereum case study* (BOOKS_Unknown_tokenization of sukuk- Ethereum case study pdf_2020.txt)
- **Key Objective & Hypothesis**: Evaluate the feasibility and cost-benefit of tokenizing Sukuk using blockchain and smart contracts on Ethereum to reduce costs for SMEs.
- **Methodology (Data, models, variables used)**: Smart contract design (Sukuk al-Murabahah on Ethereum) and cost-benefit analysis comparing conventional vs. tokenized issuance.
- **Key Findings & Contributions**: Smart contracts can automate execution (payment, register, investment) and significantly lower issuance costs, making Sukuk accessible for SMEs.

### 61. Shulthoni et al. (2018)
- **Title & Source File**: *Waqf Fundraising Management: A Proposal for a Sustainable Finance of the Waqf Institutions* (BOOKS_Unknown_waqf fundraisisng management a proposal for a sustainable finance of the waqf in_Unknown.txt)
- **Key Objective & Hypothesis**: Propose operational models to improve fundraising sustainability and management efficiency for waqf institutions.
- **Methodology (Data, models, variables used)**: Content and thematic analysis of successful international waqf institutions, combined with management frameworks.
- **Key Findings & Contributions**: Proposes three models: Venture Philanthropy of Waqf Model (VPWM), Value-Based Capital Model of Waqf (VBCM), and Social Enterprise Waqf Fund Model (SEWF). Recommends applying the Management by Objectives (MBO) framework to improve waqf governance.

### 62. Uddin et al. (2020)
- **Title & Source File**: *Which firms do prefer Islamic debt? An analysis and evidence from global sukuk and bonds issuing firms* (BOOKS_Unknown_Which firms do prefer Islamic debt- An analysis and evidence from global sukuk and bonds issuing firms_2020.txt)
- **Key Objective & Hypothesis**: Investigate firm preferences for issuing Sukuk over conventional bonds, focusing on insolvency risks and debt market barriers.
- **Methodology (Data, models, variables used)**: Cross-country sample of 346 firms issuing dollar-denominated global Sukuk and bonds, analyzed using instrumental variable probit (IVPROBIT) models.
- **Key Findings & Contributions**: Shows that firms preferring Sukuk exhibit higher insolvency risk and financial instability compared to conventional bond issuers, suggesting they use Sukuk to bypass debt market barriers.

### 63. Gheeraert & Weill (2015)
- **Title & Source File**: *Does Islamic banking development favor macroeconomic efficiency? Evidence on the Islamic finance-growth nexus* (PAPER_Does_Islamic banking development favor macroeconomic efficiency- Evidence on the Isla_Unknown.txt)
- **Key Objective & Hypothesis**: Investigate whether the development of Islamic banking influences technical efficiency at the macroeconomic level.
- **Methodology (Data, models, variables used)**: Stochastic Frontier Analysis (SFA) to estimate technical efficiency for 70 countries (2000-2005) using credit/deposits as measures of Islamic banking development.
- **Key Findings & Contributions**: Technical efficiency is positively influenced by Islamic banking development. Confirms a non-linear (inverted U-shape) relationship: development improves macroeconomic efficiency up to a threshold, but becomes detrimental beyond that point.

### 64. Rahmawati (2015)
- **Title & Source File**: *The Cost Efficiency of Islamic Bank in Indonesia: A Stochastic Frontier Approach and Data Envelopment Analysis* (PAPER_The_Cost Efficiency of Islamic Bank in Indonesia Astchastic Frontier Approach and Da_Unknown.txt)
- **Key Objective & Hypothesis**: Measure the cost efficiency of Islamic commercial banks (BUS) in Indonesia and compare parametric (SFA) and non-parametric (DEA) methods.
- **Methodology (Data, models, variables used)**: Inputs: cost of funds, cost of labor. Outputs: total financing, securities. SFA and DEA models applied to 5 Indonesian Islamic banks (2010-2013).
- **Key Findings & Contributions**: Cost efficiency levels of Islamic commercial banks are not optimal. Bank Mega Syariah has the highest SFA efficiency, while Bank Muamalat has the highest DEA efficiency. Input cost of funds and outputs are significant determinants.

### 65. Ascarya et al. (2008)
- **Title & Source File**: *Comparing the Efficiency of Conventional and Islamic Banks in Indonesia* (PAPER_Unknown_200811CfPUoMEfficiencyofConventionalnIslamicBanksinINDpdf_Unknown.txt)
- **Key Objective & Hypothesis**: Compare the cost and technical efficiency of conventional and Islamic banks in Indonesia.
- **Methodology (Data, models, variables used)**: Parametric (SFA, DFA) and non-parametric (DEA CCR/BCC) methods applied to banking panel data.
- **Key Findings & Contributions**: SFA shows both categories are improving. DFA shows conventional banks slightly more efficient, while DEA shows Islamic banks slightly more efficient. Stresses that labor is inefficient for both, deposit management is worsening for Islamic banks, and human resource shortages need attention.

### 66. Kamarudin et al. (2017)
- **Title & Source File**: *Assessing the domestic and foreign Islamic banks efficiency: Insights from selected Southeast Asian countries* (PAPER_Unknown_Assessing the domestic and foreign Islamic banks efficiency- Insights from selec_Unknown.txt)
- **Key Objective & Hypothesis**: Compare the technical efficiency, pure technical efficiency, and scale efficiency of domestic vs. foreign Islamic banks in Southeast Asia.
- **Methodology (Data, models, variables used)**: Non-parametric Data Envelopment Analysis (DEA) applied to 29 Islamic banks in Malaysia, Indonesia, and Brunei (2006-2014), using parametric t-test and non-parametric Mann-Whitney tests.
- **Key Findings & Contributions**: Domestic Islamic banks exhibit higher efficiency across all three measures compared to foreign banks, supporting the home-field advantage theory in Southeast Asia.

### 67. Ahmad & Luo (2010)
- **Title & Source File**: *Comparison of banking efficiency in Europe: Islamic versus conventional banks* (PAPER_Unknown_Comparison of banking efficiency in Europe- Islamic versus conventional bankspdf_Unknown.txt)
- **Key Objective & Hypothesis**: Measure and compare the efficiency of Islamic and conventional banks operating in Europe (Germany, Turkey, UK).
- **Methodology (Data, models, variables used)**: Non-parametric Data Envelopment Analysis (DEA VRS model, input-oriented) applied to banks (2005-2008).
- **Key Findings & Contributions**: Islamic banks are technically more efficient than conventional banks but exhibit lower allocative efficiency, resulting in lower overall cost efficiency for Islamic banks in Europe.

### 68. Mushtaq & Siddiqui (2017)
- **Title & Source File**: *Effect of interest rate on bank deposits: Evidences from Islamic and non-Islamic economies* (PAPER_Unknown_Effect of interest rate on bank deposits- Evidences from Islamic and non-Islamic_Unknown.txt)
- **Key Objective & Hypothesis**: Investigate whether interest rates affect bank deposits in Islamic vs. non-Islamic economies, testing the role of religious factors.
- **Methodology (Data, models, variables used)**: Panel ARDL (Autoregressive Distributed Lag) models applied to 23 Islamic and 23 non-Islamic countries (1999-2014).
- **Key Findings & Contributions**: In Islamic countries, interest rates have no significant impact on bank deposits in either the long or short run, whereas they have a positive significant impact in non-Islamic countries. This highlights the dominance of religious factors in deposit decisions.

### 69. Mokhtar et al. (2008)
- **Title & Source File**: *Efficiency and competition of Islamic banking in Malaysia* (PAPER_Unknown_Efficiency and competition of Islamic banking in Malaysiapdf_Unknown.txt)
- **Key Objective & Hypothesis**: Measure and compare the technical and cost efficiency of fully fledged Islamic banks, Islamic windows, and conventional banks in Malaysia.
- **Methodology (Data, models, variables used)**: Non-parametric Data Envelopment Analysis (DEA) applied to banking data from 1997 to 2003.
- **Key Findings & Contributions**: The efficiency of the Malaysian Islamic banking industry increased. Fully fledged Islamic banks were more efficient than Islamic windows, but both remained less efficient than conventional banks. Foreign Islamic windows were more efficient than domestic windows.

### 70. Hassan (2005)
- **Title & Source File**: *Evaluation of Islamic banking performance: On the current use of econometric models* (PAPER_Unknown_Evaluation-of-Islamic-bankingpdf_Unknown.txt)
- **Key Objective & Hypothesis**: Critically appraise the econometric models (SFA and DEA) used to evaluate Islamic banking performance.
- **Methodology (Data, models, variables used)**: Methodological review, examining the inputs/outputs, cost/profit functions, and theoretical assumptions (such as Shephard's Lemma).
- **Key Findings & Contributions**: Argues that standard commercial efficiency frontiers (DEA and SFA) are inadequate for Islamic banking. They fail to account for social priorities, ethical objectives, and poverty alleviation, which should serve as the primary justification for the existence of Islamic banks.

### 71. Ng et al. (2016)
- **Title & Source File**: *Multivariate market risk evaluation between Malaysian Islamic stock index and sectoral indices* (PAPER_Unknown_Multivariate market risk evaluation between Malaysian Islamic stock index and se_Unknown.txt)
- **Key Objective & Hypothesis**: Examine the returns spillover and volatility transmission between the FTSE Bursa Malaysia Emas Shariah (FBMS) index and its sectoral indices.
- **Methodology (Data, models, variables used)**: Asymmetric BEKK-GARCH model applied to daily index returns to calculate Value-at-Risk (VaR), portfolio weights, and hedge ratios.
- **Key Findings & Contributions**: The Shariah index plays a leading role in return spillovers. Significant transmission of past shocks, volatilities, and leverage effects is observed across all sectors, providing useful indicators for portfolio selection and risk management.
