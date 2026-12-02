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
<title>Lab: Correlation and Linear Regression (R)</title>
</head>

# Lab: Correlation and Linear Regression (R)
In this lab, you are analyzing sales data for a regional coffee shop chain. For 60 randomly selected days, managers recorded the day’s high temperature and the number of iced drinks, hot drinks, and pastries sold. Every part of the lab uses the same dataset, found on the __Data__ sheet (rows 2–61).

| __Variable__        | Description                         | Column name |
| :------------------ | :---------------------------------- | :------ |
| High Temp (°F)      | The day’s high temperature          | `df[[2]]` |
| Iced Drinks Sold    | Number of iced drinks sold          | `df[["Iced Drinks Sold"]]` |
| Hot Drinks Sold     | Number of hot drinks sold           | `df[["Hot Drinks Sold"]]` |
| Pastries Sold       | Number of pastries sold             | `df[["Pastries Sold"]]` |

The three big ideas of this lab:
- The __correlation coefficient__ $r$ measures the direction and strength of a __linear__ relationship. It is always between $-1$ and $1$.
- The __least-squares regression line__ $\hat{y} = b_0 + b_1 x$ predicts a response $y$ from an explanatory variable $x$.
- A __hypothesis test__ for $\rho$ (the population correlation) asks whether the relationship could just be chance. A small p-value (less than $\alpha = 0.05$) means we reject $H_0: \rho = 0$.

Correlation is not causation: a strong $r$ does not show that $x$ causes $y$.

## Setup
We use the `readxl` package to read the workbook. Everything else is built into R.

```r
# install.packages("readxl")   # run once if needed
library(readxl)

df <- read_excel("2040_Lab_Correlation.xlsx", sheet = "Data", range = "A1:E61")
x <- df[[2]]                    # High Temp (°F), the 2nd column
y <- df[["Iced Drinks Sold"]]
n <- length(x)
```

Column names contain spaces and parentheses, so storing the columns you need in short names like `x` and `y` saves typing. The temperature column is selected by position (`df[[2]]`) because the degree sign in its name can cause problems on some computers.

## Correlation

$$r = \frac{1}{n-1}\sum \left(\frac{x_i-\bar{x}}{s_x}\right)\left(\frac{y_i-\bar{y}}{s_y}\right)$$

| __Strength of $r$__ (a common guideline; textbooks vary) | |
| :--------------------- | :----------------- |
| $0.7 \le |r| \le 1$    | Strong             |
| $0.4 \le |r| < 0.7$    | Moderate           |
| $0.2 \le |r| < 0.4$    | Weak               |
| $|r| < 0.2$            | Very weak or none  |


| __Correlation__                     | R Command                                          | Excel Equivalent          |
| :---------------------------------- | :------------------------------------------------- | :------------------------ |
| Correlation $r$                     | `cor(x, y)`                                        | `=CORREL(x, y)`           |
| Correlation matrix                  | `cor(df[, 2:5])`                                   | ToolPak __Correlation__   |
| Scatterplot                         | `plot(x, y)`                                       | Insert → Scatter          |

```r
# Part A: scatterplot and correlations
plot(x, y, xlab = "High Temp (°F)", ylab = "Iced Drinks Sold")

cor(x, y)                                     # Temp & Iced
cor(x, df[["Hot Drinks Sold"]])               # Temp & Hot
cor(x, df[["Pastries Sold"]])                 # Temp & Pastries
cor(df[["Iced Drinks Sold"]], df[["Hot Drinks Sold"]])

# Correlation matrix (skip the Day column)
round(cor(df[, 2:5]), 4)
```

Unlike the ToolPak, `cor()` prints the full matrix. The upper half mirrors the lower half because $r_{xy} = r_{yx}$.

## Linear Regression

$$\hat{y} = b_0 + b_1 x \qquad b_1 = r\,\frac{s_y}{s_x} \qquad b_0 = \bar{y} - b_1\bar{x} \qquad R^2 = r^2$$

A __residual__ is $e = y - \hat{y}$. Only predict within the range of the $x$ data; predicting outside it is __extrapolation__.

