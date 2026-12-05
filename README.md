# renovate-config

Shared [Renovate](https://docs.renovatebot.com) presets for `brzzdev` repos, so a policy change is one
commit here rather than one PR per repo.

Public because a preset in a private repo only resolves where the Renovate app is also installed on that
repo. There is nothing secret in a preset.

## Presets

| Preset | Extend with | For |
| --- | --- | --- |
| `default.json` | `github>brzzdev/renovate-config` | Everything. `config:recommended`, Dependency Dashboard off, GitHub Actions pinned to commit SHAs and tracked by full version, supported updates held for three days, every update but GitHub Actions `digest` automerged once every check is green, npm and GitHub Actions non-major updates each grouped into one PR. |
| `rust.json` | `github>brzzdev/renovate-config:rust` | Rust crates. Adds monthly lockfile maintenance, so `Cargo.lock` keeps up with transitive releases. |
| `swift.json` | `github>brzzdev/renovate-config:swift` | Swift apps and packages. Adds the Point-Free grouping. |
| `no-ci.json` | `github>brzzdev/renovate-config:no-ci` | Repos with no CI. Ignores checks, so automerge doesn't wait forever for a green that never comes, and keeps majors and package replacements manual. Drop it once the repo gains CI. |
| `automerge.json` | `github>brzzdev/renovate-config:automerge` | Empty, kept only so repos that still extend it resolve. Delete it once none do. |

Renovate merges its PRs itself, rather than turning on GitHub's auto-merge, because GitHub waits only for the
checks a ruleset requires. Renovate waits for every check on the branch, required or not, so a red test job
holds the merge even where no ruleset mentions it. It merges on a later run once the checks go green, not the
moment they do, and at most one PR per run: each merge moves the base, so Renovate rebases every other
automerge branch and their checks start over. A backlog of N automergeable PRs takes about N runs. A `no-ci`
repo merges in the same run, and up to two PRs per run. The hosted app runs a repo roughly every four hours,
and daily until its first Renovate PR merges
([job scheduling](https://docs.renovatebot.com/mend-hosted/job-scheduling/)).

Keep `internalChecksAsSuccess` off. Renovate's own `renovate/*` checks pass as soon as the release-age hold
clears, and with it on they alone would read as green, so a PR could merge before the repo's CI had
reported. The same rule is why a repo without CI needs `no-ci`: a branch with only Renovate's checks never
reads as green. A repo whose only workflow is filtered by `paths` stalls a PR the same way when the update
touches none of them.

Everything automerges on green except GitHub Actions `digest` updates, and in a `no-ci` repo, majors and
package replacements. CI is the only gate, so a break it doesn't cover lands on `main`. A refreshed lockfile
gets no release-age check, so it can land a crate published minutes earlier; that risk is accepted, as for
any transitive patch.

The three-day hold applies to every supported update, and also clears pnpm 11's one-day release-age check on
lockfile entries. Renovate raises security updates immediately without applying the hold. An update whose
release has no timestamp is held forever, and with the Dependency Dashboard off nothing says so. That covers a
Swift or Cargo dependency on a Git host other than GitHub or GitLab (the `git-tags` datasource), and a Docker
image version from any registry but Docker Hub. Pins and digests are the exception: with no timestamp they
pass unheld, so a Docker digest from GHCR or ECR automerges on green at once.

A GitHub Action update is dated by its tag's commit, so a tag force-pushed to new code passes the hold at
once. That is why actions track full versions, and why action `digest` PRs never automerge: one comes from a
re-pointed tag, which green CI can't detect, or from new commits on a branch an action is pinned to. They get
their own group so they never hold back the rest. A pin records the commit its tag already points at, so the
code that runs doesn't change and pins automerge. Neither carries a release timestamp of its own: Renovate
holds them against their version's timestamp where it has one, and `timestamp-optional` stops their
`renovate/stability-days` check pending forever.

A repo that needs nothing else is the whole file:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>brzzdev/renovate-config:swift"]
}
```

Policy lives here. A rule that would hold for more than one repo, such as grouping an ecosystem's updates,
goes in a preset, even when only one repo needs it today. A repo's own `renovate.json` extends presets, `no-ci`
included when it has no CI, and adds only rules about that repo, such as pinning a dependency it can't
move yet or ignoring a vendored path, where the reason for them is next to the code they protect.

## Changing a preset

It applies to every repo on their next Renovate run, with no PR anywhere. Renovate caches resolved presets
for a short while, so a change is not always instant.
