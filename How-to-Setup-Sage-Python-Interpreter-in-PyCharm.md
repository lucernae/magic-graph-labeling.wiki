# Intro

To run PyCharm run configuration using Sage interpreter, we have to setup a
I mainly used OSX but the following methods should be able to be adapted easily for others.

# MacOSX

Go to your Sage Math installation directory. For example:

```
/Applications/SageMath-8.1.app
```

Go to `sage/local/bin` directory

```
/Applications/SageMath-8.1.app/Contents/Resources/sage/local/bin
```

It will contains `sage` executable and others such as `sage-python`, `python` etc...

copy `sage-python` as `python-sage` (Yes, PyCharm doesn't accept interpreter if it is not prefixed by `python`)

```
cp sage-python python-sage
```

Then add this as PyCharm interpreter as usual.

When running configuration, make sure no environment loaded from hosts.