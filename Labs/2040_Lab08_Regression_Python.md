<head>
<script>
  MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']]
  }
};
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<title>Lab: Correlation and Linear Regression (Python)</title>
</head>

# Lab: Correlation and Linear Regression (Python)
In this lab, you are analyzing sales data for a regional coffee shop chain. For 60 randomly selected days, managers recorded the day’s high temperature and the number of iced drinks, hot drinks, and pastries sold. Every part of the lab uses the same dataset, found on the __Data__ sheet (rows 2–61).

| __Variable__        | Description                         | Column name |
| :------------------ | :---------------------------------- | :------ |
| High Temp (°F)      | The day’s high temperature          | `"High Temp (°F)"` |
| Iced Drinks Sold    | Number of iced drinks sold          | `"Iced Drinks Sold"` |
| Hot Drinks Sold     | Number of hot drinks sold           | `"Hot Drinks Sold"` |
| Pastries Sold       | Number of pastries sold             | `"Pastries Sold"` |

The three big ideas of this lab:
- The __correlation coefficient__ $r$ measures the direction and strength of a __linear__ relationship. It is always between $-1$ and $1$.
- The __least-squares regression line__ $\hat{y} = b_0 + b_1 x$ predicts a response $y$ from an explanatory variable $x$.
- A __hypothesis test__ for $\rho$ (the population correlation) asks whether the relationship could just be chance. A small p-value (less than $\alpha = 0.05$) means we reject $H_0: \rho = 0$.

Correlation is not causation: a strong $r$ does not show that $x$ causes $y$.

## Setup
We use `pandas` for the data, `scipy.stats` for correlation, regression and the t distribution, and `matplotlib` for plots.

```python
import numpy as np
import pandas as pd
from scipy import stats
import matplotlib.pyplot as plt

df = pd.read_excel("2040_Lab_Correlation.xlsx", sheet_name="Data", usecols="A:E")
x = df["High Temp (°F)"]
y = df["Iced Drinks Sold"]
n = len(df)
```

Column names contain spaces, parentheses and a degree sign, so storing the columns you need in short names like `x` and `y` saves typing.

## Correlation

$$r = \frac{1}{n-1}\sum \left(\frac{x_i-\bar{x}}{s_x}\right)\left(\frac{y_i-\bar{y}}{s_y}\right)$$

| __Strength of $r$__ (a common guideline; textbooks vary) | |
| :--------------------- | :----------------- |
| $0.7 \le |r| \le 1$    | Strong             |
| $0.4 \le |r| < 0.7$    | Moderate           |
| $0.2 \le |r| < 0.4$    | Weak               |
| $|r| < 0.2$            | Very weak or none  |


| __Correlation__                     | Python Command                                     | Excel Equivalent          |
| :---------------------------------- | :------------------------------------------------- | :------------------------ |
| Correlation $r$                     | `x.corr(y)`                                        | `=CORREL(x, y)`           |
| $r$ and its p-value                 | `stats.pearsonr(x, y)`                             | —                         |
| Correlation matrix                  | `df.iloc[:, 1:].corr()`                            | ToolPak __Correlation__   |
| Scatterplot                         | `plt.scatter(x, y)`                                | Insert → Scatter          |

```python
# Part A: scatterplot and correlations
plt.scatter(x, y)
plt.xlabel("High Temp (°F)")
plt.ylabel("Iced Drinks Sold")
plt.show()

print(x.corr(y))                              # Temp & Iced
print(x.corr(df["Hot Drinks Sold"]))          # Temp & Hot
print(x.corr(df["Pastries Sold"]))            # Temp & Pastries
print(df["Iced Drinks Sold"].corr(df["Hot Drinks Sold"]))

# Correlation matrix (skip the Day column)
print(df.iloc[:, 1:].corr().round(4))
```

Unlike the ToolPak, `.corr()` prints the full matrix. The upper half mirrors the lower half because $r_{xy} = r_{yx}$.

## Linear Regression

$$\hat{y} = b_0 + b_1 x \qquad b_1 = r\,\frac{s_y}{s_x} \qquad b_0 = \bar{y} - b_1\bar{x} \qquad R^2 = r^2$$

A __residual__ is $e = y - \hat{y}$. Only predict within the range of the $x$ data; predicting outside it is __extrapolation__.

