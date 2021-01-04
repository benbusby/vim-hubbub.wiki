# Setup

### Prerequisites

Repoman only requires access to two commands: `openssl` and `curl`. Both of these should already be available on your computer.

_Note: For versions of OpenSSL < 1.1.1 or LibreSSL < 2.9.1, you'll need to add `let g:repoman_openssl_old = 1` to your .vimrc_

### Init

Getting started with the plugin is relatively simple:

1. Generate a GitHub personal access token
    1. On GitHub, go to `Settings > Developer Settings > Personal Access Tokens`
    2. Generate a new token with the `repo` permissions checked
    3. Copy the token to your clipboard
2. Open vim and run `:RepoManInit`
3. Paste your token when prompted
4. Enter a password to encrypt your token

<hr>

Now with your token available to the plugin, you can verify that everything is working as expected:

* Run `:RepoMan` from within a GitHub repo directory on your computer to open that repo

or

* Run `:RepoMan` from any non-git directory on your computer to open a list of your available repos on GitHub