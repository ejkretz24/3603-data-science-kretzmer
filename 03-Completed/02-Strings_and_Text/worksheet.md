# 📝 Worksheet: 03 - Strings and Text

Use this worksheet to reinforce your understanding of strings — creating them, slicing them, cleaning them up, and formatting them. Each section ends with an **🤖 Explain It** prompt — write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: String Basics

1. Why doesn't Python care whether you use `'...'` or `"..."`?  
   `Answer:` ____It treats them both the same.______

2. What's the output of this code?

```python
word = 'science'
print(word[0:3])
```

   `Answer:` ____['s', 'c', 'i']________

3. Rewrite this string so it could be written with single quotes on the outside instead of double:

```python
message = "She said \"don't stop\""
```

   `Answer:` ___message = 'She said "don\'t stop"'______

---

### ✏️ Task: Slicing Practice

```python
# Given: course = "Programming for Data Science"
# Print just the word "Data" using slicing.
# Print the string reversed.
```

print(course[16:20])

print(course[::-1])

### ✏️ Task: Multi-Line String

```python
# Write a triple-quoted string containing a 3-line "About Me" bio.
# Print it.
```

about_me = """My name is Eric.
I enjoy hockey and soccer.
Soon I will finish my bachelors."""

print(about_me)

### 🤖 Explain It

In your own words: why are strings immutable, and what do you actually have to do if you want a "modified" version of a string?

Strings are immutable so they are not easily changed. To "modify" a string you have to create a new one.

---

## 🔁 Section 2: String Methods

4. What's the difference between `.strip()` and `.replace(' ', '')`?  
   `Answer:` __.strip() removes the whitespace at either end, and .replace(' ', '') will remove any spaces._____

5. What will this print?

```python
name = "  ADA lovelace  "
print(name.strip().title())
```

   `Answer:` ___'Ada Lovelace'_____

6. If `words = "red,green,blue".split(',')`, what is `words`, and what type is it?  
   `Answer:` ____words is a list of strings____

---

### ✏️ Task: Clean and Validate

```python
# Given: raw_input = "  YES  "
# Clean it up (strip + lowercase) and check if it equals "yes".
# Print True or False.
```

clean = raw_input.strip().lower()
print(clean == 'yes')

### ✏️ Task: Build a Sentence

```python
# Given: words = ['data', 'science', 'is', 'fun']
# Use .join() to turn this into the sentence "data science is fun".
# Then use .replace() to change "fun" to "powerful" in the result.
```

sentence = ' '.join(words)

new_sentence = sentence.replace('fun', 'powerful')

print(new_sentence)

### 🤖 Explain It

In your own words: what's the difference between a method like `.upper()` that returns a new string, versus a list method like `.append()` that changes the list in place? Why do strings only work the first way?

.upper() returns a new string to be captured since strings are immutable, and .append() adds on to the end of a list since they are not immutable.

---

## 🎯 Section 3: Formatted Strings

7. What does the format spec `:.2f` do?  
   `Answer:` ___rounds to the second decimal place____

8. What will this print?

```python
item = "eraser"
qty = 5
print(f"You bought {qty} {item}(s)")
```

   `Answer:` ____'You bought 5 eraser(s)'____

9. Why might you use an f-string instead of `+` to build a string out of variables?  
   `Answer:` ___f-string is much easier to read and understand, you can place the variables right in____

---

### ✏️ Task: Formatted Receipt

```python
# Given: item = "Backpack", price = 45.999, qty = 2
# Print a line like: "2x Backpack @ $46.00 = $92.00"
# (Notice price needs rounding — that's what :.2f is for.)
```

print(f'{qty} x {item} @ ${price} = ${price * qty}')


### ✏️ Task: Aligned Table

```python
# Given: names = ["Ana", "Bartholomew", "Cy"]
# Print each name right-aligned in a 15-character field, one per line,
# so they all line up on the right edge.
```
for name in names:
    print(f"{name:>15}")

### 🤖 Explain It

In your own words: what's the practical difference between `f'{price}'` and `f'{price:.2f}'` when `price = 19.999999`? When would the difference actually matter in real code?

f{price:.2f} will round the price to the second decimal place (19.99). The difference matters when comparing values.

---

## 🚀 Section 4: Going Further (Optional)

These pair with the "🔥 Challenge" sections in the notebooks — skip if you haven't gotten there yet.

### ✏️ Task: Raw String

```python
# Write the Windows path C:\Users\you\Desktop\notes.txt as a raw string.
# Print it, and explain in a comment why the plain (non-raw) version would be risky.
```

### ✏️ Task: Debug Format Spec

```python
# Given: width = 10, height = 4
# Use the f'{expr=}' debug spec to print both "width" and "width * height"
# with their values, without writing separate print() calls for each.
```

---

## 🧾 Submit Checklist

- [ ] I created strings with single quotes, double quotes, and triple quotes.
- [ ] I indexed and sliced a string.
- [ ] I used at least three different string methods (`.strip()`, `.split()`, `.join()`, `.replace()`, etc.).
- [ ] I built an f-string with more than one embedded expression.
- [ ] I used a format spec to control decimal places or alignment.
- [ ] I completed the "Explain It" prompts in my own words.
