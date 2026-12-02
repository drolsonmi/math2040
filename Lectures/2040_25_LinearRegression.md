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
<title>Lecture 25: Linear Regression</title></head>

# Lecture 25: Linear Regression
* __Note__: 

Resources for this lecture:

Remember:

## Relationship between two variables
Correlation and Linear Regression look at the relationship of two quantitative variables.
* One variable is dependent on the other
* We show this dependence using a scatterplot
    * The independent variable is on the x-axis
    * The dependent variable is on the y-axis

Correlation:
$$R = \frac{1}{n-1}\sum \frac{x_i-\bar{x}}{s_x}\frac{y_i-\bar{y}}{s_y}$$

## A note on Modeling
1. Collect and analyze Data
2. Model the data (find patterns) - we can use these models to make predictions
3. Create laws that describe principles

For example, in physics we have the equation $F=ma$. Where did that come from?
1. Astronomer Tico Bray watched the stars and planets, recording their motion in the skies
2. Astronomer Johannes Kepler created a number of equations that modeled their motion
3. Isaac Newton created the Laws of Motion which we can now use to describe any motion

So far this semester, we have only collected and analyzed data. Once we have an analysis, we can create a couple of equations that we can use when new data is presented.
> The data shows that there is a linear relationship between height and weight among children ages 5-10.
>   * A new child comes to the doctor's office. The child 42 inches tall. What is the expected weight?
>   * We don't know the weight yet, but if we use the line that fits the data, we can estimate the weight

We're going to finish this semester looking at two simple models to make predictions:
* Linear Regression to predict numerical values
* Logistic Regression to predict categories

## Linear Regression (Least Squares Regression)

$$y = b_0 + b_1x$$

In statistics, the y-intercept ($b_0$) is known as the __bias__ term and the slope ($b_1$) is known as the __weight__ applied to $x$. Here is how we find them:

$$b_1 = \frac{s_y}{s_x}R$$

$$y-\bar{y} = b_1(x-\bar{x}) \qquad\to\qquad y = \bar{y}-b_1\bar{x} + b_1x$$

$$\to \qquad \text{Let }b_0 = \bar{y}-b_1\bar{x} \qquad \to \qquad y = b_0 + b_1x$$

> __Example__: Let's continue our look at the relationship between temperature and relative humidity.
> | Temperature | Relative Humidity |
> | :---------: | :---------------: |
> | 52          | 62                |
> | 52          | 58                |
> | 54          | 47                |
> | 54          | 50                |
> | 52          | 50                |
> | 52          | 54                |
> | 48          | 62                |
> | 46          | 66                |
> | 45          | 70                |
> | 43          | 76                |
> | 45          | 76                |
> | 45          | 70                |
> | 46          | 71                |
> | 46          | 66                |
> | 46          | 71                |
> | 46          | 76                |
>
> We saw last time that $R = -0.9289$. We also found the mean and standard deviation for both x and y
>   * For x:  $\bar{x} = 48.250 \qquad s_x = 3.715$
>   * For y:  $\bar{y} = 64.063 \qquad s_y = 9.781$
>
> $$b_1 = \frac{s_y}{s_x}R = \frac{9.781}{3.715}(-0.9289) = -2.446$$
>
> $$b_0 = \bar{y} - b_1\bar{x} = 9.781 - (-2.446*48.25) = 182.065$$
>
> $$y = 182.065 - 2.446x$$


## Predictions and Residuals
Once we have a line, we can use it to make predictions:

Recall that this prediction will not be perfect. We can calculate the error between a prediction and the true value, also known a __residual__.

$$y_i = b_0 + b_1 x_i + e_i \qquad \hat{y}_i = b_0 + b_1 x_i$$

$$y_i-\hat{y}_i = (b_0 + b_1x_i + e_i) - (b_0 + b_1x_i) = e_i$$

> Desmos: Add the predictions and the residuals

> What is the humidity if the temperature is 50F?
>
> $$y = 182.07 - 2.446(50) = 59.77$$


## Interpolation vs Extrapolation
If we use a value of $x$ in our predictions that is inside the range of our $x$ data, we call this __interpolation__.

$$x = 50 \qquad y = 182.07 - 2.446(50) = 59.77$$

An interpolation is a good prediction *if* the correlation is high. If the correlation is not high, then an interpolation should only be used knowing that there could be significant errors.

If we use a value of $x$ in our predictions that is *outside* of the range of our $x$ data, we call this __extrapolation__.

$$x = 30 \qquad y = 182.07 - 2.446(30) = 108.69$$

- Notice that this indicates a 108.69% humidity - This is impossible!! Why?

We don't know the behavior of the data outside of our range. It could continue in a straight line, or it could curve. We have no way of knowing. *We should always be careful with extrapolation*. It can be used, but only if we understand the scenario cleanly.

# Inference for Linear Regression
Our sample has a correlation of $R$. What is the population's correlation ($\rho$)? What are the population's bias ($\beta_0$) and parameter ($\beta_1$)? Are we sure that we have a strong correlation for our population?
$$y = \beta_0 + \beta_1 x$$
* We can create a confidence interval 
    * $\rho = R \pm ME$
    * $\beta_0 = b_0 \pm ME$
    * $\beta_1 = b_1 \pm ME$
* We can also do a hypothesis test to see if these measures are significant
    * $H_0:  \rho = 0 \qquad H_0:  \beta_1 = 0$
    * $H_A:  \rho < 0 \qquad H_A:  \beta_1 < 0$
    * $H_A:  \rho > 0 \qquad H_A:  \beta_1 > 0$
    * $H_A:  \rho \ne 0 \qquad H_A:  \beta_1 \ne 0$

## Conditions of a Linear Regression test
- Sample must be random
- Data must be linear
- No extreme outliers


> Do a Linear Regression Test in Excel


-----
# Homework
(13 points)

## Reading
* 8.2 Least Squares Regression
* 8.4 Inference for linear regression

## Exercises
1. Exercise 8.19 from section 8.2 exercises
2. Exercise 8.22 from section 8.2 exercises
3. Exercise 8.23 from section 8.2 exercises
4. Exercise 8.25 from section 8.2 exercises
5. Exercise 8.31 from section 8.4 exercises
6. Exercise 8.32 from section 8.4 exercises
7. Exercise 8.44 from chapter 8 exercises