- Git Repo
    - git clone < repo_url >
    - share repo with group
``` 
cd <project_dir>/                         # Enter inside the project directory
git config core.sharedRepository group    # Update the git's config
chgrp -R <group-name> .                   # Change files and directories' group
chmod -R g+w .                            # Change permissions
chmod g-w .git/objects/pack/*             # Git pack files should be immutable
chmod g+s `find . -type d`                # New files get group id of directory
```

- Jenkins Setup

- Git integration with Jenkins
    - setup post-receive hook to notify jenkins whenever there is a change in the repo
    - delete branches with a prefix after build completes
    ```
#!/bin/bash

# Remove all local branches that start with a prefix.

# $1 - The prefix to match.

# Example: delete-local-branches-regex-prefix.sh alanmac

for i in $(git branch | tr -d ' ' | egrep "^${1}")
do
  git branch -D "${i}"
done
    ```