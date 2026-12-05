# renovate-config

Shared [Renovate](https://docs.renovatebot.com) presets for `brzzdev` repos, so a policy change is one
commit here rather than one PR per repo.

Public because a preset in a private repo only resolves where the Renovate app is also installed on that
repo. There is nothing secret in a preset.

## Presets

| Preset | Extend with | For |
| --- | --- | --- |
| `default.json` | `github>brzzdev/renovate-config` | Everything. `config:recommended`, Dependency Dashboard off, GitHub Actions pinned to commit SHAs and tracked by full version, supported updates held for three days, minor and patch updates automerged once every check is green (0.x minors excluded), npm and GitHub Actions non-major updates each grouped into one PR. |
| `rust.json` | `github>brzzdev/renovate-config:rust` | Rust crates. Adds monthly lockfile maintenance, so `Cargo.lock` keeps up with transitive releases. |
| `swift.json` | `github>brzzdev/renovate-config:swift` | Swift apps and packages. Adds the Point-Free grouping. |
| `no-ci.json` | `github>brzzdev/renovate-config:no-ci` | Repos with no CI. Ignores checks, so automerge doesn't wait forever for a green that never comes. Drop it once the repo gains CI. |
| `automerge.json` | `github>brzzdev/renovate-config:automerge` | Kept only so repos that still extend it resolve; automerge is in the baseline. |

Renovate merges minor and patch PRs itself, rather than turning on GitHub's auto-merge, because GitHub
waits only for the checks a ruleset requires. Renovate waits for every check on the branch, required or
not, so a red test job holds the merge even where no ruleset mentions it. It merges on a later run once the
checks go green, not the moment they do, and at most one PR per run: each merge moves the base, so Renovate
rebases every other automerge branch and their checks start over. A backlog of N automergeable PRs takes
about N runs. A `no-ci` repo merges in the same run, and up to two PRs per run. The hosted app runs a repo
roughly every four hours, and daily until its first Renovate PR merges
([job scheduling](https://docs.renovatebot.com/mend-hosted/job-scheduling/)).

Keep `internalChecksAsSuccess` off. Renovate's own `renovate/*` checks pass as soon as the release-age hold
clears, and with it on they alone would read as green, so a PR could merge before the repo's CI had
reported. The same rule is why a repo without CI needs `no-ci`: a branch with only Renovate's checks never
reads as green. A repo whose only workflow is filtered by `paths` stalls a PR the same way when the update
touches none of them.

Majors, 0.x minors, and lockfile maintenance are never automerged. A refreshed lockfile gets no release-age
check, so it could land a crate published minutes earlier.

The three-day hold applies to every supported update, including majors and 0.x minors that still need
human review, and also clears pnpm 11's one-day release-age check on lockfile entries. Renovate raises
security updates immediately without applying the hold. An update whose release has no timestamp is held
forever, and with the Dependency Dashboard off nothing says so. That covers a Swift or Cargo dependency on
a Git host other than GitHub or GitLab (the `git-tags` datasource) and some Docker registries.

A GitHub Action update is dated by its tag's commit, so a tag force-pushed to new code passes the hold at
once. That is why actions track full versions, and why pin and `digest` PRs never automerge: a `digest`
update only comes from a re-pointed tag, and the first pin of a floating major like `@v7` skips the age
check.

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
