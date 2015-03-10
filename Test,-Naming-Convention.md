#### Test Class Name
The Name format is a free text to describe the purpose of the TC in short format. ( Sample:  Basic Sign In )

* Writing one Test Class per Test Case is the preferred and default approach. Implement more than one Test case in one Test Class only, if the TCs are designed to be used in this form.
* Give meaningful and descriptive names like LoginToApplicationTest, this is often similar to the title of the corresponding Test Case Set documentation. The best is to use the name of the implemented TC. (Sample: BasicSignInTest.java) Note: If you put more than one TC into a single class, you should find a descriptive name for it.
* Class name should end with "Test" otherwise the RecursiveTestSuite will not find it (by using ListTestSuite, which is the default, you will not face with this problem)

#### Mandatory @TestClass annotation for the Test Class
- The form is `@TestClass(id = "TEST_SCRIPT_ID", name = "TEST_SCRIPT_NAME")`
- **TEST_SCRIPT_ID** - Set it as Test Script Group ID of the implemented TC (grouping is up-to-you)
- **TEST_SCRIPT_NAME** - Set it as Test Script Name 

**Note1:** If you implement more than one TC into a single Test Class, be sure, that all of the implemented TCs has the same <TestSet> value. If it is not true, then your implementation is wrong (and the class should be split).

**Note2:*** Also, Gepard's data driven test approach means that all test methods within a test class will use the same test data. If the test methods need to use not the same test data, then your implementation is wrong (and the class should be split).  

Sample: 
- TC Name in your test management system: _Basic Sign In_ 
- Test Class Name: _BasicSignInTest.java_ 
- TEST_SCRIPT_ID = _"AccountHandling"_   (Assuming that in yout test management system this cimilar TCs are grouped into this group)
- TEST_SCRIPT_NAME = _"Basic Sign In"_

Note: If you implement more than one TC into a single Test Class, the set this value to the Test Class name, but in a more readable format, sample: TClass: _UserAccountMainFlowsTest.java_ then the _TEST_SCRIPT_NAME = "User Account Main Flows"_

#### Test Method names within the Test Class

Start the name of your test method with _test_, otherwise the framework will not run it. This means that you can create as many methods as you like in a test class, allowing for separation of util methods from the test methods.

#### Constants

If you need a constant in your test case or helper, use the _static final_ modifier and the variable name should be uppercase letters with underscores.