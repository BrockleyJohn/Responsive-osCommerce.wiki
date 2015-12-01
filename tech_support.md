[go to branch](https://github.com/BrockleyJohn/Responsive-osCommerce/tree/tech_support)
##Status#
This version is just a change to the core database functions file and has been live for ages but lacks any install for the config var. Ugly hack, actually.
##Description#
Simple mod to the error-handling in functions/database - sends an email to tech support on database error. Great for picking up weird outlying cases that never made it into your test plans and don't happen very often... handy when you don't have access to error logs (or can't get motivated to check them regularly when they're usually empty).