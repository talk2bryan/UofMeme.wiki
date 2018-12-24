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



# Code Review a Pull Request
This example demonstrates the process of reviewing a pull request of a branch called `feature-request`.

## Test the changes locally by imitating the production environment.
1. Save and commit all changes in current working branch before you switch to the `feature-request` branch.
2. ```$ git status``` should return 
> > [...] nothing to commit, working directory is clean.
3. ```$ git checkout feature-request```
4. ```$ git pull origin feature-request```

### Running the app as in prod
1. Run `bundle` from `server` directory
2. Run `RAILS_ENV=production rake db:create db:migrate db:seed`
3. Run `rake secret` and copy the output
4. `export SECRET_KEY_BASE=output-of-rake-secret`
5. Precompile your assets with `rake assets:precompile`
6. `RAILS_ENV=production rails s`
7. Inspect changes on the browser at `localhost:3000`

Should you make changes to test something, clobber the assets (`rake assets:clobber`) and re-precompile (`rake assets:precompile`).
Report comments and suggest changes on the Pull Request review page. 