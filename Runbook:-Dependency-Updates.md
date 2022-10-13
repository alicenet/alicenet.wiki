# Context

This repository utilizes [Dependabot](https://github.com/dependabot) to automatically updating dependencies for various package ecosystems, including but not necessarily limited to:

- [Go](https://pkg.go.dev/)
- [NPM](https://www.npmjs.com/)
- [Docker](https://hub.docker.com/)
- [Github Actions](https://github.com/marketplace?type=actions)

This process runs weekly, typically early Monday morning.

You can [find a list of PRs opened by Dependabot here](https://github.com/alicenet/alicenet/pulls?q=is%3Apr+author%3Adependabot%5Bbot%5D).

# Process

For any package ecosystem you have permissions via [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners), review the updated dependency.

Dependabot will provide toggles in the PR description to show the `Release notes`, `Changelog` and `Commits` to help this. A quick review of these should indicate if there are likely to be any compatibility problems. If there are any concerns, loop in [@alicenet/lead](https://github.com/orgs/alicenet/teams/lead). Otherwise, feel free to review and approve the changes.

Once the PR has all required approvals and required checks passing, it should be safe to squash and merge.

# Common Issues

## Missing reviewer sign-off

Sometimes there might be an additional reviewer required. They will be listed under the `Reviewers` section, feel free to poke them to review.

## Merge conflict

If there is a merge conflict, you can instruct Dependabot to rebase with the following comment on the PR:

> @dependabot rebase

## Forgetting to merge

Sometimes you have to wait on checks to pass and forget to come back. You can instruct Dependabot to squash and merge when reviews and checks are done with the following comment on the PR:

> @dependabot squash and merge