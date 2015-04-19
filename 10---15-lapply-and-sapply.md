# *apply family of functions, also known as loop functions
# Each of the *apply functions will SPLIT up some data into smaller pieces
# APPLY a function to each piece, then COMBINE the results
# *apply family of functions: lapply() and sapply()
# Both take a list as input, apply a function to each element of the list, then combine and return the result
# lapply() always returns a list, sapply() attempts to simplify the result.
# 'The Split-Apply-Combine Strategy for Data Analysis'

# Dataset source : http://archive.ics.uci.edu/ml/datasets/Flags

# head(flags) to preview the first six lines (i.e. the 'head') of the dataset
head(flags)

# dimensions of the dataset
dim(flags)
[1] 194  30
# there are 194 rows, or observations, and 30 columns, or variables

# complete description of the dataset in a separate text file
viewinfo()

# what format the variables have been stored.
class(flags)
[1] "data.frame"
# the entire dataset is stored as a 'data.frame'

# call the class() function on each individual column
# automate the process like a loop
# The lapply() function takes a list as input, applies a function to each element of
# the list, then returns a list of the same length as the original one
# The 'l' in 'lapply' stands for 'list'
cls_list <- lapply(flags, class)
# just supply the name of the function you want to apply  (i.e. class), without the
# usual parentheses after it.

# lapply() returns a list.
class(cls_list)
[1] "list"

# represent it as a vector instead of a list.
# since every element of the list returned by lapply() is a character vector of length one
as.character(cls_list)
 [1] "factor"  "integer" "integer" "integer" "integer" "integer" "integer" "integer"
 [9] "integer" "integer" "integer" "integer" "integer" "integer" "integer" "integer"
[17] "integer" "factor"  "integer" "integer" "integer" "integer" "integer" "integer"
[25] "integer" "integer" "integer" "integer" "factor"  "factor" 


# sapply() allows you to automate this process by calling lapply() behind the scenes
# attempting to simplify (hence the 's' in 'sapply')
# ?sapply for documentation
cls_vect <- sapply(flags, class)

# sapply() returns a character vector
class(cls_vect)
[1] "character"

# if the result is a list where every element is of length one, sapply() returns a vector
# If the result is a list where every element is a vector of the same length (> 1), sapply() returns a matrix
# If sapply() can't figure things out, then it just returns a list, no different from what lapply()

# Columns 11 through 17 of our dataset are indicator variables, each repr esenting a different color
# The value of the indicator variable is 1 if the color is present in a country's flag and 0 otherwise
# to know the total number of countries
# for example, the color orange on their flag just add up all of the 1s and 0s in the 'orange' column
sum(flags$orange)
[1] 26

# to repeat this operation for each of the colors recorded in the dataset
# to extract the columns containing the color data and store them
# comma before 11:17 tells R that we want all rows, but only columns 11 through 17
flag_colors <- flags[, 11:17]

head(flag_colors)
  red green blue gold white black orange
1   1     1    0    1     1     1      0
2   1     0    0    1     0     1      0
3   1     1    0    0     1     0      0
4   1     0    1    1     1     0      1
5   1     0    1    1     0     0      0
6   1     0    0    1     0     1      0

# get a list containing the sum of each column of flag_colors
# call the lapply() function with two arguments
# first argument is the object over which we are looping (i.e. flag_colors)
# second argument is the name of the function we wish to apply to each column (i.e. sum)
# second argument is just the name of the function with no parentheses

lapply(flag_colors, sum)

# The result is a list, since lapply() always returns a list
# result can be simplified to a vector by calling sapply() instead of lapply()

sapply(flag_colors, sum)
   red  green   blue   gold  white  black orange 
   153     91     99     91    146     52     26 
# more informative to find the proportion of flags (out of 194) containing each color

# each column is just a bunch of 1s and 0s
# arithmetic mean of each column will give us the proportion of 1s
# situation where you have three 1s and two 0s (1 + 1 + 1 + 0 + 0)/5 = 3/5 = 0.6

# Use sapply() to apply the mean() function to each column of flag_colors
# second argument to sapply() should just specify the name of the function (i.e. mean)
sapply(flag_colors, mean)
      red     green      blue      gold     white     black    orange 
0.7886598 0.4690722 0.5103093 0.4690722 0.7525773 0.2680412 0.1340206

# sapply() result to vector because each element was a vector of length one


# let's extract columns 19 through 23 from the flags dataset
flag_shapes <- flags[,19:23]
# Each col/variables represents the number of times a particular shape or design appears on a country's flag

# The range() function returns the minimum and maximum (numeric vector)
lapply(flag_shapes, range)

# using sapply()
shape_mat <- sapply(flag_shapes, range) 
     circles crosses saltires quarters sunstars
[1,]       0       0        0        0        0
[2,]       4       2        1        4       50
# gives the minimum (row 1) and maximum (row 2)

class(shape_mat)
[1] "matrix"

# the unique() function returns a vector with all duplicate elements removed
# unique() returns a vector of only the 'unique' elements
unique(c(3, 4, 5, 5, 5, 6, 6))
[1] 3 4 5 6

# unique values for each variable in the flags dataset
unique_vals <- lapply(flags, unique)
# unique_vals is a list

	# determine the length of each element of unique_vals
sapply(unique_vals, length)
      name   landmass       zone       area population   language   religion 
       194          6          4        136         48         10          8 
      bars    stripes    colours        red      green       blue       gold 
         5         12          8          2          2          2          2 
     white      black     orange    mainhue    circles    crosses   saltires 
         2          2          2          8          4          3          2 
  quarters   sunstars   crescent   triangle       icon    animate       text 
         3         14          2          2          2          2          2 
   topleft   botright 
         7          8

# the elements of the unique_vals list are all vectors of *different* length
# there's no obvious way of simplifying the result
# poses a problem for sapply()

# Use sapply() to apply the unique() function to each column of the flags dataset
sapply(flags, unique)
# same unsimplified list that you got from lapply()

# write your own
# interested in only the second item from each element of the unique_vals list
# construct our own function that returns the second element of a vector
# we are defining and using our own function right in the call to lapply()
# Our function has no name and disappears as soon as lapply() is done using it 'anonymous functions'
lapply(unique_vals, function(elem) elem[2])
# return a list containing the second item from each element of the unique_vals list
# function takes one argument, elem, which is just a 'dummy variable' that takes on the value of each element of unique_vals