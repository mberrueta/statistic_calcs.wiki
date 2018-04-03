## Binomial (Discrete distribution)

 A fixed number of tests or trials, when the outcomes of any trial are only success or failure, when trials are independent, and when the probability of success is constant throughout the experiment.
 For example, can calculate the probability that two of the next three babies born are male.

```ruby
    # Having the value to find
    options = { n: 20, r: 19, p: 0.9 }
    result = StatisticCalcs::Distributions::Binomial.new(options).calc!
    result.n # 20 number_trials
    result.r # 19 number_successes
    result.p # 0.9 probability_of_success
    result.p_x # 0.27017 probability_x
    result.f_x # 0.87842 cumulative_less_than_x_probability
    result.g_x # 0.39175 cumulative_greater_than_x_probability
    result.mean # 18.0
    result.median # 18.0
    result.variance # 1.8
    result.standard_deviation # 1.34164
    result.skewness # -0.44444
    result.kurtosis # 3.25556
    result.coefficient_variation # 1.8

    # having the F, calculate the inverse
    # knowing p
    options = { n: 20, f_x: 0.87842, p: 0.9 }
    # knowing r
    options = { n: 20, r: 19, f_x: 0.87842 }
    # having the G
    options = { n: 20, g_x: 0.87842, p: 0.9 }
    # knowing mean
    options = { mean: 18.0, r: 19, p: 0.9 }
    # knowing SD
    options = { standard_deviation: 1.34164, r: 19, p: 0.9 }
    # knowing variance
    options = { variance: 1.8, r: 19, p: 0.9 }

    # aliases.
    # p is the same than probability_of_success
    # n is the same than number_trials
    # r is the same than number_successes    
    # { number_trials: 20, number_successes: 19, probability_of_success: 0.9 }
```

## Exponential (Continuos distribution)

 It model the time between events, such as how long an automated bank teller takes to deliver cash.
 For example, you can use it to determine the probability that the process takes at most 1 minute.

```ruby
    # Having the value to find
    options = { lambda: 45, x: 0.0698 }
    result = StatisticCalcs::Distributions::Exponential.new(options).calc!
    result.x # 0.0698
    result.f_x # 0.95676
    result.g_x # 0.04324
    result.mean # 0.02222
    result.variance # 0.00049
    result.standard_deviation # 0.02222

    # having the F, calculate the inverse
    options = { lambda: 45, f_x: 0.95676 }
    # having the G
    options = { lambda: 45, g_x: 0.04324 }
    # No aliases.
```

## Geometric (Discrete distribution)

Either of two discrete probability distributions:
- The probability distribution of the number X of Bernoulli trials needed to get one success, supported on the set { 1, 2, 3, ...}
- The probability distribution of the number Y = X − 1 of failures before the first success, supported on the set { 0, 1, 2, 3, ... }

Which of these one calls "the" geometric distribution is a matter of convention and convenience.

```ruby
    # Having the value to find
    options = { r: 2, p: 0.235 }
    result = StatisticCalcs::Distributions::Geometric.new(options).calc!
    

    # having the F, calculate the inverse
    options = { r: 1, f_x: 0.7623 }
    # having the G, calculate the inverse
    options = { r: 1, g_x: 0.7623 }

    # aliases.
    # :p, :probability_of_success
    # :r, :number_successes
    # { number_successes: 2, probability_of_success: 0.235 }
```

## Hypergeometric (Discrete distribution)

Probability of a given number of sample successes, given the sample size, population successes, and population size.
Use it for problems with a finite population, where each observation is either a success or a failure, and where each subset of a given size is chosen with equal likelihood.

```ruby
    # Having the value to find
    options = { n: 25, population_size: 36, total_number_successes: 34, x: 24 }
    result = StatisticCalcs::Distributions::Hypergeometric.new(options).calc!
    
    result.p_x # 0.43651
    result.f_x # 0.91270
    result.g_x # 0.52381
    result.mean # 23.61111

    # aliases.
    # :r, :number_successes
    # :x, :number_successes
    # :n, :sample_size
```

## Pascal (Discrete distribution)

Returns the negative binomial distribution, the probability that there will be Number_f failures before the Number_s-th success, with Probability_s probability of a success.

This function is similar to the binomial distribution, except that the number of successes is fixed, and the number of trials is variable. Like the binomial, trials are assumed to be independent.

For example, you need to find 10 people with excellent reflexes, and you know the probability that a candidate has these qualifications is 0.3


```ruby
    # Having the value to find
    options = { n: 21, r: 20, p: 0.9 }
    result = StatisticCalcs::Distributions::Pascal.new(options).calc!
    
    result.p_x # 0.24315
    result.g_x # 0.87842
    result.f_x # 0.36473
    result.mean # 22.22222
    result.variance # 2.46914
    result.standard_deviation # 1.57135

    # aliases.
    # :n, :number_trials
    # :r, :number_successes
```

## Poisson (Discrete distribution)

Returns the Poisson distribution. A common application of the Poisson distribution is predicting the number of events over a specific time, such as the number of cars arriving at a toll plaza in 1 minute.

```ruby
    # Having the value to find
    options = { frequency: 25, time_period: 1, number_successes: 30 }
    result = StatisticCalcs::Distributions::Poisson.new(options).calc!
    
    result.p_x # 0.04541
    result.f_x # 0.86331
    result.g_x # 0.18210
    result.mean # 25.0
    result.variance # 25.0
    result.standard_deviation # 5.0

    # F or G
    # { frequency: 325, time_period: 1, number_successes: 288 }
    # { frequency: 325, time_period: 0.1, number_successes: 28 }

    # aliases.
    # :lambda, :frequency
    # :r, :number_successes

```

## T Student (Discrete distribution)

Returns the Student's left-tailed t-distribution. The t-distribution is used in the hypothesis testing of small sample data sets. Use this function in place of a table of critical values for the t-distribution.

Use to analyze the average of an approximately normal population when the population standard deviation is unknown.
For example, one of the uses of the t distribution is to test whether a population mean and a hypothetical measure are different. The significance tests for the regression coefficients also use the distribution t.

Is specified by the number of degrees of freedom. It is a symmetrical, bell-shaped distribution similar to the normal distribution, but with thicker tails.


```ruby
    # Having the value to find
    options = { degrees_of_freedom: 45, x: 1.33 }
    result = StatisticCalcs::Distributions::TStudent.new(options).calc!
    
    result.x # 1.33
    result.f_x # 0.90489
    result.g_x # 0.09511
    result.mean # 0
    result.variance # 1.04651
    result.standard_deviation # 1.02299

    # F or G
    # { degrees_of_freedom: 45, f_x: 0.90489 }
    # { degrees_of_freedom: 45, g_x: 0.09511 }

    # aliases.
    # :v, :degrees_of_freedom
    # :nu, :degrees_of_freedom
```