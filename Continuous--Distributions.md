## Beta (Continuous distribution)

Is generally used to study the variations, through several samples, of a percentage that represents some phenomenon.
For example, the daily time that people spend watching television.
Domain 0..1.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Beta_distribution_pdf.png/325px-Beta_distribution_pdf.png)
![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/76/Beta_distribution_cdf.png/325px-Beta_distribution_cdf.png)

```ruby
    # Having the value to find
    options = { alpha: 55, beta: 40, x: 0.53 }
    result = StatisticCalcs::Distributions::Beta.new(options).calc!
    result.x # 0.53
    result.f_x # 0.16678
    result.g_x # 0.83322
    result.mean # 0.57895
    result.variance # 0.00254
    result.standard_deviation # 0.05039

    # having the F, calculate the inverse
    options = { alpha: 55, beta: 40, f_x: 0.16678 }
    # having the G
    options = { alpha: 55, beta: 40, g_x: 0.83322 }

    # aliases.
    # alpha is the same than a
    # beta is the same than b
    # { a: 55, b: 40, g_x: 0.83322 }
```
## Chi Square (Continuous distribution)

The chi-squared distribution is commonly used to study variation in the percentage of something across samples, such as the fraction of the day people spend watching television.
Is specified by the degrees of freedom and the non-centrality parameter. The distribution is positively asymmetric, but the asymmetry decreases with increasing degrees of freedom.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/21/Chi-square_distributionPDF.png/325px-Chi-square_distributionPDF.png)
![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/cb/Chi-square_distributionCDF.png/325px-Chi-square_distributionCDF.png)
```ruby
    # Having the value to find
    options = { v: 49, x: 56 }
    result = StatisticCalcs::Distributions::ChiSquare.new(options).calc!
    result.x # 0.53
    result.f_x # 0.16678
    result.g_x # 0.83322
    result.mean # 0.57895
    result.variance # 0.00254
    result.standard_deviation # 0.05039

    # having the F, calculate the inverse
    options = { v: 49, f_x: 0.77115 }
    # having the G
    options = { v: 49, g_x: 0.22885 }

    # aliases.
    # v, :degrees_of_freedom
    # nu, :degrees_of_freedom
    # { degrees_of_freedom: 49, g_x: 0.22885 }
    # { nu: 49, g_x: 0.22885 }
```

## Fisher Snedecor (Continuous distribution)

  You can use this function to determine whether two data sets have different degrees of diversity. For example, you can examine the test scores of men and women entering high school and determine if the variability in the females is different from that found in the males.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/74/F-distribution_pdf.svg/325px-F-distribution_pdf.svg.png)
![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/df/F_distributionCDF.png/325px-F_distributionCDF.png)

```ruby
    # Having the value to find
    options = { d1: 45, d2: 36, x: 1.23 }
    result = StatisticCalcs::Distributions::FisherSnedecor.new(options).calc!
    result.x # 1.23
    result.f_x # 0.73754
    result.g_x # 0.26246
    result.mean # 1.05882
    result.variance # 0.12301
    result.standard_deviation # 0.35073

    # having the F, calculate the inverse
    options = { d1: 45, d2: 36, f_x: 0.73754 }
    # having the G
    options = { d1: 45, d2: 36, g_x: 0.26246 }
    # aliases
    # :nu1, :d1
    # :nu2, :d2
    options = { nu1: 45, nu2: 36, g_x: 0.26246 }
```

## Gamma (Continuous distribution)

The gamma distribution is commonly used in reliability survival studies.
For example, the gamma distribution can describe the time it takes for an electrical component to fail.
Most electrical components of a particular type will fail at approximately the same time, but a few will take longer to fail.
alpha, beta, x > 0

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fc/Gamma_distribution_pdf.png/220px-Gamma_distribution_pdf.png)

```ruby
    # Having the value to find
    options = { a: 5, b: 33, x: 0.25 }
    result = StatisticCalcs::Distributions::Gamma.new(options).calc!
    result.x # 0.25
    result.f_x # 0.91381
    result.g_x # 0.08619
    result.mean # 0.15152
    result.variance # 0.00459
    result.standard_deviation # 0.06776

    # having the F, calculate the inverse
    options = { a: 5, b: 33, f_x: 0.91381 }
    # having the G
    options = { a: 5, b: 33, g_x: 0.08619 }

    # aliases.
    # alpha is the same than a
    # beta is the same than b
    options = { alpha: 5, beta: 33, x: 0.25 }
```

## Gumbel (Continuos distribution)

- gumbel_maximum
- gumbel_minimum
Generalized Extreme Value distribution Type-I) is used to model the distribution of the maximum (or the minimum) of a number of samples of various distributions. This distribution might be used to represent the distribution of the maximum level of a river in a particular year if there was a list of maximum values for the past ten years. It is useful in predicting the chance that an extreme earthquake, flood or other natural disaster will occur.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/32/Gumbel-Density.svg/325px-Gumbel-Density.svg.png)
![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7d/Gumbel-Cumulative.svg/325px-Gumbel-Cumulative.svg.png)

