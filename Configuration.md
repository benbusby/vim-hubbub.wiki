# Configuration

The repoman plugin provides a number of configuration settings with varying purposes.

<hr>

#### Appearance/UI

- `g:repoman_show_outdated` - Show/hide outdated diffs and comments on pull requests
  - `0`: (Default) Disabled
  - `1`: Enabled
- `g:repoman_language` - Set the language for the plugin UI
  - `en`: (Default) English
  - `es`: Spanish
  - `fr`: French
  - `cn_sm`: Chinese (Simplified)
  - `cn_tr`: Chinese (Traditional)
- `g:repoman_emojis` - Show/hide emoji reactions on issues and comments
  - `0`: Hide (use ascii alternatives)
  - `1`: (Default) Show emojis 
- `g:repoman_split_issue` - Enable/disable opening issue buffers in a new vertical split
  - `0`: Do not split
  - `1`: (Default) Split

<hr>

#### Functionality
- `g:repoman_default_host` - Set the default host to prefer if outside of a git repo
  - `'github'`: Use GitHub as primary
  - `'gitlab'`: Use GitLab as primary
  - *Note: This should only ever be set for development purposes, as GitLab functionality is not yet officially supported*
- `g:repoman_openssl_old` - Rely on commands that work with older versions of OpenSSL / LibreSSL
  - `0`: (Default) Disabled
  - `1`: Enabled
- `g:repoman_short_commands` - Toggle the `:RepoMan<command>` requirement for all commands
  - `0`: (Default) Off
  - `1`: On
  - Example: `:RepoManComment` becomes `:Comment` when enabled

<hr>

#### Miscellaneous

If you're feeling generous, you can optionally include a footer in your comments/issues made with repoman to help support the project:

- `g:repoman_footer` - Include/exclude the vim-repoman footer from comments/issues
  - `0`: (Default) Exclude
  - `1`: Include

[[/images/footer-example.png|repoman footer example]]