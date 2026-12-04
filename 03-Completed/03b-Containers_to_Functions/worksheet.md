# 📝 Worksheet: 03b - Containers → Functions

Do this worksheet **on paper, without a computer**. The point is to practice being the computer. Each section ends with an **🤖 Explain It** prompt: write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: Trace a Loop

Fill in the table for this code:

```python
temps = [31, 45, 28, 52]
total = 0
count = 0
for t in temps:
    total += t
    if t <= 32:
        count += 1
```

| pass | `t` | `total` | `count` |
|------|-----|---------|---------|
| start | —  | 0       | 0       |
| 1     | 31 | 31      |  1      |
| 2     |45  | 76      |   1     |
| 3     |28  |  104    |    2    |
| 4     | 52 | 156     |     2   |

Which **two** patterns are mixed together in this loop?  
`Answer:` ___count and accumulate_____

> 🤖 **Explain It:** Explain the difference between Accumulate, Count, and Filter as if you were talking to someone who has never programmed.

Accumulate is totaling a group together
Count is simply counting individual numbers
Filter is creating a new list with select numbers

---

## 🧠 Section 2: Pick Your Weapon

| Scenario | Container | Why? |
|----------|-----------|------|
| Daily step counts for a month | list | one number for every day, no necessary order |
| A playing card (rank, suit) | tuple | pairs that aren't going to / need to change |
| Username → password hash | dictionary | key value pair, that password could change |
| Every distinct IP address in a log file | set | remove duplicates|
| Your class schedule, in order | dictionary | key value pair for class to time|

> 🤖 **Explain It:** Pick the scenario you were *least* sure about and argue for a different container than the one you chose.

Class schedule could be a list as well, just class times in order.
---

## 🧠 Section 3: Take It Apart

```python
course = {
    "title": "CMPS 3603",
    "students": [
        {"name": "Ana", "scores": [88, 92]},
        {"name": "Ben", "scores": [75, 81]}
    ]
}
```

Write the value after **each** step:

1. `course["students"]` → _______{"name": "Ana", "scores": [88, 92]},{"name": "Ben", "scores": [75, 81]}]_____
2. `course["students"][1]` → _____{"name": "Ben", "scores": [75, 81]}_____
3. `course["students"][1]["scores"]` → _______[75, 81]_________
4. `course["students"][1]["scores"][0]` → ________75_________

Write the expression that gets Ana's second score:  
`Answer:` ______students[0]['scores'][1]_____

---

## 🧠 Section 4: Functions

1. What prints?

```python
def f(x):
    return x + 1

print(f(f(f(0))))
```

   `Answer:` _____3________

2. What prints? Explain why.

```python
def shout(word):
    print(word.upper())

x = shout("hi")
print(x)
```

   `Answer:` ____'HI', 'hi', because the definition prints() but does not return anything_______

3. Circle the **parameters** and underline the **arguments**:

```python
def greet(name, greeting): #parameters
    return greeting + ", " + name

greet("Ada", "Hello") #arguments
```

> 🤖 **Explain It:** In your own words, explain `print()` vs. `return`. Then explain why getting it wrong breaks a pipeline.

print() displays information, 'return' sends data back from a function so it can be captured. Getting it wrong may result in losing data inside functions that was supposed to be returned, breaking the next function.

---

## 🧠 Section 5: Contracts and Tests

Write a contract for a function `longest_word(words)`:

```text
IN: string
OUT: string
DOES: Returns the longest word in a string of words.
```

Write one test of each kind:

- Normal: ____longest_word(["dog", "cat", "snake"])_____
- Boundary: _____longest_word(["dog"])______
- Weird: _____longest_word(["dog", "cat", "snake"])______

---

## 🧠 Section 6: Draw the Pipeline

> "Given a list of prices, drop any that are `0` or less, add 8.25% tax to each, then find the total."

1. Name each function you'd need.
2. For each one, write what goes **in** and what comes **out** (shape, not just "data").
3. Draw the pipeline with arrows, labeling each arrow with the data's shape.

1. filter_prices(prices), add_tax(prices), calculate_total(prices)
2. In: list Out: list,   In: list Out: list, In: list Out: float
3. list -- filter_prices(data) -- add_tax(data) -- calculate_total(prices)

> 🤖 **Explain It:** Why is a pipeline of small functions easier to fix than one big block of code?

Because you only have to fix a bug in one spot rather than in multiple spots.
