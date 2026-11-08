# Release and candidate status

**v0.9.1** is the latest public release. It includes four verified ZIPs, their SHA-256 files, and release notes. [Public release v0.9.1](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.1)

## v0.9.2 draft — November 8, 2026

The patch release is staged as a [maintainer draft](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/untagged-36761ab2a855046f59cf). It includes the guarded dashboard close and stricter smoke checks from PRs #74 and #76. [PR #77](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/77) prepared the version; tag `v0.9.2` points to `0b77f2d85727207d9136b07187f3279c5098cb6d`, tree `697d7b6b3c3a29edeb58e11c08f84da3f0340f01`.

The exact tagged source passed all 330 tests on each of Python 3.10 and 3.11. All four native builds and headless package checks passed, including extracted Linux startup under virtual X11. Independent verification matched all eight attached GitHub asset digests, all four archive sidecars, all 58 internal file hashes and the clean tagged source identity. [Tagged qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42508250654) · [Main CI](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42508237974)

The Windows ZIP SHA-256 is `b11a009045a9c806741b5d3a20ba5edc888efb238471b99f66370c9d505143b7`. The draft notes disclose that its interactive first-user walkthrough remains unverified. Capture failed twice on the preceding qualified candidate, and no native/volunteer acceptance is inferred for this draft. Publication awaits a maintainer decision; the earlier exception applied to v0.9.1. #44, #47 and #48 remain open.

## Release qualification

[PR #67](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/67) adds source-identified, immutable candidate archives. [Merged PR #68](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/68) fixes native bundled-demo codec compatibility and checks source demo decoding before freezing.

The v0.9.1 tag points to source `a1e1a777e675c8261d1bc4b5cf98dbced83a9c22`. Both Python CI jobs passed. All four tagged packages passed the offscreen dashboard render, demo, resource, diagnostic and benchmark checks. The public release carries the verified archives and checksums from the draft. [Tagged qualification run](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912)

| Target | Release archive | Headless package checks | Native walkthrough |
| --- | --- | --- | --- |
| Windows x86_64 | [Download ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.1/LaserLab-v0.9.1-windows-x86_64.zip) | Passed | Launch observed, walkthrough pending |
| Linux x86_64 | [Download ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.1/LaserLab-v0.9.1-linux-x86_64.zip) | Passed | Virtual X11 launch passed, walkthrough unverified |
| macOS Intel | [Download ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.1/LaserLab-v0.9.1-macos-x86_64.zip) | Passed | Unverified |
| macOS ARM64 | [Download ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.1/LaserLab-v0.9.1-macos-arm64.zip) | Passed | Unverified |

Earlier Linux and Intel macOS demo failures were reproduced before freezing with newer OpenCV wheels. The corrected 4.12.0.88 baseline also [decoded every public fixture on all four targets](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41465790307). Future codec updates have a separate manual compatibility probe and must still pass full package qualification.

The verified v0.9.1 Windows package opened a LaserLab window. Desktop capture timed out on the initial and fresh-binding attempts. The walkthrough still needs visual interaction and a first-user result.

The earlier v0.9.0 Linux ZIP aborted while loading OpenCV’s Qt platform plugin. PR #71 removed that conflict and added a check that starts the dashboard from the extracted Linux ZIP on Ubuntu 24.04. The tagged v0.9.1 ZIP passed that check with the Qt X11 runtime packages installed. Use v0.9.1 for further qualification. [Earlier reproduction](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41767162223) · [PR #71](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/71) · [Linux prerequisites](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting#linux-v091-on-ubuntu-2404)

Check `BUILD-INFO.json` for version, target, source revision and build channel. The bundle contains `SHA256SUMS` and the separate `.zip.sha256` identifies the native archive. If downloading an Actions artifact, extract the outer wrapper to obtain the native ZIP and its checksum, then extract the native ZIP to obtain the app and sample_media folder.

Use a separate candidate folder and the bundled practice demo. Do not request or submit personal recordings for qualification. Follow the [first-user field check](/ProhibitedTV/LaserAnalysisAI/wiki/First-User-Check) and review any support bundle before sharing it.

## Open acceptance checks

The maintainer approved publication of v0.9.1 while the Windows walkthrough remained pending. The release notes record that gap. The outstanding native and first-user checks are tracked in [#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48), with beginner and comprehension work in [#44](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/44) and [#47](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/47).

Tag builds must match the application version and exact source commit, and stage a draft rather than publishing automatically. The actual draft assets require qualification before promotion; rebuilding after acceptance requires requalification. See the [maintainer release procedure](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/release_qualification.md). Veilbreak contribution permissions and researcher acceptance remain separate work under [#41](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/41).

## Post-release candidate — November 8, 2026

[PR #74](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/74) keeps the dashboard open until background work and its queued completion finish. [PR #76](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/76) makes smoke checks stop at the first failed native command, fixes the local demo launcher's exit code, and removes its workstation-specific Python default. Both are merged. Public v0.9.1 remains the release listed above; these later changes are available in source and the candidate artifacts below.

The candidate source is `a0c97924180375c71d05e3b1b328589da166b127`. Its files match merged main `0c4ea6f54b04b4d641f88b067c6eb45391999f9e`, with source tree `e23b3d47bf5d1014b0454a589a19e938e143aa04`. All 330 tests passed on Python 3.10 and 3.11, and final-revision code review completed without findings. All four native builds, their headless package checks and the extracted Linux virtual-X11 launch passed. Independent download verification matched the four archive sidecars, all 58 internal file hashes, and each package's clean candidate source identity. [Candidate qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226449005) · [PR CI](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226451409) · [Merged-main CI](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42507330987)

| Target | Candidate artifact |
| --- | --- |
| Windows x86_64 | [Download artifact](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226449005/artifacts/13506781091) |
| Linux x86_64 | [Download artifact](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226449005/artifacts/13506228493) |
| macOS Intel | [Download artifact](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226449005/artifacts/13506985967) |
| macOS ARM64 | [Download artifact](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226449005/artifacts/13505984194) |

These Actions artifacts require GitHub access and expire under GitHub's artifact retention policy. Each contains a native ZIP and its `.sha256` sidecar. Candidate filenames include `candidate-a0c979241803` so they can be distinguished from the published release.

The verified Windows candidate ZIP has SHA-256 `fce774a811a84d81c851c2f913f2eedac990e0691a83020c666f48233e59f571`. It opened a dashboard window on November 8. Capture returned `FrameArrived timed out: timed out waiting on channel`, then `window capture timed out: timed out waiting on channel` after selecting the window again. No walkthrough or volunteer pass is claimed; #44, #47 and #48 remain open.
