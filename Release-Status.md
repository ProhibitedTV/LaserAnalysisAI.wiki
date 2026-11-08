# Release and candidate status

**v0.9.3 is the latest public release**, published on November 8, 2026. It contains safer saved-experiment opening and sealed-review recovery from PR #79. [Release notes and downloads](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.3)

## Download and qualification

Extract the complete ZIP for your operating system and CPU. Each download has an adjacent SHA-256 sidecar, and each bundle contains `BUILD-INFO.json` and `SHA256SUMS`. No Python installation is required for the native desktop app.

| Target | Download | Archive checksum | Headless package checks | Interactive walkthrough |
| --- | --- | --- | --- | --- |
| Windows x86_64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.3/LaserLab-v0.9.3-windows-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.3/LaserLab-v0.9.3-windows-x86_64.zip.sha256) | Passed | Unverified |
| Linux x86_64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.3/LaserLab-v0.9.3-linux-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.3/LaserLab-v0.9.3-linux-x86_64.zip.sha256) | Passed; extracted virtual-X11 launch passed | Unverified |
| macOS Intel | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.3/LaserLab-v0.9.3-macos-x86_64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.3/LaserLab-v0.9.3-macos-x86_64.zip.sha256) | Passed | Unverified |
| macOS ARM64 | [ZIP](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.3/LaserLab-v0.9.3-macos-arm64.zip) | [SHA-256](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/download/v0.9.3/LaserLab-v0.9.3-macos-arm64.zip.sha256) | Passed | Unverified |

[PR #79](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/79) implements the recovery fixes and prepares the patch version. Tag `v0.9.3` identifies source `e0b84ffd1fdd5be543e97fcdec5861eaa5345e76`, tree `19b1b210c9617719c6c9a353e5f36eb259455f70`. All 340 tests passed on each of Python 3.10 and 3.11, and final-revision review completed without findings. All four builds passed dashboard rendering, resource lookup, bundled-demo, diagnostic and benchmark checks. The extracted Linux ZIP opened under virtual X11 with the documented Ubuntu runtime libraries. [Tagged qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42526091543) · [Main CI](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42526069281)

Independent download verification matched all eight attached GitHub asset digests, all four archive sidecars, all 58 internal file hashes and the clean tagged source identity. Publication retained those exact assets. All eight public download URLs returned HTTP 200 after publication. The Windows ZIP SHA-256 is `b77fa720ac0892fe77f44ff861845357b93cd04c240254c55a02ca4000168b0d`.

## Open acceptance checks

The maintainer authorized publication of v0.9.3 with the Windows interactive first-user walkthrough still unverified. The release notes disclose this gap. Capture attempts on earlier builds timed out. No interactive or volunteer acceptance is inferred for v0.9.3 from automated checks or earlier launch observations. [#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48) remains open, along with beginner completion [#44](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/44) and first-user comprehension [#47](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/47).

Use the bundled practice demo and the [first-user field check](/ProhibitedTV/LaserAnalysisAI/wiki/First-User-Check). Do not request or submit personal recordings for qualification. Review support bundles before sharing. Linux prerequisites remain in [Troubleshooting](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting#linux-v091-on-ubuntu-2404). Provider contribution permissions and willing-researcher acceptance remain separate work under [#41](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/41).

## Earlier qualification

- v0.9.2 remains a [previous public release](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.2), with guarded task completion and stricter smoke checks. Its exact Windows package opened a window, but both capture attempts timed out. [Tagged qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42508250654)
- v0.9.1 remains a [previous public release](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.1). Its [tagged run](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912) passed all four packages, and it was published with the same disclosed walkthrough gap.
- The post-release fixes were first qualified from `a0c97924180375c71d05e3b1b328589da166b127`, whose files match merge `0c4ea6f54b04b4d641f88b067c6eb45391999f9e`. Four candidate archives, their sidecars and all 58 internal hashes were independently verified. The Windows candidate opened a window on November 8, but initial and fresh-binding capture attempts timed out. [Candidate qualification](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/42226449005) · [PR #76](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/76)
- The superseded v0.9.0 Linux ZIP aborted while loading OpenCV's Qt platform plugin. [PR #71](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/71) removed that conflict and added extracted Linux startup checks. [Earlier reproduction](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41767162223)

## Future releases

Tag builds must match the application version and exact source commit, and stage a draft rather than publishing automatically. Qualify the actual draft assets before promotion; rebuilding after acceptance requires requalification. Record Python/CI, headless packaging, interactive and volunteer results separately. Follow the [maintainer release procedure](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/release_qualification.md).
