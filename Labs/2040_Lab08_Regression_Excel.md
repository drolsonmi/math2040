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
<title>Lab: Correlation and Linear Regression (Excel)</title>
</head>

# Lab: Correlation and Linear Regression (Excel)
In this lab, you are analyzing sales data for a regional coffee shop chain. For 60 randomly selected days, managers recorded the day’s high temperature and the number of iced drinks, hot drinks, and pastries sold. Every part of the lab uses the same dataset, found on the __Data__ sheet (rows 2–61).

| __Variable__        | Description                         | Column on Data sheet |
| :------------------ | :---------------------------------- | :------ |
| High Temp (°F)      | The day’s high temperature          | B |
| Iced Drinks Sold    | Number of iced drinks sold          | C |
| Hot Drinks Sold     | Number of hot drinks sold           | D |
| Pastries Sold       | Number of pastries sold             | E |

The three big ideas of this lab:
- The __correlation coefficient__ $r$ measures the direction and strength of a __linear__ relationship. It is always between $-1$ and $1$.
- The __least-squares regression line__ $\hat{y} = b_0 + b_1 x$ predicts a response $y$ from an explanatory variable $x$.
- A __hypothesis test__ for $\rho$ (the population correlation) asks whether the relationship could just be chance. A small p-value (less than $\alpha = 0.05$) means we reject $H_0: \rho = 0$.

Correlation is not causation: a strong $r$ does not show that $x$ causes $y$.

## Turning On the Analysis ToolPak
This lab uses the __Data Analysis__ tools from Excel’s Analysis ToolPak add-in. You only need to turn it on once per computer. When it is on, a __Data Analysis__ button appears at the right end of the __Data__ tab.

| __Step__ | Windows                                                                          | Mac                                                                    |
| :------- | :------------------------------------------------------------------------------- | :--------------------------------------------------------------------- |
| 1        | Select __File__, then __Options__ (it may be under __More…__).                   | On the menu bar, select __Tools__, then __Excel Add-ins…__             |
| 2        | Select __Add-ins__ on the left.                                                  | Check __Analysis ToolPak__.                                            |
| 3        | Set the __Manage__ box to __Excel Add-ins__ and select __Go…__                   | Select __OK__. If Excel says it is not installed, select __Yes__.      |
| 4        | Check __Analysis ToolPak__ and select __OK__.                                    | Quit Excel completely and reopen it.                                   |
| 5        | __Data__ tab → __Analyze__ group → __Data Analysis__                             | __Data__ tab → __Data Analysis__                                       |

Check __Analysis ToolPak__, not __Analysis ToolPak – VBA__. The ToolPak is __not available in Excel for the web__ (the online version you open in a browser through Microsoft 365, OneDrive, or Teams) or in the Excel apps for iPad and phones. If you normally use Excel online, download the workbook and open it in desktop Excel on a Windows or Mac computer.

ToolPak output is plain numbers, not formulas. If the data change, run the tool again.

## Correlation

$$r = \frac{1}{n-1}\sum \left(\frac{x_i-\bar{x}}{s_x}\right)\left(\frac{y_i-\bar{y}}{s_y}\right)$$

| __Strength of $r$__ (a common guideline; textbooks vary) | |
| :--------------------- | :----------------- |
| $0.7 \le |r| \le 1$    | Strong             |
| $0.4 \le |r| < 0.7$    | Moderate           |
| $0.2 \le |r| < 0.4$    | Weak               |
| $|r| < 0.2$            | Very weak or none  |


| __Correlation__                     | Excel Command                                      |
| :---------------------------------- | :------------------------------------------------- |
| Correlation $r$                     | `=CORREL(Data!B2:B61, Data!C2:C61)`                |
| Same thing                          | `=PEARSON(Data!B2:B61, Data!C2:C61)`               |
| Correlation matrix (ToolPak)        | __Data Analysis → Correlation__                    |

ToolPak __Correlation__ settings: Input Range `Data!$B$1:$E$61`, Grouped By __Columns__, check __Labels in first row__, Output Range `$G$7` on the Part A sheet. The matrix shows only the lower half because $r_{xy} = r_{yx}$, and the diagonal is 1 because every variable correlates perfectly with itself.

