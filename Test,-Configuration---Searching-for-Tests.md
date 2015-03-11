## How test classes are found?

#### AllTestRunner

The main class is the `com.epam.gepard.AllTestRunner` java class. AllTestRunner starts a recursive search starting from the project’s source directory, and collects test classes. Then the tests are run one at a time, logs are generated, results are counted etc.

#### Filters

The recursive search can be filtered by a „filter expression”, which is evaluated by a filter class. Both can be specified using `testprj.properties` file. The default filter class `gepard.filter.class=com.epam.gepard.filter.DefaultTestFilter` is included in Gepard. It accepts filter expression for the test class name or test ID with optional ’?’ wildcard characters in it, and list of expressions. The ’?’ filter expression matches everything.
You can create custom filters by extending `com.gargoylesoftware.base.testing.AcceptAllTestFilter` and implementing the `com.epam.gepard.filter.Expression` interface. The overridden public `boolean accept(java.lang.Class clazz)` method can decide whether to accept include a found test class or not.

The filters take their effect too when we specify test list. You can decrease the range of the test cases to perform with applying the precedence description. If we don't pass test list parameter then searching will be performed. 