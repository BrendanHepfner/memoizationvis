# Memoized recursion: start at 0, or start at n−1?

An interactive visualizer for CSCI 332 (Advanced Data Structures and Algorithms). A memoized recursion is defined by its **subproblem**: what does `f(k)` mean? Once you know that, you know where the first call has to go. This page gives you a subproblem in plain words and asks you two things: which line of code computes it, and whether the first call should **start at 0** or **start at n−1**. Then both ends run side by side: one board starts at 0 and works forward, the other starts at n−1 and works back. Both make the same trip and get the same answer, but each needs its own subproblem.

## The insight

Every subproblem is measured from one fixed end, and that end is its base case.

- If `f(i)` means "from i **to the end**" (for example, "the most coins you can still collect if you're standing on stone i"), the base case is at n−1, so the first call goes at **0**.
- If `f(j)` means "**from the start** to j" (for example, "the most coins you can have collected by the time you land on stone j"), the base case is at 0, so the first call goes at **n−1**.

Both ends can answer the same question, but not with the same subproblem: starting at 0 means writing it as "from here to the end", and starting at n−1 means writing it as "from the start to here". Read the subproblem, find its base case, and start at the other end.

## Guided tour

The page opens on a six-step tour. Each step states the problem and one subproblem in words. You pick the line of code that computes it, then where the first call should start, then watch both run.

| Step | Subproblem | Line of code | Start at |
|---|---|---|---|
| 1 | the most coins you can still collect if you're standing on stone i | `for j in range(i+1, n)` … `most(j)` | 0 |
| 2 | the most coins you can have collected by the time you land on stone j | `for i in range(j-1, -1, -1)` … `most(i)` | n−1 |
| 3 | the least time it takes to get from stop 0 to stop j | `for i in range(j-1, -1, -1)` … `best(i)` | n−1 |
| 4 | the least time it still takes to reach the last stop from stop i | `for j in range(i+1, n)` … `best(j)` | 0 |
| 5 | the best total you can get from the stones after stone i | `for j in range(i+1, n)` … `most(j)` | 0 |
| 6 | the best total you can be carrying when you arrive at stone j | `for i in range(j-1, -1, -1)` … `most(i)` | n−1 |

"Explore all examples" has the same six, in any order.

## Features

- Each problem's subproblem written out in plain words, with no code
- Two picks before every run: first the line of code that computes the subproblem, then where the first call should start, with an explanation after each
- The code panels stay hidden until you pick the line
- Both ends run in lockstep and reach the same answer; the board that matches your subproblem is highlighted, so you can see what the other start's subproblem would have to be
- The code for both boards (`for j in range(i+1, n): ... coins[j] + most(j)` going forward, `for i in range(j-1, -1, -1): ... most(i) + coins[j]` going back), with the line that is running highlighted
- Step, play, pause and scrub through both runs at once
- Hover any stone to compare what each board stored there

## Running it

There is nothing to install or build. The whole site is one self-contained file, `index.html`, with no external libraries.

- **Locally:** open `index.html` in any modern browser.
- **GitHub Pages:** push this repository to GitHub, then go to **Settings → Pages**, set **Source** to "Deploy from a branch", and pick the `main` branch and the `/ (root)` folder. The site will be published at `https://<your-username>.github.io/<repo-name>/`.

## Project structure

```
index.html   the whole site: HTML, CSS and JavaScript in one file
README.md    this file
.gitignore   ignores OS and editor clutter
```
