# Issues

- [Navigating](#navigating)
- [Viewing](#viewing)
- [Creating](#creating)
- [Closing](#closing)
- [Commenting](#commenting)
- [Labeling](#labeling)

<hr>

### Navigating

In a repo's issue list view:
* Use `shift+J` and `shift+K` to move the cursor up and down between the issues in the list.
* Use `shift+H` and `shift+L` to fetch the previous page (`H`) or next page (`L`) of issues for the repo.

<hr>

### Viewing

In a repo's issue list view, hit `<Enter>` when your cursor is positioned over the issue's details to open the issue view. 

<hr>

### Creating

To create a new issue, from the repo's issue list view:
1. Run `:RepoManNew issue`
2. Fill out the issue details in the resulting buffer
3. Run `:RepoManPost` when you are finished

<hr>

### Closing

With your cursor positioned over an issue in the repo's issue list view:
1. Run `:RepoManClose`
2. Enter `y` in the confirmation dialog

This also works if your cursor is located anywhere in an issue details view.

<hr>

### Commenting

With your cursor positioned anywhere in an issue details view:
1. Run `:RepoManComment`
2. Write your comment in the resulting buffer
3. Run `:RepoManPost` to post your comment

<hr>

### Labeling

With your cursor positioned over an issue in the repo's issue list view:
1. Run `:RepoManLabel`
2. In the resulting label list buffer, hit `<Enter>` to select/deselect labels for the issue
3. Run `:RepoManPost` to submit the final list of labels for the issue