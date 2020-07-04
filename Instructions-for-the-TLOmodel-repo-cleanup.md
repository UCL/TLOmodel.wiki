# THESE INSTRUCTIONS ARE NOW DEFUNCT

## Clone the TLOModel repository as normal

These notes are for reference only - do not follow.

### Background

The TLOmodel git repository is almost 1GB in size, making it slow to clone and dangerously close to Github repository limits. The size increase is due to commits involving large binary files e.g. Excel or Word files. Because changes between versions cannot be easily determined, historic versions of the file are kept as full copies in the repository.

The solution is to:

1. Rewrite the history of the repository, removing all binary and other large files (e.g. everything in the `resources` directory). 
2. Use [Git LFS](https://git-lfs.github.com/), an extension to Git designed to version control large files (binary or not).

Before we can execute step (1), all developers of TLOmodel must commit changes and push branches they wish to keep to Github. You must then cease work on TLOmodel, close all programs that have a handle on the TLOmodel directory and archive the TLOmodel directory. The procedure to follow is:

### Procedure

1. Commit all changes to your current working branch. It does not matter if the code is unfinished, broken or otherwise. If you are working with others on a branch, you will need to coordinate and choose who will be responsible for the branch. 
2. Push the branch to Github.
3. Review your other local branches. Determine whether they are to be kept or removed.
    1. To keep: checkout the branch and push it to Github.
    2. To remove: delete the branch on your machine.
4. Move any files not part of the TLOmodel source out of that directory to a safe place.
5. Close all programs working on TLOmodel: Pycharm, Explorer windows, Command prompt windows, Word and Excel etc.
6. Copy/zip up the `.idea` directory in the TLOmodel directory. Put it somewhere safe, we will put it back after the process is complete. 
    - For example, navigate into the TLOmodel directory, and copy the `.idea` directory to your desktop. 
    - If you're on a mac then it will be hidden, so in a terminal window navigate into your TLOmodel directory then copy it to somewhere, e.g. to the desktop `cp -r .idea ~/Desktop/idea_backup`
7. Start a Terminal window. Windows users should use "Anaconda Prompt"
8. Navigate your prompt to the TLOmodel directory e.g. `cd PycharmProjects\TLOmodel` on Windows
9. _IMPORTANT_: Type the following command and press return: `git remote rm origin`
10. _IMPORTANT_: Type the following command and press return: `git remote -v`. It should not list any upstream servers.
11. Close the Terminal/Anaconda Prompt window.
12. Rename the TLOmodel directory `DONOTUSE.BACKUP.TLOmodel`
13. Move the renamed directory out of PycharmProjects and put it in your archive.
    - I recommend you zip up the directory (will take a long time). Keep only the `DONOTUSE.BACKUP.TLOmodel.zip` file and remove the directory.
14. Do the above on every single copy of the code you need to. You shouldn't have TLOmodel (other than the archived backup) anywhere on any of your machines. All work should be only on Github.
15. Delete any forks of the TLOmodel repository.

**You must not work on TLOmodel until we have cleaned up the repo history and given notification that a new copy of the repository can be cloned.**



