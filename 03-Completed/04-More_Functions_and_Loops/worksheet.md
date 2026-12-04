# 📝 Worksheet: 04 - More Functions & Loops

Do this worksheet **on paper, without a computer**. Each section ends with an **🤖 Explain It** prompt: write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: Defaults and Keywords

```python
def price(amount, tax=0.0825, discount=0):
    return round(amount * (1 + tax) - discount, 2)
```

What does each call return?

1. `price(100)` → ________108.25______
2. `price(100, discount=10)` → ________98.25_______
3. `price(100, 0)` → ______100.00________
4. `price(discount=5, amount=20)` → ______16.65________

> 🤖 **Explain It:** Why are keyword arguments easier to read than positional ones in a call like `price(100, 0, 10)`?

Because they directly tell you what the value is going to, making it much more understandable.

---

## 🧠 Section 2: Scope

What prints? Explain why.

```python
count = 0

def add_one(count):
    count = count + 1
    return count

result = add_one(count)
print(count, result)
```


`Answer:` ______0, 1, because the 'count' inside the function only existed inside, it did not change the global.______________________

> 🤖 **Explain It:** Describe the "room with two doors" model of a function in your own words.

First door is the input door, what comes through. Then the room is the belly of the function where the processes happen, and the second door is what exits.

---

## 🧠 Section 3: Trace a While Loop

```python
balance = 100
years = 0
while balance < 150:
    balance = balance + 20
    years += 1
```

| pass | `balance` at the start | `balance < 150`? | `balance` after | `years` after |
|------|------------------------|------------------|-----------------|---------------|
| 1    |        100             |      yes         |          120    |         1     |
| 2    |        120             |           yes    |           140   |       2       |
| 3    |         140            |       yes        |         160     |        3      |
| 4    |         160            |        no        |       160       |       3       |

Final `years`: _______3____  Final `balance`: ___160______

What single change would make this an **infinite** loop?  
`Answer:` ____balance = balance_____

---

## 🧠 Section 4: `for` or `while`?

| Task | `for` or `while`? | Why? |
|------|-------------------|------|
| Print each line of a file | for | known set number of lines|
| Keep asking for a password until it's correct |while | unknown number of trys until correct |
| Find the average of a list of prices |for | known number of prices|
| Double a number until it's over one million |while |flagged stopping point, unknown number to get there |

---

## 🧠 Section 5: Files

Given the file `pets.txt`:

```text
name,species
Rex,dog

# rescued in May
Tom,cat
```

1. How many times does `for line in f:` run? ____5______
2. Which lines should your code skip, and how would you detect each one?  
   `Answer:` ___the blank line and one starting with a #. if line.strip().startswith('#')_____
3. Write the list of dictionaries a `read_pets` function should return:  
   `Answer:` _____[{'name': 'Rex', 'species': 'dog'},{'name': 'Tom', 'species': 'cat'}]____

> 🤖 **Explain It:** When is `try` / `except` a good idea, and when does it just hide bugs?

When you are opening a file that cannot be found or does not exist. It can hide bugs if the boundaries are too broad.