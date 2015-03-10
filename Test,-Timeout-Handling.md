Timeout problems (for example in case of Selenium autotests) might be very painful error types. We should hunt the reason down one by one, which is sometimes not an easy task.

When you evaluate the reason of a timeout, please **check what kind of timeout occurred and whether that timeout happened exactly as you expected**.

It can be that you hit the **build timeout**. This kind of timeout happens when the test run (that is initiated as part of a CI, for example by Jenkins) and when the test execution is longer than the runner's built-in timeout for executing jobs. (Of course if you run Gepard, this timeout occurs when you get fed up with waiting for the results and press Ctrl-C ;) )

It can be a **class timeout**. **600 sec** is the default test method timeout when it elapses, Gepard will try to stop the execution. If you need more time for a test, it can be set via the _testlist.txt_. Remember on how a test row can be used:

`packagename.classname[,[classdatafeeder][,[classleveltimeoutinsec][,blockerstring]]]`

Example below shows how to override the default 600 sec timeout to 10 sec for a specific test class
`com.blah.sample,,10`

Depending on the additionally used test layer on top of Gepard, that test layer may use/implement further timeouts. For example Selenium has a **page load timeout** too. In this case please check the timeout values used by the overlaying test layers, and set appropriately.

Please do not ignore these kind of (timeout) errors saying that it will be resolved by running the test again, because most of the time, it will not help.