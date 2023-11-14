### Different types of tests
#### Unit tests
* Unit tests are very low level and close to the source of an application 
* They consist in testing individual methods and functions of the classes, components, or modules used by your software
* Unit tests are generally quite cheap to automate and can run very quickly by a continuous integration server
#### Integration tests 
* Integration tests verify that different modules or services used by your application work well together 
* For example, it can be testing the interaction with the database or making sure that microservices work together as expected
* These types of tests are more expensive to run as they require multiple parts of the application to be up and running 
#### Functional tests
* Functional tests focus on the business requirements of an application 
* They only verify the output of an action and do not check the intermediate states of the system when performing that action
* The _**difference between functional and integration tests**_ is that an integration test may simply verify that you can query the 
database, while a functional test would expect to get a specific value from the database as defined by the product requirements
#### Acceptance testing
* Acceptance tests are formal tests that verify a system satisfies business requirements. They require the entire application to be running while testing and focus on replicating user behaviors
* But they can also go further and measure performance of the system and reject changes if certain goals are not met
#### Performance testing 
* Performance tests evaluate how a system performs under a particular workload
* These tests help to measure the reliability, speed, scalability, and responsiveness of an application
* For instance, a performance test can observe the response times when executing a high number of requests, or determine how a system behaves with a significant amount of data
#### Smoke testing
* Smoke tests are basic tests that check the basic functionality of an application. They are meant to be quick to execute, and their goal is to give you the assurance that a major feature of your system are working as expected 
* Smoke tests can be useful right after a new build is made to decide whether or not you can run more expensive tests, or right after a deployment to make sure that they application is running properly in the newly deployed environment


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
* A string can be added to be outputted if the assertion fails: `assert x % 2 == 0, "Value was odd, should be even"`
* **Equals**: `assert get_words("hello world"]) == ['hello', 'world']`
* **hasattr**: check if a class has a specific attribute
    * `assert hasattr(Dog, "breed")`  
* **Exceptions**: `with pytest.raises(ZeroDivisionError) as excinfo:`
    * Can provide a specific error or just `Exception` for all errors 

#### Additional notes
* 
