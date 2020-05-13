The template is the following:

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
