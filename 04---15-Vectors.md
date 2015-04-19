# The simplest and most common data structure in R is the vector
# Vectors come in two different flavors: atomic vectors and lists
# atomic vector contains exactly one data type
# atomic vectors include numeric, logical, character, integer and complex
# list may contain multiple data types

# Logical vectors can contain the values TRUE, FALSE, and NA (for 'not available')
# logical operators include `>`, `<=`, `==` for exact equality, and `!=` for inequality

# create a numeric vector num_vect that contains the values 0.5, 55, -10, and 6
num_vect <- c(0.5, 55, -10,6)

# create a variable called tf that gets the result of num_vect < 1 (read as 'num_vect is less than 1')
tf <- num_vect < 1
[1]  TRUE FALSE  TRUE FALSE

num_vect >= 6
[1] FALSE  TRUE FALSE  TRUE

# In A and B, whether at least one is TRUE with A | B (logical 'or' a.k.a. 'union')
# whether they are both TRUE with A & B (logical 'and' a.k.a. 'intersection')
# !A is the negation of A and is TRUE when A is FALSE and vice versa

(3 > 5) & (4 == 4)
FALSE

(TRUE == TRUE) | (TRUE == FALSE)
TRUE

((111 >= 111) | !(TRUE)) & ((4 + 1) == 5)
TRUE

# Double quotes are used to distinguish character objects within Character vectors

# Create a character vector that contains the following words: "My", "name", "is"
my_char <- c("My", "name", "is")
[1] "My"   "name" "is" 

# my_char is a character vector of length 3
# join the elements of my_char together into one continuous character string

paste(my_char, collapse = " ")
[1] "My name is"

# To add (or 'concatenate') your name to the end of my_char
my_name <- c(my_char, "veerappan")
[1] "My"        "name"      "is"        "veerappan"

paste(my_name, collapse = " ")

# join two character vectors that are each of length 1 (i.e. join two words)
# the `sep` argument tells - separate the joined elements with a single space
paste("Hello", "world!", sep = " ")

# join two vectors, each of length 3
# join the integer vector 1:3 with the character vector c("X", "Y","Z")
# use sep = "" to leave no space between the joined elements
paste(1:3, c("X", "Y", "Z"), sep = "")
[1] "1X" "2Y" "3Z"

# if our vectors are of different length
paste(LETTERS, 1:4, sep = "-")
 [1] "A-1" "B-2" "C-3" "D-4" "E-1" "F-2" "G-3" "H-4" "I-1" "J-2" "K-3" "L-4" "M-1"
[14] "N-2" "O-3" "P-4" "Q-1" "R-2" "S-3" "T-4" "U-1" "V-2" "W-3" "X-4" "Y-1" "Z-2"