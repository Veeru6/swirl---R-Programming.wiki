# 2 / 15 Workspace and Files

# R provides a common API (a common set of commands) for interacting with files
# code will work across different kinds of computers.

# Determine R session current working directory
getwd()
[1] "C:/Users/513955/Documents"

# List all the objects in your local workspace
ls()
[1] "my_div"  "my_sqrt" "x"       "y"       "z" 

# Both Linux and Mac operating systems are based on an operating system called Unix.

# Assign 9 to x
x <- 9

# List all the files in your working directory
list.files()
dir()

# help page for list.files
?list.files

# args() function on a function name
# args() function to determine the arguments to list.files()
args(list.files)
function (path = ".", pattern = NULL, all.files = FALSE, full.names = FALSE, 
    recursive = FALSE, ignore.case = FALSE, include.dirs = FALSE, 
    no.. = FALSE) 
NULL

# Assign value of the current working directory to a variable called "old.dir"
old.dir <- getwd()

#to create a directory in the current working directory "testdir"
dir.create('testdir')

# R analog to "Take only pictures, leave only footprints."

# Set your working directory to "testdir"
setwd("testdir")

# Create a file "mytest.R"
file.create("mytest.R")

# see if "mytest.R" exists
file.exists("mytest.R")

# Access information about the file "mytest.R"
file.info("mytest.R")

# use the $ operator

# Change the name of the file "mytest.R" to "mytest2.R"
file.rename("mytest.R","mytest2.R")

# to delete mytest.R
file.remove('mytest.R')

# Make a copy of "mytest2.R" called "mytest3.R"
file.copy("mytest2.R","mytest3.R")

# relative path to the file "mytest3.R"
file.path("mytest3.R")

# use file.path to construct file and directory paths
# Pass 'folder1' and 'folder2' as arguments
file.path("folder1", "folder2")

# documentation for dir.create
?dir.create

# Create a directory called "testdir2" and a subdirectory called "testdir3"
dir.create(file.path('testdir2', 'testdir3'), recursive = TRUE)

# Delete the "testdir2" directory
# unlink is the traditional Unix command for removing directories.
unlink("testdir2", recursive = TRUE)

# Go back to your original working directory using created the variable old.dir
setwd(old.dir)