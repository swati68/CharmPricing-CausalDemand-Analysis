# 📊 Charm Pricing & Consumer Behavior  
## 🧠 A Causal Bayesian Analysis using Online Retail II

This project investigates whether **charm price endings** (e.g., £x.95, £x.75, £x.99) *causally* increase consumer purchase quantities after accounting for **product popularity** as a confounder.

Using a **Bayesian Negative Binomial regression** and explicit **causal modeling**, the analysis shows that—contrary to common intuition—**charm pricing does not increase demand** once popularity is controlled for, and may even be associated with slightly lower quantities sold.

---

## ❓ Research Question (Estimand)

**Do charm price endings lead to higher order quantities than non-charm prices, once product popularity is accounted for?**

- **Treatment (I):** Charm price ending (binary indicator)
- **Outcome (Q):** Quantity purchased (count data)
- **Confounder (P):** Product popularity

Causal estimand:

\[
\Delta = \mathbb{E}[Q \mid I=1, P] - \mathbb{E}[Q \mid I=0, P]
\]

---

## 🗂️ Dataset

- **Source:** UCI Machine Learning Repository  
  **Online Retail II (2009–2011)**  
  https://archive.ics.uci.edu/dataset/502/online+retail+ii

- ~1 million transaction records from a UK-based online retailer
- Key attributes:
  - `StockCode`
  - `Quantity`
  - `UnitPrice`
  - `InvoiceDate`
  - `CustomerID`
  - `Country`

📦 The dataset is included in this repository as a **ZIP file** for reproducibility.

---

## 🔗 Causal Model

### Variables
- **P → I:** Popular products are more likely to receive charm pricing
- **P → Q:** Popular products sell more units
- **I → Q:** Psychological effect of charm pricing on demand

Controlling for popularity is essential to isolate the causal effect of charm pricing.

---

## 📐 Statistical Model

### Outcome Distribution
- **Negative Binomial**, chosen due to over-dispersed count data

### Model Specification

\[
Q_i \sim \text{NegBin}(\mu_i, \phi), \quad
\log \mu_i = \alpha + \beta_I I_i + \beta_P P_i
\]

### Priors
- Intercept and coefficients: weakly informative normal priors
- Dispersion parameter: half-normal prior

Prior predictive checks were used to validate plausibility before fitting.

---

## 🧪 Model Validation

- Prior predictive checks show realistic quantity ranges  
- Simulation recovery confirms parameter identifiability  
- Posterior diagnostics indicate good convergence (R-hat ≈ 1, high ESS)  
- Posterior predictive checks align well with observed data  

---

## 📊 Empirical Results

### 🔍 Main Finding
After adjusting for product popularity:

- The posterior estimate of the **charm pricing effect is negative**
- Credible intervals do not support a positive effect
- Apparent benefits of charm pricing in naïve analyses are explained by **confounding**, not causality

**Conclusion:** Charm pricing does *not* increase demand when analyzed causally.

---

## 🧪 Key Observations

- Product popularity is a **strong confounder** in pricing analysis
- Charm pricing appears effective only in unadjusted comparisons
- Bayesian modeling provides transparent uncertainty quantification
- Negative Binomial regression is well suited for retail quantity data

---

## 🚀 Future Extensions

- Study **heterogeneous effects** across product categories
- Introduce **temporal dynamics** (seasonality, trends)
- Compare Bayesian causal estimates with frequentist GLMs
- Extend to multi-price or dynamic pricing strategies
