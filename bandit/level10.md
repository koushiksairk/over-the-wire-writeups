# Bandit Level 10 → Level 11

**Goal:**

## What I Tried
The data in the file had to be base64-decoded, so I used cat and piped the output through base64 -d. I got the flag back to its original form.

## Solution
```bash
cat data.txt | base64 -d
```
