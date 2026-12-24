# Bandit Level 5 → Level 6

**Goal:**

## What I Tried
I ls and saw that there are too many files to check each one manually. I used the man page for du to check for any useful options. I saw that the man page had the following options that could help me:
-a to check for all the files in the current working directory.
-h for making the sizes human-readable
--aparent-size for making the output read in bytes only. 
The output was a jumbled mix of all the files. From there, I used sort to organise them using their sizes. I saw that the top 4 files had 1.1K bytes. Then I checked them out manually and found the flag.


## Solution
```bash
cd inhere/
du -a -h --apparent-size | sort -n
cat ./maybehere07/.file2

```


