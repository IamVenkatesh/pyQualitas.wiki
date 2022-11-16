This package contains the checks that can be used to ensure the Data Quality. The following are description and 
examples for the various functionality it offers:

* Single Dataframe Checks
* Dual Dataframe Checks
* Arbitary Checks

# **Single Dataframe Checks**

This feature allows us to apply certain checks on a single dataframe. The instantiation of the class can be done 
from your script by passing in the dataframe (that has to be validated) as a parameter.

For example let's consider that you have a dataframe called df1. so if you are going to instantiate, it can be done as 
follows:

```
from pyqualitas.checks.singledfchecks import SingleDataFrameChecks

single_df_checks = SingleDataFrameChecks(df1)

```
Now "single_df_checks" will have access to all the methods that are available as part of the class.

Let's go into detail about the methods available and how to use them.

## check_duplicates

This function allows us to check if there are any duplicates in all columns (by default) or specific columns of a dataframe

Default Behavior - All the columns will be considered for duplicates check

```
For example: single_df_checks.check_duplicates()

```

User Specific columns will be considered for duplicates check

```
For example: single_df_checks.check_duplicates(["employee_id"])

```

The check will return the status as either 'Passed' or 'Failed' (in cases where duplicates are present). The log file 
will have the collection of duplicate values present in that column.

## check_threshold_count

This function helps us to check if the total record count in the table is within the defined lower & upper limits.
The method takes the lower limit and upper limit values and checks if the record count in the dataframe is within the 
given limits. 

```
For example: single_df_checks.check_threshold_count(lower_limit=1, upper_limit=5)
```

The check will return the status as either 'Passed' or 'Failed' (in cases where record count is not within the limits). 
The log file will have the actual record count of the dataframe in case of failure.

## check_empty

This function allows us to check if a dataframe is not empty. This method does not take any additional parameters.

```
For example: single_df_checks.check_empty()
```

The check will return the status as either 'Passed' or 'Failed' (in cases where the dataframe is empty).
The log file will have the actual record count of the dataframe in case of success.

## check_threshold_sum

This function allows us to check if the sum of a numeric column in a dataframe is within the the defined lower & upper limits.
The method takes the lower limit and upper limit values, the column on which the sum operation has to performed and a list of 
columns for grouping.

```
For example: single_df_checks.check_threshold_sum(lower_limit=50000, upper_limit=30000, sum_column="salary", group_columns=["employee_id"])
```

The check will return the status as either 'Passed' or 'Failed'. The logger returns the number of grouping instances where the sum was above the 
threshold limit in case of failure.

## check_nulls

This function allows us to check if there are null values present in the columns of a dataframe. The method takes list of columns present in
the dataframe as a parameter.

```
For example: single_df_checks.check_nulls(["firstname","middlename"])
```

The check will return the status as either 'Passed' or 'Failed'. The logger returns the columns with the total number of null values in case of
failure.

## check_threshold_nulls

This function allows us to check if the total amount of null values present in the columns of a dataframe are within a defined limit. The method takes list of columns present in the dataframe, lower limit, upper limit as parameters.

```
For Example: single_df_checks.check_threshold_nulls(["middlename"], 0.1, 0.6)
```

Note: 0.1 represents 10% and 0.6 represents 60%. 

The check will return the status as either 'Passed' or 'Failed'. The logger returns the column names that are not within the defined 
percentage in case of failure.

## check_columns

This function allows us to check if the dataframe has the expected columns. The method takes list of expected columns as parameter.

```
For Example: single_df_checks.check_columns(["firstname", "middlename", "lastname", "employee_id", "gender", "salary"])
```

The check will return the status as either 'Passed' or 'Failed'. The logger returns the list of not matching columns available in the 
dataframe in case of failure.

## check_pattern

This function allows us to check if a column in the dataframe is conformant with a regular expression pattern. The method takes a single
column from the dataframe and the regular expression it has to match.

```
For Example: single_df_checks.check_pattern("salary", "^[\\d]+$")
```

The check will return the status as either 'Passed' or 'Failed'. The logger returns the list of not conformant values available in the 
column in case of failure. 

## check_datatype

This function allows us to check the datatype of each columns present in the dataframe. The method takes a list of tuples which defines
the column and the datatype which is expected in the dataframe.

```
For Example: single_df_checks.check_datatype([("firstname", "string"), ("middlename", "string"),
                                              ("lastname", "string"), ("employee_id", "int"),
                                              ("gender", "string"), ("salary", "int")])
```

