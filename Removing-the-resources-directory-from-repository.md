## Background

We have a directory `resources` containing many large Excel files. These have caused the repository to grow in size (~740MB) that it is now very slow to clone. We want to remove the resources directory (the files will be placed elsewhere) and clean up the history.

## Procedure

### Everyone (last thing on Friday)

1. Commit changes and push branches.
1. Remove branches that have been deleted on remote
    - `git fetch --all --prune`
1. Check _your_ unpushed commits in branches (ignore branches which aren't yours)
    - `git log --branches --not --remotes --no-walk --decorate --oneline`
    - Decide whether these should be pushed (checkout branch & push as normal) or removed:
        - `git push -d origin <branch name>`
        - `git branch -d <branch name>`
1. Detach this repository from origin
    `git remote rm origin`
1. Zip it all up and back it up somewhere, remove the TLOmodel directory.
1. Close all programs and stop working TLOmodel for the weekend!

### Administrator

1. Make copies of the files in the `resources` directory. Put them somewhere safe
    - TODO: on every branch?!
1. Get the blob ids for files to remove. (Follow the procedure outlined in https://github.com/rtyley/bfg-repo-cleaner/issues/12#issuecomment-233701287). In the TLOmodel repository run:
    1. git rev-list --all --objects -- ./resources
    1. git cat-file --batch-check='%(objectname) %(objecttype) %(rest)'
    1. rg "\bblob\b"
    1. cut -d' ' -f1
    1. Pipe the above commands together and save to a file (to_delete.txt)
1. Download BFG cleaner from https://rtyley.github.io/bfg-repo-cleaner/
1. Do a fresh clone of the repository:
    - `git clone --mirror git@github.com:UCL/TLOmodel.git`
1. On mirror copy of repository, run:
    - `java -jar bfg-1.13.0.jar --no-blob-protection --strip-blobs-with-ids ./to_delete.txt TLOmodel.git`
1. Examine the repository, see if everything is intact
    - TODO: how, and check what?
1. Then clean up:
    - `cd TLOmodel.git`
    - `git reflog expire --expire=now --all && git gc --prune=now --aggressive`
1. Check everything _again_
    - TODO: how and check what?
1. Once happy, push back
    - `git push`

### Everyone

1. Perform a fresh clone of the TLOmodel
1. Create a symbolic link from the resource store (Dropbox etc.) to `TLOmodel/resources`

