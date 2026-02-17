* STEP 1
** Pseudocode

``` Python
define the function
Clean the string (remove symbols and make lowercase).

Set two pointers:  One starting at the beginning.
                    One starting at the end.

Compare characters moving inward.( using While loop)

If any pair doesn’t match → return false (not a palindrome)

If the loop finishes → return true (its a palindrome)


*** python Implementation

def check(s):
    s = ''.join(c.lower() for c in s if c.isalnum())    # this line of code cleans the  string

    left = 0         # points to the first character of the string
    right = len(s) - 1      # points to the last character of the string

    while left < right:
        if s[left] != s[right]:  #comparism of the characters in the string
            return False
        
        left += 1  # increamenting to  the right
        right -= 1 # decreamenting to the left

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

 Answer: Now that i think about solving the problem before AI, i understand that they are hunderd ways to solving a particular problem and hence, am more open to thinking critically and productively towards problems

 3. Could you now write similar functions (e.g., reverse a string) without help?

 Answer: With the critical thinking and careful approach to this question, i believe strongly that i can reverse a string without help

