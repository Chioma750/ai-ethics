# Exercise 00: Learning to Use AI Ethically as a Coder

# Part A: The Critical Distinction

## 1. My honest Answers
## Question: How have you used AI for coding so far?
> Ans: I've used AI to explain questions I don't understand, help fix errors when I'm lost and don't know what to do,and sometimes I also use AI to generate code most especially when I don't know where to start from.
## Question: Do you ask AI for solutions before trying yourself? Ans: 
> Ans: As a beginner, I try simpler problems myself first, but when I get confused or stuck on harder problems, I often ask AI for help.
## Question: Can you explain code you've submitted without AI's help?
> Ans: For simpler code,maybe yes. For more dificult solutions that AI helped with, I can usually explain what the code does after studying it again and again, but I might not have come up with it on my own.
## Question: What would happen if AI was suddenly unavailable during an exam or interview?
> Ans: I would struggle more and probably make lot of mistakes, but I could solve some simple problems. I will need more time and would not be able to solve difficult problems without help.
## 2. Identify your current pattern: Which learner are you now? Learner A: "AI is my answer generator" or Learner B: "AI is my learning amplifier"
> Ans: Learner A: "AI is my answer generator". 
## 3. Write a brief paragraph: Where are you now, and where do you want to be?
> Ans: Right now, I'm probably a Learner A "using AI as an answer generator" because I'm still a beginner trying to build my foundation. But I want to move towards being a Learner B "using AI as a learning amplifier".

# Part B: The Wrong Way vs. The Right Way
## Challenge: Implement a simple function to check if a string is a palindrome.
## Track A — The Wrong Way (observe but DO NOT do this):
> 1. Immediately ask AI for the function without going through the questions 
> 2. Copy and paste the code
> 3. Test run it, submit it, move on.
> * Why this fails: You will learn nothing, you won't be able to handle variations, you won't be able to explain your code, and you will literally be dependent on AI.*
## Track B — The Right Way (DO THIS): 
## Step 1: Attempt independently
### 1. Write pseudocode for a palindrome check
> Ans: The name of my function would be called CheckPalindrome and it will take a string as input/argument and it will iterate through the characters of the string from the left(0) and right(-1) and will comfirm that the string is a palindrome.
### 2. Implement your solution in Python.

``` python

def checkPalindrome(s):
   cleaned = "".join(i.lower() for i in s if i.isalnum())
   return cleaned == cleaned[::-1] 

print(checkPalindrome("racecar"))  # True
print(checkPalindrome("hello"))    # False
print(checkPalindrome("A man a plan a canal Panama"))  # True

```
## Step 2: Strategic AI use After you have a working solution, ask AI:
### 1. What's the time complexity?
> O(n) - where n is the length of the input string. You loop through each character once to clean it, then again to reverse it.
### 2. What edge cases am I missing?
> * Empty string "" → Returns True (an empty string is a palindrome)
  * Single character "a" → Returns True
  * With punctuation "race, car!" → Returns True
  * Numbers "12321" → Returns True
  * Only non-alphanumeric "!@#$" → Returns True (becomes empty string)
### 3. Alternatives and trade-offs?
> * Two-pointer approach
### 4. How does it perform on very long strings?"
> * For long strings: This uses half the memory of your original because it doesn't create a reversed copy. It's better for very long strings (like entire books) since it compares characters directly without duplication.
## Step 3: Reflection
### What did you learn by struggling first?
> By strugling first I actually understood how it works. Then when an AI explains things like edge cases or better ways to do it, it actually makes sense to me. I stop being someone who just copies code and become someone who truly gets why one solution might be better than another."
### How is your understanding different than if you'd just asked for the solution?
> I now think about not just "does it work?" but "what does 'work' mean for this specific use case?". If I had just asked AI for the solution I would'nt have known what I know now.
### Can you now implement similar functions (reverse a string, find duplicates) without AI?
> Yes
### What mental model did you build?
>  "A palindrome is like folding a string in half, the first and last characters must match, then move inward until you meet in the middle, after cleaning away everything that doesn't matter (case, spaces, punctuation)."

# Part C: Testing Your Understanding 








