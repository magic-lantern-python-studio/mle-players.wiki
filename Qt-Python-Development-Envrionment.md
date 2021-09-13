This page describes how to set up the Qt Python development environment.

# Dependencies

The following components were used to set up the Qt Python tools.

* Qt 5.15.2
* Qt Creator 4.13.3
* Python 3.7.3
* PySide2 5.15.2

# Creating a virtual environment

The python venv module allows you to create a local, user-writeable copy of a python environment into which arbitrary modules can be installed and which can be removed after use:

````
$ python -m venv python-env  # your interpreter could be called 'python3'
$ source python-env/bin/activate
````

will create and use a new virtual environment, which is indicated by the command prompt changing.

## Install PySide2

PySide is a Python binding of the cross-platform GUI toolkit Qt developed by The Qt Company, as part of the Qt for Python project.

Install the Qt Python bindings:

````
pip install PySide2
````

# Add interpreter to Qt Creator

A reference to the virtual environment must be added to the Qt Creator tool.

TBD - Add Preferences instructions here.