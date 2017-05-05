A lot of work has been done by several people in coding and testing changes for compatibility with PHP7.

It's not clear when this will be merged into core code and in the meantime, changes to the core keep throwing up conflicts with these changes. Until they do get into core, I'm keeping the changes in a branch ready to apply to the core code if needed for your project, but there will be a lag between core changes going live and the branch catching up. 

**Please note that every new set of conflicts needs a new branch, so where to get the latest keeps changing. Use the link below to find the current clean branch:**

[see the branch here](https://github.com/BrockleyJohn/Responsive-osCommerce/tree/php_compatibility_02)

The following details let you work out the current status of that branch.

Last check: 5/May/2017 

Against (gburton/master): PR #538 (10/Apr/2017)

Status: merge conflicts exist (but they are just two redundant classes that have been deleted from the master branch)

Comment: Rebuilt in a single commit
