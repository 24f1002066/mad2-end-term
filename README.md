# MAD-2 end term notes and practice

Notes and past-paper practice for **Modern Application Development II (MAD-2)**, a diploma course in the IIT Madras BS in Data Science. It is free, needs no login and starts from the basics.

**Open it here:** https://24f1002066.github.io/mad2-end-term/

## What is inside

| Page | What you get |
|---|---|
| `notebook.html` | 37 topics in 6 units, with examples, summaries and a "Cover notes" button for self-testing |
| `lab.html` | 147 questions from seven past papers, with explanations, filters, a 60 minute mock test and a JavaScript console |

Units: JavaScript, Vue, Router and Vuex, APIs and security, Async jobs and messaging, Performance and Git.

## How to use it

1. Read one topic in the notebook and type its examples yourself.
2. Press **Cover notes** and answer the red questions from memory.
3. Solve the same unit in the PYQ lab.
4. In the last week, take mock tests and redo the questions you got wrong.

Progress is saved in your own browser only.

## Run it on your computer

Download the repository and open `index.html`. There is nothing to install.

## Good to know

- 40 JavaScript questions run in the console. Vue and Flask questions are solved by reading.
- In the console, `fetch` and browser storage are simulated.
- Papers A, B and C had no date on them.
- 12 questions have a note because the official key looks wrong or doubtful. Choose **Show: key disputed** to see them.

## Add or correct a question

All questions are in `questions.js`, one per line:

| Key | Meaning |
|---|---|
| `id` | unique id |
| `t` | unit: `js`, `vue`, `route`, `api`, `async` or `perf` |
| `s`, `m` | paper, marks |
| `q`, `c` | question, code |
| `o`, `a` | options, positions of the correct ones (first option is 0) |
| `n` | the answer, for number questions |
| `x` | 1 if more than one option can be correct |
| `r` | 1 if the code runs in the console |
| `e`, `k` | explanation, note about the official key |

Found a mistake? Open an issue or send a pull request.

## Credits

Made by **Abhishek Yadav** ([GitHub](https://github.com/24f1002066), [LinkedIn](https://linkedin.com/in/natkhaatbalak)).

This is a student project, not an official IIT Madras page. The questions come from course papers and belong to their owners.
