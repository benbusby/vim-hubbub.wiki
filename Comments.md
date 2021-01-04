# Comments

- [Navigating](#navigating)
- [Viewing](#viewing)
- [Creating](#creating)
- [Deleting](#deleting)
- [Reacting](#reacting)

### Navigating

In a issue or PR details view:
* Use `J` and `K` to move the cursor up and down between the comments on the issue/PR.

### Viewing

All comments are displayed by default on the issue/PR details view.

### Creating

With your cursor positioned anywhere in an issue details view:
1. Run `:RepoManComment`
2. Write your comment in the resulting buffer
3. Run `:RepoManPost` to post your comment

### Deleting

With your cursor positioned over one of your comments in an issue/PR details view:
* Run `:RepoManDelete`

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
