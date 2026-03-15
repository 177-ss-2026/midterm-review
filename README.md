# Midterm Review

## How This Works

This is not a passive assignment. It has two phases:

**Phase 1 — Attempt first.** Work through each section on your own before watching. Get as far as you can. Getting stuck is part of it.

**Phase 2 — Watch, then reflect.** Start the video at the matching section. Compare what you did to what the video shows. The reflection at the end is where the real learning happens.

---

## Setup

Accept the GitHub Classroom assignment and clone it. Run `bun install`, then open `index.js`.

You'll be working with this starter data:
```js
const roster = [
  { name: "Alice", grade: 88, subject: "Math" },
  { name: "Bob", grade: 72 },
  { name: "Carol", grade: 95, subject: "History" },
];
```

---

## Section 1: Variables & Types

**Attempt before watching.**

1. Add yourself to `roster` as a fourth student object. Include `name`, `grade`, `subject`, and a nested `address` object with `city` and `state`.
2. Declare a variable for your name using the correct keyword. Declare a variable for your current GPA using the correct keyword. Add a comment explaining your keyword choice for each.
3. Log the `typeof` each value in your student object.

---

## Section 2: Conditionals & Refactoring

**Attempt before watching.**

4. Write a `getLetterGrade` function that takes a `score` and returns a letter grade. Use **early returns** — no `else`.
5. Here is some code with high cognitive debt. Rename everything so it communicates its purpose, and extract any magic numbers into named constants:
```js
const x = g * 1.0825;
const y = x > 100 ? "over" : "under";
```

---

## Section 3: Arrays & Loops

**Attempt before watching.**

6. Using a `for` loop, log each student's name and their position number in the roster (1-based, not 0-based).
7. Using a `while` loop, log only students with a grade of 80 or above.

---

## Section 4: Objects

**Attempt before watching.**

8. Log all keys of your own student object using `Object.keys()`.
9. Use a variable to dynamically access one property using bracket notation. Add a comment explaining why dot notation wouldn't work here.
10. Loop through all students and log each `subject`. Use optional chaining — one student is missing it.

---

## Section 5: Functions

**Attempt before watching.**

11. Write a `describeStudent` function that takes a student object and returns a sentence like: `"Alice is taking Math and earned a B."` Call `getLetterGrade` inside it.
12. Write a `getTopStudent` function that takes the `roster` array and returns the student with the highest grade.
13. Call `describeStudent` on every student in the roster and log the results.

---

## Reflection

After watching the full video, answer these in writing — typed or handwritten, your choice. Upload a photo or paste text.

1. Which section gave you the most trouble before watching? What specifically did you not remember?
2. Was your solution to any section meaningfully different from the video? Describe the difference — not whether yours was "wrong," but *how* it was different.
3. What is one thing you would do differently now that you've seen the walkthrough?

There is no grade for being stuck before watching. There is a grade for being honest in the reflection.

---

## Submission

- GitHub repo link (commit history should show your work — not one giant commit at the end)
- Reflection (typed or photo)