| __Regression__                      | R Command                                          | Excel Equivalent                   |
| :---------------------------------- | :------------------------------------------------- | :--------------------------------- |
| Fit the line                        | `model <- lm(y ~ x)`                               | ToolPak __Regression__             |
| Intercept and slope                 | `coef(model)`                                      | `=INTERCEPT(y, x)`, `=SLOPE(y, x)` |
| Full output                         | `summary(model)`                                   | ToolPak Summary Output             |
| $R^2$                               | `summary(model)$r.squared`                         | `=RSQ(y, x)`                       |
| Standard error $s_e$                | `summary(model)$sigma`                             | `=STEYX(y, x)`                     |
| Prediction                          | `predict(model, data.frame(x = 80))`               | `=FORECAST.LINEAR(80, y, x)`       |
| Residuals                           | `resid(model)`                                     | `=y - yhat`                        |
| Add the line to a scatterplot       | `abline(model)`                                    | Add Trendline                      |

`lm(y ~ x)` reads as “model `y` by `x`,” so the response goes on the left, just like Excel’s y-first order.

```r
# Part B: least-squares line by hand and with lm
r <- cor(x, y)
b1 <- r * sd(y) / sd(x)
b0 <- mean(y) - b1 * mean(x)
c(b0 = b0, b1 = b1, R2 = r^2)

model <- lm(y ~ x)
summary(model)                                # like the ToolPak Summary Output

# Predictions and a residual
predict(model, data.frame(x = c(80, 110)))    # 110°F is extrapolation!
c(x[1], y[1], resid(model)[1])                # Day 1

# Scatterplot with the line, and a residual plot
plot(x, y); abline(model, col = "red")
plot(x, resid(model)); abline(h = 0, col = "gray")
```

In `summary(model)`, the `x` row of the Coefficients table holds the slope, its t value and its p-value (`Pr(>|t|)`), the same numbers as the x-variable row of the ToolPak output. `Residual standard error` is $s_e$ and `Multiple R-squared` is $R^2$.

## Correlation Hypothesis Test

$$H_0: \rho = 0 \qquad H_a: \rho \ne 0 \qquad t = \frac{r\sqrt{n-2}}{\sqrt{1-r^2}} \qquad df = n-2$$

| __Correlation Test__                | R Command                                          | Excel Equivalent            |
| :---------------------------------- | :------------------------------------------------- | :-------------------------- |
| Test statistic                      | `r * sqrt(n - 2) / sqrt(1 - r^2)`                  | `=r*SQRT(n-2)/SQRT(1-r^2)`  |
| Two-sided p-value                   | `2 * pt(abs(t_stat), dof, lower.tail = FALSE)`     | `=T.DIST.2T(ABS(t), df)`    |
| Critical value $t^*$                | `qt(1 - alpha/2, dof)`                             | `=T.INV.2T(alpha, df)`      |
| Built-in test                       | `cor.test(x, y)`                                   | ToolPak slope P-value       |

Be careful not to name a variable `df` for degrees of freedom, since `df` already holds the data, and avoid naming a variable `t`, which hides R’s transpose function `t()`. This sheet uses `dof` and `t_stat`.

```r
# Part C: test both pairs
dof <- n - 2
for (name in c("Iced Drinks Sold", "Pastries Sold")) {
  r <- cor(x, df[[name]])
  t_stat <- r * sqrt(dof) / sqrt(1 - r^2)
  p_value <- 2 * pt(abs(t_stat), dof, lower.tail = FALSE)
  print(c(r = r, t = t_stat, p_value = p_value))
}

# Built-in checks: cor.test tests rho = 0; the lm slope test gives the same t and p
cor.test(x, df[["Pastries Sold"]])
summary(lm(df[["Pastries Sold"]] ~ x))$coefficients

qt(0.975, dof)                                # critical value t*
```

The correlation test and the slope test always give the __same__ $t$ and p-value: if $\rho = 0$, the population slope is also 0.

## Which Procedure Do I Use?

| __Question involves...__                                         | Procedure / Measure              | Lab Part |
| :--------------------------------------------------------------- | :------------------------------- | :------- |
| Direction, form and strength of a relationship (picture)         | Scatterplot                      | A        |
| Measuring the strength of a linear relationship                  | Correlation coefficient $r$      | A        |
| Predicting $y$ from $x$                                          | Least-squares regression line    | B        |
| How much of the variation in $y$ is explained by $x$             | $R^2$                            | B        |
| Whether the population correlation (or slope) is different from 0 | t-test for $\rho$ (or $\beta_1$) | C     |
