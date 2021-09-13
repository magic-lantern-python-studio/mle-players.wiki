This page describes how to set up the Qt Python development Environment.

# Creating a virtual environment

The python venv module allows you to create a local, user-writeable copy of a python environment into which arbitrary modules can be installed and which can be removed after use:

````
$ python -m venv testenv  # your interpreter could be called 'python3'
$ source testenv/bin/activate
````

will create and use a new virtual environment, which is indicated by the command prompt changing.

## Install PySide2

Install the Qt Python bindings:

````
pip install PySide2
````