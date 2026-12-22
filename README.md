# SDAV Lab - Statistical Data Analysis and Visualization

Lab programs and case studies for the SDAV Lab (Sem 3, undergraduate AIML).

**Name:** Krish Kumar Ravi Das  
**Roll number:** 1BY26AI418  
**Faculty in-charge:** Sanjay M

## Contents

| Folder | Contents |
|--------|----------|
| [`lab1`](lab1), [`lab2`](lab2) | Python basics, coin and dice simulation, conditional probability |
| [`lab3`](lab3) | Program 1: probability and Bayes' theorem |
| [`lab4`](lab4), [`lab5`](lab5) | Program 2: discrete probability distributions (web apps and notebook) |
| [`lab6`](lab6), [`lab7`](lab7), [`lab8`](lab8) | Program 3: continuous distributions and Central Limit Theorem |
| [`lab9`](lab9) | Programs 4 and 5: curve fitting, correlation and regression |
| [`lab10`](lab10) | Program 5 lab exercise: EV range prediction |
| [`Lab11`](Lab11) | Programs 7 and 8: t-tests, Chi-square tests and time series analysis |
| [`Case Studies`](Case%20Studies) | OE1 spam detection, OE4 student performance, OE5 stock market |
| [`datasets`](datasets) | Data files for the case studies |

---

## Lab Program 2 - Discrete Probability Distributions

### Binomial web app (`lab4`)

An interactive web app that lets students explore how the **Binomial distribution** behaves. Plain HTML, CSS and JavaScript, with no installation or libraries.

| File | Purpose |
|------|---------|
| `lab4/index.html` | The lab application (Home page + Binomial module) |
| `lab4/homework.html` | Homework Exercise 1 (Binomial) and Exercise 2 (Poisson) |

Open either file in any modern browser.

X ~ Binomial(n, p) is the number of successes in n independent trials, each with success probability p.

- **Inputs:** number of trials `n` (default 20) and probability of success `p` (default 0.35). `n` must be a positive integer and `p` must be between 0 and 1.
- **Statistics cards:**

  | Statistic | Formula |
  |-----------|---------|
  | Mean | `np` |
  | Variance | `np(1-p)` |
  | Standard deviation | `sqrt(np(1-p))` |
  | Second moment E[X²] | `Variance + Mean²` |
  | Skewness | `(1-2p) / sqrt(np(1-p))` |

  For the defaults n = 20, p = 0.35 the app verifies mean = 7 and variance = 4.55.
- **PMF calculator:** enter `k` (0 ≤ k ≤ n) to get `P(X=k) = C(n,k) p^k (1-p)^(n-k)`.
- **CDF calculator:** enter `k` to get `P(X <= k)` and `P(X > k) = 1 - P(X <= k)`.
- **PMF bar chart:** probabilities for X = 0 to n, with a dashed line at the mean and a hover tooltip.

### Homework

**Exercise 1: Binomial, n = 15, p = 0.6**

| Question | Result |
|----------|--------|
| Mean | 9 |
| Variance | 3.6 |
| P(X = 9) | 0.206598 |
| P(X ≤ 10) | 0.782722 (so P(X > 10) = 0.217278) |
| Highest probability | k = 9 (about 0.2066), the tallest bars are at k = 8 to 10 |

Inference: the distribution has a single peak at the mean, is slightly left-skewed because p > 0.5, and about 78% of outcomes are 10 successes or fewer.

**Exercise 2: Poisson, λ = 6**

| Question | Result |
|----------|--------|
| Mean | 6 |
| Variance | 6 |
| P(X = 8) | 0.103258 |
| P(X ≤ 5) | 0.445680 |

The page also compares the Poisson PMF for λ = 2, 6 and 10. As λ increases, the distribution shifts right, becomes wider (σ = √λ), its peak gets lower, and its shape becomes more symmetric and bell-like.

### Formulas used

- Binomial: `P(X=k) = C(n,k) p^k (1-p)^(n-k)`, mean `np`, variance `np(1-p)`
- Poisson: `P(X=k) = e^(-λ) λ^k / k!`, mean `λ`, variance `λ`

