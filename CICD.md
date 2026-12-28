# CI/CD

HallPass is a SwiftPM package plus a SwiftUI app in one repository — no
`.xcodeproj` — so its CI builds and tests with `swift build` / `swift test`,
then proves the packaging path by running `scripts/build-app.sh --universal`
into `dist/HallPass.app`. The release workflow does the same on a tag and
publishes an unsigned, ad-hoc-codesigned `.zip` and `.dmg` as a GitHub Release.

**Mac jobs.** GitHub has few Mac machines, so the Mac jobs run only for releases and
when started by hand (`gh workflow run ci.yml --ref <branch>`). On pull requests and
pushes to `main` they are skipped.

## Workflows

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `.github/workflows/ci.yml` | Manual dispatch; skipped on pull requests and pushes to `main` | License/bundle-id assertions, `swift build`, `swift test`, universal `.app` assembly on a pinned Xcode toolchain. |
| `.github/workflows/zai-code-review.yml` | Pull requests (opened / reopened / synchronize / ready for review) | Automated review pass with GLM 5.3 (deep) and StepFun step-5 (fast tier). |
| `.github/workflows/release.yml` | Pushing a `v*` tag (e.g. `v1.2.0`) | Re-run tests, build the universal `.app`, package `.zip` + `.dmg`, publish a GitHub Release, then byte-compare the published assets. |

## Continuous integration (`ci.yml`)

One job on `macos-26` selecting **Xcode 26.0** via `maxim-lobanov/setup-xcode` —
pinned so a runner-image bump can't silently change the toolchain. In-progress
runs for the same *PR branch* are cancelled on a new push; main-branch runs are
never cancelled.

Third-party actions are pinned to immutable commit SHAs for the same reason
`zai-code-review.yml` pins its action.

After packaging, CI launches the actual app with `--demo` and exercises mouse
selection, text/draft undo, editing, review, JSON export/import, preview apply,
search focus, resizing, fullscreen, inspector, and Window-menu/Dock reopening.
This requires Accessibility access and never applies system network settings.
Both debug and release tests run; the latter catches optimized C-buffer
lifetime errors that a debug build can hide.

CI also builds the documented host-architecture app, captures light/dark
appearances, and restores the runner's original appearance. A CI-owned private
recovery fixture checks unchanged legacy values and close/quit cancellation in
a normal launch. Its bytes are checked afterward; no privileged load or apply
is invoked. Existing recovery files are never overwritten by fixture setup.

The `HallPass-macos-universal` artifact retains the app ZIP, window/desktop,
host-build, dark, and recovery screenshots, plus launch logs. Failure captures
remain available for diagnosis. Window capture uses `scripts/window-number.swift`
to select the app's largest visible normal window.

`workflow_dispatch` is enabled. It was added family-wide when GitHub throttled
webhook delivery during an Actions incident and `pull_request` events stopped
starting workflows at all; dispatch goes through the API instead. It is worth
keeping regardless — re-running CI no longer needs an empty commit.

### Running CI checks locally

```sh
swift build
swift test
./scripts/build-app.sh --universal
```

This requires Xcode 26 to match CI.

To repeat the UI check, quit HallPass, then run:

```sh
open dist/HallPass.app --args --demo
osascript scripts/check-preview.applescript
```

## PR review (`zai-code-review.yml`)

Identical to the workflow in every other repo in the family, including its
hardening:

- It is a `pull_request_target` workflow, which exposes repository secrets and a
  write-capable token, so it **only runs for branches in this repository** —
  never for a fork's.
- The third-party action is pinned to an immutable commit rather than a moving tag.
- One review per PR at a time; a superseded review of an outdated diff is cancelled.
- `ZAI_API_KEY` is required; `STEPFUN_API_KEY` is optional —
  empty secrets keep the dedicated fast tier and the outage fallback disabled.
- Note: because `pull_request_target` reads the workflow from the base branch, a
  PR that introduces this file is not itself reviewed; reviews start with the
  next PR.

Findings are advice, not a gate. `CLAUDE.md` in this repo describes how to
triage them — apply, decline with recorded reasons, or refute with evidence —
and when to stop.

## Releases (`release.yml`)

```sh
scripts/release.sh 1.2.0 --push   # bump Info.plist + README marker, commit, tag v1.2.0, push
```

The tag triggers `release.yml`, which gates publication on `swift test`, builds
the universal `.app` via `scripts/build-app.sh --universal`, stamps
`CFBundleVersion` with the run number and `CFBundleShortVersionString` with the
tag version, then packages `HallPass-<vX.Y.Z>-macos-universal.zip` and
`.dmg`. A post-publish step downloads what GitHub actually serves and
byte-compares it against the build output, removing a mismatched asset rather
than serving it.

**Why unsigned.** The app is ad-hoc signed (`codesign --sign -`), which Apple
Silicon requires to launch, but carries no Developer ID signature and is not
notarized — CI needs no Apple credentials this way, and macOS Gatekeeper warns
on first launch. The release notes tell users how to open it. Nothing here
precludes adding Developer ID signing later; the workflow's only change would
be in the sign step.
