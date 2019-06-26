In essence, there are two main components to making a C++ extension:

1. the C++ module code to make the package
2. the setup.py to export the package

I will walk through the ConversionExample in the main directory. It was basically ripped off of the Python Docs, but there are a few notes that are relevant to our case, and the information is a little spread out. 

The example from the docs is pretty straightforward: we are wrapping a built-in C function "system" which basically calls a command line argument. The end goal is to be able to compile example-import.py without errors. 

## C++ Module
This thing is a little nebulous, but once it's set up, I think it will be easy to add functions. **This is all done in one file** (per Module -- if we need more modules we will cross that bridge).

#### Import statements: 

```
#define PY_SIZE_T_CLEAN
#include <Python.h> # <-- this is accessible only in Python 3, which CERN does not have installed. Annoyingly.
```

There are four main components to the Module code: 
1. Actual Method Wrapper
2. Method Table
3. Module Definition
4. Initialization Function

Let's go down the list:

### Method Wrapper

```

```