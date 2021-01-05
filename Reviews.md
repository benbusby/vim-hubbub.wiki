# Reviews

- [Creating](#creating)
- [Commenting](#commenting)
- [Suggestions](#suggestions)
- [Submitting](#submitting)

<hr>

### Creating

To create a review for a pull request, from the pull request details view:
* Run `:RepoManReview new`

This will open a new buffer containing a diff of the most recent changes for the current pull request.

<hr>

### Commenting

##### Single-Line
With your cursor positioned over a line in the review buffer:
1. Run `:RepoManComment`
2. Write your comment in the resulting buffer
3. Run `:RepoManPost` to save your comment
    * Note: This will add your comment to the buffer, but will not be published until submitting the full review (see [submitting](#submitting))

##### Multi-Line
With multiple lines selected in the buffer:
1. Run `:RepoManComment`

...(same process as single line comments)

<hr>

### Suggestions

##### Single-Line
With your cursor positioned over a line in the review buffer:
1. Run `:RepoManSuggest`
    * A new buffer will open containing the contents of the current line wrapped in the required suggestion formatting.
2. Update the line of content in the resulting suggestion buffer
3. Run `:RepoManPost` to save your suggestion
    * Note: This will add your suggestion to the buffer, but will not be published until submitting the full review (see [submitting](#submitting))

##### Multi-Line
With multiple lines selected in the buffer:
1. Run `:RepoManSuggest`
    * A new buffer will open containing the contents of the selected lines wrapped in the required suggestion formatting.
2. Update the lines of content in the resulting suggestion buffer
3. Run `:RepoManPost` to save your suggestion
    * Note: This will add your suggestion to the buffer, but will not be published until submitting the full review (see [submitting](#submitting))

<hr>

### Submitting
Once you are finished with the review:
1. Run `:RepoManReview [action]`
    * `action` can be:
        * `approve`
        * `request_changes`
        * `comment`
        * `pending` -- Use this action to submit the review to GitHub, but not publicly post the review. You can view your review on the GitHub website before final submission.
2. Enter a comment if prompted
    * Only for `request_changes` and `comment` review submissions