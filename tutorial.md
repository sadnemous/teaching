# Computer Science & Python: A Beginner-Friendly Guide for Renee

## 1. What Is Computer Science?

Computer Science (CS) is the study of **how computers think, work, and
solve problems**. It helps us understand how apps, websites, and
machines process information.

### Why Is Computer Science Important?

Computer science powers everyday things: - Apps like **Airbnb, Uber,
Expedia** find best matches quickly. - **Amazon** processes millions of
orders using fast algorithms. - **Banks and credit cards** verify
transactions instantly. - **Grocery stores** use computers for billing
and inventory.

Computers solve problems by processing huge amounts of data **lightning
fast**.

### Practice Problems

1.  List 3 apps you use daily. Explain how CS helps them work.
2.  Why do you think computers can process data faster than humans?
3.  Name a task that would be slow for a human but fast for a computer.
4.  Identify a real-life problem that CS helps solve.
5.  Explain "lightning-fast processing" in your own words.

------------------------------------------------------------------------

## 2. How Computers Work & Our Learning Scope

### What's Inside a Computer?

A computer has these main parts:
- **CPU (Central Processing Unit)** – The "brain" that does all the thinking and calculations.
- **Memory (RAM)** – Short-term memory where the computer keeps things it's working on right now.
- **Storage (Hard Drive/SSD)** – Long-term memory where files, apps, and games are saved.
- **Input Devices** – Keyboard, mouse, touchscreen – how you talk to the computer.
- **Output Devices** – Screen, speakers, printer – how the computer talks back to you.

### How Does a Computer Run Programs?

1. You write code (instructions) in a language like Python.
2. The computer translates your code into **machine language** (1s and 0s).
3. The CPU reads and executes these instructions super fast!
4. Results appear on screen or get saved to storage.

### What We Will Learn Together

In this tutorial, we will focus on:
- **Understanding how computers think** – files, folders, and organizing data
- **Learning Python** – a beginner-friendly programming language
- **Writing simple programs** – solving problems step by step
- **Building fun projects** – games, calculators, and more!

We are NOT covering (for now):
- Hardware building
- Networking or internet protocols
- Advanced math or data science

### Practice Problems

1.  What does the CPU do? Explain in your own words.
2.  What's the difference between RAM and a hard drive?
3.  Name 2 input devices and 2 output devices.
4.  Why do computers use 1s and 0s (binary)?
5.  List 3 things you're excited to learn from this tutorial.

------------------------------------------------------------------------

## 3. How Computer Languages Work

Computers need languages to understand instructions.

### Interpreted Languages

Examples: Python, JavaScript - Run code **line by line**. - Easier to
test and learn.

### Compiled Languages

Examples: C, C++, Go - Convert entire program to machine code first. -
Usually faster.

### Practice Problems

1.  Is Python interpreted or compiled? Explain why.
2.  Name two compiled languages.
3.  Why do you think compiled programs run faster?
4.  Which type (interpreted/compiled) is better for beginners and why?
5.  Write a sentence comparing Python and C.

------------------------------------------------------------------------

## 4. How Computers Organize Things

Computers store information using **files** and **directories**.

### Shell (Terminal)

A text-based way to control the computer. Examples:

    ls       # show files
    cd dir   # change into folder
    mkdir a  # create folder

### Practice Problems

1.  What is a file? Give 3 examples.
2.  What is a directory? Why do we need directories?
3.  Practice writing 3 shell commands and describe what they do.
4.  Explain the difference between a GUI and a shell.
5.  Create a folder structure for a school project (draw or describe).

------------------------------------------------------------------------

## 5. Introduction to Python

Python is a beginner-friendly language used everywhere.

------------------------------------------------------------------------

### 5.1 Variables

Variables are like **labeled boxes** that store values. You give the box a name, and put something inside it.

``` python
name = "Renee"
age = 11
```

### Types of Variables

Python has different types of data you can store:

#### 1. Strings (Text)
Text wrapped in quotes. Can use single `'` or double `"` quotes.

