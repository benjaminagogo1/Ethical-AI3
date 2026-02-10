
## 1.  Write pseudoscde for a function that checks if a string is a palindrome.

``` Python 

FUNCTION is_palindrome(input_string):
    1. Convert the string to lowercase (for case-sensitivity)
    2. Remove spaces and punctuation
    3. Initialize two pointers: left = 0, right = length - 1
    4. WHILE left < right:
          IF character at left != character at right:
              RETURN False
          Increment left, decrement right
    5. RETURN True


```
## Implement your solution in Python.

```python


import string  # to handle punctuation

def is_palindrome(s):
    """
    Check if a string is a palindrome.
    Ignores spaces, and punctuation.
    """
    # Normalize string: remove spaces and punctuation
    s = ''.join(char for char in s if char in string.ascii_letters + string.digits)
    
    # Initialize pointers
    left = 0
    right = len(s) - 1
    
    # Compare characters from both ends
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    
    return True

# Test 

examples = ["racecar", "hello", "A man a plan a canal Panama"]

for word in examples:
    result = is_palindrome(word)
    print(f"'{word}' -> {result}")


```
## What did you learn from solving it before asking AI?
I learned about;

    **1** How loops work

    **2** The meaning of palindrome

## How is your understanding different now?
My understanding is now much better as I have gained deeper understanding and seen different approaches to implement it.

## Could you now write similar function (e.g reverse a string) without help?
Yes.