| __Regression__                      | Python Command                                     | Excel Equivalent                   |
| :---------------------------------- | :------------------------------------------------- | :--------------------------------- |
| Fit the line                        | `fit = stats.linregress(x, y)`                     | ToolPak __Regression__             |
| Slope $b_1$                         | `fit.slope`                                        | `=SLOPE(y, x)`                     |
| Intercept $b_0$                     | `fit.intercept`                                    | `=INTERCEPT(y, x)`                 |
| $r$                                 | `fit.rvalue`                                       | `=CORREL(x, y)`                    |
| $R^2$                               | `fit.rvalue**2`                                    | `=RSQ(y, x)`                       |
| p-value for the slope               | `fit.pvalue`                                       | ToolPak P-value                    |

Notice the order: `linregress(x, y)` takes __x first__, the opposite of Excel’s `SLOPE(y, x)`.

```python
# Part B: least-squares line by hand and with linregress
r = x.corr(y)
b1 = r * y.std() / x.std()
b0 = y.mean() - b1 * x.mean()
print(b0, b1, r**2)

fit = stats.linregress(x, y)
print(fit.intercept, fit.slope, fit.rvalue**2)

# Standard error of the regression (Excel's STEYX)
yhat = fit.intercept + fit.slope * x
resid = y - yhat
se = np.sqrt((resid**2).sum() / (n - 2))
print(se)

# Predictions and a residual
print(fit.intercept + fit.slope * 80)         # prediction at 80°F
print(fit.intercept + fit.slope * 110)        # 110°F: extrapolation!
print(x[0], y[0], resid[0])                   # Day 1 (row 0 in Python)

# Scatterplot with the line, and a residual plot
plt.scatter(x, y)
plt.plot(x.sort_values(), fit.intercept + fit.slope * x.sort_values(), color="red")
plt.show()

plt.scatter(x, resid)
plt.axhline(0, color="gray")
plt.show()
```

Python counts rows from 0, so Day 1 is `x[0]`.

## Correlation Hypothesis Test

$$H_0: \rho = 0 \qquad H_a: \rho \ne 0 \qquad t = \frac{r\sqrt{n-2}}{\sqrt{1-r^2}} \qquad df = n-2$$

| __Correlation Test__                | Python Command                                     | Excel Equivalent            |
| :---------------------------------- | :------------------------------------------------- | :-------------------------- |
| Test statistic                      | `r * np.sqrt(n - 2) / np.sqrt(1 - r**2)`           | `=r*SQRT(n-2)/SQRT(1-r^2)`  |
| Two-sided p-value                   | `2 * stats.t.sf(abs(t), dof)`                      | `=T.DIST.2T(ABS(t), df)`    |
| Critical value $t^*$                | `stats.t.ppf(1 - alpha/2, dof)`                    | `=T.INV.2T(alpha, df)`      |
| Built-in test                       | `stats.pearsonr(x, y)`                             | ToolPak slope P-value       |

Be careful not to name a variable `df` for degrees of freedom, since `df` already holds the data. This sheet uses `dof` instead.

```python
# Part C: test both pairs
dof = n - 2
for name in ["Iced Drinks Sold", "Pastries Sold"]:
    r = x.corr(df[name])
    t = r * np.sqrt(dof) / np.sqrt(1 - r**2)
    p_value = 2 * stats.t.sf(abs(t), dof)
    print(name, r, t, p_value)

    # Checks: pearsonr tests rho = 0; linregress tests slope = 0. Same p-value.
    print(stats.pearsonr(x, df[name]).pvalue, stats.linregress(x, df[name]).pvalue)

print(stats.t.ppf(0.975, dof))                # critical value t*
```

The correlation test and the slope test always give the __same__ p-value: if $\rho = 0$, the population slope is also 0.

## Which Procedure Do I Use?

| __Question involves...__                                         | Procedure / Measure              | Lab Part |
| :--------------------------------------------------------------- | :------------------------------- | :------- |
| Direction, form and strength of a relationship (picture)         | Scatterplot                      | A        |
| Measuring the strength of a linear relationship                  | Correlation coefficient $r$      | A        |
| Predicting $y$ from $x$                                          | Least-squares regression line    | B        |
| How much of the variation in $y$ is explained by $x$             | $R^2$                            | B        |
| Whether the population correlation (or slope) is different from 0 | t-test for $\rho$ (or $\beta_1$) | C     |
