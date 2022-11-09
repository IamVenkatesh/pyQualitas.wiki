The test results can be published in the following ways:

* Generating CSV Report
* Generating HTML Report

# **Generating CSV Report**

The test results can be generated as CSV by utilizing a helper function. Please find below the example:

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

checks = CheckSuite(checks)
test_results = checks.collect_result(checks)

helper.generate_report_csv(test_results, '/home/pyquality/test_results.csv')

```

This will save the CSV report in the defined folder location. Note that the function used to generate the CSV report is a static method which means that we do not have to instantiate the class to use this method. 


# **Generating HTML Report**

The test results can be generated as HTML by utilizing a helper function. Please find below the example:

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

checks = CheckSuite(checks)
test_results = checks.collect_result(checks)

helper.generate_html_report(test_results, '/home/pyquality/test_results.html')

```

The generated HTML report will look like below:

![image](https://user-images.githubusercontent.com/49906536/200765965-e4c89611-5f4b-4892-888a-d115b8a64bdb.png)


This will save the HTML report in the defined folder location. Note that the function used to generate the HTML report is a static method which means that we do not have to instantiate the class to use this method. 