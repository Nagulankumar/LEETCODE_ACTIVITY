# LeetCode Activity

My accepted LeetCode solutions, written mainly in **Java** and synced automatically using GitHub Actions.

I am a Computer Science and Engineering student with an AIML specialization, practising data structures and algorithms (DSA).

## Repository Structure

```
.
├── .github/workflows/sync_leetcode.yml   # Automation
├── LeetCode/
│   └── 0001-two-sum/
│       ├── README.md                     # Problem statement
│       └── solution.java                 # My solution
└── README.md
```

## Topics Practised

- Arrays and Strings
- Searching and Sorting
- Two Pointers
- Math and Bit Manipulation

## How It Works

1. I solve a problem on LeetCode and get **Accepted**.
2. A GitHub Actions workflow runs once a day (about 10:00 PM IST).
3. New solutions are committed to the `LeetCode/` folder.

The workflow uses [joshcai/leetcode-sync](https://github.com/joshcai/leetcode-sync). LeetCode cookies are stored as GitHub Secrets, not in the code.

## Run a Solution

Each `solution.java` contains the LeetCode `Solution` class. To run one locally, add a `main` method (and any required imports) that calls it.

## Goal

To build strong problem-solving skills through regular practice.

## Author

**Nagulan K** ([@Nagulankumar](https://github.com/Nagulankumar))
