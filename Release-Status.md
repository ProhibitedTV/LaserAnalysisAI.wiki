# Release and candidate status

**v0.9.2 is the latest public release**, published on November 8, 2026. It contains the guarded dashboard close and stricter smoke checks from PRs #74 and #76. [Release notes and downloads](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.2)

## Download and qualification

Extract the complete ZIP for your operating system and CPU. Each download has an adjacent SHA-256 sidecar, and each bundle contains `BUILD-INFO.json` and `SHA256SUMS`. No Python installation is required for the native desktop app.

| Target | Download | Archive checksum | Headless package checks | Interactive walkthrough |
| --- | --- | --- | --- | --- |
| Windows x86_64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.2/LaserLab-v0.9.2-windows-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.2/LaserLab-v0.9.2-windows-x86_64.zip.sha256) | Passed | Launch observed; walkthrough unverified |
| Linux x86_64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.2/LaserLab-v0.9.2-linux-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.2/LaserLab-v0.9.2-linux-x86_64.zip.sha256) | Passed; extracted virtual-X11 launch passed | Unverified |
| macOS Intel | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.2/LaserLab-v0.9.2-macos-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.2/LaserLab-v0.9.2-macos-x86_64.zip.sha256) | Passed | Unverified |
| macOS ARM64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.2/LaserLab-v0.9.2-macos-arm64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.2/LaserLab-v0.9.2-macos-arm64.zip.sha256) | Passed | Unverified |

[PR #77](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/77) prepared the patch version. Tag `v0.9.2` identifies source `0b77f2d85727207d9136b07187f3279c5098cb6d`, tree `697d7b6b3c3a29edeb58e11c08f84da3f0340f01`. All 330 tests passed on each of Python 3.10 and 3.11, and final-revision review completed without findings. All four builds passed dashboard rendering, resource lookup, bundled-demo, diagnostic and benchmark checks. The extracted Linux ZIP opened under virtual X11 with the documented Ubuntu runtime libraries. [Tagged qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42508250654) · [Main CI](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42508237974)

Independent download verification matched all eight attached GitHub asset digests, all four archive sidecars, all 58 internal file hashes and the clean tagged source identity. Publication retained those exact assets. All eight public download URLs returned HTTP 200 after publication. The Windows ZIP SHA-256 is `b11a009045a9c806741b5d3a20ba5edc888efb238471b99f66370c9d505143b7`.

## Open acceptance checks

The maintainer authorized publication of v0.9.2 with the Windows interactive first-user walkthrough still unverified. The release notes disclose this gap. After publication, the exact verified Windows archive opened a dashboard window. Initial and fresh-window capture attempts both returned `window capture timed out: timed out waiting on channel`; no UI input or walkthrough pass is claimed. [#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48) remains open, along with beginner completion [#44](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/44) and first-user comprehension [#47](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/47).

Use the bundled practice demo and the [first-user field check](/ProhibitedTV/LaserAnalysisAI/wiki/First-User-Check). Do not request or submit personal recordings for qualification. Review support bundles before sharing. Linux prerequisites remain in [Troubleshooting](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting#linux-v091-on-ubuntu-2404). Provider contribution permissions and willing-researcher acceptance remain separate work under [#41](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/41).

## Earlier qualification

- v0.9.1 remains a [previous public release](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.1). Its [tagged run](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912) passed all four packages, and it was published with the same disclosed walkthrough gap.
- The post-release fixes were first qualified from `a0c97924180375c71d05e3b1b328589da166b127`, whose files match merge `0c4ea6f54b04b4d641f88b067c6eb45391999f9e`. Four candidate archives, their sidecars and all 58 internal hashes were independently verified. The Windows candidate opened a window on November 8, but initial and fresh-binding capture attempts timed out. [Candidate qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226449005) · [PR #76](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/76)
- The superseded v0.9.0 Linux ZIP aborted while loading OpenCV's Qt platform plugin. [PR #71](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/71) removed that conflict and added extracted Linux startup checks. [Earlier reproduction](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41767162223)

## Future releases

Tag builds must match the application version and exact source commit, and stage a draft rather than publishing automatically. Qualify the actual draft assets before promotion; rebuilding after acceptance requires requalification. Record Python/CI, headless packaging, interactive and volunteer results separately. Follow the [maintainer release procedure](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/release_qualification.md).