### Binomial, Poisson and Geometric web app (`lab5`)

You enter the values and it shows mean, variance, standard deviation, E[X²], skewness, PMF, CDF and a bar graph. Open `lab5/index.html` in a browser.

### Use Case 1 - Manufacturing Quality Control

**Binomial n=20, p=0.05**
- mean = 1
- variance = 0.95
- P(X=2) = 0.1887
- graph is skewed to the right, most bars at 0 and 1 defects

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/76ab512d-7bf1-4858-822c-37dacd360ce3" />

**Changed p to 0.10**
- mean becomes 2, P(X=2) = 0.2852
- graph shifts right and gets wider

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/95c748ae-4c3f-4816-bd87-a03f7d87aaa1" />

**Poisson λ=5**
- P(X=3) = 0.1404
- Binomial(100, 0.05) gives 0.1396 so almost the same, Poisson works as approximation when p is small

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/fb0df606-9459-4aac-ba13-a69d5a51ece5" />

**Geometric p=0.05**
- mean = 20 inspections
- P(X=1) = 0.05
- bars keep going down, long tail on the right

**Inference:** defects are rare at p=0.05 (about 1 per batch of 20). If p doubles the defects go up a lot, so the defect rate needs monitoring.

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/86be3c59-6208-46c5-abe9-c5f25b9d375c" />

### Use Case 2 - Cloud Ops and Cybersecurity

Data: 1200 requests, 27 failed so p = 27/1200 = 0.0225. 36 alerts in 12 intervals so λ = 3.

**Binomial n=100, p=0.0225**
- mean = 2.25
- variance = 2.1994
- P(X=3) = 0.2026
- P(X≤3) = 0.8112

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/1d1e731c-ce8c-4b7c-a0a1-f9af5369f08c" />

**Poisson λ=3**
- P(X=0) = 0.0498, P(X=1) = 0.1494, P(X=2) = 0.2240, P(X=3) = 0.2240

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/bc4d1c28-6188-4349-a197-26721d38d231" />

- P(X=5) = 0.1008
- P(4 or more) = 0.3528

**Comparing λ = 2, 3, 5**

Bigger λ means the graph moves right and gets flatter and wider.

P(5 or more alerts) for λ=2 is 0.0527:

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/ebae22cc-5c8e-405b-b578-556c4a8e247d" />

For λ=3 it is 0.1847:

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/d9e2271e-471f-4b4f-9ac7-23c495c16e73" />

For λ=5 it is 0.5595:

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/a85d40f8-f745-4751-8654-26d64b09f18d" />

**Geometric p=0.8**
- mean = 1.25
- P(X=1) = 0.8, P(X=2) = 0.16, P(X=3) = 0.032
- P(success within 3 tries) = 0.992

<img width="1024" height="372" alt="image" src="https://github.com/user-attachments/assets/952cfbf1-2778-4dd4-8a22-f056ea820cc5" />

**Inference:**
- 6 or more alerts in 10 min only happens about 8% of the time so it can be used as a threshold
- more than 3 failures in 100 requests is about 19%, so it's normal. Only very high counts (7+) need investigating
- 3 retries is enough since 99.2% succeed by then
- p=0.8 is just assumed, in a real outage retries are not independent so it can be wrong

---

## Lab Program 3 - Continuous Distributions and Central Limit Theorem

File: `lab8/AEC Class 8.ipynb` (Google Colab notebook, uses NumPy, SciPy and Matplotlib)

**Normal distribution and the 68-95-99.7 rule** (standard normal Z ~ N(0, 1))
- P(-1 < Z < 1) ≈ 0.6827
- P(-2 < Z < 2) ≈ 0.9545
- P(-3 < Z < 3) ≈ 0.9973

**Z-score standardization** (exam scores, μ = 70, σ = 10, `Z = (X - μ) / σ`)

