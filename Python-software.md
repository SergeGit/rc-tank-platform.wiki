Auto start of program, maybe as: [Shell link](https://www.instructables.com/Remote-Raspberry-Pi-Robot-PS3-Controller-Fablab-Ne/)

# Code
**main.py**
```python
# This is the main function of project

from test import tekstfunction, tekstmain # from test.py import functions
#from test import *

if __name__ == "__main__":
    tekstfunction()
```

**function.py**
```python
# This is a function library

def tekstfunction():
    testword = "Import"
    print(f"This file is executed as: {testword} function")

def tekstmain():
    testword = "Main"
    print(f"This file is exuted as: {testword} function")

if __name__ == "__main__":
    tekstmain()    main()
```
