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
* pytest needs to be downloaded (`python -m pip install pytest`)
* You must import pytest to any file you want it to run
* The pytest command can accept one or more test files. If none are provided it will run any tests it finds in the current directory
* It will look for any python functions that start with `test`

