* All tests must be in the `raytracing/tests/` directory.
* Look at tests (`testsMatrix.py` is a good start) to see what tests are.
* The file name must be testsXXXX.py (tests with an 's') so that they are recognized when typing `python -m unittest discover` from the `tests/` directory.


* The template is the following:

```python
import unittest
import env  # modifies path
from raytracing import *

class TestSomething(unittest.TestCase):
    def testDetail(self):
        // Setup

        // Perform

        // Assert & Validate
        self.assertTrue()

if __name__ == '__main__':
    unittest.main()

```
