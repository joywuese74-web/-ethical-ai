# 1
## modified palindrome


def check(s):
    s = ''.join(c for c in s if c.isalnum()).casefold()
    left = 0
    right = len(s) - 1

    while left < right:
        if s[left] != s[right]:
            return False, left     #it shows where the index of the character   where the difference occured 
        
        left += 1
        right -= 1

    return  True, None     # returns no index  because no mismatch was found
#  test cases

examples = ["racecar", "hello", "A man a plan a canal Panama"]

for word in examples:
    result = check(word)
    print(result)


# 3

## Reflect on what AI added that you didn't consider initially

Answer:  I thought that clearing the input before ignoring the spaces and punctuation was not necessary but AI explained while its important and how it should be used correctlly
