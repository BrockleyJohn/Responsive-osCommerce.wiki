A lot of work has been done by several people in coding and testing changes for compatibility with PHP7.

It's not clear when this will be merged into core code and in the meantime, changes to the core keep throwing up conflicts with these changes. Until they do get into core, I'm keeping the changes in a branch ready to apply to the core code if needed for your project, but there will be a lag between core changes going live and the branch catching up.

[see the branch here](https://github.com/BrockleyJohn/Responsive-osCommerce/tree/php7_consolidated_redo)

This lets you know the current status of that branch.

Last check: 16/Oct/2016

Against (gburton/master): Paypal App merge

Status: lots of conflicts!

Comment:
Conflicts arise from changes to the various Paypal payment modules. I have a working copy with the conflicts resolved, where I am currently working on fixing PHP7 compatibility issues in the newly merged code.
[The working branch is here](https://github.com/BrockleyJohn/Responsive-osCommerce/tree/php_consolidated_working)