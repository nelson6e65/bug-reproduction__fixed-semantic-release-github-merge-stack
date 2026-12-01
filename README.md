# Reproduction: `@semantic-release/github` comments only on the bottom pull request of a merged stack

Minimal reproduction for
[semantic-release/github#1345](https://github.com/semantic-release/github/issues/1345):
when a stack of pull requests is merged in one go with GitHub's **Merge stack**,
the `success` step adds the comment and the `released` label only to the bottom
pull request of the stack. The other pull requests get neither, even though
their commits are part of the release.

## Setup

- `semantic-release` 25.0.9 with `@semantic-release/commit-analyzer`,
  `@semantic-release/release-notes-generator` and `@semantic-release/github`
  ([`.releaserc.json`](.releaserc.json)).
- The [release workflow](.github/workflows/release.yml) runs on every push to
  `main` with `DEBUG=semantic-release:github`, and prints the installed version
  of the plugin.
- Pull request titles follow
  [Conventional Commits](https://www.conventionalcommits.org), like the commits,
  because a squash merge can take the title as the commit message.

## Steps

1. Open three pull requests, each with one `fix:` commit: the first one targets
   `main`, and each of the others targets the head branch of the previous one.
2. Group them in a stack and merge the whole stack.
3. Let the release workflow run on `main`.

The steps are repeated with each merge method: merge commit, squash and rebase.

## Expected

Every pull request of the stack gets the success comment and the `released`
label.
