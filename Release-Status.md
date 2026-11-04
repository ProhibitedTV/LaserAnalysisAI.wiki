# Release and candidate status

The current public release is **v0.8.2**. The **v0.9.1** release is staged as a draft with four verified ZIPs, four checksum files and release notes. [Public release v0.8.2](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.8.2)

## Qualification candidates

[PR #67](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/67) adds source-identified, immutable candidate archives. [Merged PR #68](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/68) fixes native bundled-demo codec compatibility and checks source demo decoding before freezing.

The v0.9.1 tag points to source `a1e1a777e675c8261d1bc4b5cf98dbced83a9c22`. Both Python CI jobs passed. All four tagged packages passed the offscreen dashboard render, demo, resource, diagnostic and benchmark checks. Each downloaded draft ZIP matched its sidecar and every internal file checksum. [Tagged qualification run](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912)

| Target | Candidate artifact | Headless package checks | Native walkthrough |
| --- | --- | --- | --- |
| Windows x86_64 | [Download wrapper](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912/artifacts/13294387251) | Passed | Launch observed, walkthrough pending |
| Linux x86_64 | [Download wrapper](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912/artifacts/13294128198) | Passed | Virtual X11 launch passed, walkthrough unverified |
| macOS Intel | [Download wrapper](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912/artifacts/13293997656) | Passed | Unverified |
| macOS ARM64 | [Download wrapper](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41769118912/artifacts/13294232832) | Passed | Unverified |

Earlier Linux and Intel macOS demo failures were reproduced before freezing with newer OpenCV wheels. The corrected 4.12.0.88 baseline also [decoded every public fixture on all four targets](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41465790307). Future codec updates have a separate manual compatibility probe and must still pass full package qualification.

The verified v0.9.1 Windows draft opened a LaserLab window. Desktop capture timed out on the initial and fresh-binding attempts. The walkthrough still needs visual interaction and a first-user result.

The earlier v0.9.0 Linux ZIP aborted while loading OpenCV’s Qt platform plugin. PR #71 removed that conflict and added a check that starts the dashboard from the extracted Linux ZIP on Ubuntu 24.04. The tagged v0.9.1 ZIP passed that check with the Qt X11 runtime packages installed. Use v0.9.1 for further qualification. [Earlier reproduction](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41767162223) · [PR #71](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/71) · [Linux prerequisites](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting#linux-v091-on-ubuntu-2404)

Check `BUILD-INFO.json` for version, target, source revision and build channel. The bundle contains `SHA256SUMS` and the separate `.zip.sha256` identifies the native archive. If downloading an Actions artifact, extract the outer wrapper to obtain the native ZIP and its checksum, then extract the native ZIP to obtain the app and sample_media folder.

Use a separate candidate folder and the bundled practice demo. Do not request or submit personal recordings for qualification. Follow the [first-user field check](/ProhibitedTV/LaserAnalysisAI/wiki/First-User-Check) and review any support bundle before sharing it.

## What still gates publication

Integration, UI and CI checks must pass before publication. Native capture has repeatedly failed during earlier Windows qualification attempts, and no volunteer pass is inferred. Current observations and remaining criteria are tracked in [#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48), with beginner/comprehension work in [#44](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/44) and [#47](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/47).

Tag builds must match the application version and exact source commit, and stage a draft rather than publishing automatically. The actual draft assets require qualification before promotion; rebuilding after acceptance requires requalification. See the [maintainer release procedure](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/release_qualification.md). Veilbreak contribution permissions and researcher acceptance remain separate work under [#41](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/41).
