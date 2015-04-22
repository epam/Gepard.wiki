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
 