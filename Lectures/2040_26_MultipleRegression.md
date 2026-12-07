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
<title>Lecture 26: Multiple Regression</title></head>

# Lecture 26: Multiple Regression
* __Note__: 

Resources for this lecture:

Remember:

## Regression with multiple variables
With linear regression, we can get a good estimate of our y value. However, it is not perfect.
* With the Duke Forest dataset, we only got a correlation of 0.66. Why? Other variables.

Wouldn't it be nice to add these other variables into our model? We can! 

> on desmos.com/3d, look at a 3d equation like $f(x,y) = 1 + 2x + (1/3)y$
>     * The output now depends on both $x$ and $y$

A regression model with more than one variable as an input is known as __Multiple Regression__.

$$y = b_0 + b_1x_1 + b_2x_2 + b_3x_3 + \dots$$

> Regression Worksheet in Excel

## Correlation and $R^2$
Calculating the correlation coefficient is more difficult with more variables. We saw how to calculate *R* between two variables. Here is another form to find the correlation:

$$R^2 = 1 - \frac{\text{variance of residuals}}{\text{variance of outcomes}} = 1 - \frac{s_{residuals}^2}{s_{outcomes}^2}$$

However, the variability with more than two variables will cause a more biased estimate. To compensate, we use the adjusted $R^2$ equation:

$$R_{adj}^2 = 1 - \frac{s_{residuals}^2 / (n-k-1)}{s_{outcomes}^2 / (n-1)}$$

-----
# Homework
(9 points)

## Reading
* 9.1 Introduction to multiple regression
* 9.4 Multiple regression case study: Mario kart

## Exercises
1. Exercise 9.4 from section 9.1 exercises
2. Exercise 9.6 from section 9.1 exercises
3. Exercise 9.19 from Chapter 9 exercises