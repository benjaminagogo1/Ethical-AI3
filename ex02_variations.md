## Modify your palindrome function to:

   **1** Ignore spaces and punctuation.


**2** Be case-insensitive.

**3**  Return the position where the string stops being a palindrome (if not one).

    ```` python



import string  # to handle punctuation


def is_palindrome(s):

    """
    Check if a string is a palindrome.
    Ignores spaces, and punctuation.
    """

    # Normalize string: lowercase, remove spaces and punctuation
    s = s.lower()
    s = ''.join(char for char in s if char in string.ascii_lowercase + string.digits)
    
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


examples = ["racecar", "hello", "A man a plan a canal Panama"]

for word in examples:
    result = is_palindrome(word)
    print(f"'{word}' -> {result}")

