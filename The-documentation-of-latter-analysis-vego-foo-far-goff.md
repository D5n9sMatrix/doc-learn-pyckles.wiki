Welcome to the doc-learn-pyckles wiki!

copyreg.pickle(type, function, constructor=None)

    Declares that function should be used as a “reduction” function for objects of type type. function should return either a string or a tuple containing two or three elements.

    The optional constructor parameter, if provided, is a callable object which can be used to reconstruct the object when called with the tuple of arguments returned by function at pickling time. A [TypeError](https://devdocs.io/python~3.9/library/exceptions#TypeError) is raised if the constructor is not callable.

    See the [pickle](https://devdocs.io/python~3.9/library/pickle#module-pickle) module for more details on the interface expected of function and constructor. Note that the [dispatch_table](https://devdocs.io/python~3.9/library/pickle#pickle.Pickler.dispatch_table) attribute of a pickler object or subclass of [pickle.Pickler](https://devdocs.io/python~3.9/library/pickle#pickle.Pickler) can also be used for declaring reduction functions.

Example

The example below would like to show how to register a pickle function and how it will be used:
```python
>>> import copyreg, copy, pickle
>>> class C:
...     def __init__(self, a):
...         self.a = a
...
>>> def pickle_c(c):
...     print("pickling a C instance...")
...     return C, (c.a,)
...
>>> copyreg.pickle(C, pickle_c)
>>> c = C(1)
>>> d = copy.copy(c)  
pickling a C instance...
>>> p = pickle.dumps(c)  
pickling a C instance...
```