``` python
name = "Renee"
greeting = 'Hello, World!'
favorite_movie = "Frozen"

# You can combine strings
full_greeting = greeting + " My name is " + name
print(full_greeting)  # Hello, World! My name is Renee
```

#### 2. Integers (Whole Numbers)
Numbers without decimals.

``` python
age = 11
score = 100
temperature = -5
year = 2025

# You can do math with integers
total = score + 50
print(total)  # 150
```

#### 3. Floats (Decimal Numbers)
Numbers with decimal points.

``` python
height = 4.5
price = 19.99
pi = 3.14159

# Math with floats
tax = price * 0.10
print(tax)  # 1.999
```

#### 4. Booleans (True/False)
Only two possible values: `True` or `False`. Used for yes/no decisions.

``` python
is_student = True
has_pet = False
is_raining = True

# Booleans are used in conditions
if is_student:
    print("You go to school!")
```

#### 5. None (Empty/Nothing)
A special value meaning "nothing" or "no value yet."

``` python
favorite_sport = None  # Haven't decided yet!
```

### Checking Variable Types

Use `type()` to find out what kind of variable you have:

``` python
name = "Renee"
age = 11
height = 4.5
is_happy = True

print(type(name))      # <class 'str'>
print(type(age))       # <class 'int'>
print(type(height))    # <class 'float'>
print(type(is_happy))  # <class 'bool'>
```

### Variable Naming Rules

- Must start with a letter or underscore (`_`)
- Can contain letters, numbers, and underscores
- Cannot use spaces (use `_` instead)
- Case-sensitive: `Name` and `name` are different!

``` python
# Good names
my_name = "Renee"
player1_score = 100
favorite_Color = "blue"

# Bad names (will cause errors!)
# 1st_place = "Gold"    ❌ Can't start with number
# my name = "Renee"    ❌ Can't have spaces
```

#### Practice Problems

1.  Create 3 variables: your name (string), grade (integer), favorite color (string).
2.  Write Python code storing two numbers and adding them.
3.  Create one variable of each type: string, integer, float, boolean.
4.  Use `type()` to check and print the type of 3 different variables.
5.  Create a variable with a decimal value and multiply it by 2.
6.  What happens if you try to add a string and a number? Try it!
7.  Create a variable called `my_age`, then change it and print both values.

------------------------------------------------------------------------

### 5.2 Control (If Statements)

If statements let your program **make decisions**. The code inside only runs if the condition is `True`.

#### Basic If Statement

``` python
age = 11

if age >= 10:
    print("You are learning Python!")
```

#### If-Else (Two Choices)

``` python
temperature = 30

if temperature > 25:
    print("It's hot outside! ☀️")
else:
    print("It's cool outside! 🌤️")
```

#### If-Elif-Else (Multiple Choices)

``` python
score = 85

if score >= 90:
    print("Grade: A - Excellent!")
elif score >= 80:
    print("Grade: B - Great job!")
elif score >= 70:
    print("Grade: C - Good")
elif score >= 60:
    print("Grade: D - You passed")
else:
    print("Grade: F - Keep trying!")
```

#### Comparison Operators

| Operator | Meaning                  | Example       |
|----------|--------------------------|---------------|
| `==`     | Equal to                 | `age == 11`   |
| `!=`     | Not equal to             | `name != "Bob"` |
| `>`      | Greater than             | `score > 90`  |
| `<`      | Less than                | `temp < 0`    |
| `>=`     | Greater than or equal    | `age >= 13`   |
| `<=`     | Less than or equal       | `price <= 100`|

#### Combining Conditions (and, or, not)

``` python
age = 11
has_permission = True

# Both must be true
if age >= 10 and has_permission:
    print("You can play the game!")

# At least one must be true
if age < 5 or age > 65:
    print("Free ticket!")

# Opposite of a condition
is_raining = False
if not is_raining:
    print("Let's go outside!")
```

#### Practice Problems

