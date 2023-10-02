For everyone who struggles with master rebase: you have 2 ways:

**First one** is easier if you can move new code manually - create a new branch from the new master and move your code there + make a new PR.

**Second one**, if you can't move the code manually with ease: 
- abort current rebase with ```git rebase --abort```
- make a local backup of your branch ('my-branch'): ```git branch my-branch-backup my-branch```
- ```git fetch origin```
- ```git rebase master```
- then execute this bash script in the plugin's folder (you need to google how to do it on Windows / Mac):

```
#!/bin/bash

while true; do
    # Check for conflicts
    if git diff --name-only --diff-filter=U | grep -q "."; then
        # Loop through each conflicting file
        git diff --name-only --diff-filter=U | while read -r file; do
            # Check if the file has an "our" version
            if git show :2:"$file" &>/dev/null; then
                # If it does, check out our version
                git checkout --ours -- "$file"
            else
                # If it doesn't, delete the file (as it doesn't exist in "our" version)
                git rm "$file"
            fi
        done

        # Add all changes and attempt to continue the rebase
        git add .
        if git rebase --continue | grep -q "No changes - did you forget to use 'git add'?"; then
            # If we encounter the "No changes" message, skip the current commit
            git rebase --skip
        fi

    else
        # No more conflicts, break out of the loop
        break
    fi
done
```

- If the script shows something after execution (something like "No changes - did you forget to use 'git add'?") do ```git rebase --skip```, then execute the script again. It may show something several times, just do this point again until it silently finishes
- ```git status```, commit if you have something to commit 
- git merge my-branch
- resolve the conflicts
- ```npm i --legacy-peer-deps```
- ```npm start```
- check the plugin is working
- you may see doubled imports in some files from the merge - resolve them by removing the second import
- commit and push my-branch
- the history now should be ok, no 5000+ commits, just your new code