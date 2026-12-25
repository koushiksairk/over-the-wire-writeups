# Bandit Level 0 → Level 1

**Goal:**

## What I Tried
I first cat the head of data.txt to check how the lines were. Then I used sort and found that there were many strings with multiple copies. I realised that counting each unique string would be very time-consuming. I read the man page for uniq and saw the option -c. It basically counts the number of times a specific line has occurred in a file. From there I piped all my outputs into uniq and found the fla with count 1 while others had 10.

## Solution
```bash
cat data.txt | sort -n | uniq -c
```
