Centos 6 ships with Python 2.6, which cannot be upgraded to Python 2.7 since `yum` depends on it. Python 2.6 was released back in [October 2008](https://www.python.org/download/releases/2.6/) and has reached its end-of-life in [October 2013](https://mail.python.org/pipermail/python-dev/2013-September/128287.html). Hence, `mtools` is discontinuing support for Python 2.6 in future releases.

To obtain Python 2.7 without breaking `yum`, Centos 6 can use the [Software Collections](https://www.softwarecollections.org/) package, which creates a separate environment for Python 2.7 that doesn't interfere with the system's Python 2.6.

To install Python 2.7 using Software Collections, please follow the instructions at https://www.softwarecollections.org/en/scls/rhscl/python27/

