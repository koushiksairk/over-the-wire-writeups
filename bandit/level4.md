# Bandit Level 4 → Level 5

**Goal:**

## What I Tried
Same as the one before. ls, cd into inhere, and ls -al in inhere. I found 10 files starting from -file00 to -file09. My first thought was to cat into all of them, but I didn't have to do that. I used the * property to cat all of them at once. I found gibberish in the first half of the output and the flag in between, so I narrowed it to the second half of the files. So I started catting from -file06, and I found the flag in -file07.

## Solution
```bash
cd inhere/
cat ./-file0*
cat ./-file07
```

