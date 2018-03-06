1. Commit messages should be as informative as possible.

2. This block will help you: delete tmp files before committing, or delete tmp files so that you are able to pull from origin. The following will work for either.  
>WE DO NOT WANT TO COMMIT TMP FILES. TO DELETE TMP FILES BEFORE YOU COMMIT!
```sh
$ git status
```
stage the files you want to push in the regular way (if its too long do `git commit -a` to see the "file" youre pushing (if there are too many tmp files then you wont be able to see the actual changed files with `git status`)) OR save the files you want before pulling  
```sh
$ git status
```
to make sure you staged the files you want   
```sh
$ git clean -n
```
to see the files you're going to delete (you want to delete the tmp files)  (-n: show me what i am going to delete without deleting)
```sh
$ git clean -d -f
```
to delete the tmp files and directories (should be tmp/cache/..,. most files are tmp/cache/bootsnap-load-...)  (-d: directories, -f: force)
```sh
$ git status
```
to review what you've done (deleted untraced files shouldnt be there anymore)  
If you were pushing your changes: you can now set your message `git commit -m ""` then push changes.  
If you were deleting files so you could pull: you can now `git pull origin [branch_name]` and it should work  