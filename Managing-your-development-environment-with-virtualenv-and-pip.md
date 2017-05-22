# What is pip?
Python comes with a rich standard library, but there are still useful libraries outside of the standard distribution.

[PyPI](https://pypi.python.org/pypi) is the global Python package index. Similar to the Maven repository for Java, this is *the* place to go to find functionality or to publish your own packages.

[pip](https://pip.pypa.io/en/stable/) is the tool used to install these packages. All modern versions of Python come with `pip`. However, if your OS for some reason does not, you can download the [get-pip.py](https://bootstrap.pypa.io/get-pip.py) script to install it.

Installing packages is straightforward. This will, for example, install the latest version of the Boto3 SDK:

    sudo pip install boto3

But what if you don't have root access? Or what if you have two different applications that need different versions of the same library?

# Enter virtualenv

The `virtualenv` command creates a virtual environment that can be activated or deactivated on command. To create a virtual environment in your home directory:

    virtualenv ~/venv

This will create a mini installation of Python, pip, and a few other tools in `~/venv`. If, for some reason, virtualenv picked up the wrong version of Python (e.g. 2.7 instead of 3.5), remove the directory and specify the version manually:

    rm -rf ~/venv
    virtualenv --python=python3.5 ~/venv

Using it requires modifying your shell's environment a bit; it's easiest to do:

    source ~/venv/bin/activate

Note that you *must* `source` this; if you execute it directly, nothing will happen.

Now when you install packages from PyPI via pip, they will go into `~/venv/lib/python3.5/site-packages`, which is automatically picked up by the virtual environment's Python.
