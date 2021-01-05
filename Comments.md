# Comments

- [Navigating](#navigating)
- [Viewing](#viewing)
- [Creating](#creating)
- [Editing](#editing)
- [Deleting](#deleting)
- [Reacting](#reacting)

<hr>

### Navigating

In a issue or PR details view:
* Use `J` and `K` to move the cursor up and down between the comments on the issue/PR.

<hr>

### Viewing

All comments are displayed by default on the issue/PR details view.

<hr>

### Creating

With your cursor positioned anywhere in an issue details view:
1. Run `:RepoManComment`
2. Write your comment in the resulting buffer
3. Run `:RepoManPost` to post your comment

<hr>

### Editing

With your cursor positioned over one of your comments in an issue/PR details view:
1. Run `:RepoManEdit`
2. Update the contents of the comment in the resulting buffer
3. Run `:RepoManPost` to update your comment

<hr>

### Deleting

With your cursor positioned over one of your comments in an issue/PR details view:
* Run `:RepoManDelete`

<hr>

### Reacting

With your cursor positioned over a comment in an issue/PR details view:
* Run `:RepoManReact [reaction]`
    * `[reaction]` can be any of the following:
        * +1
        * -1
        * laugh
        * eyes
        * hooray
        * confused
        * heart
        * rocket
