# fundamental building blocks of the R language
# small pieces of reusable code that can be treated like any other R object

Sys.Date()
[1] "2015-04-18"

# Inputs to functions are often called arguments
# Providing arguments to a function is called passing arguments to that function.

mean(c(2, 4, 5))
[1] 3.666667

# function to take one argument, x, and return x without modifying it
boring_function <- function(x) {
x
}

boring_function('My first function!')
[1] "My first function!"

# To understand computations in R, two slogans are helpful:
# 1. Everything that exists is an object.
# 2. Everything that happens is a function call.

# to see the source code for any function
boring_function
function(x) {
x
}

# replicate the functionality of the mean() function by creating a function called: my_mean()

# You're free to implement the function my_mean however you want, as long as it
# returns the average of all of the numbers in `my_vector`.

my_mean <- function(my_vector) {
  # Write your code here!
  # Remember: the last expression evaluated will be returned!
  sum(my_vector) / length(my_vector)
}

my_mean(c(4, 5, 10))
[1] 6.333333


# writing a function with default arguments

# You're going to write a function called "remainder." remainder() will take
# two arguments: "num" and "divisor" where "num" is divided by "divisor" and
# the remainder is returned. Imagine that you usually want to know the remainder
# when you divide by 2, so set the default value of "divisor" to 2. Please be
# sure that "num" is the first argument and "divisor" is the second argument.

remainder <- function(num, divisor = 2) {
  # Write your code here!
  # Remember: the last expression evaluated will be returned!
  num %% divisor
}

remainder(5)
[1] 1

remainder(11, 5)
[1] 1

remainder(divisor = 11, num = 5)
[1] 5

remainder(4, div = 2)
[1] 0

# args(remainder) to examine the arguments for the remainder function
args(remainder)
function (num, divisor = 2) 
NULL


# Finish the function definition below so that if a function is passed into the
# "func" argument and some data (like a vector) is passed into the dat argument
# the evaluate() function will return the result of dat being passed as an
# argument to func.

evaluate <- function(func, dat){
  # Write your code here!
  # Remember: the last expression evaluated will be returned! 
  func(dat)
}

evaluate(sd, c(1.4, 3.6, 7.9, 8.8))
[1] 3.514138

evaluate(function(x){x+1}, 6)
[1] 7

# with an anonymous function to return the first element of the vector c(8, 4, 0)
evaluate(function(x){x[1]}, c(8, 4, 0))
[1] 8

# with an anonymous function to return the last element of the vector c(8, 4, 0)
evaluate(function(x){x[length(x)]}, c(8, 4, 0))
[1] 0

# use the paste() function
?paste
 
# paste() any number of strings can be passed as arguments
# paste() will return all of the strings combined into one string.
paste("Programming", "is", "fun!")
[1] "Programming is fun!"


# write our own modified version of paste()

# Telegrams used to be peppered with the words START and STOP in order to
# demarcate the beginning and end of sentences. Write a function below called 
# telegram that formats sentences for telegrams.
# For example the expression `telegram("Good", "morning")` should evaluate to:
# "START Good morning STOP"

telegram <- function(...){
  paste("START", ..., "STOP", sep = " ")
}

telegram(c("Hello", "world", ",", "how", "are", "we", "today", "?"))
[1] "START Hello STOP" "START world STOP" "START , STOP"     "START how STOP"  
[5] "START are STOP"   "START we STOP"    "START today STOP" "START ? STOP"



# Have you ever played Mad Libs before? The function below will construct a
# sentence from parts of speech that you provide as arguments. We'll write most
# of the function, but you'll need to unpack the appropriate arguments from the
# ellipses.

mad_libs <- function(...){
  # Do your argument unpacking here!
 
  args <- list(...)
  
  place <- args[["place"]]
  adjective <- args[["adjective"]]
  noun <- args[["noun"]]
  
  # Don't modify any code below this comment.
  # Notice the variables you'll need to create in order for the code below to
  # be functional!
  paste("News from", place, "today where", adjective, "students took to the streets in protest of the new", noun, "being installed on 

campus.")
}

mad_libs(place = "London", adjustive = "beautiful", noun = "dog")
[1] "News from London today where  students took to the streets in protest of the new dog being installed on campus.




# Write your own binary operator below from absolute scratch! Your binary
# operator must be called %p% so that the expression:
#
#       "Good" %p% "job!"
#
# will evaluate to: "Good job!"

"%p%" <- function(left, right){ # Remember to add arguments!
  paste(left, right, sep = " ")
}

"I" %p% "love" %p% "R!"
[1] "I love R!"