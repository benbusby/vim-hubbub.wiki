# Pull Requests

- [Navigating](#navigating)
- [Viewing](#viewing)
- [Creating](#creating)
- [Closing](#closing)
- [Commenting](#commenting)
- [Labeling](#labeling)

<hr>

### Viewing

In a repo's issue list view, hit `<Enter>` when your cursor is positioned over a PR's details to open the pull request view.

A pull request is indicated in the issue list with the `(Pull Request)` indicator in front of the issue title.  

<hr>

### Creating

To create a new pull request, from the repo's issue list view:
1. Run `:RepoManNew pr`
2. Fill out the PR details in the resulting buffer
    * If you're running this command from within a repo, your current branch will be autofilled in the buffer as the branch to use for the PR.
3. Run `:RepoManPost` when you are finished

<hr>

### Reviewing

To create a review for a pull request, from the pull request details view:
* Run `:RepoManReview new`
* See [the Reviews guide](https://github.com/benbusby/vim-repoman/wiki/Reviews) for further assistance

<hr>

### Merging

To merge a pull request, from the pull request details view:
* Run `:RepoManMerge <optional type>`
    * `type` can be:
        * `merge` (default, assumed if blank)
        * `rebase`
        * `squash`
* Note: At the moment, merge actions will use the default title/body provided by git

<hr>

### Closing

With your cursor positioned over a PR in the repo's issue list view:
1. Run `:RepoManClose`
2. Enter `y` in the confirmation dialog

This also works if your cursor is located anywhere in an issue details view.

<hr>

### Commenting

With your cursor positioned anywhere in a pull request details view:
1. Run `:RepoManComment`
2. Write your comment in the resulting buffer
3. Run `:RepoManPost` to post your comment

**Note: Comments on the PR details view will appear as "regular" comments. If you're wanting to create review comments, refer to the [Reviews](https://github.com/benbusby/vim-repoman/wiki/Reviews) guide. 

<hr>

### Labeling

With your cursor positioned over an issue in the repo's issue list view:
1. Run `:RepoManLabel`
2. In the resulting label list buffer, hit `<Enter>` to select/deselect labels for the issue
3. Run `:RepoManPost` to submit the final list of labels for the issue