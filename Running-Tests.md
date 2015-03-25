The tests in the library are designed to run on any platform by using a mocking framework to simulate platform-specific data.  

To run the tests first make sure the python [Python mock library](https://pypi.python.org/pypi/mock) is installed (using pip run `pip install mock`).  Then use setuptools to run tests by executing in the project root:

```
python setup.py test
```

All test should be run and results printed to the screen.  Currently no tests are expected to fail.