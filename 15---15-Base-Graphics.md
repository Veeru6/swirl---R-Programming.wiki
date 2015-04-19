# Not covered lattice, ggplot2 and ggvis - advanced portions of graphics
# Refer http://varianceexplained.org/r/teach_ggplot2_to_beginners/

# Load the included data frame cars
data(cars)

?cars
# or
help(cars)

# Before plotting, it is always a good idea to get a sense of the data.
dim(cars)
names(cars)
head(cars)
tail(cars)
summary(cars)

# Run the plot() command
plot(cars)

# data frame given has just two columns, assumes to plot one column versus the other
# labels - not provided for either axis, R uses the names of the columns
# it creates axis tick marks at nice round numbers and labels them
# it uses the other defaults supplied in plot()

plot(cars$speed, cars$dist)

# show speed on the x-axis and dist on the y-axis
plot(x = cars$speed, y = cars$dist)

# show dist on the x-axis and speed on the y-axis
plot(x = cars$dist, y = cars$speed)

# plot with the label of the x-axis set to "Speed"
plot(x = cars$speed, y = cars$dist, xlab = "Speed")

plot with the label of the y-axis set to "Stopping Distance"
plot(x = cars$speed, y = cars$dist, ylab = "Stopping Distance")

plot with "Speed" and "Stopping Distance" as axis labels.
plot(x = cars$speed, y = cars$dist, xlab = "Speed", ylab = "Stopping Distance")

# Plot cars with a main title of "My Plot"
plot(cars, main = "My Plot")

# Plot cars with a sub title of "My Plot Subtitle"
plot(cars, sub = "My Plot Subtitle")

# (?plot) only covers a small number of the many arguments
# ?par - to explore the many other options

# Plot cars with a red color
plot(cars, col = 2)

# Plot cars while limiting the x-axis to 10 through 15
plot(cars, xlim = c(10, 15))

# change the shape of the symbols in the plot - (?points)

Plot cars using triangles
plot(cars, pch = 2)

# Load the mtcars data frame
data(mtcars)

# help page for boxplot()
?boxplot

# boxplot() takes a "formula" argument
# an expression with a tilde ("~") which indicates the relationship between the input variables
# like mpg ~ cyl to plot the  relationship between cyl (number of cylinders) on the x-axis
# and mpg (miles per gallon) on the y-axis.

# Use boxplot() with formula = mpg ~ cyl and data = mtcars
boxplot(formula = mpg ~ cyl, data = mtcars)

# Use hist() with the vector mtcars$mpg
hist(mtcars$mpg)