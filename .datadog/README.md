# The datadog branch

The `datadog` branch of DataDog/content is upstream ComplianceAsCode master
at the base commit that `branches.yml` names, plus one commit for every
commit of the branches it lists, cherry-picked in that order.
`datadog.py sync` rebuilds it from the branches, and `datadog.py check`
verifies it. Each of its commits keeps the author and message of its source
and ends with two trailers that name the source:

	Datadog-Branch: sshd-private-key-cis
	Datadog-Source: 0123456789abcdef0123456789abcdef01234567

- `branches.yml`: the base and the ordered branches. An entry contributes the
  commits of its branch beyond the base and the earlier entries, so a branch
  stacked on another contributes its own commits: one, or the number its
  `commits` field gives. A squash entry contributes one commit holding a
  whole upstream pull request. An entry marked `onto: datadog` names a
  Datadog-only branch built on `datadog` itself, as the entries before it
  make it: it contributes its last commits (one, or `commits`), which must
  sit on a datadog commit. It suits changes that edit the files of several
  topics, such as the CIS profiles of the products Datadog keeps after
  upstream dropped them. `sync` moves such a branch onto the new datadog
  state when the entries before it change, and `restack` and `rebase` leave
  it to `sync`.
- `resolve/<branch>.yml`: when the pick of a branch conflicts with the
  branches before it, the texts that replace each conflict block, in order.
- `datadog.py`: `list`, `sync`, `check`, `restack` the branches stacked on an
  amended one, `rebase` onto a new upstream master or try it with
  `rebase --dry-run`, `push` to DataDog/content, `notes` for a release, and
  `next-tag` to name it.
- `tests/`: `python3 -m unittest discover -s .datadog/tests`.

## Changing a branch

After amending a branch, `datadog.py restack <branch> <old head>` moves the
branches stacked on it. Then `sync`, `check` and `push`: `push` checks
`datadog` again and sends every changed branch in one atomic `git push`,
each under a lease.

## Releases

A tag `v<release>-dd.<YYYYMMDD>.<N>` on the head of `datadog` makes
`.github/workflows/datadog-release.yaml` publish a release. `<release>` is
the newest release upstream published before the base, such as 0.1.82,
`<YYYYMMDD>` the UTC commit date of the base, and `<N>` counts the releases
on that base, from 1.

The workflow checks the branch with `datadog.py check --trailers` and builds
rhel7 with its amzn2 derivative, rhel8, rhel9, rhel10, almalinux9, al2023,
ubuntu2004, ubuntu2204 and ubuntu2404, with `<release>-dd.<YYYYMMDD>.<N>` as
the version of every data stream. It then
publishes `scap-security-guide-<version>.zip`, its `.sha512`, and
`manifest.json`, which lists the base and the head of every branch.

A push to `datadog` runs the same check and build as a dry run and keeps the
zip for 14 days. The workflow refuses a tag whose release exists, so a bad
release gets the next tag.

`datadog.py next-tag` prints the tag the head of `datadog` takes next, from
the tags that exist, the base, and upstream's releases (fetched, or read
from `--releases`); `--prefix` prints `v<release>-dd.<YYYYMMDD>`, which the
workflow requires of a pushed tag. When the repository variable
`DATADOG_RELEASE_AUTO_TAG` is `true`, a push to `datadog` whose check and
build pass also runs the job `tag`, which waits for a reviewer of the
environment `datadog-release-tag` to approve it, then pushes that tag as
dd-octo-sts, under `.github/chainguard/datadog-release.tag.sts.yaml` of
`master`. The tag runs the workflow again, and so publishes the release.
A newer push cancels a tag still waiting, and the job tags nothing when
`datadog` moved on or its head has a tag already.

## Rebase dry run

`datadog.py rebase --dry-run <upstream master>` tries the rebase, then the
sync and the check of the moved branches, without moving a ref or writing
the rebase state: the commits it writes are unsigned and stay unreferenced.
It goes on past a conflicting branch, skips the branches stacked on it,
restacks the branches stacked on one that the sync moved onto the new
datadog state, and syncs again, as one would by hand, and prints a
Markdown report of every conflict, with its stage (`rebase` for a branch
onto upstream, `sync` for a pick onto the branches before it) and its
paths, the branches upstream took, and the commit `datadog` would become;
`--json` writes the same report as JSON. It exits 1 unless the rebase is
clean.

`.github/workflows/datadog-rebase.yaml` runs it every day onto the latest
upstream master, builds and tests the rebased branch as a release would,
and keeps one issue labelled `datadog-rebase` up to date: it opens the
issue when the stack, the build or the tests break, rewrites it on every
run, and closes it when they pass again. GitHub runs a schedule only on
the default branch, `master`, so `.github/workflows/datadog-schedule.yaml`
there calls the workflow at `@datadog`, which runs the tooling of the head
of `datadog`.
