### Mock object
* Mock objects are simulated objects that mimic the behavior of real objects in controlled ways, most often as part of a software testing initiative
* In a unit test, mock objects can simulate the behavior of complex, real objects and are therefore useful when a real object is impractical or impossible to incorporate into a unit test. 
* If an object has any of the following characteristics, it may be useful to use a mock object in its place:
    * The object supplies non-deterministic results (e.g. the current time or the current temperature);
    * It has states that are difficult to create or reproduce (e.g. a network error);
    * It is slow (e.g. a complete database, which would have to be prepared before the test);
    * It does not yet exist or may change behavior;
    * It would have to include information and methods exclusively for testing purposes (and not for its actual task)
* For example, an alarm clock program which causes a bell to ring at a certain time might get the current time from a time service. To test this, the test must wait until the alarm time to know whether it has rung the bell correctly. If a mock time service is used in place of the real time service, it can be programmed to provide the bell-ringing time (or any other time) regardless of the real time, so that the alarm clock program can be tested in isolation.
* Mock objects have the same interface as the real objects they mimic, allowing a client object to remain unaware of whether it is using a real object or a mock object

## Python (pytest)
#### Links:
* [How to pass arguments to pytest on CLI](https://stackoverflow.com/questions/40880259/how-to-pass-arguments-in-pytest-by-command-line)
* [What is the conftest.py for pytest?](https://stackoverflow.com/questions/40880259/how-to-pass-arguments-in-pytest-by-command-line)

#### General info:
* pytest needs to be downloaded (`python -m pip install pytest`) and must be imported to any file you want it to run
* The pytest command can accept one or more test files, or you can tell it all files in current directory: `pytest ./*`
* It will look for any python files and functions that start with `test`
* Can add CLI arguments for pytest to pass to any test functions it finds that has a parameter of the same name
    * Look at [pytest example code](https://github.com/robbiehume/CS-Notes/tree/main/test/pytest) in the repo for an example
* Can create a whole test class that contains test methods 
* Can have a unique tmp directory for each functional test by adding the `tmp_path` parameter to the test functions definition
* Tests include `assert` statements

#### assert statements
* A string can be added to be outputted if the assertion fails: `assert x % 2 == 0, "Value was odd, should be even"
* **Equals**: `assert get_words("hello world"]) == ['hello', 'world']
* **hasattr**: check if a class has a specific attribute
    * `assert hasattr(Dog, "breed")  
* **Exceptions**: `with pytest.raises(ZeroDivisionError) as excinfo:`
    * Can provide a specific error or just `Exception` for all errors 

#### Additional notes
* 
