# Bandit Level 0 → Level 1

**Goal:**

## What I Tried
The goal tells us that it's somewhere on the server, so the first thought I had was to cd to /. I then used ls -a, but there were again way too many files. I first tried to use the size option of find, but there again were way too many files to check manually. I searched the man page and found -user and -group options to narrow my search down. I then found a file that had enough permission for me to access, and I found the flag.

## Solution
```bash
cd /
find -group bandit6 -user bandit7
cat ./var/lib/dpkg/info/bandit7.password
```

