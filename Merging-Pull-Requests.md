# Opening Pull Requests
Once a feature has been completed, open a pull request on your branch. This is done by going to:[https://github.com/SWEngGroup4/scranplan/pulls](https://github.com/SWEngGroup4/scranplan/pulls) and clicking on the green new pull request button. Select which branch you want to compare (the one you've been working on) and open the pull request.

# Rebasing, Merging and Peer Review
This section will cover all the necessary steps to merge the pull request into the master branch. Any issues please contact **@Nathan** in the first instance.
## Rebasing
1. Before merging or peer review code should be rebased onto the master. This can be done in the [GitHub Desktop App](https://desktop.github.com/). This moves the changes from being on their own branch to being put on top of the master and makes the job of merging alot easier!
2. During rebasing there **WILL** be merging issues, these need to be resolved manually and once any issues are resolved the app **MUST** be tested before pushing back to github. All local tests in android studio should also be re-run.

3. Once rebased you must **Force Push** the changes to github. [travis-ci.org](https://travis-ci.org/github/SWEngGroup4/scranplan) tests will re-run.

![](https://i.imgur.com/m8l9F4b.png)

## Peer Review
When reviewing a pull request, you will be doing what's know as a peer review. During this you will be looking at the code and spotting any obvious issues. On the drive there is a [Peer Review Document](https://drive.google.com/drive/u/1/folders/1sjBAj9rZ2iMNFeIT5M7XtGG2iE2AxMo1). This should be filled in together with any comments for the coder. Any big issues can be commented on github and request review of the code. If there are no issues then the code can be approved.

![](https://i.imgur.com/lg4v6G9.png)

## Merging
Once the Re-base and Peer Review has been undertaken the branch is ready to be merged! Just click the merge changes button and the branch will be merged to the master! Now complete the [Integration Report](https://drive.google.com/drive/u/1/folders/1TSa4mso8Ye_oLlXAtbcfKHoLA8wnHyUA) with any intergration testing that you've done and any issues that have been found!

Congratulations you've just merged your first pull request!