1.  Write an if-statement that checks if a number is positive, negative, or zero.
2.  Write a program that checks if someone is a child (0-12), teenager (13-19), or adult (20+).
3.  Write code that prints "even" or "odd" for a number. (Hint: use `%`)
4.  Write an if-statement that checks if a password equals "secret123".
5.  Write a program that gives a greeting based on time: morning (6-12), afternoon (12-17), evening (17-21), night (21-6).
6.  Check if a number is between 1 and 100 (inclusive).
7.  Write a program that checks if a year is a leap year.

------------------------------------------------------------------------

### 5.3 Loops

Loops let you **repeat code** multiple times without writing it over and over.

#### For Loop – When You Know How Many Times

``` python
# Print numbers 0 to 4
for i in range(5):
    print(i)
# Output: 0, 1, 2, 3, 4
```

#### Understanding range()

``` python
# range(stop) - starts at 0
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# range(start, stop) - starts at start, stops before stop
for i in range(1, 6):
    print(i)  # 1, 2, 3, 4, 5

# range(start, stop, step) - skip by step
for i in range(0, 10, 2):
    print(i)  # 0, 2, 4, 6, 8 (even numbers!)

# Count backwards
for i in range(5, 0, -1):
    print(i)  # 5, 4, 3, 2, 1 (countdown!)
```

#### Loop Through a String

``` python
name = "Renee"
for letter in name:
    print(letter)
# Output: R, e, n, e, e (each on new line)
```

#### Loop Through a List

``` python
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print("I like " + fruit)
```

#### While Loop – When You Don't Know How Many Times

Keeps running **as long as** the condition is `True`.

``` python
count = 1
while count <= 5:
    print("Count is:", count)
    count = count + 1  # Don't forget this or it loops forever!
```

#### Useful Loop Tricks

``` python
# Break - exit the loop early
for i in range(10):
    if i == 5:
        break  # Stop when i is 5
    print(i)  # Prints 0, 1, 2, 3, 4

# Continue - skip to next iteration
for i in range(5):
    if i == 2:
        continue  # Skip when i is 2
    print(i)  # Prints 0, 1, 3, 4
```

#### Nested Loops (Loop inside a Loop)

``` python
# Print a rectangle of stars
for row in range(3):
    for col in range(5):
        print("*", end="")
    print()  # New line after each row

# Output:
# *****
# *****
# *****
```

#### Practice Problems

1.  Print numbers from 1 to 20.
2.  Print all even numbers from 2 to 50.
3.  Print each letter in your name on a separate line.
4.  Print the multiplication table of 5 (5x1=5, 5x2=10, etc.).
5.  Use a while loop to count down from 10 to 1, then print "Blast off!"
6.  Print a triangle of stars (1 star, then 2, then 3, etc.).
7.  Find and print all numbers from 1 to 100 that are divisible by both 3 and 5.

------------------------------------------------------------------------

### 5.4 Basic Python Program Structure

A well-organized program is easier to read and fix. Here's the typical order:

``` python
# 1. IMPORTS (libraries you need)
import random

# 2. VARIABLES (data your program uses)
player_name = "Renee"
max_score = 100

# 3. FUNCTIONS (reusable blocks of code)
def greet(name):
    print("Hello, " + name + "!")

def calculate_bonus(score):
    return score * 2

# 4. MAIN LOGIC (where the program actually runs)
greet(player_name)
score = random.randint(1, 100)
print("Your score:", score)
bonus = calculate_bonus(score)
print("With bonus:", bonus)
```

#### Comments – Notes for Humans

Comments are ignored by Python. Use them to explain your code.

``` python
# This is a single-line comment

"""
This is a multi-line comment.
You can write as many lines as you want.
Great for explaining complex code!
"""

name = "Renee"  # You can also put comments at the end of a line
```

#### Complete Example Program

