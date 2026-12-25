# Bandit Level 11 → Level 12

**Goal:**

## What I Tried
I cat data.txt and saw that the text was scrambled. I looked at tr --help for clues to translate back the ROT13. I also looked at the wiki page for clues and found it in the implementation section. I tried understanding it first and did some trials, but it went wrong. Finally, I got the flag when I used the correct syntax and the correct SET1 and SET2.

## Solution
```bash
cat data.txt | tr 'N-Mn-m' 'A-Za-z
```
