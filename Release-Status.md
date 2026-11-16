# Release and candidate status

**v0.9.5 is the latest public release**, published on November 15, 2026 (America/Denver). It preserves the active workspace on failed demos, confines saved review paths and protects research data during review ZIP export. [Release notes and downloads](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.5)

## Download and qualification

Extract the complete ZIP for your operating system and CPU. No Python installation is required. Each download has a SHA-256 sidecar; each bundle contains BUILD-INFO.json and SHA256SUMS.

| Target | Download | Archive checksum | Headless package checks | Interactive walkthrough |
| --- | --- | --- | --- | --- |
| Windows x86_64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.5/LaserLab-v0.9.5-windows-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.5/LaserLab-v0.9.5-windows-x86_64.zip.sha256) | Passed | Unverified |
| Linux x86_64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.5/LaserLab-v0.9.5-linux-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.5/LaserLab-v0.9.5-linux-x86_64.zip.sha256) | Passed; extracted virtual-X11 startup passed | Unverified |
| macOS Intel | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.5/LaserLab-v0.9.5-macos-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.5/LaserLab-v0.9.5-macos-x86_64.zip.sha256) | Passed | Unverified |
| macOS ARM64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.5/LaserLab-v0.9.5-macos-arm64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.5/LaserLab-v0.9.5-macos-arm64.zip.sha256) | Passed | Unverified |

Source is `df0a994bcd985fe49bda6adda897c488c4f21e8f`, tree `781fc664ca68f14f0de8c6e1858dc2b3a84a1903`. PRs [#81](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/81), [#82](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/82), [#83](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/83) and [#84](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/84) provide the fixes. Final-source review completed without findings. All **361 tests passed on each supported Python version**, with GUI, CLI, fixture, benchmark and protocol smokes. All four native builds passed packaged dashboard rendering, resources, bundled demo, diagnostics and synthetic benchmark checks. [Tagged qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/43793049048) · [Main CI](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/43793012281)

Independent verification matched all eight GitHub asset digests, all four sidecars, all 58 internal file hashes and the exact clean tagged source identity. Publication retained the verified assets; all eight unauthenticated download checks returned HTTP 200. The Windows ZIP SHA-256 is `946d2e5263932a22e80623784890fa3754976ea0f64d67f4a33c67217693c541`.

The exact extracted Windows CLI also refused all seven protected destinations, including an original image during blinded review. Normal ZIP replacement succeeded. A forced Windows file-lock replacement failure preserved the earlier ZIP and removed staging files. Saved research files and the sealed map remained unchanged; the ZIP omitted sealed source identifiers and the private map. These are packaged CLI checks, separate from native UI acceptance.

## Review export recovery

ZIPs are staged beside their destination, flushed and synced, then replaced only after completion. Existing complete exports survive write or replacement failure. Use a separate export folder; experiment/exports/ is supported. The manifest, all analysis runs, imported frames, original source files and original image-set directories are protected destinations.

During blinded review, source protection reads an integrity-checked sealed map solely to prevent overwrites. It does not unblind the review or add private source paths to the ZIP. If that map is missing, changed or inconsistent, export stops. Restore the matching saved experiment/run from a backup or choose another experiment. Do not edit hidden run files to bypass this check.

## Development source after v0.9.5

[PR #86](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/86) fixes [#85](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/85): GUI candidate previews now share image-path validation with review ZIP export. Previews must stay in the selected run; legacy imported-frame fallback requires unblinding and remains inside the experiment. Invalid or changed saved selections clear old previews. All 367 tests passed on each supported Python version, all smokes passed and final-source review found no issues. [Final PR CI](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/43803767241)

This correction is merged into main at `97b2b202e99e424c0f3b608b9fbae710c7961771`. Existing public v0.9.5 packages are unchanged; no new native release is claimed for this follow-up.

## Open acceptance checks

Publication follows the maintainer's authorization with the interactive gap disclosed. Native first-user walkthroughs and volunteer acceptance remain **unverified**. [#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48) is now the canonical field-acceptance issue. The exact remaining beginner demo and results-comprehension criteria from [#44](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/44) and [#47](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/47) were transferred there, still unchecked; those two issues are closed as duplicates.

A November 15 recheck of the exact v0.9.5 Windows release opened a dashboard window and exposed Start controls through accessibility. Initial capture returned `FrameArrived timed out: timed out waiting on channel`; fresh-window retry returned `window capture timed out: timed out waiting on channel`. An accessibility-only How it works action returned `coordinate input geometry is unavailable`; refreshed state still showed Start. Both Windows executables still match their qualified checksums. No native walkthrough, demo completion or beginner pass is established.

Use the bundled practice demo and [first-user field check](/ProhibitedTV/LaserAnalysisAI/wiki/First-User-Check). No personal footage is needed. Review support exports before sharing. Provider contribution permission and willing-researcher acceptance remain separate work under [#41](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/41).

## Earlier qualification

- v0.9.4 remains an **unpublished qualification draft**. Automated builds and hashes passed, but its exact frozen Windows CLI reproduced an original-image overwrite during blinded export. PR #84 corrected that gap; the tag and artifacts are retained for diagnosis. Use v0.9.5.
- [v0.9.3](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.3) is a previous public release with saved-experiment recovery fixes. Its Windows walkthrough remained unverified.

- v0.9.2 remains a [previous public release](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.2), with guarded task completion and stricter smoke checks. Its exact Windows package opened a window, but both capture attempts timed out. [Tagged qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42508250654)
- v0.9.1 remains a [previous public release](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.1). Its [tagged run](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912) passed all four packages, and it was published with the same disclosed walkthrough gap.
- The post-release fixes were first qualified from `a0c97924180375c71d05e3b1b328589da166b127`, whose files match merge `0c4ea6f54b04b4d641f88b067c6eb45391999f9e`. Four candidate archives, their sidecars and all 58 internal hashes were independently verified. The Windows candidate opened a window on November 8, but initial and fresh-binding capture attempts timed out. [Candidate qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226449005) · [PR #76](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/76)
- The superseded v0.9.0 Linux ZIP aborted while loading OpenCV's Qt platform plugin. [PR #71](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/71) removed that conflict and added extracted Linux startup checks. [Earlier reproduction](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41767162223)

## Future releases

Tag builds must match the application version and exact source commit, and stage a draft. Qualify the actual draft assets before promotion; rebuilding requires requalification. Keep automated, interactive and volunteer results distinct. Follow the [maintainer release procedure](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/release_qualification.md).
