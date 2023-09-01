The diseasy coding standard closely follows the R coding standards with some clarifications.

(code should pass devtools::lint() with no issues)

We also like the Zen of Python.


# 1) We prefer longer variable names:
Good:
```
start_date <- as.Date("2020-01-01")

for (row_index = seq(10)) {
    print(mtcars[row_index, ])
}
```

Bad:
```
sd <- as.Date("2020-01-01")

for (i = seq(10)) {
    print(mtcars[i, ])
}
```

# 2) Validate function input with `checkmate`
We prefer to validate input to functions and provide easily understood feedback to the user

Good:
```
do_something <- function(character_variable, character_vector_variable, date_variable) {
    coll <- checkmate::makeAssertCollection()
    checkmate::assert_character(character_variable, len = 1, add = coll)
    checkmate::assert_character(character_variable, add = coll)
    checkmate::assert_date(date_variable, lower = as.Date("2020-01-01"), add = coll)
    checkmate::reportAssertions(coll)

    ...
}
```

Bad:
```
do_something <- function(character_variable, character_vector_variable, date_variable) {
    stopifnot(is.character(character_variable) && length(character_variable) == 1)
    stopifnot(is.character(character_variable))
    stopifnot(inherits(date_variable, "Date"))
    stopifnot(date_variable >= as.Date("2020-01-01"))

    ...
}
```


# 3) Minimize nesting:

Code shoud use the minimum nesting needed.

Utilize early return and refactoring as needed to reduce nesting

Good:
```
test_valid_date_range <- function(start_date, end_date) {
    if (start_date < as.Date("2020-01-01")) return(FALSE)
    if (end_date > as.Date("2023-12-31")) return(FALSE)
    if (end_date < start_date) return(FALSE)

    return (TRUE)
}
```


Bad:
```
test_valid_date_range <- function(start_date, end_date) {

    if (start_date >= as.Date("2020-01-01")) {
        if (end_date <= as.Date("2023-12-31")) {
            if (end_date >= start_date) {
                return(TRUE)
            } else {
                return(FALSE)
            }
        } else {
            return(FALSE)
        }
    } else {
        return(FALSE)
    }
}
```