| Score | Z | Percentile |
|-------|---|------------|
| 60 | -1.00 | 15.9% |
| 70 | 0.00 | 50.0% |
| 80 | 1.00 | 84.1% |
| 90 | 2.00 | 97.7% |

**Exponential distribution** (λ = 1)
- Mean = 1/λ = 1, Variance = 1/λ² = 1
- Memoryless property: P(X > 3 | X > 1) = P(X > 2) = e^(-2) ≈ 0.135335

**Central Limit Theorem**
- Takes 3000 samples of size n = 5, 30, 100 and 500 from Exp(1) and plots a histogram of the sample means.
- Even though Exp(1) is heavily right-skewed, the sample means look more and more like a normal curve as n grows, centred at 1 and getting narrower (spread ≈ 1/√n).

---

## Lab 9 - Curve Fitting, Correlation and Regression

### Lab Program 4 - Curve Fitting by Method of Least Squares

File: `lab9/Lab_Pgm_4.ipynb` (uses NumPy and Matplotlib)

Fitted four types of curves to generated noisy data (seed 42) and measured goodness of fit with R².

| Fit | Model | Method |
|-----|-------|--------|
| Linear | `y = ax + b` | Normal equations |
| Quadratic | `y = ax² + bx + c` | `np.polyfit` with degree 2 |
| Exponential | `y = a·e^(bx)` | Linearized as `ln y = ln a + bx` |
| Power | `y = a·x^b` | Linearized as `ln y = ln a + b ln x` |

All four fits are plotted in a 2×2 grid with their R² values.

### Lab Program 5 - Correlation Analysis and Lines of Regression

File: `lab9/Lab_Pgm_5.ipynb` (uses NumPy, SciPy and Matplotlib)

**Study hours vs exam marks** (10 observations)
- Pearson r ≈ 0.9988, calculated manually and checked with SciPy
- Y on X: `y = 4.6703x + 36.4066`
- X on Y: `x = 0.2136y - 7.7600`
- `r² = byx × bxy` ≈ 0.9977
- Predicted marks for 7.5 study hours ≈ 71.43

**Spearman rank correlation** (ranks given by two judges): ρ ≈ 0.8424

Plots: both regression lines, residual plot and rank plot.

---

## Lab 10 - EV Range Prediction

### Lab Program 5 - Predicting Electric Vehicle (EV) Range Using Linear Regression

File: `lab10/Lab_Pgm_5_Lab_Exercise.ipynb` (uses NumPy, SciPy, Matplotlib and scikit-learn)

X = battery charge (%), Y = driving range (km), 10 observations.

| Task | Result |
|------|--------|
| Pearson r | 0.999563 |
| Spearman ρ | 1.000000 |
| Regression equation | `Range = 3.0224 × Charge - 0.9333` |
| Predicted range at 75% charge | 225.75 km |
| MSE | 6.5952 |
| RMSE | 2.5681 km |
| R² score | 0.999126 |

Plots: actual data with the regression line, and a residual plot.

**Inference:** driving range increases almost perfectly linearly with battery charge. About 99.91% of the variation in range is explained by charge.

---

## Lab 11 - Hypothesis Tests and Time Series Analysis

### Lab Program 7 - Student's t-Test and Chi-Square Test

File: `Lab11/Lab_Pgm_7.ipynb` (uses NumPy, SciPy, Pandas and Matplotlib)

All tests use α = 0.05.

