# Fork workflow

This repository is a fork of [mattpocock/skills](https://github.com/mattpocock/skills). Daily work happens in [ruygox/skills-mattpocock](https://github.com/ruygox/skills-mattpocock). Upstream stays connected so this fork can pull later changes.

## Remotes

| Remote | URL | Access |
| --- | --- | --- |
| `origin` | `https://github.com/ruygox/skills-mattpocock.git` | fetch and push |
| `upstream` | `https://github.com/mattpocock/skills.git` | fetch only (`push` URL is `no_push`) |

Push, pull requests, issues, and `gh` commands target `origin`. Do not open a pull request into `mattpocock/skills` unless that is an explicit request.

One-time setup for a new clone:

```shell
git remote add upstream https://github.com/mattpocock/skills.git
git remote set-url --push upstream no_push
git config --local remote.pushDefault origin
gh repo set-default ruygox/skills-mattpocock
```

If `upstream` already exists, skip `git remote add` and only set the push URL.

Check the setup:

```shell
git remote -v
gh repo set-default --view
```

Expected remotes:

```text
origin    https://github.com/ruygox/skills-mattpocock.git (fetch)
origin    https://github.com/ruygox/skills-mattpocock.git (push)
upstream  https://github.com/mattpocock/skills.git (fetch)
upstream  no_push (push)
```

`gh repo set-default --view` should print `ruygox/skills-mattpocock`.

## Update the fork from upstream

Syncing copies new commits from `mattpocock/skills` into this fork. It does not send this fork's commits to the original author.

Work on a clean tree, or stash local changes first.

### Command line

```shell
git fetch origin
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

If `main` has no unique commits, Git fast-forwards. If both sides changed the same files, resolve the conflicts, then commit the merge and push to `origin`.

See how far the fork is from upstream before merging:

```shell
git fetch upstream
git rev-list --left-right --count origin/main...upstream/main
git log --oneline origin/main..upstream/main
```

The two numbers are: commits on `origin/main` missing from upstream, then commits on `upstream/main` missing from the fork.

### GitHub CLI

This updates the fork on GitHub from its parent. Then pull the result locally.

```shell
gh repo sync ruygox/skills-mattpocock -b main
git pull origin main
```

Do not pass `--force` unless you intend to overwrite `main` on the fork.

### GitHub website

1. Open [ruygox/skills-mattpocock](https://github.com/ruygox/skills-mattpocock).
2. Click **Sync fork**.
3. Click **Update branch**.
4. Locally: `git pull origin main`.

If GitHub reports conflicts, it offers a pull request to resolve them. Resolve those conflicts in this fork. Do not retarget that pull request at `mattpocock/skills`.

## After the update

Installed copies of these skills do not refresh themselves from this fork. Re-run the install or link step you use for this checkout if the updated files need to reach a local agent.

## What stays in place

- GitHub still labels this repository as forked from `mattpocock/skills`.
- The **Contribute** menu and **Sync fork** controls remain, because the fork relationship is what makes later updates possible.
- Ignore **Contribute** and **Open pull request** when the base repository is `mattpocock/skills`.
