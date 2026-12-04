# 📝 Worksheet: 06 - Foundations

Use this worksheet to reinforce the Jupyter/IPython tooling skills from this module. There's one section per notebook, in order. Each section ends with an **🤖 Explain It** prompt. Write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧙 Section 1: Magic Commands (01)

1. What magic command lists every variable currently in memory, along with its type?  
   `Answer:` ____%whos________

2. What's the difference between a line magic (`%pwd`), a cell magic (`%%writefile`), and a shell command (`!ls`)?  
   `Answer:` ___line magic goes to a single line, cell magic goes to a whole cell, and shell command goes to the systems shell_______

3. Why does `%cd ..  # go up` fail, and how do you fix it?  
   `Answer:` __it is passed as one of the srguments, place the comment above or below the line of code____

---

### ✏️ Task: Write, Run, and Reload

```python
# Use %%writefile to create tools.py containing a function shout(text)
# that returns text in uppercase with "!" on the end.
# Turn on %load_ext autoreload and %autoreload 2, then import tools and call shout().
# Rewrite tools.py so shout() adds "!!!" instead, and call it again WITHOUT restarting.


%%writefile tools.py

def shout(text):
    return text.upper() + "!"

%load_ext autoreload
%autoreload 2

import tools

print(tools.shout("hello"))

%%writefile tools.py

def shout(text):
    return text.upper() + "!!!"

print(tools.shout("hello"))
```

### 🤖 Explain It

In your own words: why can `!pip install` "succeed" while `import` still fails with `ModuleNotFoundError`? Why does `%pip` avoid the problem?

Because it might point to a different python installation, while %pip goes with the associated notebook kernel.

---

## ⚡ Section 2: Jupyter Workflow (02)

4. What are the two Jupyter cell modes, and what key switches to each?  
   `Answer:` ___edit and command, enter goes into edit and esc goes into command____

5. What do the numbers in `[3]`, `[4]`, `[12]` next to code cells tell you, and what *don't* they tell you?  
   `Answer:` ___they tell you the order they were ran in, but they do not tell you the order they are in the notebook.____

6. A cell's code ends with three expressions on three lines. How many of their values are displayed?  
   `Answer:` ____the last one____

---

### ✏️ Task: Shortcut Drill

```
Using only the keyboard (no mouse):
- Insert 2 new cells below this one.
- Turn one into a Markdown cell and the other into a Code cell.
- Move the Code cell above the Markdown cell.
- Delete the Markdown cell, then undo the deletion.
- Run the Code cell.
```

### ✏️ Task: Break It, Then Fix It

```python
# In three separate cells, IN THIS ORDER, type:
#   print(area)
#   width, height = 4, 5
#   area = width * height
# Get it to work by running cells out of order. Then Restart & Run All,
# watch it fail, and fix the ORDER so it runs top to bottom.
```

### 🤖 Explain It

In your own words, using the "recipe and kitchen" idea: why can a notebook look correct on your screen and still fail for your grader?

All the ingredients can be in the notebook, but they need to be in the right order. If they are not in the right oredr, they can fail for the grader when they run all.

---

## 📚 Section 3: Getting Help (03)

7. What's the difference between `help(len)` and `len?`? Which one also works in a plain `.py` script?  
   `Answer:` ___both siplay information about the function, but 'len'? will only work in jupyter.___

8. In the signature `round(number, ndigits=None)`, which argument is required and which is optional? What's the optional one's default?  
   `Answer:` ____number is required, ndigits is not, the default in None_____

9. Name the error type for each: `'5' + 5`, `int('hello')`, `[1, 2][5]`, `{'a': 1}['b']`.  
   `Answer:` ___typeError, typeError, indexError, KeyError_____

---

### ✏️ Task: Investigate Without Searching

```python
# Using only ?, Tab/IntelliSense, dir(), and help() (no web searching):
# 1. Find a string method that checks whether a string contains only digits.
# 2. Use a wildcard search (np.*sum*?) to list NumPy functions with "sum" in the name.
# 3. Find out whether np.random.randint's upper limit is included. Prove it with code.
```

