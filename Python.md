Colab Notebooks

* [Python General Notes and Tips/Tricks](https://colab.research.google.com/drive/1-o89-XytBzpIEQLEFa41k7CXh0TKYQMS?usp=sharing)
* [Python Advanced Topics](https://colab.research.google.com/drive/1vbhfUD-MYFj2iBjREJvmQGAA1Cy_SNQr?usp=sharing)
* [Python OOP/Classes](https://colab.research.google.com/drive/1-V8h4utFCHCHVvtDoasluk-k1Pmr9rcj?usp=sharing)

Links
* [Python Functions: Lambdas, Closures, Decorators, and Currying](https://betterprogramming.pub/python-functions-lambdas-closures-decorators-and-currying-83165d099abe)
* [Intro to Advanced Python Topics](https://python-course.eu/advanced-python/)

General resource websites:
* [Real Python](https://realpython.com)
* [Python Like You Mean It](https://www.pythonlikeyoumeanit.com/intro.html)


---

# Python Environment Notes
### pip
* PyPI is the central repository of software that pip uses to download from 
* pip installs packages, which are usually bunded into 'wheels' (.whl) prior to installation 
* A wheel is a zip-style archive that contains all the files necessary for a typical package installation 

### Wheel files (.whl)

### Virtual environments (venv)


# Python Language Notes
### Variables and parameter passing
* [Deep dive into variables in Python](https://medium.com/swlh/a-deep-dive-into-variables-in-python-8f55f69c3653)
* Python uses pass-by-object-reference for function parameter passing
    * Any changes to the actual object held in the parameter will change the original variable 
    * Any reassignment will not be reflected in the original variable 
* When passing a variable of a mutable object (list, dict, set, classes, etc.), make sure that you pass a copy if you don't want the original variable object to be modified by any changes in the function 

### Dunder Methods (aka Magic Methods)
* Dunder methods are methods that allow instances of a class to interact with the built-in functions and operators of the language