```ruby
    # Having the value to find
    options = { thita: 2, beta: 3, x: 1 }
    result = StatisticCalcs::Distributions::GumbelMinimum.new(options).calc!
    
    result.f_x # 0.51156
    result.g_x # 0.48844
    result.mean # 3.73165
    result.variance # 14.80441
    result.standard_deviation # 3.84765

    result = StatisticCalcs::Distributions::GumbelMaximum.new(options).calc!
    
    result.f_x # 0.24768
    result.g_x # 0.75232
    result.mean # 3.73165
    result.variance #  14.80441
    result.standard_deviation # 3.84765

    # aliases.
    # :location, :thita
    # :scale, :beta
    options = { location: 2, scale: 3, x: 1 }
```

## Normal (Continuos distribution)

Returns the normal distribution for the specified mean and standard deviation. This function has a very wide range of applications in statistics, including hypothesis testing.

Is specified by the mean and the standard deviation. 
The average is the peak or center of the bell-shaped curve.
The standard deviation determines the dispersion of the distribution.

When `mean: 0, standard_deviation: 1` is a standardized normal distribution

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Normal_distribution_pdf.png/325px-Normal_distribution_pdf.png)
![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/19/Normal_distribution_cdf.png/325px-Normal_distribution_cdf.png)

```ruby
    # Having the value to find for a standarized
    options = { mean: 0, standard_deviation: 1, x: 1.64489 }
    # same as options = {x: 1.64489}

    result = StatisticCalcs::Distributions::Normal.new(options).calc!    
    result.x # 1.64489
    result.f_x # 0.95
    result.g_x # 0.05
    result.sigma # 1
    
    # F or G
    # { mean: 0, standard_deviation: 1, f_x: 0.95 }
    # { mean: 0, standard_deviation: 1, g_x: 0.05 

    # with other values
    options = { mean: 47.9, standard_deviation: 1.33, x: 46.779 }

    result.x # 46.779
    result.f_x # 0.19965
    result.g_x # 0.80035
    result.sigma # 1.76890

    # NO aliases.
```

## Log normal (Continuos distribution)

Returns the log normal distribution of x, where ln(x) is normally distributed with parameters Mean and Standard_dev.

Use this function to analyze data that has been logarithmical transformed


```ruby
    # Having the value to find for a standarized
    options = { zeta: 4, sigma: 3, x: 78 }

    result = StatisticCalcs::Distributions::LogNormal.new(options).calc!    
    result.x # 1.64489
    result.f_x # 0.95
    result.g_x # 0.05
    result.sigma # 1
    
    # F or G
    # { zeta: 4, sigma: 3, f_x: 0.54732 }
    # { zeta: 4, sigma: 3, g_x: 0.45268 }

    # with sigma instead of standard deviation
    options = { zeta: 0.554, sigma: 1, x: 3.2 }
    # NO aliases.
```

## Pareto (Continuos distribution)

Is a power-law probability distribution that is used in description of social, scientific, geophysical, actuarial, and many other types of observable phenomena.
The Pareto distribution has colloquially become known and referred to as the Pareto principle, or "80-20 rule". 
This rule states that, for example, 80% of the wealth of a society is held by 20% of its population.

However, the Pareto distribution only produces this result for a particular power value, alpha.

```ruby
    # Having the value to find for a standarized
    options = { m: 45, alpha: 3, x: 55 }

    result = StatisticCalcs::Distributions::Pareto.new(options).calc!    
    result.x # 55
    result.f_x # 0.45229
    result.g_x # 0.54771
    result.mean # 67.5
    result.variance # 1518.75
    result.standard_deviation # 38.97114
 
    # F or G
    # { m: 45, alpha: 3, f_x: 0.45229 }
    # { m: 45, alpha: 3, g_x: 0.54771 }

    # aliases
    # :a, :alpha
```

## Weibull (Continuos distribution)

Waloddi Weibull offered the distribution that bears his name as an appropriate analytical tool for modeling the breaking strength of materials. Current usage also includes reliability and lifetime modeling. The Weibull distribution is more flexible than the exponential for these purposes.

To see why, consider the hazard rate function (instantaneous failure rate). If f(t) and F(t) are the pdf and cdf of a distribution

```ruby
    # Having the value to find for a standarized
    options = { alpha: 14, beta: 25, x: 23.9 }

    result = StatisticCalcs::Distributions::Weibull.new(options).calc!    
    result.x # 23.9
    result.f_x # 0.41293
    result.g_x # 0.58707
    result.mean # 25.80829
    result.variance # 2.10164
    result.standard_deviation # 1.4497
 
    # F or G
    # { alpha: 14, beta: 25, f_x: 0.41293 }
    # { alpha: 14, beta: 25, g_x: 0.58707 }

    # No aliases
```






