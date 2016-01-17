Install development version:

```r
install.packages("devtools")
devtools::install_github("MansMeg/markmyassignment")
```



## Teachers

To use `markmyassignment` as a teacher the following steps are needed. 

#### 1. Create a lab and task unit test files using `testthat`

The first step is to create a lab. =) Then produce unit tests using the `testthat` package. If the task is to create a numeric vector with the values `pi` and `e` an example test file can be found [here](https://github.com/MansMeg/markmyassignment/blob/master/inst/extdata/example_task1.R).

In a similar way one or more mandatory test files can be used for testing that should be tested. This is more to test the structure of the lab file. One example is that there should exist a `name` character vector with the students name.

#### 2. Create an assignment yml file

The next step is to put tasks together to an assignment. This is collection of testfiles and mandatory test files ordered hiearchically. The assignment files is in [yaml](http://www.yaml.org/) format and consists of the root nodes `name` (assignment name), `description` (assignment description),`reporter` (reporter to use, see below), `tasks` (tasks in assignments as separate nodes) and `mandatory` (optional, with urls to mandatory test). 

A working example can be seen [here](https://github.com/MansMeg/markmyassignment/blob/master/inst/extdata/example_assignment01.yml).

#### 3. Let the students work with the assignments and retrun lab R files with soulutions.

#### 4. Mark all student solutions with `set_assignment()` and `mark_my_dir()`.

All solutions from the students can be collected and stored in a local directory. The assignment to test needs to be set with `set_assignment()`. The `mark_my_dir()` function can the be used for the directory with the student solutions. The function returns a `data.frame` with one row per unit test file and lab file. 


### Additional testthat expectations

In marking of student lab files there are som extra exceptions created with this specific purpose. The purpose of this is to have specific test for common problems for students.

The extra exceptations implemented are:

- `expect_self_contained` tests if a function is self contained. 
- `expect_package_not_used` tests that an packas is *not* used.
- `expect_function_arguments` tests the argument namings of a function.

### Reporters

To return the results to the students all `testthat` reporters can be used. As default the `summary` reporter is used.

One extra reporter is implemented in `markmyassignment` called `student` reporter with minimal information (only test name and expectation information). The purpose is to minimize (more complex) unit tests results.

### Future work

- more expectations 
  - Expect tidy code
  - Expect ROxygen
- oauth connections to github