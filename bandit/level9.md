# Bandit Level 9 → Level 10

**Goal:**

## What I Tried
I did grep "=*" data.txt. But the output said "binary file matches", meaning it had non-text data and couldn't grep normally. I then forced it out with the -a option and found the flag, but I still had to scroll and search for it. Rather, I looked at the man page for strings and converted the unreadable to readable text. I then piped the output through grep and found the flag behind multiple =s.


## Solution
```bash
strings data.txt | grep "=="
```

