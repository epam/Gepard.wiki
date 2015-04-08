## Built-in Data Feeders

#### SimpleMultiplierDataFeeder
This feeder loads the data from the TXT and CSV data files, and use the first N rows. N is given as feeder parameter.

This is the most common usage of the feeders. Because of this, its parameter (int) can be used in the testlist file without specifying the feeder class, i.e. this is the default feeder for "int" type parameters.

#### SingleRowSelectorDataFeeder
Select the Nth row only, from an existing array. The First row is 1.
 This does not add new parameters, just reduces it to a single row, therefore parent feeder in the feeder chain is a must.
 
#### BruteMultiplierDataFeeder

This feeder executes the input class several times, do nothing else. Be aware that ads " - #n" to the end of the first parameter, to identify the multiplication of the class.

#### Label Based Data Feeder

This feeder is a complex feeder and has a bit different approach than the others has. 
Feeder parameter is has special format, starts with `[` and ends with `]`. Between these signs a feeder descriptor specified that can handle 4 sub-parameters, those are separated with `:` sign.

**1. sub-parameter: Data file name**
It can be 
- an empty string or the string 'DEFAULT' - this will select the default test data for the test, same path as the test and same filename as the test itself
- full path on the classpath separated by '/'-es, which describes the location of the data file
- any other string, which is a key of a global (environment) property, eg.: `feeders.example1=com/epam/feeders/ExampleFeerder.csv`

**2. sub-parameter: Row number to load**
TBC...

#### FakeDataFeeder

This feeder just offers to give a single parameter value to the test class, no change in data array at all.
If you use subsequent FakeDataFeeder, then you will get the latest parameter only.
You can get the parameter value as String by using:
  `String parameter = GenericListTestSuite.globalDataStorage.get("XFakeDataFeeder-" + className)` call.

## Writing your Own Data Feeders

The following interface need to be implemented: `GepardDataFeeder`
See Javadoc of the interface class for details on how to implement the class.