#  matrices and data frames represent 'rectangular' data types, to store tabular data, with rows and columns.
# Difference - matrices can only contain a single class
# data frames can consist of many different classes of data

# create a vector containing the numbers 1 through 20
my_vector <- c(1:20)
[1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20

# dim() function tells us the 'dimensions' of an object
dim(my_vector)
NULL
# my_vector is a vector, it doesn't have a `dim` attribute 

# find its length
length(my_vector)
[1] 20

# give my_vector a `dim` attribute
dim(my_vector) <- c(4, 5)
# we assigned the value c(4, 5) to the `dim` attribute of my_vector

dim(my_vector)
[1] 4 5

# or

attributes(my_vector)
$dim
[1] 4 5

# dealing with a 2-dimensional object
# the first number is the number of rows 
# and the second is the number of columns

my_vector
     [,1] [,2] [,3] [,4] [,5]
[1,]    1    5    9   13   17
[2,]    2    6   10   14   18
[3,]    3    7   11   15   19
[4,]    4    8   12   16   20

# class() function
class(my_vector)
[1] "matrix"

# Store the value of my_vector in a new variable
my_matrix <- my_vector

# matrix is simply an atomic vector with a dimension attribute
# more direct method of creating - use the matrix() function

?matrix

# create a matrix containing the same numbers (1-20) and dimensions (4 rows, 5columns)
my_matrix2 <- matrix(my_vector,4,5)
	
# confirm that my_matrix and my_matrix2 are actually identical
identical(my_matrix,my_matrix2)
[1] TRUE

# creating a character vector containing the names of our patients
patients <- c("Bill", "Gina", "Kelly", "Sean")

# use the cbind() function to 'combine columns'
cbind(patients,my_matrix)
     patients                       
[1,] "Bill"   "1" "5" "9"  "13" "17"
[2,] "Gina"   "2" "6" "10" "14" "18"
[3,] "Kelly"  "3" "7" "11" "15" "19"
[4,] "Sean"   "4" "8" "12" "16" "20"

# appears everything to be enclosed in double quotes
# matrices can only contain ONE class of data
# when we tried to combine a character vector with a numeric matrix
# R was forced to 'coerce' the numbers to characters
# This is called 'implicit coercion'

# how to include the names in the table without destroying the integrity of our numeric data
my_data <- data.frame(patients, my_matrix)
  patients X1 X2 X3 X4 X5
1     Bill  1  5  9 13 17
2     Gina  2  6 10 14 18
3    Kelly  3  7 11 15 19
4     Sean  4  8 12 16 20

# data.frame() function allowed us to store our character vector of names right alongside our matrix of numbers
# the data.frame() function takes any number of arguments and returns a single object of class `data.frame`
class(my_data)
[1] "data.frame"

# create a vector containing one element for each column
cnames <- c("patient", "age", "weight", "bp", "rating", "test")

# use the colnames() function to set the `colnames` attribute for our data frame.
colnames(my_data) <- cnames

my_data
  patient age weight bp rating test
1    Bill   1      5  9     13   17
2    Gina   2      6 10     14   18
3   Kelly   3      7 11     15   19
4    Sean   4      8 12     16   20