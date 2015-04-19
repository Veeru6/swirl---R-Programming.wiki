# working with a new dataset
# What is the format of the data?
# What are the dimensions?
# What are the variable names?
# How are the variables stored?
# Are there missing data?
# Are there any flaws in the data?

# class of the plants variable
class(plants)
[1] "data.frame"

# how many rows and columns
dim(plants)
[1] 5166   10
# (5166) is the number of rows (observations) and (10) is the number of columns (variables)

# see only the number of rows
nrow(plants)
[1] 5166

# see only the number of columns
ncol(plants)
[1] 10

# how much space the dataset is occupying in memory
object.size(plants)
538888 bytes

# return a character vector of column (i.e.variable) names
names(plants)
 [1] "Scientific_Name"      "Duration"             "Active_Growth_Period"
 [4] "Foliage_Color"        "pH_Min"               "pH_Max"              
 [7] "Precip_Min"           "Precip_Max"           "Shade_Tolerance"     
[10] "Temp_Min_F" 

# to preview the top of the dataset
head(plants)

# to preview the first 10 rows of plants
head(plants,10)

# to view the last 15 rows
tail(plants,15)

# how each variable is distributed and how much of the dataset is missing.
summary(plants)

# how many times each value actually occurs in the data with table

table(plants$Active_Growth_Period)

Fall, Winter and Spring                  Spring         Spring and Fall 
                     15                     144                      10 
      Spring and Summer    Spring, Summer, Fall                  Summer 
                    447                      95                      92 
        Summer and Fall              Year Round 
                     24                       5 

# understanding the *structure of your data
str(plants)