| Test | Statistic | p-value | Decision |
|------|-----------|---------|----------|
| One-sample t-test (μ₀ = 70) | t = 2.1009 | 0.0595 | Fail to reject H0 |
| Two-sample t-test | t = 2.8649 | 0.0103 | Reject H0 |
| Paired t-test (mean difference -7.1) | t = -22.5780 | < 0.0001 | Reject H0 |
| Chi-square goodness of fit (dice fairness) | χ² = 5.1600 | 0.3967 | Fail to reject H0 |
| Chi-square test of independence (Cramer's V = 0.2252) | χ² = 20.2800 | < 0.0001 | Reject H0 |

### Lab Program 8 - Time Series Analysis: Decomposition, Smoothing and ARIMA

File: `Lab11/Lab_Pgm_8.ipynb` (uses NumPy, Pandas, Matplotlib and statsmodels)

Data: 72 months of generated (synthetic) data from January 2018 with a trend, a yearly seasonal pattern and random noise (seed 42).

**Decomposition (additive):** the trend rises from 106.23 to 152.61, the lowest seasonal effect is -20.69 and the residual standard deviation is 3.7521.

**Stationarity (ADF test)**

| Series | ADF statistic | p-value | Result |
|--------|---------------|---------|--------|
| Original | 1.5265 | 0.9976 | Not stationary |
| First difference | -8.6544 | < 0.0001 | Stationary |

**Smoothing and forecasting**

| Method | RMSE |
|--------|------|
| Moving average (3 months) | 7.8077 |
| Moving average (6 months) | 14.5240 |
| Moving average (12 months) | 14.5975 |
| Holt-Winters additive | 4.0972 |
| Seasonal ARIMA(1,1,1)(1,1,1,12), last 12 months held out | 4.4580 (MAPE 2.48%) |

The ARIMA error is measured on unseen months and the others on fitted values, so they are not directly comparable.

Plots: decomposition, ACF and PACF, and the ARIMA forecast.

---

## Case Studies (Part B)

The OE1 and OE5 notebooks are based on instructor notebooks.

### OE1 - Spam Detection using Naive Bayes

File: `Case Studies/Spam Detection Case study.ipynb`

Classifies 5,574 SMS messages (86.6% ham, 13.4% spam) using Bag of Words and Multinomial Naive Bayes.

| Accuracy | Spam precision | Spam recall | Spam F1 |
|----------|----------------|-------------|---------|
| 98.48% | 97.83% | 90.60% | 94.08% |

### OE4 - Student Performance Analysis

File: `Case Studies/Student Performance Analysis Case Study.ipynb`

Uses the UCI Student Performance mathematics data (395 students, 33 variables).

- **Gender and final grade** (Welch's t-test): p = 0.0396, significant but small effect (Cohen's d ≈ -0.21)
- **First-period vs final grade** (paired t-test): p = 0.0004, final grades are about 0.49 marks lower
- **Mother's education and pass/fail** (Chi-square): p = 0.099, no significant association
- **Study time and final grade** (Spearman): ρ = 0.105, p = 0.037, very weak
- **Multiple linear regression:** test R² = 0.053, RMSE = 4.41, so the predictors explain little

### OE5 - Stock Market Return Analysis and Forecasting

File: `Case Studies/Stock Market Case Study.ipynb`

Three years of daily Infosys (INFY.NS) prices from Yahoo Finance, with an 80:20 chronological split.

- Log returns are not normally distributed (Shapiro-Wilk p < 0.05)
- Prices are non-stationary (ADF p = 0.856) and become stationary after first differencing

| Model | MAE | RMSE | MAPE |
|-------|-----|------|------|
| ARIMA(0,1,0) | 67.65 | 79.04 | 6.03% |
| Moving average (30 days) | 88.90 | 105.87 | 8.44% |
| Holt's smoothing | 96.38 | 118.49 | 8.50% |

---

## Datasets

| Case study | Files | Data |
|------------|-------|------|
| OE1 Spam Detection | `datasets/raw/oe1/` | SMS Spam Collection |
| OE2 Manufacturing Quality Control | `datasets/generated/oe2_quality_control/`, `datasets/raw/secom/` | Synthetic dimensions data (generated) and SECOM manufacturing data |
| OE3 House Price Prediction | `datasets/raw/oe3_house_pricing/` | House price records |
| OE4 Student Performance | `datasets/student-performance/` | UCI Student Performance |
| OE5 Stock Market | `datasets/raw/oe5_stock_market/` | INFY.NS daily prices from Yahoo Finance |
| OE6 COVID-19 | `datasets/raw/oe6_covid/` | Source details for Our World in Data (CC BY) |

The repository has notebooks for OE1, OE4 and OE5. OE2, OE3 and OE6 have data or source notes only.
