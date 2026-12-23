# DSA Practice in C++: study guide

For revising the project before an interview. A [PDF version](GUIDE.pdf) is next to this file.

## In one minute

Interviews test problem solving under time pressure, and that only improves with regular practice.

**Built with:** C++17, GitHub Actions

## How it flows

```mermaid
flowchart LR
    N0["<b>Pick a topic</b><br/>patterns, maths, strings"]
    N1["<b>Pseudocode</b><br/>plan it in to-implement/"]
    N2["<b>C++</b><br/>write it and move it up a folder"]
    N3["<b>GitHub Actions</b><br/>compiles every solution"]
    N4["<b>Review</b><br/>note time and space cost"]
    N0 --> N1 --> N2 --> N3 --> N4
```

## The parts and how they connect

| Part | What it is |
|---|---|
| Frontend | None. |
| Backend | None. Each file is a separate console program. |
| Data | Input typed by the user. |
| Connection | Each push compiles all finished files. |

## Read the code in this order

1. `patterns/butterfly-pattern.cpp`: nested loops with spaces
2. `math/sum-of-digits-until-single-digit.cpp`: loops over digits
3. `strings/to-implement`: the plans to turn into code next

## Basics to know

| Term | Meaning |
|---|---|
| **Time complexity** | How the work grows as the input grows. |
| **Two pointers** | One index from each end moving inwards, as in a palindrome check. |
| **Modulo and division** | n % 10 gives the last digit and n / 10 removes it. |
| **Euclid's algorithm** | gcd(a, b) = gcd(b, a % b). |

## Interview questions

**Check a palindrome without extra space?**

Compare the first and last characters and move both inwards. O(n) time and O(1) space.

**Why is the prime check loop up to the square root?**

If n = a × b, one of them is at most √n, so a divisor would already have been found.

## Where this is used

The same skills decide whether a search takes a millisecond or a minute.

## What to improve next

- **Finish the plans:** Write the 14 pseudocode files in C++ yourself.
- **Add complexity:** Put time and space cost at the top of each file.
- **Next topics:** Arrays, binary search, linked lists, trees, graphs.

## What to learn

- [ ] Arrays and strings
- [ ] Binary search
- [ ] Recursion
- [ ] Linked lists
- [ ] Trees and graphs
- [ ] Dynamic programming
