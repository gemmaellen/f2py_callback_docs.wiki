# Introduction

F2PY is a Fortran to Python interface generator contained within NumPy that allows Fortran code to be wrapped into a module that can be called from Python. This is particularly useful when you want to write fast numerical code, because Fortran code often runs considerably faster than the equivalent Python code.

If you are new to F2PY, I recommend [this tutorial](https://sites.engineering.ucsb.edu/~shell/che210d/f2py.pdf). The official documentation for F2PY can be found [here](https://numpy.org/doc/stable/f2py/index.html).

One thing that I found difficult, when starting to use F2PY, was the comparative lack of documentation around how to write callbacks, in Fortran, to Python functions. A _callback_ happens when we pass a function to another function. For example, in Python we could write:

```
def evaluate_at_0(func):
    return func(0)
```

This function takes another function `func` and returns the value of `func` at 0.

# Writing a basic callback function

Suppose we wanted to write an `evaluate_at_0` function in Fortran, and have it be called from Python. 