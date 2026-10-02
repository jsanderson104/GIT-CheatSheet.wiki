To see a quick history of the changes to the repo:
```
git log
```
Each of the shown "commits" will generate a HASH. We use this hash because it's like a memory address that can take you back to that point or be referenced later. Which is what we're doing next.

To get details about the changes via a diff-like output:
```
git show [HASH]
```

If you want to see the changes to the files since the last commit:
```
git diff
```
* The above command will show all files modifications since the last commit.

You can, alternatively, provide a filename if you just want to see the changes for that specific file
```
git diff README.md
```

Oops! I accidentally committed a file/change that I didn't want in the next push... What do I do.
Well, it's good you caught it before the push, we can fix it w/o much headache now, locally.
The next command will take you back exactly 1 commit "in time".
```
git reset HEAD~1
```
* NOTE: There is a soft (default) mode that will keep the changes of your files. Using the ``` --hard ``` option will delete the changes you made since your last commit. This includes actually deleting or add back files from the filesystem (not just the repo). Use it with caution.
* You can go back more than ~1... you can change that to a 3 or however far you want to go back.
<b> IMPORTANT: This will delete the commit history info so if you're sharing a repo with a large codebase that could mess them up. </b>

A better, more modern way of removing the changes is with:
```
git revert [HEAD]
```
* This leaves your history intact while backing out the changes you made.


Looking for a specific commit.... you can search the commit messages for a REGEXP pattern like this:
```
git log --grep='patternhere'
```

To see all actions to a repo:
```
git log
```





 git reflog
  752  git reset --hard HEAD@{5}



