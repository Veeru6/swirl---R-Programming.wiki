# vapply() and tapply() serves a very specific purpose within the Split-Apply-Combine methodology
# Dataset source : http://archive.ics.uci.edu/ml/datasets/Flags

# return a list containing one vector of unique values for each column of the flags dataset
sapply(flags, unique)

# sapply() tries to 'guess' the correct format of the result
# vapply() allows you to specify it explicitly
# vapply() will throw an error, if the result doesn't match the format specified

# to be explicit about the format of the result we expect
vapply(flags, class, character(1))
      name   landmass       zone       area population   language   religion 
  "factor"  "integer"  "integer"  "integer"  "integer"  "integer"  "integer" 
      bars    stripes    colours        red      green       blue       gold 
 "integer"  "integer"  "integer"  "integer"  "integer"  "integer"  "integer" 
     white      black     orange    mainhue    circles    crosses   saltires 
 "integer"  "integer"  "integer"   "factor"  "integer"  "integer"  "integer" 
  quarters   sunstars   crescent   triangle       icon    animate       text 
 "integer"  "integer"  "integer"  "integer"  "integer"  "integer"  "integer" 
   topleft   botright 
  "factor"   "factor" 
# 'character(1)' argument tells R that we expect the class function to return a character vector of length 1

# vapply() as being 'safer' than sapply(), it requires you to specify the format of the output in advance
# vapply() perform faster than sapply() for large datasets


# tapply() split your data up into groups based on the value of some variable, then apply a function to the members of each group
?tapply

# The 'landmass' variable in our dataset takes on integer values between 1 and 6
# each of which represents a different part of the world
# see how many flags/countries fall into each group
table(flags$landmass)

 1  2  3  4  5  6 
31 17 35 52 39 20 

# The 'animate' variable in our dataset takes the value 1 
# if a country's flag contains an animate image (e.g. an eagle, a tree, a human hand)
# see how many flags contain an animate image
table(flags$animate)

  0   1 
155  39

# take the arithmetic mean of a bunch of 0s and 1s
# apply the mean function to the 'animate' variable separately for each of the six landmass groups
# give proportion of flags containing an animate image WITHIN each landmass group
tapply(flags$animate, flags$landmass, mean)
        1         2         3         4         5         6 
0.4193548 0.1764706 0.1142857 0.1346154 0.1538462 0.3000000 

# summary of population values (in round millions) for countries with and without the color red on their flag
tapply(flags$population, flags$red, summary)
$`0`
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   0.00    0.00    3.00   27.63    9.00  684.00 

$`1`
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    0.0     0.0     4.0    22.1    15.0  1008.0

# look at a summary of population values for each of the six landmasses
tapply(flags$population, flags$landmass, summary)
$`1`
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   0.00    0.00    0.00   12.29    4.50  231.00 

$`2`
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   0.00    1.00    6.00   15.71   15.00  119.00 

$`3`
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   0.00    0.00    8.00   13.86   16.00   61.00 

$`4`
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  0.000   1.000   5.000   8.788   9.750  56.000 

$`5`
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   0.00    2.00   10.00   69.18   39.00 1008.00 

$`6`
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   0.00    0.00    0.00   11.30    1.25  157.00