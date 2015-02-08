# Contributing to QUILTBAG++

There are a few different ways to use GitHub and Git (the command-line tool that GitHub is based upon) to contribute.

---

## Option 1: Edit On GitHub

For certain types of files, especially README.md and other markdown-format files, you may want to edit the file directly on GitHub.

For instance, let's say you are in the [main repository (or 'repo') for QUILTBAG++](https://github.com/quiltbagtech/whatisquiltbag), and you want to modify the README.md file.

#### First: click on the name of the file you want to edit.
![](https://s3-us-west-2.amazonaws.com/s.cdpn.io/215332/quiltbagtech_whatisquiltbag.png)

The name of the file will be in blue.

#### Second: click the 'edit' icon, which looks like a pencil. 

![](https://s3-us-west-2.amazonaws.com/s.cdpn.io/215332/whatisquiltbag_README_md_at_master_·_quiltbagtech_whatisquiltbag.png)

(or, simply go to [https://github.com/quiltbagtech/whatisquiltbag/edit/master/README.md](https://github.com/quiltbagtech/whatisquiltbag/edit/master/README.md))

#### Third: edit the file, write a commit message, and hit 'commit changes' at the bottom.

If the file is a Markdown file, and you don't know Markdown syntax, check out this little [Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

## Option 2: Command-line Git: committing to the master branch

This method is faster and easier than forking and making a pull request, but you can only use this method if you are changing your own repository, or if the owner of the repository in question has given your account permission to push to the repository's master branch.

Let's say that you want to suggest a change to a file in the repository https://github.com/quiltbagtech/whatisquiltbag; for instance, let's pretend that there's a file called `queer-stuff.html`, and it is on the master (default) branch.

1. If you have not already done so, [install Git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on your command line tool of choice.
2. Download the 'remote repository' (the one online) to your computer.
  * The command for this is `git clone [repository]`.
  * When you download the repository, it will make a new directory as a child of the directory you are currently looking at in your CLI. So, if you are at Documents/Internets/Repos, and you clone the repository "ATerribleRepo", it will make Documents/Internets/Repos/ATerribleRepo, and populate that folder with every file in the remote repository.
  * If you want to clone the QUILTBAG++ repository, the command is `git clone https://github.com/quiltbagtech/whatisquiltbag.git`. 
3. In your command line tool, navigate to the directory that was just created with `git clone`.
  * Keep in mind that you will not automatically be in the cloned repository.
  * For unix-based computers (OSX or Linux), to clone the repo to your computer, and then, in bash, navigate immediately to that folder: `git clone https://github.com/quiltbagtech/whatisquiltbag.git; cd whatisquiltbag`
4. Has it been a while since you `clone`d the repo? Have any changes been made to the repo since you started working on it locally? Update your local repo to match the online repo.
  * `git pull origin master`
5. Open `queer-stuff.html` in your code editor of choice, make your changes, and save the file.
6. Tell git to track changes to the file you just edited
  * `git add queer-stuff.html`
7. Make sure git saw the changes you made
  * `git status`
8. Make a commit to your local version of the repository
  * `git commit -m "Commit message goes here"`
  * for instance, `git commit -m "Adds more queerness to queer-stuff.html"`
9. Upload your local repository to the remote repository
  * `git push origin master`
10. You're done! Good job!