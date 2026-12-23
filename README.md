# ASPI-Pre-Post-Covid-19-Time-Series-Modeling-2015---2025-
A financial time-series modeling case study built with R analyzing Sri Lanka's All Share Price Index (ASPI) from 2015–2025. Applied Holt-Winters smoothing, SARIMA, and Interrupted Time Series (ARIMA-ITS) models with Ljung-Box and ARCH-LM diagnostics to quantify post-COVID structural growth and volatility clustering.
## 📌 Project Overview
The All Share Price Index (ASPI) is the benchmark index of the Colombo Stock Exchange (CSE). This project investigates how the COVID-19 pandemic altered the return dynamics, trend structure, and volatility of Sri Lanka's equity market using 10 years of monthly index data (January 2015 – November 2025).

## 📊 Key Findings
- **Pre- vs. Post-COVID Returns (Welch Two-Sample t-Test):** Mean monthly returns rose in the post-COVID period alongside a marked increase in volatility, though the difference in means was not statistically significant at the 5% level ($t = -1.78$, $p = 0.080$).
- **SARIMA Mean Modeling:** After confirming stationarity via ADF ($p = 0.01$) and KPSS ($p = 0.10$) tests on first-differenced data, a $\text{SARIMA}(0,1,1)(0,0,1)_{12}$ model successfully captured linear serial dependence (Ljung-Box $p = 0.289$).
- **Interrupted Time Series (ARIMA-ITS) on $\log(\text{ASPI})$:** Fitted with $\text{ARIMA}(2,0,0)$ errors:

$$
\log(\text{ASPI}_t) = 8.813 - 0.0418(\text{COVID Step}_t) + 0.0013(\text{COVID Trend}_t) + 0.0238(\text{Post-COVID Trend}_t) + u_t
$$

  - **Immediate Shock:** The COVID-19 level shift ($p = 0.525$) and during-COVID trend ($p = 0.656$) were not statistically significant.
  - **Post-COVID Structural Growth:** The post-COVID recovery trend was highly significant ($\hat{\beta}_3 = 0.0238$, $p = 4.15 \times 10^{-16}$), indicating an average monthly multiplicative growth rate of approximately **2.4%**.
- **Volatility Clustering:** While Ljung-Box tests confirmed white-noise mean residuals for both SARIMA ($p = 0.289$) and ARIMA-ITS ($p = 0.695$), ARCH-LM tests were statistically significant (SARIMA $p = 0.012$; ITS $p = 0.002$), revealing persistent conditional heteroscedasticity and motivating future GARCH-family volatility modeling.

## 🔬 Methodology & Diagnostics
1. **Descriptive & Inferential Analysis:** Compared pre- and post-COVID monthly return distributions and conducted a Welch two-sample $t$-test.
2. **Holt-Winters Exponential Smoothing:** Fitted additive and multiplicative seasonal models to track evolving level, trend, and seasonality.
3. **SARIMA Modeling:** Tested stationarity (ADF, KPSS), identified orders via ACF/PACF, and estimated $\text{SARIMA}(0,1,1)(0,0,1)_{12}$.
4. **Interrupted Time Series (ITS):** Constructed step and segmented trend regressors on $\log(\text{ASPI})$ with outlier handling (`tsclean`) and $\text{ARIMA}(2,0,0)$ errors.
5. **Residual Diagnostics:** Evaluated serial correlation (Ljung-Box test) and conditional heteroscedasticity (ARCH-LM test at 12 lags).

## 📁 Data Source
- **Colombo Stock Exchange (CSE):** Monthly closing values of the All Share Price Index (ASPI), spanning **January 2015 – November 2025**.

## 🛠️ Tech Stack
- **Language:** R
- **Libraries:** `forecast`, `tseries`, `FinTS`, `lmtest`, `tsoutliers`, Base R (`HoltWinters`, `arima`, `t.test`)

## 📂 Repository Contents
- `data/` — Monthly ASPI time-series dataset (2015–2025)
- `report/` — Full research report (PDF)
- `presentation/` — Project presentation slides
- `scripts/` — R scripts for t-test, Holt-Winters, SARIMA, and ARIMA-ITS modeling

## 🎓 Academic Context
Conducted as a Level III Case Study II (MFM 3151) in the **Department of Mathematics, Faculty of Science, University of Ruhuna, Sri Lanka**, under the supervision of **Dr. K. D. Prasangika**.
```[cite: 115, 118, 136, 137, 143, 145, 146, 148, 149, 150, 151, 152, 161, 164, 166]
