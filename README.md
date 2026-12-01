# Reproduction: `@semantic-release/github` comments only on the bottom pull request of a merged stack

Minimal reproduction for
[semantic-release/github#1345](https://github.com/semantic-release/github/issues/1345):
when a stack of pull requests is merged in one go with GitHub's **Merge stack**
and the **Create a merge commit** method, the `success` step adds the comment
and the `released` label only to the bottom pull request of the stack. The other
pull requests get neither, even though their commits are part of the release.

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

1. Open three pull requests, each with one `fix:` or `feat:` commit: the first
   one targets `main`, and each of the others targets the head branch of the
   previous one.
2. Group them in a stack and merge the whole stack.
3. Let the release workflow run on `main`.

The steps are run once with each merge method (merge commit, squash and rebase)
with the published plugin, and once more with a merge commit and the plugin
installed from the fix.

## Expected

Every pull request of the stack gets the success comment and the `released`
label.

## Results

| Round | Plugin     | Merge method | Pull requests                         | Release  | `found pull requests` in the run | Comment and label                     |
| ----- | ---------- | ------------ | ------------------------------------- | -------- | -------------------------------- | ------------------------------------- |
| 1     | 12.0.11    | Merge commit | [#1][pr1], [#2][pr2], [#3][pr3]       | [v1.0.1] | [`[ 1 ]`][run1]                  | **Only [#1][pr1]**                    |
| 2     | 12.0.11    | Squash       | [#4][pr4], [#5][pr5], [#6][pr6]       | [v1.0.2] | [`[ 6, 5, 4 ]`][run2]            | [#4][pr4], [#5][pr5], [#6][pr6]       |
| 3     | 12.0.11    | Rebase       | [#7][pr7], [#8][pr8], [#9][pr9]       | [v1.0.3] | [`[ 9, 8, 7 ]`][run3]            | [#7][pr7], [#8][pr8], [#9][pr9]       |
| 4     | [Fix][fix] | Merge commit | [#14][pr14], [#15][pr15], [#16][pr16] | [v1.1.0] | [`[ 14, 13, 15, 16 ]`][run4]     | [#14][pr14], [#15][pr15], [#16][pr16] |

- Only the merge commit method is affected. With 12.0.11, [#2][pr2] and
  [#3][pr3] have no comment and no label, although [v1.0.1] contains their
  commits.
- With the fix, the same steps and the same merge method reach the three pull
  requests of the stack.
- Round 4 also finds [#13][pr13], which is not part of a stack: it installed the
  fix with a `chore:` commit that published no release, so [v1.1.0] is the first
  release that contains it.
- The run of round 1 has two attempts. In the first one, GitHub rejected with a
  server error the push of the Git notes that `semantic-release` makes after it
  creates the tag, before the release was published. The `v1.0.1` tag was
  deleted and the run was repeated.

## Why only the merge commit method is affected

With **Create a merge commit**, GitHub lands the whole stack with a single merge
commit ([`538a44a`][merge1] in round 1). Every pull request of the stack reports
that commit as its merge commit, but the `associatedPullRequests` field of the
GraphQL API returns only the bottom pull request, for the merge commit and for
each of the commits it brings in. The `success` step finds the pull requests of
a release through that field, so it never sees the other ones.

With **Squash and merge** and **Rebase and merge**, GitHub lands the commits of
each pull request separately and associates them with their own pull request, so
the published plugin already finds them all.

## The fix

Round 4 installs the plugin from
[commit `49c86ef` of the fix branch][fix] instead of the published version
([#13][pr13]). The `overrides` field of [`package.json`](package.json) makes
`semantic-release` load that copy instead of the one it depends on.

With the fix, the `success` step reads the stack of each pull request it finds,
through the `stack` field of the GraphQL API, and adds the pull requests in it
that were merged by a commit of the release.

[pr1]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/1
[pr2]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/2
[pr3]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/3
[pr4]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/4
[pr5]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/5
[pr6]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/6
[pr7]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/7
[pr8]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/8
[pr9]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/9
[pr13]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/13
[pr14]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/14
[pr15]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/15
[pr16]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/pull/16
[v1.0.1]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/releases/tag/v1.0.1
[v1.0.2]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/releases/tag/v1.0.2
[v1.0.3]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/releases/tag/v1.0.3
[v1.1.0]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/releases/tag/v1.1.0
[run1]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/actions/runs/46550846781
[run2]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/actions/runs/46552700207
[run3]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/actions/runs/46553426404
[run4]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/actions/runs/46565088036
[merge1]: https://github.com/nelson6e65/bug-reproduction__fixed-semantic-release-github-merge-stack/commit/538a44a
[fix]: https://github.com/nelson6e65/github/commit/49c86ef1b81ca1bfc503e03e0d425b5d33681361
