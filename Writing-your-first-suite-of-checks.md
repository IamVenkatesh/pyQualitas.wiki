The entry point to define your checks. The following example shows you how to define a checksuite:

```
checks = {"Test Name": 
   {"Test Description": Check that has to be performed}
}

check_suite = CheckSuite(checks)

```

The details about the available checks will be explained in the later sections. The checksuite will return the result of your tests in the following way:

```
[["Test Name", "Test Description", "Passed"], 
 ["Test Name", "Test Description", "Failed"]]

```

Checkout next section - [Checks](https://github.com/IamVenkatesh/pyvalidator/wiki/Checks)