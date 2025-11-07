# 🛡 Project 13 — Machine Learning and Data Privacy for Sure Tomorrow Insurance

### 🏢 Project Context
The **Sure Tomorrow** insurance company wants to explore several business tasks using **machine learning** while maintaining **data privacy**.  
You were tasked with evaluating the feasibility of applying ML to various problems and implementing **data masking (obfuscation)** that preserves model performance.

---

## 🎯 Project Objectives

### **Task 1 — Client Similarity Search**
Identify customers similar to a given client based on demographic and behavioral data.  
👉 Used **feature scaling** and **distance metrics** (e.g., Euclidean distance) to group customers with comparable characteristics.  
This helps the marketing team target relevant clients with personalized offers.

---

### **Task 2 — Insurance Claim Probability**
Build a **classification model** to predict whether a new client will receive an insurance payout.  
Compared performance against a **dummy baseline model** to ensure predictive value.

- Applied preprocessing: missing values, encoding, and scaling.  
- Handled **class imbalance** to improve recall on rare insurance claim events.  
- Evaluated models using **accuracy**, **precision**, **recall**, and **F1-score**.

✅ The predictive model outperformed the dummy baseline, confirming ML viability for risk prediction.

---

### **Task 3 — Predicting Number of Insurance Claims**
Developed a **linear regression model (OLS)** to predict the number of potential claims per customer.  

- Checked assumptions of linearity, homoscedasticity, and residual normality.  
- Scaled continuous features for stable training.  
- Achieved good agreement between predicted and actual claim counts using **RMSE** and **R²** metrics.

---

### **Task 4 — Data Privacy via Obfuscation**
Designed a **data transformation algorithm** to protect client information while maintaining model quality.

#### 🔐 Theoretical foundation:
The goal was to create a transformation `X' = X·P`,  
where **P** is an **invertible matrix**, ensuring that:
$$
\hat{y} = X' \cdot \beta' = X \cdot \beta
$$

Thus, model predictions and residual-based metrics (RMSE, R²) remain **identical** even though the features are scrambled.

#### ✅ Empirical validation:
- Predictions from the original and obfuscated datasets are **numerically identical** (differences ≤ 1e–10).  
- RMSE and R² match exactly across both cases.  
- Confirms the **analytical proof** that linear obfuscation with an invertible matrix **does not affect regression outputs**.

---

## 🧠 Key Findings

| Aspect | Result | Comment |
|--------|--------|----------|
| **Data preparation** | Columns renamed, types corrected | Improved clarity and semantic integrity |
| **Exploration** | Visual analysis of relationships | Aided feature understanding |
| **Scaling** | Proper standardization | Essential for ML algorithms |
| **Class imbalance** | Detected and mitigated | Strengthened model robustness |
| **Model baseline** | DummyClassifier | Provided a fair benchmark |
| **Regression** | OLS implemented | Stable with scaled data |
| **Obfuscation** | Matrix-based transformation | Preserves privacy and performance |

---

## 🧾 Conclusions

- **Machine learning can effectively support Sure Tomorrow’s business objectives**:
  - Identify customer clusters for targeted marketing.
  - Predict claim likelihood and expected claim count.
- The **custom data obfuscation algorithm** successfully hides sensitive data **without performance loss**.
- **Analytical and numerical results** both confirm that:
  > Linear obfuscation with an invertible transformation matrix preserves regression behavior.

✅ In summary, secure ML modeling is possible —  
data privacy and predictive accuracy can **coexist without trade-offs**.

---

## 🧰 Tools and Libraries
- **Python:** pandas, numpy, scikit-learn  
- **Models:** Logistic Regression, Decision Tree, Linear Regression  
- **Metrics:** RMSE, R², Accuracy, F1-score  
- **Visualization:** matplotlib, seaborn  
- **Privacy:** Custom obfuscation via matrix transformation  

---

## 💡 Business Implications
- Marketing teams can segment customers efficiently while respecting privacy laws (GDPR-style).  
- Risk departments can predict potential payouts accurately without exposing client identities.  
- The approach offers a **blueprint for privacy-preserving ML systems** in the insurance sector.

---

## 👨‍💻 Author
**Diego Francisco Domínguez Aguilar**  
Data Science Bootcamp – TripleTen (2025)