To make a scatterplot, select `Data!B1:C61`, then __Insert → Charts → Scatter__. To add the regression line, right-click a point → __Add Trendline__ → __Linear__, and check __Display Equation on chart__ and __Display R-squared value on chart__.

## Linear Regression

$$\hat{y} = b_0 + b_1 x \qquad b_1 = r\,\frac{s_y}{s_x} \qquad b_0 = \bar{y} - b_1\bar{x} \qquad R^2 = r^2$$

A __residual__ is $e = y - \hat{y}$. A positive residual means the point is above the line. Only predict within the range of the $x$ data; predicting outside it is __extrapolation__.

| __Regression Functions__            | Excel Command                                      |
| :---------------------------------- | :------------------------------------------------- |
| Slope $b_1$                         | `=SLOPE(y_range, x_range)`                         |
| Intercept $b_0$                     | `=INTERCEPT(y_range, x_range)`                     |
| $R^2$                               | `=RSQ(y_range, x_range)`                           |
| Standard error of regression $s_e$  | `=STEYX(y_range, x_range)`                         |
| Prediction $\hat{y}$ for a new $x$  | `=FORECAST.LINEAR(x, y_range, x_range)`            |
| Prediction by hand                  | `=b0 + b1*x`                                       |
| Residual                            | `=y - yhat`                                        |

__Watch the order:__ `CORREL` doesn’t care which range comes first, but `SLOPE`, `INTERCEPT`, `RSQ`, `STEYX` and `FORECAST.LINEAR` all need the __y-range first__.

ToolPak __Regression__ settings: Input Y Range `Data!$C$1:$C$61`, Input X Range `Data!$B$1:$B$61`, check __Labels__, Output Range `$E$7` on the Part B sheet. Optionally check __Residual Plots__ and __Line Fit Plots__.

| __ToolPak Output Label__              | Meaning                                         | Cell (Output Range `$E$7`) |
| :------------------------------------ | :---------------------------------------------- | :------------------------- |
| Multiple R                            | $|r|$ (never negative; the sign comes from the slope) | `F10`                |
| R Square                              | $R^2$                                           | `F11`                      |
| Standard Error                        | $s_e$                                           | `F13`                      |
| Observations                          | $n$                                             | `F14`                      |
| Intercept → Coefficients              | $b_0$                                           | `F23`                      |
| High Temp (°F) → Coefficients         | $b_1$                                           | `F24`                      |
| High Temp (°F) → t Stat / P-value     | Test of $H_0: \beta_1 = 0$                      | `H24` / `I24`              |

## Correlation Hypothesis Test

$$H_0: \rho = 0 \qquad H_a: \rho \ne 0 \qquad t = \frac{r\sqrt{n-2}}{\sqrt{1-r^2}} \qquad df = n-2$$

| __Correlation Test__                | Excel Command                                      |
| :---------------------------------- | :------------------------------------------------- |
| Degrees of freedom                  | `=n-2`                                             |
| Test statistic                      | `=r*SQRT(n-2)/SQRT(1-r^2)`                         |
| Two-sided p-value                   | `=T.DIST.2T(ABS(t), df)`                           |
| Critical value $t^*$                | `=T.INV.2T(alpha, df)`                             |
| Check with the ToolPak              | t Stat and P-value in the x-variable row           |

The correlation test and the ToolPak’s slope test always give the __same__ $t$ and p-value. If $\rho = 0$, the population slope is also 0, so $H_0: \rho = 0$ and $H_0: \beta_1 = 0$ are the same hypothesis. For Pair 2 (temperature and pastries), run the Regression tool again with Input Y Range `Data!$E$1:$E$61` and Output Range `$F$7` on the Part C sheet; the slope’s t Stat and P-value are then in `I24` and `J24`.

## Which Procedure Do I Use?

| __Question involves...__                                         | Procedure / Measure              | Lab Part |
| :--------------------------------------------------------------- | :------------------------------- | :------- |
| Direction, form and strength of a relationship (picture)         | Scatterplot                      | A        |
| Measuring the strength of a linear relationship                  | Correlation coefficient $r$      | A        |
| Predicting $y$ from $x$                                          | Least-squares regression line    | B        |
| How much of the variation in $y$ is explained by $x$             | $R^2$                            | B        |
| Whether the population correlation (or slope) is different from 0 | t-test for $\rho$ (or $\beta_1$) | C     |
