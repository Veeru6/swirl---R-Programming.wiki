# Missing values play an important role in statistics and data analysis
# missing values must not be ignored, but rather they should be carefully studied
# NA is used to represent any value that is 'not available' or 'missing'

# Any operation involving NA generally yields NA as the result

# create a vector c(44, NA, 5, NA)
x <- c(44, NA, 5, NA)

# multiply x by 3
x*3
132  NA  15  NA

# create a vector containing 1000 draws from a standard normal distribution
y <- rnorm(1000)

# create a vector containing 1000 NAs
z <- rep(NA, 1000)

# select 100 elements at random from these 2000 values (combining y and z)
my_data <- sample(c(y, z), 100)

# The is.na() function tells us whether each element of a vector is NA
my_na <- is.na(my_data)

  [1]  TRUE FALSE FALSE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE  TRUE  TRUE FALSE
 [14] FALSE FALSE  TRUE FALSE FALSE FALSE  TRUE  TRUE  TRUE FALSE  TRUE FALSE FALSE
 [27]  TRUE FALSE  TRUE  TRUE FALSE FALSE  TRUE  TRUE FALSE FALSE  TRUE FALSE  TRUE
 [40]  TRUE FALSE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE
 [53] FALSE  TRUE FALSE  TRUE FALSE FALSE FALSE FALSE  TRUE  TRUE FALSE FALSE FALSE
 [66]  TRUE FALSE  TRUE  TRUE  TRUE FALSE FALSE FALSE FALSE  TRUE FALSE FALSE FALSE
 [79]  TRUE FALSE FALSE  TRUE FALSE FALSE  TRUE FALSE FALSE  TRUE  TRUE  TRUE FALSE
 [92] FALSE  TRUE  TRUE FALSE  TRUE  TRUE  TRUE FALSE FALSE

# Everywhere a TRUE, the corresponding element of my_data is NA.

my_data == NA
  [1] NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA
 [28] NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA
 [55] NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA
 [82] NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA

# Reason - NA is not really a value, but just a placeholder for a quantity that is not available.
# logical expression is incomplete and R has no choice but to return a vector of the same length as my_data
# be cautious when using logical expressions anytime NAs might creep in
# single NA value can derail the entire thing.

# R represents TRUE as the number 1 and FALSE as the number 0
# Call the sum() function on my_na to count the total number of TRUEs
sum(my_na)

# second type of missing value --NaN, stands for 'not a number'
0 / 0
[1] NaN

# In R, Inf stands for infinity
Inf - Inf
[1] NaN