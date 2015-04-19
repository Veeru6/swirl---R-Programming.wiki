# vast collection of tools for simulating random numbers

# to generate random numbers
# pull up the documentation
?sample

# simulate rolling four six-sided dice
sample(1:6, 4, replace = TRUE)
[1] 1 5 5 3
# Sampling with replacement means that each number is "replaced" after it is selected
# same number can show up more than once

# sample 10 numbers between 1 and 20, WITHOUT replacement
sample(1:20, 10)
 [1]  3  9  8  6  1 20  7  5 11 19

# LETTERS is a predefined variable in R containing a vector
LETTERS
 [1] "A" "B" "C" "D" "E" "F" "G" "H" "I" "J" "K" "L" "M" "N" "O" "P" "Q" "R" "S" "T"
[21] "U" "V" "W" "X" "Y" "Z"

# to permute, or rearrange, the elements of LETTERS
sample(LETTERS)
 [1] "I" "L" "X" "R" "G" "O" "M" "P" "N" "V" "Z" "T" "H" "F" "E" "C" "K" "B" "Y" "Q"
[21] "J" "W" "D" "A" "S" "U"

# R takes a sample equal in size to the vector from which you are sampling

# to simulate 100 flips of an unfair two-sided coin
# particular coin has a 0.3 probability of landing 'tails' and a 0.7 probability of 'heads'
# Let the value 0 represent tails and the value 1 represent heads
# sample of size 100 from the vector c(0,1), with replacement, prob = c(0.3, 0.7)

flips <- sample(c(0,1), 100, replace = TRUE, prob = c(0.3, 0.7))
  [1] 0 1 1 0 0 0 1 0 1 1 1 1 1 1 1 0 1 1 1 0 1 0 0 0 0 1 0 0 1 0 0 0 1 1 0 1 1 1 0 0 1
 [42] 1 0 1 1 1 1 0 1 1 1 1 0 1 1 1 1 0 1 0 1 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1 0 1 1 1 1 1
 [83] 1 0 0 1 1 1 1 1 1 1 1 1 1 1 0 1 1 1

sum(flips)
[1] 71

# simulate a binomial random variable
?rbinom

# probability distribution in R has an 
# r*** function (for "random")
# d*** function (for "density")
# p*** (for "probability")
# q*** (for "quantile")

# generate a single random variable that represents the number of heads
# 100 flips of our unfair coin using rbinom(1, size = 100, prob = 0.7)
rbinom(1, 100, prob = 0.7)
[1] 73

# request 100 observations, each of size 1, with success probability of 0.7
flips2 <- rbinom(100, 1, prob = 0.7)
  [1] 0 1 1 1 1 1 1 1 1 0 1 1 1 1 1 1 1 1 0 1 1 1 1 1 1 1 0 0 1 0 0 0 1 0 1 1 0 1 1 1 1
 [42] 0 0 0 1 0 1 1 0 1 0 1 1 1 1 1 0 0 1 1 1 1 1 1 0 0 1 1 0 1 1 1 1 1 1 1 1 1 1 1 1 1
 [83] 1 1 1 1 1 0 1 1 1 1 0 1 1 0 0 1 1 1

sum(flips2)
[1] 75

Pull up the documentation - normal distribution
?rnorm

# standard normal distribution has mean 0 and standard deviation 1

# generate 10 random numbers from a standard normal distribution
rnorm(10)
 [1] -0.7075849 -0.3635638  0.6835926 -1.2385168  0.4420313  0.9415632  0.6973912
 [8] -1.3646930  0.5451982  0.2886631

# with a mean of 100 and a standard deviation of 25
rnorm(10, mean = 100, sd = 25)
 [1]  94.83277 121.05722 121.38218 111.22333  89.25398 116.04048  99.33086  94.94971
 [9]  96.71823 100.52020

# Generate 5 random values from a Poisson distribution with mean 10
rpois(5, 10)
[1] 12  9 11 12  8

# simulate 100 *groups* of random numbers, each containing 5 values generated from a Poisson distribution with mean 10
my_pois <- replicate(100, rpois(5, 10))

# find the mean of each column
cm <- colMeans(my_pois)

# Plot histogram - distribution of our column means
hist(cm)

# All of the standard probability distributions are built into R, including
# exponential (rexp()), chi-squared (rchisq()), gamma (rgamma())