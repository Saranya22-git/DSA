Hey everybody!!!

# **TABLE OF CONTENTS**
- [**TABLE OF CONTENTS**](#table-of-contents)
- [**LOGICAL THINKING \& PROBLEM-SOLVING FOUNDATIONS**](#logical-thinking--problem-solving-foundations)
  - [**Understanding Problem-Solving**](#understanding-problem-solving)
    - [**What is Problem Solving?**](#what-is-problem-solving)
    - [**What is Logical Thinking?**](#what-is-logical-thinking)
    - [**What is Computational Thinking?**](#what-is-computational-thinking)
    - [**Breaking Complex Problems into Smaller Problems**](#breaking-complex-problems-into-smaller-problems)
    - [**Identifying Patterns**](#identifying-patterns)
    - [**Understanding problem statements**](#understanding-problem-statements)
    - [**Identifying inputs and expected outputs**](#identifying-inputs-and-expected-outputs)
    - [**Identifying constraints**](#identifying-constraints)
    - [**Identifying edge cases**](#identifying-edge-cases)

# **LOGICAL THINKING & PROBLEM-SOLVING FOUNDATIONS**

## **Understanding Problem-Solving**

### **What is Problem Solving?**

*Problem-solving means understanding a problem and finding a step-by-step solution to solve it.*

**Example:** *You want to make a cup of tea*

*You cannot make tea without following some steps*
1. *Take a vessel*
2. *Add water*
3. *Heat the water*
4. *Add tea powder*
5. *Add milk and sugar*
6. *Boil the mixture*
7. *Filter and serve*

*You followed a sequence of steps to acheive your expected result.That is problem-solving.*

**Programming Example:** *Find the sum of two numbers*

**Input:**
- *First number - 10*
- *Second number - 20*

**Expected Output:** *30*

- *Take two numbers*
- *Add the numbers*
- *Store the result*
- *Display the result*

```python
a = 10
b = 20

c = a + b
print(c)                # 30
```

*Problem-Solving in programming is the process of understanding a given problem, identifying its inputs and expected outputs, developing a logical step-by-step solution and implementing that solution using a programming language.*

---

### **What is Logical Thinking?**

*Logical thinking means using facts, information and reasoning to reach a correct conclusion step by step.*

*Imagine this situation*
- *You woke up late*
- *Your college bus leaves at 8:00 AM*
- *The current time is 7:50 AM*
- *It takes 20 minutes to reach the bus stop*

*Can you catch the bus?*

- *Current time 7:50 AM*
- *Bus departure time 8:00 AM*
- *Time available 10 minutes*
- *Tracel time 20 minutes*

*You cannot reach the bus stop before the bus leaves. We didn't guess. We used the given information and reasoning.*

---

**Programming example:** *Suppose you have three numbers and your task is to find the largest number*

```python
a = 10
b = 25
c = 15
```

- *Compare ```a``` and ```b```*
- *10 is smaller than 25*
- *Compare 25 and 15*
- *25 is greater than 15*
- *Therefore, the largest number is 25*

---

**Important logical thinking skills**

|Skill|	Meaning|
|-----|--------|
|Observation|	Carefully notice the given information|
|Reasoning|	Think about why something is true|
|Comparison|	Identify similarities and differences|
|Decision-making|	Choose an answer based on evidence|
|Conclusion|	Reach an answer using logical steps|

---

*Logical thinking is the ability to analyze information, identify relationships, and make decisions using facts and step-by-step reasoning rather than guessing.*

---

### **What is Computational Thinking?**

*Computational thinking means approaching a problem in an organised way so that we can develop a solution that a computer can execute.*

*It involves four important concepts*

- **Decomposition:** *Breaking a big problem into smaller problems*

  **Example:** *You want to build a student result calculator*

  *Instead of solving everything together divide it into*
  - *Get student marks*
  - *Calculate total marks*
  - *Calculate percentage*
  - *Determine pass or fail*
  - *Display the result*

  *This is decomposition*

- **Pattern Recognition:** *Identifying similarities or repeated patterns*

  **Example:**
  - *2,4,6,8,10*
  - *10,20,30,40,50*

  *Both sequences increase by adding a fixed number each time*

- **Abstraction:** *Focusing on important information and ignoring unnecessary details*

  **Example:** *You want to calculate a student's percentage*

  *You have these details*
  - *Student name*
  - *Student age*
  - *Student address*
  - *Marks in five subjects*
  - *Student phone number*

  *Only the marks in five subjects is enough. We can ignore the other details for this calculation.*

- **Algorithm Design:** *Creating step-by-step instructions to solve the problem*

  **Example:** *Find the sum of three numbers*

  - *Start*
  - *Take three numbers*
  - *Add the numbers*
  - *Store the result*
  - *Display the result*
  - *Stop*

  *This is an algorithm*

---

### **Breaking Complex Problems into Smaller Problems**

- *When a problem is too large or complicated, we divide it into smaller, simpler tasks.*
- *Instead of solving everything at once, we solve one small task at a time and combine the results.*
- *This is also called Decomposition.*

*Imagine you want to organise a birthday party*

*Instead of thinking about the entire party as one big task divide it*
- *Prepare the guest list*
- *Choose the location*
- *Arrange food and drinks*
- *Buy decorations*
- *Send invitations*
- *Organise the celebration*

*Each task is easier to manage individually*

---

**Programming example:** *Imagine you want to build a Student Result Management System*

*We can divide it into smaller tasks*

- **Task 1:** *Store students details*
- **Task 2:** *Collect subject marks*
- **Task 3:** *Calculate total and average*
- **Task 4:** *Generate result*

*Decomposition is the process of breaking a complex problem into smaller, manageable subproblems so that each part can be solved independently and combined to achieve the final solution.*

---

### **Identifying Patterns**

*A pattern is a sequence or arrangement that follows a particular rule or repeats in a predictable way.*

**Number pattern example**

*Consider ```2,4,6,8,10,?```*

- *2 → 4: Add 2*
- *4 → 6: Add 2*
- *6 → 8: Add 2*
- *8 → 10: Add 2*

*The rule is add 2. Therefore ```10+2=12```*

---

**Common patterns**

|Pattern|	Example|	Rule|
|-------|--------|------|
|Addition|	2, 4, 6, 8|	Add 2|
|Subtraction|	20, 15, 10, 5|	Subtract 5|
|Multiplication|	3, 6, 12, 24|	Multiply by 2|
|Division|	100, 50, 25|	Divide by 2|
|Repetition|	A, B, A, B	|Repeat A, B|

---

**Programming example:** *Suppose you have the list ```numbers = [2,4,6,8,10]```*

*You observe that every number increases by 2. Identifying this rule can help you solve problems involving sequences, arrays and loops.*

*Pattern recognition is the process of identifying repeated behaviours, similarities or reltionships in data or problems to understand their underlying rules and solve them efficiently.*

---

### **Understanding problem statements**

*A problem statement is a description of a task or problem that needs to be solved.*

**Example:** 

**Problem -** *Write a program to find the largest number in a list*

*What does this question ask?*
- *We are given a list of numbers*
- *We need to identify the largest value*
- *We must produce that largest value as the answer*

*Understanding a problem statement means carefully reading and analysing a problem to identify what needs to be done, what result is expected, and what conditions must be considered before writing code.*

---

### **Identifying inputs and expected outputs**

**Input:** *An input is the information or data given to a program so that it can perform a task*

**Output:** *An output is the result produced by a program after processing the input*

**Example:** *Add two numbers*

- *Input - 10 and 20*
- *Processing - Addition*
- *Output - 30*

*Input is the data provided to a program, while output is the result produced after processing the data.*

---

### **Identifying constraints**

*Constraints are the conditions or limitations given in a problem that we must follow while solving it.*

**Example:** *The person's age must be between 1 and 120*

```python
age = 25
```

- *Constraint: Age must be between 1 and 120*
- *If the input age is 150 it violates the constraint because 150 is outside the allowed range*

---

**Common types of constraints**

|Constraint|	Meaning|	Example|
|----------|---------|---------|
|Minimum value|	Smallest allowed value	|N >= 1|
|Maximum value|	Largest allowed value|	N <= 100|
|Range	|Allowed interval	|1 <= N <= 100|
|Array size|	Number of elements allowed	|1 <= len(arr) <= 1000|
|Data type|	Type of accepted input|	Integer only|
|Time limit|	Maximum execution time|	1 second|

---

*Constraints are the limitations or conditions specified in a problem statement. They define the allowed input values, input size and other restrictions that our solution must satisfy.*

**Example:** *Find the largest number in a list*

*Given ```numbers = [10,25,15,40,30]```*

*Constraints*
- *List must contain atleast 1 element*
- *List can contain at most 100 elements*
- *Every element must be an integer*
- *Each number must be between 1 and 1000*

---

### **Identifying edge cases**

*Edge cases are special or unusual inputs that may cause a program to behave differently or produce errors.*

**Example:** *Write a program to divide two numbers*

```python
a = 10
b = 2
```

**Output:** *5*

*Now consider*

```python
a = 10
b = 0
```

*We cannot divide a number by zero. This is an edge case that our program must handle.*

```python
if b == 0:
  print("Cannot divide by zero")
else:
  print(a/b)
```

---

**Common types of edge cases**

|Edge case|	Example|
|------------------|
|Zero value|	number = 0|
|Negative value|	number = -5|
|Empty list|	numbers = []|
|Single element|	numbers = [10]|
|Duplicate values|	[5, 5, 5]|
|Very large value|	number = 1000000000|
|Boundary values|	Minimum or maximum allowed input|

---

**Example:** *Find the largest number in a list ```numbers = [10,25,15,40]```*

- **Case 1: Empty list**

  ```python
  numbers = []
  ```

  *There is no number to find. Our program needs to handle this situation*

- **Cae 2: One element**

  ```python
  numbers = [10]
  ```

  *Expected output ```10```*

- **Case 3: Duplicate values**

  ```python
  numbers = [20,20,20]
  ```

  *Expected output is ```20```*

- **Case 4: Negative numbers**

  ```python
  numbers = [-10,-5,-20]
  ```

  *Expected output ```-5```*

---