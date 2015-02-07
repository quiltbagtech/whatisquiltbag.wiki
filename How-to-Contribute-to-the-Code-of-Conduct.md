Let's say that you want to suggest a change to a file in the repository https://github.com/quiltbagtech/whatisquiltbag.

To clone the repo to your computer: `git clone https://github.com/quiltbagtech/whatisquiltbag.git`

Navigate to that folder: `cd whatisquiltbag/`

To see what branches are in the repo: `git checkout code-of-conduct`

Then, make whatever changes you would like to make locally.

To make a commit:
* `git status` to see what's going on in your local version of the repository.
* `git add [files]`, where `[files]` are the file paths to the changed files.
* `git commit -m "a commit message"`, where `a commit message` is whatever you want the changes to be labelled with -- for instance, `git commit -m "changes code of conduct"`
* finally, `git push origin code-of-conduct`
