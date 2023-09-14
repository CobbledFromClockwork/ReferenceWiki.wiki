# Imports (Relative)
* You will use the packages "os" and "sys" alongside the special Object __file__ to acquire the path to the .PY file you are currently in
* The code block below assumes that there is a folder "modules" containing the Python Files you wish to import
```python
"""
Import Requirements
"""
import sys
import os

sys.path/append(os.path.realpath(__file__)).split('modules')[0] + "modules/folder1/"
sys.path/append(os.path.realpath(__file__)).split('modules')[0] + "modules/folder2/"
```
test 


# Reportlab
* Reportlab is a useful package to generate PDFs
