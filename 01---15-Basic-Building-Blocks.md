Welcome to the swirl---R-Programming wiki!
# 1 / 15 Basic Building Blocks

# open a menu of resources
help.start()

# interactive calculator
5 + 7

# assign a value to a variable
# be read as 'x gets 5 plus 7'
x <- 5 + 7

# to print the result or value of x
x

# Any object that contains data is called a data structure
# numeric vectors are the simplest type of data structure in R
# even a single number is considered a vector of length one.

# create a small collection of numbers called a vector
# c() function stands for 'concatenate' or 'combine'
z <- c(1.1, 9, 3.14)

# information on the c() function, type ?c

# can combine vectors to make a new vector
c(z,555,z)
[1]   1.10   9.00   3.14 555.00   1.10   9.00   3.14

# Numeric vectors can be used in arithmetic expressions
z * 2 + 100
really computes as: z * c(2, 2, 2) + c(100, 100, 100).
[1] 102.20 118.00 106.28

# common arithmetic operators are `+`, `-`, `/`, and `^` (where x^2 means 'x squared')

# square root, use sqrt() function and absolute value, use abs() function.
my_sqrt <- sqrt(z-1)
[1] 0.3162278 2.8284271 1.4628739
my_div <- z / my_sqrt
[1] 3.478505 3.181981 2.146460

# two vectors of the same length, R performs arithmetic operation (`+`, `-`, `*`, etc.) element-by-element.
# vectors are of different lengths, R 'recycles' the shorter vector until it is the same length as the longer vector.

c(1, 2, 3, 4) + c(0, 10)
[1]  1 12  3 14

c(1, 2, 3, 4) + c(0, 10, 100)
Warning message:
In c(1, 2, 3, 4) + c(0, 10, 100) : longer object length is not a multiple of shorter object length

# time-saving tricks
# the up arrow will cycle through previous commands.
# hit the Tab key for auto-completion of the variable name