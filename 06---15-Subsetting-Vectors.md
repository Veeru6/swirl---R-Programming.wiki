# x contains a random ordering of 20 numbers (from a standard normal distribution) and 20 NAs

x
 [1]  0.75800854  0.07113651 -1.87727109          NA          NA -0.48665294
 [7] -0.10063090 -0.31350731          NA          NA  0.77255819          NA
[13]          NA          NA          NA          NA          NA          NA
[19] -0.78071142          NA          NA  1.10712650          NA  0.27202641
[25]          NA  0.53919820  0.81966061          NA  0.14179922 -0.56712835
[31]          NA -0.37920685  0.48854498 -0.39419699          NA          NA
[37]  1.06202360 -1.06988650  0.23272682          NA


# select some particular elements (i.e. a 'subset') from a vector
# first ten elements of x
x[1:10]
 [1]  0.75800854  0.07113651 -1.87727109          NA          NA -0.48665294
 [7] -0.10063090 -0.31350731          NA          NA

# Index vectors come in four different flavors -- 
# logical vectors,
# vectors of positive integers,
# vectors of negative integers,
# and vectors of character strings

# extract all elements of a vector that are not NA (i.e. missing data)

x[is.na(x)]
 [1] NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA NA

y <- x[!is.na(x)]
 [1]  0.75800854  0.07113651 -1.87727109 -0.48665294 -0.10063090 -0.31350731
 [7]  0.77255819 -0.78071142  1.10712650  0.27202641  0.53919820  0.81966061
[13]  0.14179922 -0.56712835 -0.37920685  0.48854498 -0.39419699  1.06202360
[19] -1.06988650  0.23272682

# get all of the positive elements of y
y[y > 0]
 [1] 0.75800854 0.07113651 0.77255819 1.10712650 0.27202641 0.53919820 0.81966061
 [8] 0.14179922 0.48854498 1.06202360 0.23272682

# expression NA > 0 evaluates to NA
x[x > 0]
 [1] 0.75800854 0.07113651         NA         NA         NA         NA 0.77255819
 [8]         NA         NA         NA         NA         NA         NA         NA
[15]         NA         NA 1.10712650         NA 0.27202641         NA 0.53919820
[22] 0.81966061         NA 0.14179922         NA 0.48854498         NA         NA
[29] 1.06202360 0.23272682         NA

# Combining logical operators & knowledge of subsetting
# only values of x that are both non-missing AND greater than zero.
x[!is.na(x) & x > 0]
 [1] 0.75800854 0.07113651 0.77255819 1.10712650 0.27202641 0.53919820 0.81966061
 [8] 0.14179922 0.48854498 1.06202360 0.23272682


# Many programming languages use what's called 'zero-based indexing'
# R uses 'one-based indexing', means the first element of a vector is considered element 1
x[0]
numeric(0)

x[3000]
[1] NA

# subset the 3rd, 5th, and 7th elements of x
x[c(3, 5, 7)]
[1] -1.8772711         NA -0.1006309

# all elements of x EXCEPT the 2nd and 10th
x[c(-2, -10)]
# or 
x[-c(2, 10)]

 [1]  0.7580085 -1.8772711         NA         NA -0.4866529 -0.1006309 -0.3135073
 [8]         NA  0.7725582         NA         NA         NA         NA         NA
[15]         NA         NA -0.7807114         NA         NA  1.1071265         NA
[22]  0.2720264         NA  0.5391982  0.8196606         NA  0.1417992 -0.5671284
[29]         NA -0.3792068  0.4885450 -0.3941970         NA         NA  1.0620236
[36] -1.0698865  0.2327268         NA


# vector type - 'named' elements

# numeric vector with three named elements
vect <- c(foo = 11, bar = 2,norf = NA)
 foo  bar norf 
  11    2   NA 

names(vect)
[1] "foo"  "bar"  "norf"

# create an unnamed vector vect2 with c(11, 2, NA)
vect2 <- c(11, 2, NA)

# add the `names` attribute to vect2
names(vect2) <- c("foo", "bar", "norf")

# check that vect and vect2 are the same
identical(vect,vect2)
[1] TRUE

# element named "bar"
vect["bar"]
bar 
  2 

vect[c("foo", "bar")]
foo bar 
 11   2 