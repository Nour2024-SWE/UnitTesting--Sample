
# Unit Testing in Python with unittest Framework

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/)
[![unittest](https://img.shields.io/badge/unittest-builtin-green.svg)](https://docs.python.org/3/library/unittest.html)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A comprehensive demonstration of **unit testing** in Python using the built-in `unittest` framework, featuring a Calculator class with comprehensive test coverage.

## 🎯 Overview

This project demonstrates best practices for unit testing in Python, including:

- **Test case organization** with unittest.TestCase
- **Assertion methods** (assertEqual, assertRaises, etc.)
- **Test skipping** with decorators
- **Exception testing** for edge cases
- **Test documentation** with docstrings

## 🧮 Calculator Class

```python
class Calculator:
    def add(self, a, b):      # Addition
        return a + b
    
    def sub(self, a, b):      # Subtraction
        return a - b
    
    def mul(self, a, b):      # Multiplication
        return a * b
    
    def div(self, a, b):      # Division with zero check
        if b == 0:
            raise ZeroDivisionError("The divisor must not be zero")
        return a / b
```

## ✅ Test Cases

### Test Results

```
test_add (__main__.TestCalculator)
Test case function for addition ... ok
test_div (__main__.TestCalculator)
Test case function for division ... FAIL
test_mul (__main__.TestCalculator)
Test case function for multiplication ... skipped 'Some reason'
test_sub (__main__.TestCalculator)
Test case function for subtraction ... ok

======================================================================
FAIL: test_div (__main__.TestCalculator)
Test case function for division
----------------------------------------------------------------------
Traceback (most recent call last):
  File "<ipython-input-8>", line 26, in test_div
    self.assertEqual(result, expected)
AssertionError: 5.0 != 4

----------------------------------------------------------------------
Ran 4 tests in 0.003s

FAILED (failures=1, skipped=1)
```

## 🚀 Quick Start

### Installation

No installation required! `unittest` is part of Python's standard library.

### Run Tests

```bash
# Run all tests
python -m unittest unittesting.py

# Run with verbose output
python -m unittest -v unittesting.py

# Run specific test class
python -m unittest unittesting.py TestCalculator

# Run specific test method
python -m unittest unittesting.py TestCalculator.test_add
```

### Basic Usage

```python
import unittest

class TestCalculator(unittest.TestCase):
    def test_add(self):
        calc = Calculator()
        self.assertEqual(calc.add(4, 7), 11)
        self.assertEqual(calc.add(-1, 1), 0)
        self.assertEqual(calc.add(0, 0), 0)

if __name__ == '__main__':
    unittest.main()
```

## 📊 unittest Assertion Methods

| Assertion | Description |
|-----------|-------------|
| `assertEqual(a, b)` | a == b |
| `assertNotEqual(a, b)` | a != b |
| `assertTrue(x)` | bool(x) is True |
| `assertFalse(x)` | bool(x) is False |
| `assertIs(a, b)` | a is b |
| `assertIsNot(a, b)` | a is not b |
| `assertIsNone(x)` | x is None |
| `assertIsNotNone(x)` | x is not None |
| `assertIn(a, b)` | a in b |
| `assertNotIn(a, b)` | a not in b |
| `assertRaises(Error, func, *args)` | func raises Error |

## 🔧 Advanced Testing Patterns

### 1. Exception Testing

```python
def test_division_by_zero(self):
    calc = Calculator()
    with self.assertRaises(ZeroDivisionError):
        calc.div(10, 0)
```

### 2. Multiple Assertions

```python
def test_multiple_operations(self):
    calc = Calculator()
    self.assertEqual(calc.add(5, 3), 8)
    self.assertEqual(calc.sub(10, 4), 6)
    self.assertEqual(calc.mul(2, 6), 12)
    self.assertEqual(calc.div(20, 4), 5)
```

### 3. Setup and Teardown

```python
class TestCalculator(unittest.TestCase):
    def setUp(self):
        """Runs before each test"""
        self.calc = Calculator()
        print("Setting up test")
    
    def tearDown(self):
        """Runs after each test"""
        print("Cleaning up")
    
    def test_add(self):
        self.assertEqual(self.calc.add(2, 3), 5)
```

### 4. Class-level Setup

```python
class TestCalculator(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        """Runs once before all tests"""
        cls.calc = Calculator()
    
    @classmethod
    def tearDownClass(cls):
        """Runs once after all tests"""
        pass
```

### 5. Skipping Tests

```python
@unittest.skip("Reason for skipping")
def test_mul(self):
    pass

@unittest.skipIf(condition, "Skip if condition is True")
def test_conditional_skip(self):
    pass

@unittest.skipUnless(sys.platform.startswith("win"), "Windows only")
def test_windows_only(self):
    pass

@unittest.expectedFailure
def test_known_failure(self):
    self.assertEqual(1, 2)  # Expected to fail
```

## 📁 Repository Structure

```
unittesting-python/
│
├── unittesting.py            # Calculator class + test cases
├── requirements.txt          # Dependencies (none needed)
├── README.md                 # This file
└── LICENSE                   # MIT License
```

## 💡 Best Practices

### ✅ DO

- **Test one thing per test method**
- **Use descriptive test names** (`test_division_by_zero` not `test_div2`)
- **Write tests before code** (Test-Driven Development)
- **Test edge cases** (zero, negative numbers, large values)
- **Keep tests independent** (order shouldn't matter)
- **Use docstrings** to document test purpose

### ❌ DON'T

- **Don't test implementation details** (test behavior)
- **Don't have test dependencies** (avoid shared state)
- **Don't ignore failed tests** (fix them immediately)
- **Don't write overly complex tests** (keep simple)

## 🔄 Test-Driven Development (TDD) Workflow

```python
# Step 1: Write failing test
def test_multiply(self):
    calc = Calculator()
    self.assertEqual(calc.mul(3, 4), 12)  # Fails - method doesn't exist

# Step 2: Implement minimum code
class Calculator:
    def mul(self, a, b):
        return a * b

# Step 3: Refactor and repeat
```

## 📊 Test Coverage

Run with coverage.py:

```bash
pip install coverage
coverage run -m unittest discover
coverage report -m
coverage html  # Generates HTML report
```

## 🧪 Example: Complete Test Suite

```python
import unittest

class TestCalculator(unittest.TestCase):
    
    def setUp(self):
        self.calc = Calculator()
    
    def test_add(self):
        self.assertEqual(self.calc.add(2, 3), 5)
        self.assertEqual(self.calc.add(-1, 1), 0)
        self.assertEqual(self.calc.add(0, 0), 0)
    
    def test_sub(self):
        self.assertEqual(self.calc.sub(10, 4), 6)
        self.assertEqual(self.calc.sub(0, 5), -5)
    
    def test_mul(self):
        self.assertEqual(self.calc.mul(3, 7), 21)
        self.assertEqual(self.calc.mul(0, 100), 0)
        self.assertEqual(self.calc.mul(-2, 3), -6)
    
    def test_div(self):
        self.assertEqual(self.calc.div(10, 2), 5)
        self.assertEqual(self.calc.div(7, 2), 3.5)
    
    def test_division_by_zero(self):
        with self.assertRaises(ZeroDivisionError):
            self.calc.div(10, 0)

if __name__ == '__main__':
    unittest.main(verbosity=2)
```

## 📚 References

- [Python unittest Documentation](https://docs.python.org/3/library/unittest.html)
- [Test-Driven Development with Python](https://www.obeythetestinggoat.com/)
- [unittest.mock - Mock object library](https://docs.python.org/3/library/unittest.mock.html)

## 🤝 Contributing

Contributions welcome! Add examples for:
- Mock objects with `unittest.mock`
- Parameterized tests
- Integration tests
- Test fixtures
- Performance testing

## 📝 License

MIT License – see [LICENSE](LICENSE) file.

---

⭐ **Star this repo** if you found it helpful for learning unit testing in Python!
```

This README provides complete documentation for your unit testing demonstration, including test results, assertion methods, best practices, and TDD workflow. Replace `yourusername` with your actual GitHub username before publishing.