``` python
# Guess the Number Game
# A simple game where you try to guess a secret number

import random

# Game settings
secret_number = random.randint(1, 10)
max_attempts = 3

# Game functions
def check_guess(guess, secret):
    if guess == secret:
        return "correct"
    elif guess < secret:
        return "too low"
    else:
        return "too high"

def play_game():
    print("Welcome to Guess the Number!")
    print("I'm thinking of a number between 1 and 10.")
    
    for attempt in range(1, max_attempts + 1):
        guess = int(input("Attempt " + str(attempt) + ": Enter your guess: "))
        result = check_guess(guess, secret_number)
        
        if result == "correct":
            print("You got it!")
            return
        else:
            print("That's " + result + ". Try again!")
    
    print("Game over! The number was " + str(secret_number))

# Run the game
play_game()
```

#### Practice Problems

1.  Write a small program with imports, variables, a function, and main logic.
2.  Add helpful comments to explain each part of your program.
3.  Write a program that uses variables, a loop, and prints a result.
4.  Create a program with two functions that call each other.
5.  Write a tip calculator: ask for bill amount, calculate 15% tip, show total.
6.  Create a simple quiz program with 3 questions and a final score.

------------------------------------------------------------------------

### 5.5 Functions

Functions are **reusable blocks of code**. Write once, use many times!

#### Why Use Functions?

- **Avoid repeating code** – Write it once, call it many times
- **Organize your program** – Break big problems into small pieces
- **Make code readable** – Give meaningful names to actions

#### Basic Function

``` python
def say_hello():
    print("Hello, World!")

# Call the function
say_hello()  # Output: Hello, World!
say_hello()  # You can call it as many times as you want!
```

#### Function with Parameters (Inputs)

``` python
def greet(name):
    print("Hello, " + name + "!")

greet("Renee")   # Output: Hello, Renee!
greet("Papa")     # Output: Hello, Papa!
greet("Mamma")    # Output: Hello, Mamma!
```

#### Function with Multiple Parameters

``` python
def add(a, b):
    result = a + b
    print(result)

add(5, 3)   # Output: 8
add(10, 20) # Output: 30
```

#### Function with Return Value (Output)

``` python
def add(a, b):
    return a + b  # Sends the answer back

# Store the returned value
sum_result = add(5, 3)
print(sum_result)  # Output: 8

# Use it directly
print(add(10, 20))  # Output: 30

# Use it in calculations
total = add(5, 3) + add(2, 2)
print(total)  # Output: 12
```

#### Default Parameter Values

``` python
def greet(name, greeting="Hello"):
    print(greeting + ", " + name + "!")

greet("Renee")                    # Output: Hello, Renee!
greet("Renee", "Good morning")    # Output: Good morning, Renee!
```

#### Returning Multiple Values

``` python
def get_min_max(numbers):
    return min(numbers), max(numbers)

lowest, highest = get_min_max([5, 2, 8, 1, 9])
print("Lowest:", lowest)   # Output: Lowest: 1
print("Highest:", highest) # Output: Highest: 9
```

#### Real-World Function Examples

``` python
# Calculate area of a rectangle
def rectangle_area(length, width):
    return length * width

area = rectangle_area(5, 3)
print("Area:", area)  # Output: Area: 15

# Convert Fahrenheit to Celsius
def fahrenheit_to_celsius(f):
    return (f - 32) * 5 / 9

temp_c = fahrenheit_to_celsius(98.6)
print("Body temp in Celsius:", temp_c)  # Output: 37.0

# Check if a number is even
def is_even(number):
    return number % 2 == 0

print(is_even(4))  # Output: True
print(is_even(7))  # Output: False
```

#### Practice Problems

1.  Write a function `square(n)` that returns n × n.
2.  Write a function `maximum(a, b)` that returns the bigger number.
3.  Write a function `greet_person(name)` that prints "Hello, [name]! Nice to meet you!"
4.  Write a function `celsius_to_fahrenheit(c)` that converts temperature.
5.  Write a function `word_length(word)` that returns how many letters are in a word.
6.  Write a function `is_positive(n)` that returns True if n > 0, else False.
7.  Write a function `calculate_tip(bill, tip_percent)` that returns the tip amount.
8.  Write a function that takes a list of numbers and returns the sum.

