I researched Python interview preparation material published in **2025–2026**, including interview question collections, coding-round discussions, and practical interview experiences.

Below is a consolidated question bank for Python Developer interviews, covering basic, core, intermediate, advanced and coding-round questions.

I've kept it as **questions only, without answers**, as requested.

# **1. Python Basic Questions**

1. What is Python?
2. What are the main features of Python?
3. Why is Python called a dynamically typed language?
4. Is Python compiled or interpreted?
5. What are the different data types in Python?
6. What is the difference between mutable and immutable data types?
7. What is the difference between a list and a tuple?
8. What is the difference between a set and a dictionary?
9. What is the difference between `==` and `is`?
10. What is the difference between `None`, `0`, and `False`?
11. What is type casting?
12. What is type conversion?
13. What is type coercion?
14. What is the difference between `break`, `continue`, and `pass`?
15. What is the difference between `range()` and `xrange()`?
16. What is PEP 8?
17. What are Python keywords?
18. What is indentation in Python?
19. What is slicing in Python?
20. What is negative indexing?

# **2. Python Core Concepts**

1. What is the difference between shallow copy and deep copy?
2. What is the difference between `append()` and `extend()`?
3. What is the difference between `remove()`, `pop()`, and `del`?
4. What is the difference between `sort()` and `sorted()`?
5. What is the difference between `map()`, `filter()`, and `reduce()`?
6. What is list comprehension?
7. What is dictionary comprehension?
8. What is a lambda function?
9. What are `*args` and `**kwargs`?
10. What is variable scope in Python?
11. What is the difference between local and global variables?
12. What are `global` and `nonlocal` keywords?
13. What is a namespace in Python?
14. What is variable unpacking?
15. What is the difference between an iterable and an iterator?
16. What is a generator?
17. What is the difference between `yield` and `return`?
18. What is a decorator?
19. What is a closure in Python?
20. What is recursion?
21. What is the difference between `any()` and `all()`?
22. What is the difference between `enumerate()` and `zip()`?
23. What is the difference between `copy()` and assignment?
24. How does Python pass arguments to functions?
25. What happens when you modify a mutable object inside a function?

# **3. Object-Oriented Programming (OOP)**

1. What is OOP?
2. What are the four pillars of OOP?
3. What is a class?
4. What is an object?
5. What is the difference between a class and an object?
6. What is the purpose of `self`?
7. What is the purpose of `__init__()`?
8. What is the difference between `__init__()` and `__new__()`?
9. What is inheritance?
10. What are the different types of inheritance in Python?
11. What is multiple inheritance?
12. What is polymorphism?
13. What is encapsulation?
14. What is abstraction?
15. What is method overriding?
16. Does Python support method overloading?
17. What is the difference between instance methods, class methods, and static methods?
18. What is `super()`?
19. What are magic methods or dunder methods?
20. What is the difference between `__str__()` and `__repr__()`?
21. What is MRO (Method Resolution Order)?
22. What is duck typing?
23. How does Python implement private and protected attributes?
24. What is the `@property` decorator?

# **4. Exception Handling and File Handling**

1. What is exception handling?
2. What is the difference between an error and an exception?
3. What is the difference between syntax errors and runtime errors?
4. What is the purpose of `try` and `except`?
5. What is the purpose of `finally`?
6. What is the difference between `raise` and `assert`?
7. How do you create a custom exception?
8. Can we use multiple `except` blocks?
9. What is the purpose of the `else` block in exception handling?
10. What is file handling in Python?
11. What are the different file opening modes?
12. What is the difference between `read()`, `readline()`, and `readlines()`?
13. What is the purpose of the `with` statement?
14. Why should we close a file after opening it?
15. How do you read and write CSV files?

# **5. Advanced Python Concepts**

1. How does memory management work in Python?
2. What is garbage collection?
3. What is reference counting?
4. What is the Global Interpreter Lock (GIL)?
5. What is the difference between multithreading and multiprocessing?
6. What is concurrency?
7. What is parallelism?
8. What is asynchronous programming?
9. What is `async` and `await`?
10. What is a coroutine?
11. What is the difference between threading and asyncio?
12. What is a context manager?
13. How do you create a custom context manager?
14. What is a metaclass?
15. What is monkey patching?
16. What are Python modules and packages?
17. What is the purpose of `if __name__ == "__main__"`?
18. What are Python type hints?
19. What is the difference between `@staticmethod` and `@classmethod`?
20. What is the difference between a process and a thread?

# **6. Python Output-Based and Tricky Questions**

1\. What will be the output of this code?

```
a = [1, 2, 3]b = ab.append(4)print(a)
```

2\. What will be the output?

```
x = 10def test():    x = 20test()print(x)
```

3\. What will be the output?

```
a = [1, 2, 3]print(a[::-1])
```

4\. What will be the output?

```
print(bool([]))print(bool(" "))print(bool(None))
```

5\. What will be the output?

```
x = [1, 2, 3]print(x * 2)
```

6\. What will be the output?

```
a = [1, 2, 3]b = a.copy()b.append(4)print(a)print(b)
```

7\. What will be the output?

```
for i in range(3):    print(i)else:    print("Completed")
```

8\. What will be the output?

```
def add(a, b=[]):    b.append(a)    return bprint(add(1))print(add(2))
```

