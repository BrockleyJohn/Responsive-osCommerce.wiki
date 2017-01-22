A lot of work has been done by several people in coding and testing changes for compatibility with PHP7.

It's not clear when this will be merged into core code and in the meantime, changes to the core keep throwing up conflicts with these changes. Until they do get into core, I'm keeping the changes in a branch ready to apply to the core code if needed for your project, but there will be a lag between core changes going live and the branch catching up. 

**Please note that every new set of conflicts needs a new branch, so where to get the latest keeps changing. Use the link below to find the current clean branch:**

[see the branch here](https://github.com/BrockleyJohn/Responsive-osCommerce/tree/php7_compatibility_01)

The following details let you work out the current status of that branch.

Last check: 22/Jan/2017 

Against (gburton/master): PR #480 (22/Jan/2017)

Status: clean to merge

Comment: On last changes (for Paypal App): as well as merge conflicts to resolve, there were lots of new php7 compatibility changes to apply (separate commit). Tested on clean install
