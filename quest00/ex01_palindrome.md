* STEP 1
** Pseudocode

``` Python
FUNCTION check(input_string):

1 remove spaces and punctuation
2 initialize two pointers: left = 0, right = length -1
3 WHILE left < right:
    IF character at left != character at right:
        RETURN False
    Increment left, decrement right 
4 RETURN True


*** python Implementation

def check(s):
    s = ''.join(c.lower() for c in s if c.isalnum())
    left = 0
    right = len(s) - 1

    while left < right:
        if s[left] != s[right]:
            return False
        
        left += 1
        right -= 1

    return True

# test cases

examples = ["racecar", "hello", "A man a plan a canal Panama"]

for word in examples:
    result = check(word)
    print(result)

* Step 3
** Reflection
 
 1. what did you learn from sloving it before asking AI?

 Answer: solving it before asking AI helps me to think wide and deep about a particular problem not just limiting my self to the answers provided by the AI

 2. How is your understanding different now?

 Answer: Now that i think about solving the problem before AI, i understand that they are million ways to solving a particular problem and hence, am more open to thinking critically and productively towards problems

 3. Could you now write similar functions (e.g., reverse a string) without help?

 Answer: With the critical thinking and careful approach to this question, i believe strongly that i can reverse a string without help

