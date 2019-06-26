In essence, there are two main components to making a C++ extension:

1. the C++ module code to make the package
2. the setup.py to export the package

I will walk through the ConversionExample in the main directory. It was basically ripped off of the Python Docs, but there are a few notes that are relevant to our case, and the information is a little spread out. 

The example from the docs is pretty straightforward: we are wrapping a built-in C function "system" which basically calls a command line argument. The end goal is to be able to compile example-import.py without errors and get the correct output, which looks like a verbose ls. 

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
This is where the Meat<sup>TM</sup> is. It handles errors, calls the function, and returns values. In our example code, this is what it looks like: 
```
static PyObject* spam_system(PyObject *self, PyObject *args){
        const char *command; // 1
        int sts; // 2


        // error handling ---- 3
        if ( !PyArg_ParseTuple(args, "s", &command) ){
                return NULL; //this is the error code for this function
        }

        // function calling  ----- 4
        sts = system(command);
        return PyLong_FromLong(sts); // 5
}
```

Notes on this: 
1. *command is apart of the Python.h library
2. sts is where we will be storing our result. This will change with what the method returns
3. error handling is difficult and I may make another wiki on how to deal with it. She's a complicated creature but also super necessary. 
4. Finally, we actually call the function
5. PyLong and C/C++ long are different, thankfully the Python.h library has a conversion method. 

### Method Table
This acts as a list of methods that we can call with our module. Whenever you make a new method wrapper, you have to add it to the method table. Here is the code: 

```
static PyMethodDef SpamMethods[] = {
        {"system", spam_system, METH_VARARGS, "execute shell command."}, // 1
        {NULL, NULL, 0, NULL} // 2
};
```

Notes: 
1. These four arguments are what you need to register the method. They are: 
    - "system" -- this is will be the method you call after you import the module. In this case, we call `"spam.system(..)"`
    - spam_system -- this is the wrapper method name. 
    - METH_VARARGS -- this is how to deal with the arguments given. Will make a separate wiki for the different kinds of things you can put here. For now, METH_VARARGS seems to be usable enough. 
    - "execute shell command." -- this is for the documentation. Just give a short description of the method and what it does. 
2. This is in every implementation that I have seen. Not sure what it does, don't really care. 

### Module Definition
This puts the whole thing into a Module with titles and everything!
```
static struct PyModuleDef spammodule = {

        PyModuleDef_HEAD_INIT,
        "spam",                  // Name of Module
        NULL,                    // Module Documentation
        -1,                      // 1
        SpamMethods              // This is the thing we made in the previous step

};
```
Notes:
1. From the Python Docs:
> Size of the per-interpreter state if the Module. -1 if module keeps state in Global Variables. 

From what I can understand if we have an object this will not be -1. Will do more research. 

### Initialization Function
This is where library magic comes in and makes us an executable without anymore thinking. In this function we call another function and badabing we have a shiny new Module. 

It is important to note that the naming here is very important. The function name must always have the signature `PyMODINIT_FUNC PyInit_name(void)`, where _name_ is the name of the module. This function should also be the *only* non-static item in the module file. Here's the code: 

```
PyMODINIT_FUNC PyInit_spam(void){
        return PyModule_Create(&spammodule);
}
```

The above is pretty self-explanitory. 