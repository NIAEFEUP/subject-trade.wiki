# Unittest 

The unittest is a python testing frame work inspired by JUnity.  
Testing a class requires 3 steps:  

- __Arrange__: where the test is setup and the data is __arranged__.
- __Act__: Where the actual method under test is __invoked__.
- __Assert__: Where a __single logical assert__ is used to test the outcome.  

This is the list of assert functions of unittest: 

- assertEqual(a, b)
-  assertNotEqual(first, second, msg=None)  
-  assertTrue(expr, msg=None)
-  assertFalse(expr, msg=None)
-  assertIs(a, b)
-  assertIsNot(a, b)
-  assertIsNone(x)
-  assertIn(a, b)
- assertAlmostEqual(a, b)
- assertNotAlmostEqual(a, b)
- assertGreater(a, b)
- assertGreaterEqual(a, b)
- assertLess(a, b)
- assertLessEqual(a, b)

**IMPORTANT**: methods in unittest are just executed if the name starts with `test`.      
 
## Example code: 

```python
import unittest        #import the library
import hour

 
#all test classes must receive a unittest.TestCase parameter
class Test_Hour(unittest.TestCase): 
    def test_lower(self): 
        # Arrange
        h1 = hour.Hour(12,10)    
        h2 = hour.Hour(13,10)
        h3 = hour.Hour(12,10)
        h4 = hour.Hour(12, 11)
        h5 = hour.Hour(12,12)
        h6 = hour.Hour(12,12)
        
        # assert and invoke
        self.assertEqual(True, h1<h2)
        self.assertEqual(False, h2<h1)
        self.assertEqual(True,h3<h4)  
        self.assertEqual(False,h4<h3)
        self.assertEqual(False, h5<h6)
        
    def test_higher(self):
        # Arrange
        h1 = hour.Hour(12,10)    
        h2 = hour.Hour(13,10)
        h3 = hour.Hour(12,10)
        h4 = hour.Hour(12, 11)
        h5 = hour.Hour(12,12)
        h6 = hour.Hour(12,12)
        
        #assert and invoke
        self.assertEqual(True, h2>h1)
        self.assertEqual(False, h1>h2)        
        self.assertEqual(True,h4>h3)  
        self.assertEqual(False,h3>h4)        
        self.assertEqual(False, h5>h6)

# invoke all code 
if __name__ == '__main__': 
    unittest.main() 
```



## For more information

Junity and unit test theory: [Andre Restivo slides](https://web.fe.up.pt/~arestivo/presentation/unit-testing/#25) 
Official documentation: [unittest](https://docs.python.org/3/library/unittest.html)