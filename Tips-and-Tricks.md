**Using pre-conditions and post-conditions**

The suggested way of using pre- and post-conditions is to override the beforeTestCase() and afterTestCase() methods.
Example:
```
private beforeTestCase() {
    super.beforeTestCase();
    //put your preconditions here
    // ...
    }
```
Using the constructor of the test class for arranging pre-conditions is not recommended.
 
**Cannot compile gepard-selenium module, or tests that use the gepard-selenium module**

The typical compilation error is:
```
Error: java: cannot find symbol
         symbol: method getSelenium()
```
This happens when you didn't install lombok.jar properly (i.e. it is not available at jdk compiler classpath).
To fix it, download [lombok.jar](http://projectlombok.org/downloads/lombok.jar), and put it into your jdk's compiler classpath.