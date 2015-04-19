# create a sequence of numbers using the `:` operator
1:20
[1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20

15:1
[1] 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1

# create a sequence of real numbers
pi:10
[1] 3.141593 4.141593 5.141593 6.141593 7.141593 8.141593 9.141593

# documentation for `:`
?`:`

# The seq() function serves this purpose
seq(1, 20)
[1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20

# vector of numbers ranging from 0 to 10, incremented by 0.5
seq(0, 10, by=0.5)
 [1]  0.0  0.5  1.0  1.5  2.0  2.5  3.0  3.5  4.0  4.5  5.0  5.5  6.0  6.5  7.0  7.5
[17]  8.0  8.5  9.0  9.5 10.0

# sequence of 30 numbers between 5 and 10
my_seq <- seq(5, 10, length=30)

# confirm that my_seq has length 30
length(my_seq)

# generate a sequence of integers from 1 to N, where N represents the length of the my_seq vector
seq(1:length(my_seq))
 [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27
[28] 28 29 30

# or
seq(along.with = my_seq)
 [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27
[28] 28 29 30

# R has a separate built-in function for this purpose called seq_along()
seq_along(my_seq)
 [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27
[28] 28 29 30

# creating sequences of numbers
# rep() stands for 'replicate'
rep(0, times = 40)
[1] 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

# vector to contain 10 repetitions of the vector (0, 1, 2)
rep(c(0, 1, 2), times = 10)
[1] 0 1 2 0 1 2 0 1 2 0 1 2 0 1 2 0 1 2 0 1 2 0 1 2 0 1 2 0 1 2

# vector to contain 10 zeros, then 10 ones, then 10 twos
rep(c(0, 1, 2), each = 10)
[1] 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2 2 2