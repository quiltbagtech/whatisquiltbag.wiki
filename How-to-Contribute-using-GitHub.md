# Contributing to QUILTBAG++

There are a few different ways to use GitHub and Git (the command-line tool that GitHub is based upon) to contribute.

---

## Option 1: Edit On GitHub

For certain types of files, especially README.md and other markdown-format files, you may want to edit the file directly on GitHub.

For instance, let's say you are in the main repository for QUILTBAG++, and you want to modify the README.md file.

#### First: click on the name of the file you want to edit.
![](https://s3-us-west-2.amazonaws.com/s.cdpn.io/215332/quiltbagtech_whatisquiltbag.png)

The name of the file will be in blue.

#### Second: click the 'edit' icon, which looks like a pencil. 

![](https://s3-us-west-2.amazonaws.com/s.cdpn.io/215332/whatisquiltbag_README_md_at_master_·_quiltbagtech_whatisquiltbag.png)

(or, simply go to [https://github.com/quiltbagtech/whatisquiltbag/edit/master/README.md](https://github.com/quiltbagtech/whatisquiltbag/edit/master/README.md))

#### Third: edit the file, write a commit message, and hit 'commit changes' at the bottom.

If the file is a Markdown file, and you don't know Markdown syntax, check out this little [Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

## Option 2: Committing to the master branch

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