## You Can't Fork A Fork
If you use github and sourcetree to keep your project up to date with Edge, sooner or later you're going to want to take content from someone else's Fork of gburton/Responsive-osCommerce like this repo for example. Lets assume for the explanation that you want to implement one of my addon branches into your project. Pressing Fork at the top doesn't work because your repo and mine are already both forks of the same repo. You could just download the files from my repo and copy them into your project but that would just be a once-off without any of the source control benefits of the environment we're using.
## The Easy Way
This is how to do it with Sourcetree. If you use another local git tool with github, there's probably a similar way of working but the detailed instructions won't apply.
1. Add my repo as an additional remote in Sourcetree.
2. Checkout the addon branch and set it to track my branch. Lets call this tracker - you're going to keep it.
3. Merge the tracker into your project branch.
4. Resolve any conflicts and test.
5. Every so often, check if there have been changes to my addon branch and if so merge into your project.
## The Hard Way
If you hit a lot of issues that need resolving in step 4 above, there are a couple of possibilities
* You might have branched your project from the master a long time ago. This can lead to a lot of rework if you don't do something about it
* Your project needs a variant of the addon so it fits your code better. In this case it's sometimes better to keep a branch with your own modified version of the addon. You can do this by making a branch of the tracker, changing it to your needs and then merging this variant into your project.
## More detail
...to follow...