9\. What will be the output?

```
x = 10def outer():    x = 20    def inner():        nonlocal x        x = 30    inner()    print(x)outer()
```

10\. What will be the output?

```
a = (1, 2, [3, 4])a[2].append(5)print(a)
```

# **7. Python Coding Interview Questions**

These are practical coding problems to solve without depending on ready-made solutions.

## **A. String-based coding**

1. Reverse a string without using built-in reverse methods.
2. Check whether a string is a palindrome.
3. Count the frequency of each character in a string.
4. Find the first non-repeating character in a string.
5. Find duplicate characters in a string.
6. Remove duplicate characters from a string.
7. Check whether two strings are anagrams.
8. Count vowels and consonants in a string.
9. Count the number of words in a sentence.
10. Reverse each word in a sentence.
11. Find the longest word in a sentence.
12. Find the most frequently occurring character.
13. Check whether a string contains only digits.
14. Find the first repeated character in a string.
15. Find the longest substring without repeating characters.

## **B. List-based coding**

1. Find the largest element in a list.
2. Find the second-largest element without using `sort()`.
3. Find the smallest and largest elements in a list.
4. Remove duplicates from a list.
5. Find duplicate elements in a list.
6. Find the missing number in a list from 1 to N.
7. Find the common elements between two lists.
8. Merge two lists.
9. Sort a list without using `sort()`.
10. Reverse a list without using `reverse()`.
11. Find the sum of all elements in a list.
12. Find the frequency of each element in a list.
13. Move all zeros to the end of a list.
14. Find pairs whose sum equals a target value.
15. Rotate a list by K positions.
16. Flatten a nested list.
17. Separate even and odd numbers.
18. Find the intersection and union of two lists.
19. Find the maximum difference between two elements.
20. Find the longest consecutive sequence.

## **C. Number-based coding**

1. Check whether a number is prime.
2. Print the Fibonacci series.
3. Find the factorial of a number.
4. Check whether a number is an Armstrong number.
5. Check whether a number is a palindrome.
6. Reverse a number.
7. Find the sum of digits of a number.
8. Count the digits in a number.
9. Find the GCD of two numbers.
10. Find the LCM of two numbers.
11. Check whether a number is even or odd.
12. Swap two numbers without a third variable.
13. Find all prime numbers within a given range.
14. Print multiplication tables.
15. Find the power of a number without using `**`.

## **D. Dictionary and Set Coding**

1. Count the frequency of words in a sentence using a dictionary.
2. Find duplicate values in a dictionary.
3. Merge two dictionaries.
4. Sort a dictionary by values.
5. Find the key with the maximum value.
6. Invert a dictionary (swap keys and values).
7. Find common keys between two dictionaries.
8. Remove duplicate values from a dictionary.
9. Group words by their first character.
10. Find the intersection of two sets.
11. Find the union of two sets.
12. Find elements present in one set but not another.

## **E. Intermediate Coding Challenges**

1. Implement a stack using a list.
2. Implement a queue using a list or deque.
3. Implement binary search.
4. Implement bubble sort.
5. Implement selection sort.
6. Implement insertion sort.
7. Find the longest increasing subsequence.
8. Find the maximum subarray sum.
9. Solve the Two Sum problem.
10. Implement a function to check balanced parentheses.
11. Implement an LRU cache.
12. Find the kth largest element in a list.
13. Find the intersection of two sorted arrays.
14. Implement a recursive function to flatten a nested list.
15. Find the spiral traversal of a matrix.

# **8. Python Backend / FastAPI Related Questions**

Since Python Developer and Python Full Stack roles are also relevant, prepare these questions:

1. What is an API?
2. What is REST API?
3. What are HTTP methods?
4. What is the difference between GET and POST?
5. What are HTTP status codes?
6. What is FastAPI?
7. Why do we use FastAPI?
8. What is Pydantic?
9. What is data validation?
10. What is dependency injection?
11. What is middleware?
12. What is JWT authentication?
13. What is the difference between authentication and authorization?
14. What is password hashing?
15. What is SQLAlchemy?
16. What is ORM?
17. What is database migration?
18. What is the difference between synchronous and asynchronous API endpoints?
19. How do you handle exceptions in FastAPI?
20. How do you connect FastAPI with PostgreSQL?

**Research references:**

- [Mimo – Python Interview Questions 2026](https://mimo.org/blog/python-interview-questions?utm_source=chatgpt.com)
- [Udacity – Python Interview Questions](https://www.udacity.com/blog/top-python-interview-questions-for-your-next-job-opportunity/?utm_source=chatgpt.com)
- [Coddy – 91 Python Interview Questions](https://coddy.tech/interview-questions/python?utm_source=chatgpt.com)
- [2025 Python coding-round interview experiences](https://www.reddit.com/r/dataengineersindia/comments/1lzk2zr/data_engineer_python_interview_questions/?utm_source=chatgpt.com)
- [IIT Kanpur EICTA – Python Interview Questions](https://www.eicta.iitk.ac.in/knowledge-hub/artificial-intelligence/python-interview-questions-answers?utm_source=chatgpt.com)

*Note: This is a consolidated preparation list based on 2025–2026 interview resources and reported experiences, not a verified list of questions asked by every company.*