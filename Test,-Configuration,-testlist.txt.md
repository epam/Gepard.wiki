#### AllTestRunner

The main class is the `com.epam.gepard.AllTestRunner` java class. AllTestRunner starts a recursive search starting from the project’s source directory, and collects test classes. Then the tests are run one at a time, logs are generated, results are counted etc.

#### testlist.txt

Gepard use **testlist.txt** to collect tests to be executed. The location of this file (and its filename) is specified in **testprj.properties** file in the following way:

```
gepard.basefolder=.
gepard.test.resource.path=${gepard.basefolder}/build/resources/main
gepard.testlist.file=${gepard.test.resource.path}/testlist.txt
```  

The file contains rows in the following format:

`packagename.classname[,[classdatafeeder][,[classleveltimeoutinsec][,blockerstring]]]`

Where:
- packagename.classname are full class names of the test class, like: `com.epam.gepard.examples.core.basic.SampleOtherTest`
- classdatafeeder - is the data feeder information, see details below
- classleveltimeoutinsec - if present overwrites the default class level timeout value (measured in seconds) 
- blockerstring - used to manage parallel execution of the test class, see more information below

**Note:** Empty rows and rows started with "#" are ignored.

**Example:**
```
#sample usage of timeout handling
com.epam.gepard.examples.core.basic.SampleTimeoutHandlingTest,,2
#sample usage of not-applicable tests
com.epam.gepard.examples.core.basic.SampleAllNotApplicableTest,,10

#sample for using blocker strings in case of parallel test execution
com.epam.gepard.examples.core.basic.SampleParallelTestA,,10,AAA
com.epam.gepard.examples.core.basic.SampleParallelTestB,,10,BBB
com.epam.gepard.examples.core.basic.SampleParallelTestC,9,,AAA*

#sample usage of feeders and data driven tests
com.epam.gepard.examples.core.datadriven.DataDrivenSampleTestCSV,SimpleMultiplierDataFeeder:11
```

**Class Data Feeder**

The **classdatafeeder** part may be very complex, as the following possibilities are all accepted:

- param - if param is a number, use SimpleMultiplierFeeder class is used as Feeder class
- feederdescriptor - feeder descriptor describes the used feeder classes, the used parameters and may chaing to the next feeder descriptor, so the following possibilities we have:
    - feederclass - like: `FakeDataFeeder`
    - feederclass:param - like: `SingleRowSelectorDataFeeder:2`
    - feederclass:param@feederdescriptor - like: `SimpleMultiplierDataFeeder:11@SingleRowSelectorDataFeeder:2`
    - feederclass@feederdescriptor - like: `FakeDataFeeder:SingleRowSelectorDataFeeder:2` 
    - :param  //with default feeder class, specified in _gepard.datadriven.feeder.class_ property of _testprj.properties_ file

**Blocker String**

During parallel test execution, the following rules are applied:
- within a single Test Class, if there are more than one test method in a test class, all test methods executed in serial way
- in case no blocker string present, that means the test class can be executed in parallel with any other test classes (including itself)
- in case a blocker string preset., the Test Classes those marked with the same blocker string, executed is serial mode
- in case there is a "*" at the end of a marker string, that means cannot be executed in parallel with other test cases marked with the same blocker string, but can be executed in parallel to itself.

#### Filters

The recursive search can be filtered by a „filter expression”, which is evaluated by a filter class. Both can be specified using `testprj.properties` file. The default filter class `gepard.filter.class=com.epam.gepard.filter.DefaultTestFilter` is included in Gepard. It accepts filter expression for the test class name or test ID with optional ’?’ wildcard characters in it, and list of expressions. The ’?’ filter expression matches everything.
You can create custom filters by extending `com.gargoylesoftware.base.testing.AcceptAllTestFilter` and implementing the `com.epam.gepard.filter.Expression` interface. The overridden public `boolean accept(java.lang.Class clazz)` method can decide whether to accept include a found test class or not.

The filters take their effect too when we specify test list. You can decrease the range of the test cases to perform with applying the precedence description. If we don't pass test list parameter then searching will be performed. 