Note: The column order should be maintained while passing the value as a parameter

The check will return the status as either 'Passed' or 'Failed'. The logger returns the list of not conformant column names available in the 
dataframe in case of failure.

## check_rank_over_grouping

This function is used to check if the order of values in a column based on ranking logic. The method takes List of columns for group by 
where the first column name of it will be the part of the result and used as a select column, single column for ordering and List of 
expected values in ascending order

```
For Example: single_df_checks.check_rank_over_grouping(["firstname", "gender"], "salary", [["James"], ["Jen"], ["Maria"], ["Michael"], ["Robert"]])
```

The check will return the status as either 'Passed' or 'Failed'. The logger returns the number of variations or if there are any additional elements in case of failure.

## check_negatives

This function allows us to check if there are negative values in the columns defined by the user.

```
For example: single_df_checks.check_negatives(["salary"])
``` 

The check will return the status as either 'Passed' or 'Failed'. The logger returns the columns and count of negative values in case of failure.

## check_distinct_values

This function allows us to check if the values available under a column are as defined by the user. 

```
For example: single_df_checks.check_distinct_values("firstname", ["James", "Michael", "Robert", "Maria", "Jen"])
```

The check will return the status as either 'Passed' or 'Failed'. The logger returns the values from the column which are not matching with
the user defined values in case of failure.

# **Dual Dataframe Checks**

This feature allows us to apply certain checks on two different dataframes. The instantiation of the class can be done from your script by passing in the dataframes (that has to be validated) as a parameter.

For example let's consider that you have 2 dataframes called df1 & df2. so if you are going to instantiate, it can be done as follows:

```
from pyqualitas.checks.dualdfchecks import DualDataFrameChecks

dual_df_checks = DualDataFrameChecks(df1, df2)

```

Now "dual_df_checks" will have access to all the methods that are available as part of the class.

Let's go into detail about the methods available and how to use them.

## check_columns

This function allows us to check if all the columns present in df1 are available in df2.

```
For example: dual_df_checks.check_columns()
```

The check will return the status as either 'Passed' or 'Failed' (in cases where there are missing/additional columns in df1 but not in df2). The log file will have the collection of columns which are not present in df2 in case of failure.

## check_datatype

This function allows us to check if the columns & its data types present in df1 are available in df2.

```
For example: dual_df_checks.check_datatype()
```

The check will return the status as either 'Passed' or 'Failed' (in cases where there is mismatch in column/data types for a column in df1 & df2). The log file will have the collection of columns & data types which are either not present in df2 or having a mismatch in case of failure.

## check_distinct_values

This function allows us to check if the distinct values in a column is the same between two data frames.

```
For example: dual_df_checks.check_distinct_values("employee_id", "employee_id")
```

The check will return the status as either 'Passed' or 'Failed' (in cases where the distinct values are not matching between the two data frames). The log file will contain values missing in both df1 and df2 in case of failure.

## check_count

This function allows us to check if the total record counts are same between the two data frames.

```
For example: dual_df_checks.check_count()
```


The check will return the status as either 'Passed' or 'Failed' (in cases where the total record counts are not matching). The log file will contain the record count of both data frames in case of failure.

## check_compare_data

This function allows us to check if the data present in the first data frame are available in the second data frame. This method takes one 
parameter which is the list of column for which the sample data set has to be returned in case of a failure. The aim of this is to aid in 
the analysis of the data set further and the same will be available in the logs. 

```
For example: dual_check.check_compare_data(["firstname", "lastname"])
```

The check will return the status as either 'Passed' or 'Failed'. The log file will also return the total number of mismatched records present
in the first data frame.

# **Arbitary Checks**

This check enable users to define their own test. The main agenda behind this test is it enable users to define their own tests but 
ensure the results are returned in the expected format (i.e. Passed or Failed)

```
from pyqualitas.checks.arbitarychecks import ArbitaryChecks

arbitary_test = ArbitaryChecks()

```

This check takes in the 2 parameters, check (i.e. user defined test) & expected result. The method just compares if the results returned 
from the check is the same as expected result. There is counter implemented which indicates which instance of your arbitary check 
has failed. Please find below an example:

```
arbitary_test.arbitary_check(employee.columns, ["firstname", "middlename", "lastname", "employee_id", "gender", "salary"])

```

Checkout next section: [Check Suite](https://github.com/IamVenkatesh/pyQualitas/wiki/Check-Suite)