------------------------------------------------------------------------

### 5.6 Lists

Lists store **multiple items** in one variable. Like a shopping list!

#### Creating Lists

``` python
# List of strings
fruits = ["apple", "banana", "cherry"]

# List of numbers
scores = [95, 87, 92, 78, 88]

# Mixed types (allowed but not common)
mixed = ["Renee", 11, True, 4.5]

# Empty list
empty_list = []
```

#### Accessing Items (Indexing)

Python counts from **0**, not 1!

``` python
fruits = ["apple", "banana", "cherry", "date"]
#          0         1         2         3

print(fruits[0])   # Output: apple (first item)
print(fruits[1])   # Output: banana (second item)
print(fruits[-1])  # Output: date (last item)
print(fruits[-2])  # Output: cherry (second to last)
```

#### Changing Items

``` python
fruits = ["apple", "banana", "cherry"]
fruits[1] = "blueberry"
print(fruits)  # Output: ['apple', 'blueberry', 'cherry']
```

#### List Length

``` python
fruits = ["apple", "banana", "cherry"]
print(len(fruits))  # Output: 3
```

#### Adding Items

``` python
fruits = ["apple", "banana"]

# Add to the end
fruits.append("cherry")
print(fruits)  # ['apple', 'banana', 'cherry']

# Add at specific position
fruits.insert(1, "blueberry")
print(fruits)  # ['apple', 'blueberry', 'banana', 'cherry']
```

#### Removing Items

``` python
fruits = ["apple", "banana", "cherry", "banana"]

# Remove by value (first occurrence)
fruits.remove("banana")
print(fruits)  # ['apple', 'cherry', 'banana']

# Remove by index
del fruits[0]
print(fruits)  # ['cherry', 'banana']

# Remove and get the last item
last = fruits.pop()
print(last)    # banana
print(fruits)  # ['cherry']
```

#### Slicing (Getting Parts of a List)

``` python
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print(numbers[2:5])   # [2, 3, 4] - from index 2 to 4
print(numbers[:4])    # [0, 1, 2, 3] - first 4 items
print(numbers[6:])    # [6, 7, 8, 9] - from index 6 to end
print(numbers[::2])   # [0, 2, 4, 6, 8] - every 2nd item
```

#### Looping Through Lists

``` python
# Basic loop
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print("I love " + fruit)

# Loop with index
for i in range(len(fruits)):
    print(str(i) + ": " + fruits[i])
# Output:
# 0: apple
# 1: banana
# 2: cherry

# Loop with index AND value using enumerate
for index, fruit in enumerate(fruits):
    print(str(index) + ": " + fruit)
```

#### Useful List Operations

``` python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

# Check if item exists
print("apple" in fruits)  # True
print(5 in numbers)       # True

# Count occurrences
print(numbers.count(1))   # 2 (1 appears twice)

# Find index of item
print(numbers.index(4))   # 2 (4 is at index 2)

# Sort the list
numbers.sort()
print(numbers)  # [1, 1, 2, 3, 4, 5, 6, 9]

# Reverse the list
numbers.reverse()
print(numbers)  # [9, 6, 5, 4, 3, 2, 1, 1]

# Get sum, min, max
print(sum(numbers))  # 31
print(min(numbers))  # 1
print(max(numbers))  # 9
```

#### Combining Lists

``` python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

# Using +
combined = list1 + list2
print(combined)  # [1, 2, 3, 4, 5, 6]

# Using extend
list1.extend(list2)
print(list1)  # [1, 2, 3, 4, 5, 6]
```

#### List Comprehension (Advanced but Cool!)

A short way to create lists:

``` python
# Create a list of squares
squares = [x * x for x in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]

# Create a list of even numbers
evens = [x for x in range(1, 11) if x % 2 == 0]
print(evens)  # [2, 4, 6, 8, 10]
```

