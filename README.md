# CS351 - Setup and Environment Testing

**Due Date:** Sep 3

## Overview

Welcome to CS351: Programming Languages! This initial assignment ensures you have:

1. Working devcontainer environment with PLCC
2. Successfully run PLCC and evaluate a simple grammar
3. Basic understanding of PLCC workflow
4. Provided background information to help tailor the course

This assignment verifies your development environment works before we dive into complex language implementation projects.

---

## QUESTION 1: Environment Setup and First PLCC Grammar

Verify your devcontainer environment and create your first PLCC language.

**Setup Check:** Create a file called `setup-verification.md`:

# Setup Verification

## Environment Status

- **GitHub Classroom working:** ✅ (you're reading this!)
- **DevContainer loaded:** ✅ Yes / ❌ No
- **Java available:** ✅ Yes / ❌ No
- **PLCC available:** ✅ Yes / ❌ No

## Version Information

```
[Run: java -version]
```

```
[Run: plccmk -h | head -3]
```

**Troubleshooting:** Make sure you're using VS Code with Dev Containers extension and Docker is running.

**First Grammar:** Now create your first PLCC language! In the `q1/` directory, create a `grammar` file:

```
# Lexical specification
skip WS '\s+'
token HELLO 'hello'
token WORLD 'world'

# Syntactic specification
<program> ::= <greeting>
<greeting> ::= HELLO WORLD
```

**Test your grammar:**

```bash
# Navigate to q1 directory
cd q1

# Compile the grammar
plccmk -c grammar

# Test the scanner
scan < input

# Test the parser
parse < input
```

**Document results:** Add to your `setup-verification.md`:

## First Grammar Results

### Scanner Output

```
[paste scan output here]
 1: !ERROR("1")
   1: !ERROR(":")
   1: !ERROR("H")
   1: !ERROR("E")
   1: !ERROR("L")
   1: !ERROR("L")
   1: !ERROR("O")
   1: !ERROR("'")
   1: HELLO 'hello'
   1: !ERROR("'")
   2: !ERROR("1")
   2: !ERROR(":")
   2: !ERROR("W")
   2: !ERROR("O")
   2: !ERROR("R")
   2: !ERROR("L")
   2: !ERROR("D")
   2: !ERROR("'")
   2: WORLD 'world'
   2: !ERROR("'")
```

### Parser Output

```
--> %%% Parse error: expected token HELLO, got !ERROR("1")
[paste parse output here]

```

### Test Questions

1. What tokens did the scanner identify?
It identified what was in input and if was the correct grammar to what was in the grammar file 
2. Did the parser accept "hello world"?
Yes it did 
3. What happens with "world hello"? Try: `echo "world hello" | parse`

**Answers:**
It will give you an error because the grammar sets it to hello world must be grammar correct.
when trying the 'echo world hello' you will get an error -> %%% Parse error: expected token HELLO, got !ERROR("`"


> **Development Tip:** This is the basic PLCC workflow you'll use all semester:
>
> 1. Write/modify grammar file
> 2. Compile with `plccmk -c grammar`
> 3. Test with `scan` and `parse` commands
> 4. Iterate until working correctly

---

## QUESTION 2: PLCC Understanding

Based on your experience with Question 1, answer these questions in a file called `q2/understanding.md`:

# PLCC Understanding

## Question 2.1

What is the difference between the lexical specification and syntactic specification sections in a PLCC grammar?

**Answer:** [your answer here]

## Question 2.2

What does the `skip WS '\s+'` line do, and why is it important?

**Answer:** [your answer here]

## Question 2.3

In the grammar rule `<greeting> ::= HELLO WORLD`, what do the angle brackets `< >` represent versus the all-caps tokens?

**Answer:** [your answer here]

## Question 2.4

What would happen if you removed the `skip WS '\s+'` line and tried to parse "hello world" (with a space)?

**Answer:** [your answer here]

## Question 2.5

Based on what you've seen, what do you think the `plccmk`, `scan`, and `parse` commands do?

**Answer:** [your answer here]
---

## QUESTION 3: Course Background and Expectations

To help tailor the course content and pace, please create a file called `background.md` with the following information:

## Course Expectations

### Question 3.1: Learning Goals

What do you hope to learn in this programming languages course?
**Answer:** [your answer]

### Question 3.2: Concerns

Are there any particular topics or concepts you're worried about or find challenging?
**Answer:** [your answer]

### Question 3.3: Programming Language Interest

Are there specific programming languages or language features you're curious about?
**Answer:** [your answer]

---

## Submission Requirements

Ensure your repository contains the following files:

```
.
├── setup-verification.md
├── background.md
├── q1/
│   └── grammar
└── q2/
    └── understanding.md
```

**To Submit:**

1. Commit all files to your repository
2. Push to GitHub (the `main` branch)
3. Verify all files are visible on GitHub.com
4. No additional submission required - we'll grade from your GitHub repository

**Grading Criteria:**

- **Submission (33.3%):** Work made available to instructoras required by submission guidelines. Software artifacts are located and named as specified in the assignment.
- **Completeness (33.3%):** All problems are attempted. Incomplete problems are also incorrect.
- **Correctness (33.3%):** Work demonstrates a clear understanding of the material.

**Due Date:** Sep 3 by 11:59 PM

**Late Policy:** 10% per day, maximum 5 days late

---

## Getting Help

- **Office Hours:** Wednesday 12:30-1:30 PM (Herman 207), Tuesday 12:30-1:30 PM (Herman 207)
- **Discord:** Course Discord server for peer discussion
- **Syllabot:** AI assistant available 24/7 in your devcontainer
- **Email:** declan.gray-mullen@wne.edu for private questions

---

_Course content developed by Declan Gray-Mullen for WNEU with Claude_
