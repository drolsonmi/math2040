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
<title>Lecture 24: Correlation</title></head>


Resources:
* [Desmos: Linear Regression](https://www.desmos.com/calculator/ezcqkdityj)

# Lecture 24: Correlation
* __Note__: 

## Relationship
Correlation and Linear Regression look at the relationship of two quantitative variables.
* One variable is dependent on the other
* We show this dependence using a scatterplot
    * The independent variable is on the x-axis
    * The dependent variable is on the y-axis

> Show Desmos: Linear Regression
>   - show the datapoints and a line
>   - Change the slope to show better fits

In a perfect relationship, a scatterplot would show points along a straight line.
* Indicates the two variables are related to each other and not influenced from other variables

$$y = b_0 + b_1 x$$

In reality, there are always outside influences (confounding variables), creating an error $\epsilon$.

$$y = b_0 + b_1 x + \epsilon$$

* Sometimes, this relationship is a line (linear regression)
* Sometimes, it follows another function (polynomial regression, exponential regression)

We'll focus on linear regression here.

> Show Desmos: Linear Regression
>   - Residuals

Obviously, it's not perfect. We can calculate the error between a prediction and the true value, also known a __residual__.

$$y_i-\hat{y}_i = (b_0 + b_1x_i + e_i) - (b_0 + b_1x_i) = e_i$$

How do we know we have the right line? When the variance of the residuals is minimized

> Show Desmos: Linear Regression
>   - Variance of Residuals
>   - Rotate line until variance is minimized

To find this line, we need something called the correlation.

## Correlation
In a perfect relationship, a scatterplot would show points along a straight line.
* Indicates the two variables are related to each other and not influenced from other variables

$$y = b_0 + b_1 x \qquad \epsilon = 0$$

This perfect relationship has a 100% correlation ($R = 1.0$). The __correlation__ indicates the strength of the relationship. It takes on a value between -1.0 and +1.0.
* Show an image of high correlation, moderate correlation, low correlation

We find the correlation using the variability of the x-variable and of the y-variable

$$R = \frac{1}{n-1}\sum \frac{x_i-\bar{x}}{s_x}\frac{y_i-\bar{y}}{s_y} = \frac{\sum z_xz_y}{n-1}$$

> __Example__: Let's look at the relationship between temperature and relative humidity.
>   - Display the Temperature and Relative Humidity data (put into Excel). We'll do the other data later as we work on the problem.
>
> | Temperature | Relative Humidity |  $z_x$ |  $z_y$ | $z_x\cdot z_y$ |
> | :---------: | :---------------: | :----: | :----: | :------------: |
> | 52          | 62                |  1.009 | -0.211 | -0.213         |
> | 52          | 58                |  1.009 | -0.620 | -0.626         |
> | 54          | 47                |  1.548 | -1.745 | -2.700         |
> | 54          | 50                |  1.548 | -1.438 | -2.225         |
> | 52          | 50                |  1.009 | -1.438 | -1.451         |
> | 52          | 54                |  1.009 | -1.029 | -1.039         |
> | 48          | 62                | -0.067 | -0.211 |  0.014         |
> | 46          | 66                | -0.606 |  0.198 | -0.120         |
> | 45          | 70                | -0.875 |  0.607 | -0.531         |
> | 43          | 76                | -1.413 |  1.221 | -1.725         |
> | 45          | 76                | -0.875 |  1.221 | -1.068         |
> | 45          | 70                | -0.875 |  0.607 | -0.531         |
> | 46          | 71                | -0.606 |  0.709 | -0.430         |
> | 46          | 66                | -0.606 |  0.198 | -0.120         |
> | 46          | 71                | -0.606 |  0.709 | -0.430         |
> | 46          | 76                | -0.606 |  1.221 | -0.739         |
>
> Find the mean and standard deviation for x and y
>   * For x:  $\bar{x} = 48.250 \qquad s_x = 3.715$
>   * For y:  $\bar{y} = 64.063 \qquad s_y = 9.781$
>
> Find the z-scores for each point in x and y, then multiply them together. Take the average of these products following the correlation equation
>
> $$R = \frac{1}{n-1}\sum z_xz_y = \frac{1}{16-1}(-13.933) = -0.9289$$

## $R^2$ coefficient
Although *R* is commonly used to describe the relationship, it is more common to use $R^2$
* $R^2$ describes what amount of variation in the dependent variable can be attributed to variations in the independent variable

> $$R^2 = (-0.9289)^2 = 0.8628$$
>
> 86.28% of the variation in the relative humidity can be attributed to variations in the temperature

-----
# Homework
(14 points)

## Reading
* 8.1 Fitting a line, residuals, and correlation
* 8.2.7 Using $R^2$ to describe the strength of a fit

## Exercises
1. Exercise 8.2 from section 8.1 exercises
2. Exercise 8.5 from section 8.1 exercises
3. Exercise 8.7 from section 8.1 exercises
4. Exercise 8.12 from section 8.1 exercises
5. Exercise 8.16 from section 8.1 exercises
6. Exercise 8.37 from chapter 8 exercises
7. What is the correlation between these datasets? Do this calculation by hand and show your work (You may use the calculator to find the means and standard deviations and to do the final calculations). Then use a calculator's linear regression function to check your work.

        |   x   |   y   | 
        | :---: | :---: |
        | 18.01 | 19.04 |
        | 17.53 | 28.79 |
        | 16.53 | 19.29 |
        | 13.57 | 24.73 |
        | 15.22 | 28.10 |
        | 16.03 | 28.67 |
        | 15.86 | 28.77 |
        | 16.78 | 29.67 |
        | 15.88 | 26.90 |
        | 15.68 | 27.81 |
        | 14.66 | 27.05 |
        | 18.02 | 29.73 |
        | 14.32 | 26.58 |
        | 18.05 | 31.30 |
        | 18.82 | 30.76 |

8. Find the $R^2$ value of the data in the previous question. Interpret what this number means.