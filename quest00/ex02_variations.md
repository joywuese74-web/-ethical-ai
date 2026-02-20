# 1
## modified palindrome
```py
def check(s):    
    # Validate input
    if not isinstance(s, str):  # this line of code checks if the input is a string, 
        raise TypeError("Input must be a string") # and if it is not then, it stops the program and gives an error massage

    # Clean the string: remove non-alphanumeric characters and casefold
    s = ''.join(c for c in s if c.isalnum()).casefold()

    left = 0
    right = len(s) - 1

    while left < right:
        if s[left] != s[right]:
            return False, left  # index in cleaned string
        left += 1
        right -= 1

    return True, None

examples = ["racecar", "hello", "A man a plan a canal Panama", "!!!"]

for word in examples:
    result = check(word)
    print(f"{word!r} -> {result}")

```


* What's the time complexity?
Answer:  
the time complexity is O(n) because the runtime increases proportionally with input size. that is  if the character of the string is 100 then 100 checks is been done. also, if the length of the string is 100 then the comparism happens 50 time.

*What edge cases am I missing?
Answer: the function has handled punctuation, spaces, numbers etc. But the function lacks the following 
1. Non-string input: instead showing error when a non-string is inputted, just add  isinstance(object, type)
2. unicode normalization: some characters can look the same but can mean different thing especially the international characters and such scenario, the function lacks the capacity to identify them as they are because python may see them as same meanwhile there are not the same.
 and this can be handled by importing Unicodedata and then inside the function, it will look like this # s= unicodedata.normalize("", s)


* can it be more efficient?
Answer: another efficient way of writing this is by using the reversed string method



# 2
##   After your first attempt, ask AI:
  Answer:  after the my first attempt, i asked AI  in the case of "case-insensitivity; i was told that casefold() is more better than lower() because it can handle non-english words but the lower() cannot handle non-english words. 







# 3


## Reflect on what AI added that you didn't consider initially

Answer:  Initially, i never considere the casefold() but when AI added it i saw the need to implement it.
