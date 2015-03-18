This framework is an extension to JUnit. Before you get into writing tests with Gepard, we recommend that you get familiar with JUnit if you aren't already. You can visit [www.junit.org](http://www.junit.org) to learn more about JUnit.

Gepard test classes are extensions to **_com.epam.gepard.generic.CommonTestCase_**. If you need to have a project specific Test Case base class, use it as parent class. 

There is a sample Test Class that can be used as it is:  **_com.epam.gepard.generic.OtherTestCase_**. We will use this sample implementation to show how to write test cases.

 Programmers can use normal JUnit test case sets with Gepard as well, however this way they loose some major advantages of Gepard. HTML logging support and built-in support are not available for normal JUnit test cases. 

## How to write a Test Case Set (Test Class)

In this section we explain by examples what programmers should pay attention to when they're writing (non data-driven) Gepard tests.

Note: If you plan to use data driven tests, it is better to follow the sample provided for [Data Driven Test Cases](https://github.com/epam/Gepard/wiki/Test,-Creating-and-Using-Data-Driven-Tests). 

```
// Typical import declarations needed for a test
import com.epam.gepard.generic.OtherTestCase;
import com.epam.gepard.annotations.TestClass;

// Class should extend OtherTestCase, and @TestClass annotation should be used with ID and Name parameters. 
// These parameters will be used to grouping the results in the HTML report.`

@TestClass(id = "DEMO-1", name = "Basic Results, Sample")
public class SampleTest extends OtherTestCase {

    // This is a normal test method. The method name always begins with 'test', 
    // it's public, and has no return value. See JUnit documentation for more
    // about test methods.
    public void testSomethingBasicThing() {
        // ... method body
        }

    // ... other methods
}
```

## How exceptions are handled and logged

Since Gepard tests are extended JUnit tests, everything work just like in JUnit. A test class contains some predefined annotations (see above) and zero or more test methods. There can also be other methods you need, no restriction, except that their name cannot begin with "test".

The tests are instantiated and run one by one. Throwables (Exceptions or Errors) may occur either because an assertion fails or any other exception was thrown. If there is an `Throwable` thrown during executing a test method, that test is marked as failed. Additionally, the exception is logged and gets thrown up the class hierarchy as an `AssertionFailedError` so that JUnit may also catch it. Also short messages of exceptions are printed out to the standard output if you use the `AllTestRunner `class.

If there is no `Throwable` thrown during the execution of a test method, the test passes. A test case set (a test class) is only succeeded if all the test methods in that class pass.

## How to write a Data Driven Test Case Set

In this section we explain by examples what programmers should pay attention to when they're writing data-driven Gepard tests. There are many ways of accessing the test data parameters, you will find several examples in gepard-examples module, in _com.epam.gepard.examples.core.datadriven_ package.

The example below uses the simplest way of accessing data driven parameters.

```
// Typical import declarations needed for a test
import com.epam.gepard.annotations.TestClass;
import com.epam.gepard.annotations.TestParameter;
import com.epam.gepard.generic.OtherTestCase;

@TestClass(id = "DEMO-2", name = "Data Driven Test Sample - CSV - Recommended DD approach")
public class DataDrivenSampleTestCSVTestParameterTest extends OtherTestCase {

    @TestParameter(id = "ID")
    private String tcRun;
    @TestParameter(id = "PART1")
    private String tcText;
    @TestParameter(id = "PART2")
    private String tcAssertText;

    /**
     * Sample test method, lists all the available data, and passes only if the 3. parameter is 'WILLFAIL'.
     *
     * @throws Exception in case of failure
     */
    public void testDoUseData() throws Exception {
        logStep("Test if we can use the params:");
        logEvent("Param 1:" + tcRun + ", Param 2:" + tcText + ", Param 3:" + tcAssertText);
        logStep("Test fails, if Param 3 is 'WILLFAIL'");
        assertTrue("This need to be failed.", tcAssertText.compareTo("WILLFAIL") != 0);
    }

}
```

Fine. But **WHERE** are the data for the test case?

  **1.** In the **testlist.txt** file, where the classes to be executed are listed, (see [Gepard Configuration - testlist.txt] for further details,) put a number after the name of the class instructing Gepard to re-run the specific class many times (in our case, 4 times): 

`com.epam.gepard.examples.core.datadriven.DataDrivenSampleTestCSVTestParameterTest,4`

  **2.** In **testprj.properties** file a parameter specifies where data files will be searched (see [Gepard Configuration - testprj.properties] )

```
gepard.datadriven.pathbase=${gepard.basefolder}/src/main/java
gepard.test.script.path=${gepard.basefolder}/src/main/java
```

This will instruct Gepard to search for **<classname>.CVS** file first, then **<classname>.TXT** file, and loads as many rows as many times the test class should be executed, 4 in our case.

  **2.** In the **given file** (see above), put the parameters, one row for a Test Case Set (class) run. 

    The sample file content below can be used to run the Test Case 4 times, and for every run 3 parameters are used.
    Note: Do not forget, that in case of TXT file, the first parameter row is used to name the parameters.
    Note2: empty rows, and rows starting with '#' will be ignored in case of TXT files. 

So the example (CSV in our case):

```
ID,PART1,PART2
0A,E,This is OK
0B,EP,This is OK
0C,EPA,WIllFAIL
```

    That's all, now you can run data driven tests with Gepard. 

 