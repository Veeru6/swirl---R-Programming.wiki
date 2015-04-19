# Dates are represented by the 'Date' class
# times are represented by the 'POSIXct' and 'POSIXlt' classes
# Internally, dates are stored as the number of days since 1970-01-01
# times are stored as either the number of seconds since 1970-01-01 (for 'POSIXct')
# a list of seconds, minutes, hours, etc. (for 'POSIXlt')

# get the current date
d1 <- Sys.Date()

class(d1)
[1] "Date"

d1
[1] "2015-04-19"

# what d1 looks like internally
unclass(d1)
[1] 16544
# That's the exact number of days since 1970-01-01

# reference a date prior to 1970-01-01
d2 <- as.Date("1969-01-01")

unclass(d2)
[1] -365

# access the current date and time
t1 <- Sys.time()
[1] "2015-04-19 16:09:34 IST"

class(t1)
[1] "POSIXct" "POSIXt"

unclass(t1)
[1] 1429439975

# Sys.time() returns an object of class POSIXct
# coerce the result to POSIXlt
t2 <- as.POSIXlt(Sys.time())
[1] "2015-04-19 16:11:08 IST"

class(t2)
[1] "POSIXlt" "POSIXt"

unclass(t2)

# to have a more compact view
str(unclass(t2))
List of 11
 $ sec   : num 8.24
 $ min   : int 11
 $ hour  : int 16
 $ mday  : int 19
 $ mon   : int 3
 $ year  : int 115
 $ wday  : int 0
 $ yday  : int 108
 $ isdst : int 0
 $ zone  : chr "IST"
 $ gmtoff: int 19800
 - attr(*, "tzone")= chr [1:3] "" "IST" "IST"

# just the minutes from the time stored in t2
t2$min
[1] 11

# the Date object that contains today's date
weekdays(d1)
[1] "Sunday"

# months() function also works on any date or time object
months(t1)
[1] "April"

# quarters() function returns the quarter of the year (Q1-Q4) from any date or time object
quarters(t2)
[1] "Q2

# if the dates and times in a dataset in a different format
# strptime() converts character vectors to POSIXlt

# character string "October 17, 1986 08:24"
t3 <- "October 17, 1986 08:24"

# use strptime(t3, "%B %d, %Y %H:%M") to help R convert our date/time object to a format that it understands
t4 <- strptime(t3, "%B %d, %Y %H:%M")
[1] "1986-10-17 08:24:00 IST"

class(t4)
[1] "POSIXlt" "POSIXt"

# compare t1 to the current time
Sys.time() > t1
[1] TRUE

# subtracting t1 from the current time
Sys.time() - t1
Time difference of 15.8713 mins

# use difftime(), it allows to specify a 'units' parameter
# find the amount of time in DAYS that has passed since you created t1
difftime(Sys.time(), t1, units = 'days')
Time difference of 0.01187719 days