### 🤖 Explain It

In your own words: when would you reach for `?` versus `??` versus `help()` versus `dir()` versus the official docs? Is there a natural order you'd try them in?

'?' is more broad and gives the parameters, '??' is more specific and gives the source code, help() when in python, and dir() to see all the methods for a object.

---

## 📝 Section 4: Markdown (04)

10. What's the difference between `*italic*` and `**bold**` in Markdown?  
    `Answer:` ___italic is single * and bold is double **.__

11. Write the Markdown for a 2-item bulleted list where the second item has its own sub-bullet.  
    `Answer:` _______________________

    - item1
        - item 2

12. How do you show a literal price like `$5` in Markdown without it turning into math?  
    `Answer:` ____\$5_______

---

### ✏️ Task: Mini Report

```markdown
# Write a Markdown cell with:
# - a level-2 heading
# - a short paragraph with a line break in the middle
# - a 3-item list
# - one inline LaTeX expression (try the mean, \bar{x})
# - a small table with a right-aligned number column
```

## Heading

This is my markdown cell showcasing how to use markdown. It must be a couple sentence long in order to hit a short paragraph. Jupyter notebook is a fantastic too that I have enjoyed learning. <br>
I cannot wait to learn more and keep growing my profile.

- Item1
- Item2
- Item3

$\bar{x}$

| Student | Score |
|:--------|------:|
| Dan     | 70    |
| John    | 80    |
| Mike    | 85    |


### 🤖 Explain It

In your own words: what's lost if you write an entire notebook as code + comments only, with no Markdown cells at all? When would *generating* Markdown from code (`display(Markdown(...))`) be better than typing it?

You would lose the ability to easily read and understand the notebook and the corresponding code. 
When the values that are displayed may be changing.

---

## 📂 Section 5: Files and Paths (05)

13. What does the `with` keyword do when you open a file, and why is it preferred over a plain `open()`/`.close()` pair?  
    `Answer:` ____automatically closes the file, with open()/.close(), if you forget to close it will stay open.____

14. What's the difference between modes `'w'`, `'a'`, and `'x'`?  
    `Answer:` __'w' clears the file and allows you to write to it, 'a' allows you to append the file, and x creates a new file but errors if it is already created.____

15. For `Path('reports') / 'final.pdf'`, what are the `.name`, `.stem`, `.suffix`, and `.parent`?  
    `Answer:` ___'final.pdf', 'final', '.pdf', Path('reports')_____

---

### ✏️ Task: Build, Save, Reload

```python
# Create a dictionary describing yourself (name, major, hobbies as a list).
# Save it to a JSON file with indent=2 (use pathlib to build the path).
# Read it back into a NEW variable and confirm it matches the original with ==.
# Then add a tuple to the dictionary and repeat. Does it still match? Why not?


OUT = Path('06-OutputFiles')
OUT.mkdir(exist_ok=True)


student = {"name": "Eric","major": "Computer Science", "hobbies": ["Video Games", "Hockey", "Soccer"]}

path = OUT / 'student.json'

with open(path, "w") as f:
    json.dump(student, f, indent=2)

with open(path, "r") as f:
    student_copy = json.load(f)

# Check matching
print(student == student_copy)

student["grades"] = (90, 85, 95)

#Reading out
with open(path, "w") as f:
    json.dump(student, f, indent=2)

# Reading in
with open(path, "r") as f:
    student_copy = json.load(f)

# They will not match because json does not support tuples, so whe it was read back in it will be a list.
print(student == student_copy)
```

### ✏️ Task: Find Files

```python
# Write three small .txt files into a folder using a loop.
# Use glob('*.txt') to find them WITHOUT typing their names, and print each
# file's name and size in bytes.


OUT = Path('OutputFiles')
OUT.mkdir(exist_ok=True)

for i in range(1, 4):
    (OUT / f'file{i}.txt').write_text(f'This is file {i}.', encoding='utf-8')

for file in OUT.glob('*.txt'):
    print(f'{file.name}: {len(file)} rows')

```

