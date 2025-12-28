This page documents **recurring patterns observed across multiple cohorts** in JavaScript Fundamentals.
These are not isolated errors, but predictable challenges that emerge as students learn to think programmatically.

The course design, labs, and assessments are intentionally structured to **surface, address, and correct** these mistakes early.

---

## 1. Confusing Syntax with Logic

### What Students Do

* Focus on making code “run” rather than understanding *why* it runs
* Memorize syntax without understanding execution flow
* Change code randomly until errors disappear

### Why It Happens

Beginners often assume programming is about learning rules, not reasoning.

### Instructional Response

* Early labs require students to **trace code manually**
* Students must explain logic in plain language before coding
* Partial marks reward correct reasoning even when syntax is imperfect

---

## 2. Weak Mental Model of Program Flow

### What Students Do

* Struggle to predict what code will output
* Misunderstand loop execution order
* Misplace `break`, `continue`, or return statements

### Why It Happens

Students read code line-by-line instead of understanding execution paths.

### Instructional Response

* Visual walkthroughs of control flow
* Small loop-focused labs before integrative problems
* Debugging exercises where predicting output is required

---

## 3. Scope Confusion

### What Students Do

* Declare variables in the wrong scope
* Expect variables to exist outside their block
* Confuse global and local variables

### Why It Happens

Scope is invisible and abstract, especially to beginners.

### Instructional Response

* Scope is introduced gradually, not all at once
* Labs intentionally create scope-related bugs
* Students must identify *where* variables live, not just *what* they store

---

## 4. Over-Reliance on Trial and Error

### What Students Do

* Modify code repeatedly without a plan
* Refresh or rerun without understanding changes
* Avoid debugging tools

### Why It Happens

Students fear breaking code and lack structured debugging strategies.

### Instructional Response

* Debugging is taught explicitly as a skill
* Students are required to describe their debugging steps
* Random guessing is discouraged through rubric criteria

---

## 5. Misunderstanding Arrays and Iteration

### What Students Do

* Confuse array index with array value
* Hard-code values instead of iterating
* Use loops without understanding bounds

### Why It Happens

Arrays combine multiple abstract ideas: storage, indexing, and repetition.

### Instructional Response

* Arrays are delayed until loops are understood
* Labs isolate array traversal before combining concepts
* Off-by-one errors are discussed openly and normalized

---

## 6. Function Misuse and Overcomplication

### What Students Do

* Write functions that do too much
* Ignore return values
* Duplicate logic instead of reusing functions

### Why It Happens

Students see functions as syntax requirements, not design tools.

### Instructional Response

* Functions are framed as *problem decomposition tools*
* Early function labs are intentionally small and focused
* Naming and single-responsibility are emphasized

---

## 7. Asynchronous Programming Confusion

### What Students Do

* Expect asynchronous code to behave synchronously
* Misuse `async` and `await`
* Assume data is available immediately

### Why It Happens

Asynchronous execution contradicts students’ earlier mental models.

### Instructional Response

* Asynchronous topics are delayed until execution flow is mastered
* Visual timelines are used to explain execution order
* Labs contrast synchronous vs asynchronous behavior explicitly

---

## 8. DOM and Event Handling Misconceptions

### What Students Do

* Assume DOM elements exist before the page loads
* Attach events incorrectly
* Modify HTML without understanding structure

### Why It Happens

Students conflate JavaScript logic with browser behavior.

### Instructional Response

* DOM is introduced only after core JavaScript fundamentals
* Event flow is taught before complex interactions
* Labs focus on *one event type at a time*

---

## 9. Poor Code Organization and Readability

### What Students Do

* Write long, unstructured scripts
* Use inconsistent naming
* Ignore indentation and formatting

### Why It Happens

Beginners prioritize correctness over maintainability.

### Instructional Response

* Readability is explicitly graded
* Starter code models good structure
* Feedback highlights readability alongside correctness

---

## 10. Fear of Making Mistakes

### What Students Do

* Avoid experimentation
* Hesitate to submit incomplete work
* Seek “perfect” solutions prematurely

### Why It Happens

Students equate mistakes with failure rather than learning.

### Instructional Response

* Labs are framed as low-risk learning tools
* Partial credit rewards progress and reasoning
* Common mistakes are discussed openly and normalized

---

## Closing Note

These challenges are **expected**, not exceptional.
The course design anticipates them and treats mistakes as **diagnostic signals**, not deficiencies.

Addressing these patterns early allows students to:

* Build confidence
* Develop disciplined thinking
* Succeed in more advanced programming contexts
