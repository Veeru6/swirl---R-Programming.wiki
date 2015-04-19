# two logical values in R, also called boolean values
# TRUE and FALSE
# arithmetic operators -  `+`, `-`, `*`, and `/`.
# equality operator, represented by two equals signs `==`

TRUE == TRUE
[1] TRUE

(FALSE == TRUE) == FALSE
[1] TRUE

6 == 7
[1] FALSE

6 < 7
[1] TRUE

10 <= 10
[1] TRUE

5 != 7
[1] TRUE

# !TRUE (say: not true)
# !FALSE (say: not false)

! 5==7
[1] TRUE

# examine relationships between multiple logical expressions
# Using AND operator and the OR operator

FALSE & FALSE
[1] FALSE

TRUE & c(TRUE, FALSE, FALSE)
[1]  TRUE FALSE FALSE
# this case is that the left operand `TRUE` is recycled across every
# element in the vector of the right operand
# c(TRUE, TRUE, TRUE) & c(TRUE, FALSE, FALSE)

TRUE && c(TRUE, FALSE, FALSE)
[1] TRUE
# this case, the left operand is only evaluated with the first member of the right operand (the vector)

# The OR operator follows a similar set of rules
# The `|` version of OR evaluates OR across an entire vector
# the `||` version of OR only evaluates the first member of a vector

TRUE |c(TRUE, FALSE, FALSE)
[1] TRUE TRUE TRUE

TRUE || c(TRUE, FALSE, FALSE)
[1] TRUE

# All AND operators are evaluated before OR operators
5 > 8 || 6 != 8 && 4 > 3.9
[1] TRUE

# function isTRUE() takes one argument
isTRUE(6 > 4)
[1] TRUE

# The function identical() will return TRUE if the two R objects
identical('twins', 'twins')
[1] TRUE

# The xor() function stands for exclusive OR
# If one argument evaluates to TRUE and one argument evaluates to FALSE, 
# then this function will return TRUE, otherwise it will return FALSE
xor(5 == 6, !FALSE)
[1] TRUE

# create a vector of integers
# The vector `ints` is a random sampling of integers from 1 to 10 without replacement.
ints <- sample(10)
 [1]  6  5  7  9  3 10  8  2  1  4

ints > 5
 [1]  TRUE FALSE  TRUE  TRUE FALSE  TRUE  TRUE FALSE FALSE FALSE

# Use the which() function to find the indices of ints that are greater than 7
which(ints > 7)
[1] 4 6 7

# any() function will return TRUE if one or more of the elements in the logical vector is TRUE
# all() function will return TRUE if every element in the logical vector is TRUE

any(ints < 0)
[1] FALSE

all(ints > 0)
[1] TRUE