### 🤖 Explain It

In your own words: why does `csv.reader` give you `'90'` instead of `90`, and why does splitting a CSV line on `','` break on a value like `"Smith, John"`?

Because csv only stores text, it does not store integers. Because "John, Smith" has quotes around it keeping them together.

---

## 📊 Section 6: Data Input and Output (06)

16. Name three things `.info()` tells you about a DataFrame that `.head()` doesn't.  
    `Answer:` __number of non-null values, data types, and memory usage, .head() only displays first 5 rows of data_________

17. What does `index=False` do in `df.to_csv(...)`, and what happens if you forget it?  
    `Answer:` ___Prevents the index from being writtin the csv file, it will write it as a column._____

18. When would you use `pd.json_normalize()` instead of `pd.read_json()`?  
    `Answer:` ___when you want to flatten the data.____

---

### ✏️ Task: CSV Round Trip

```python
# Create a small DataFrame from a dictionary of lists (use pd.DataFrame(your_dict)).
# Save it to a CSV, then read that CSV back into a new DataFrame.
# Use .equals() to confirm the reloaded DataFrame matches the original.

OUT = Path('OutputFiles')
OUT.mkdir(exist_ok=True)

df = pd.DataFrame(your_dict)

# Read out
df.to_csv(OUT / 'your_dict.csv', index=False)

# Read in
df_copy = pd.read_csv(OUT / 'your_dict.csv')

#Match
df.equals(df_copy)
```

### ✏️ Task: Convert Between Formats

```python
# Take the same DataFrame and save it as JSON (orient='records') and as Excel.
# Read the Excel file back and convert it to a CSV.
# Print the raw text of the JSON and CSV files and compare them.

OUT = Path('OutputFiles')
OUT.mkdir(exist_ok=True)

df = pd.DataFrame('your_dict')

# Save as JSON
df.to_json(OUT / 'your_dict.json', orient='records', indent=2)

# Save as Excel
df.to_excel(OUT / 'your_dict.xlsx', index=False)

# Read Excel back 
df_excel = pd.read_excel(OUT / 'your_dict.xlsx')

# Excel to CSV
df_excel.to_csv(OUT / 'your_dict_from_excel.csv', index=False)


print((OUT / 'your_dict.json').read_text(encoding='utf-8'))

print((OUT / 'your_dict_from_excel.csv').read_text(encoding='utf-8'))
```

### 🤖 Explain It

In your own words: what information can get lost or changed when converting Excel → CSV, or CSV → DataFrame? Give two examples.

When going from excel to csv, alot can be lost as excel has a lot more variability with its data; formulas, colors, fonts, sizing etc. That csv does not support. Csv only holds text so any numerical values could be miss converted.

---

## 📈 Section 7: Plotting with NumPy (07)

19. What's the difference between `[1, 2, 3] * 2` and `np.array([1, 2, 3]) * 2`?  
    `Answer:` ___First one would repeat the list, second one would multiply all values in the list by 2.___

20. What does `plt.legend()` require in order to show meaningful labels (hint: think about the `plot()` calls before it)?  
    `Answer:` ___It requires a label parameter somewher before it, otherwise there will be nothing to put ont he legend.____

21. Which chart would you use for: comparing categories, change over time, a relationship between two numbers, and the distribution of one number?  
    `Answer:` ___bar graph, line graph, scattergraph, and histograph._______

---

### ✏️ Task: Compare Three Categories

```python
# Given: subjects = ["Math", "Science", "History"]
#        hours_studied = [5, 8, 3]
# Build a bar plot with a title and axis labels (with units).
# Save it to a PNG file, then display it.


plt.bar(subjects, hours_studied, color='cornflowerblue')

plt.title('Hours Studied')
plt.xlabel('Class')
plt.ylabel('Hours Studied')

plt.savefig(OUT / 'studying.png')
plt.show()
```

