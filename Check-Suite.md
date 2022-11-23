This package helps us retrieving the results of our defined checks. The package has a single method which when called will check for the status of the checks and returns us the result in following format:

Test Case Name, Test Scenario Description, Test Result

The class can be instantiated as follows:

```
from pyqualitas.checksuite.checksuite import CheckSuite

check_suite = CheckSuite(checks)
```

Note: Checks is a dictionary format which is used to define the Test Case details and the check we are planning to do. An example checks variable will be as follows:

```
checks = {
            "Test Case 1": {
                "Validate if there are no duplicates in employee id column":
                    single_df.check_duplicates(["employee_id"])
            },
            "Test Case 2": {
                "Validate if the employee table is not empty":
                    single_df.check_empty()
            }
        }

check_suite = CheckSuite(checks)
check_suite.collect_result()
```

There is a retry functionality implemented in the collect result with a default retry value of 10 and an interval of 60 secs for every retry. if you anticipate that your tests will take longer to run, these values can be overridden during the class instantiation.

```
For Example: check_suite = CheckSuite(checks, retries=10, sleep_time=180)
``` 

Note: The sleep time mentioned is for every individual tests. So all the tests would be submitted in a single go and in case if the test 10 (out of 30) is taking time there are chances that the subsequent tests would be completed. 

Checkout next section: [Publish Results](https://github.com/IamVenkatesh/pyQualitas/wiki/Publishing-Results)