#### Practice Problems

1.  Create a list of 5 of your favorite foods and print it.
2.  Print the first and last item from your list.
3.  Add a new food to the end of the list.
4.  Remove one food from the list.
5.  Loop through the list and print each food with a number (1. pizza, 2. burger, etc.)
6.  Create a list of numbers 1-10 and print only the even ones.
7.  Create two lists and combine them into one.
8.  Sort a list of 5 names alphabetically.
9.  Find the sum, minimum, and maximum of a list of numbers.
10. Use list comprehension to create a list of the first 10 multiples of 3.

------------------------------------------------------------------------

## 6. Practice Environment for Renee

For Chromebook & MacBook: - Use **replit.com** (no installation
needed) - Or Mac: install Python + VS Code - Chromebook Linux terminal
optional

------------------------------------------------------------------------

## 7. Full Learning Path (Step-by-Step)

1.  Learn what CS is
2.  Understand searching
3.  Know files/folders and shell basics
4.  Learn Python basics
5.  Do mini projects
6.  Practice real-world problems
7.  Move to intermediate Python:
    -   dictionaries
    -   sets
    -   loops in detail
    -   more functions
8.  Build starter apps and scripts

------------------------------------------------------------------------

## 8. What Comes Next

Once the basics are strong: - File handling - Dictionaries - Tuples -
Error handling - Small programs

Later: - Web development (Flask) - Game dev (Turtle or Pygame) - Data
science basics

------------------------------------------------------------------------

## 9. Exercise Workbook (Additional Practice)

### A. Logic & Thinking

1.  Write in your own words what an algorithm is.
2.  Create steps to make a sandwich --- this is an algorithm!
3.  Describe a problem at home that a computer could help solve.
4.  Explain the difference between data and information.
5.  Sort a list of 10 numbers manually and compare with your code.

### B. Python Mini-Exercises

1.  Write a program to find the largest of three numbers.
2.  Reverse a string.
3.  Count how many vowels are in a word.
4.  Create a list of favorite movies and print them.
5.  Make a dictionary with 3 friends' names and ages.

------------------------------------------------------------------------

## 10. Project Ideas (Beginner Friendly)

### Project 1: **Guess the Number Game**

-   Computer chooses a number.
-   Player guesses.
-   Computer gives hints.

### Project 2: **Simple Calculator**

-   Add, subtract, multiply, divide.

### Project 3: **To-Do List Manager**

-   Add a task
-   Remove a task
-   Show tasks

### Project 4: **Flashcard Quiz App**

-   Store questions + answers
-   Randomly quiz the user

### Project 5: **Birthday Countdown**

-   Ask for a date
-   Calculate days left

------------------------------------------------------------------------

## 11. Day-by-Day Teaching Plan for Renee

### **Day 1 -- What is Computer Science?**

-   Read Chapter 1
-   Solve practice problems
-   Discuss real-life examples

### **Day 2 -- Searching & Algorithms**

-   Linear vs Binary
-   Illustrate using number lists
-   Solve 5 problems

### **Day 3 -- Computer Languages**

-   Interpreted vs Compiled
-   Try running Python on Replit

### **Day 4 -- Files, Folders & Shell**

-   Practice shell: ls, cd, mkdir
-   Create a mini folder project

### **Day 5 -- Python Basics: Variables & Control**

-   Introduce print(), input(), variables
-   Work through 5 exercises

### **Day 6 -- Loops**

-   for, while
-   Print patterns (stars, numbers)

### **Day 7 -- Lists**

-   List creation, indexing
-   Small tasks with lists

### **Day 8 -- Functions**

-   Why functions are needed
-   Create simple reusable ones

### **Day 9 -- Mini Project Day**

-   Choose: calculator, number guessing, flashcards
-   Build together

### **Day 10 -- Review & Practice**

-   Recap all topics
-   Do mixed exercises
-   Talk about next steps (files, dictionaries, web apps)

------------------------------------------------------------------------

**Happy Learning!**