### ✏️ Task: Distribution
```python
# Generate 200 test scores with np.random.normal(75, 10, size=200).
# Plot a histogram and mark the mean with a vertical dashed line and a legend.
# Then show the same data as a box plot side by side, using subplots.

scores = np.random.normal(75, 10, size=200)
mean = scores.mean()

fig, axes = plt.subplots(1, 2, figsize=(10, 4))

axes[0].hist(scores, bins=12, color='steelblue', edgecolor='white')
axes[0].axvline(mean, color='red', linestyle='--', label=f'Mean = {mean:.1f}')
axes[0].set_title('Test Scores')
axes[0].set_xlabel('Test Score')
axes[0].set_ylabel('Frequency')
axes[0].legend()

axes[1].boxplot(scores)
axes[1].set_title('Test Scores')
axes[1].set_ylabel('Test Score')

plt.show()
```

### 🤖 Explain It

In your own words: why does a line plot make sense for `sin(x)` or monthly revenue but not for the categories `"Math"`, `"Science"`, `"History"`? What's different about the two kinds of data?

sin(x) and monthly revenue both show changes over time. While categories are better for direct comparisons betwen them.

---

## ⏱️ Section 8: Timing and Performance (08)

22. What's the difference between `%time`, `%timeit`, `%%time`, and `%%timeit`?  
    `Answer:` __times a single line once, times single line mutliple times and dispenses average, times entire cell once, and times cell over multiple runs dispensing average.______

23. Name two things that make a timing comparison **unfair**.  
    `Answer:` ____starting data not formulated at the same times, and ensuring mulitple timings for comparison.____

24. What does `%prun` tell you that `%timeit` doesn't?  
    `Answer:` ____tells you what functions are taking what time.______

---

### ✏️ Task: Timing Comparison

```python
# Build a list of the first 500,000 integers, and a NumPy array of the same.
# Use %timeit -o to compare squaring the list with a comprehension
# vs. squaring the array (numbers ** 2).
# Confirm both give the same values, then print how many times faster NumPy is.

nums = list(range(500_000))
nums_np = np.array(numbers)


timel = %timeit -o [x**2 for x in numbers]

timen = %timeit -o numbers_np ** 2

resultl = [x**2 for x in numbers]
resultn = numbers_np ** 2

if np.array_equal(resultl, resultn):
    print("Data matches")
else:
    print("Data does not match")

faster = timel.average / timen.average
print(f"NumPy is {speedup:.2f} times faster than list.")
```

### ✏️ Task: Find the Repeated Work

```python
# This function is slow. Time it, find the repeated work, fix it, and time it again:
def above_average(values):
    return [v for v in values if v > sum(values) / len(values)] #timed at 84819724

    def above_average(values):
        avg = sum(values) / len(values) #timed at 2521
        return [v for v in values if v > avg] #timed at 35572

```

### 🤖 Explain It

In your own words: why does `%timeit` run your code many times instead of just once like `%time`? And why should you "measure first" instead of rewriting code that just *looks* slow?

To get the average time instead of just a snapshot after just one pass through. Other things could effect the times of functions, even backround processes on the computer. Because the re-write that you do just based upon 'looking' may not actually help speed up the code at all. 

---

## 🧾 Submit Checklist

- [ ] I used at least 3 different magic commands, including one cell magic and one `!` shell command.
- [ ] I fixed a notebook that only worked when run out of order, and I can explain why it failed.
- [ ] I ran **Restart & Run All** on my notebooks before submitting.
- [ ] I used `?`, `help()`, or `dir()` to look something up instead of guessing.
- [ ] I wrote a Markdown cell with a heading, a list, a table, and LaTeX math.
- [ ] I wrote and read back a text file, a JSON file, and a CSV file using `pathlib` paths.
- [ ] I loaded data with Pandas and converted it between at least two formats.
- [ ] I built at least one plot with a title, axis labels, and (if applicable) a legend, and saved it to a file.
- [ ] I timed two approaches fairly with `%timeit`.
- [ ] I uploaded each notebook's `NN-OutputFiles` folder along with the notebook.
- [ ] I completed the "Explain It" prompts in my own words.
