# Release and candidate status

The current published native release is [v0.8.2](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.8.2). It retains its original behavior. Development source is **0.9.0.dev0** and includes the newer onboarding, independent-pair inference, OCR-validity and support features described elsewhere in this Wiki.

## Qualification candidates

[PR #67](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/67) adds source-identified, immutable candidate archives. [Merged PR #68](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/68) fixes native bundled-demo codec compatibility and checks source demo decoding before freezing.

The [current qualification run](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41465977412) targets source `3cc29d781b5d16c9fb4be345e39998e1d650e545`, whose files exactly match merged main commit `fdf848c24e082b9a457af23dac603641c0f1b915`. Both supported Python suites passed 323 tests each, and all four source/frozen demo, resource, diagnostic and benchmark checks passed. Actions artifacts are test candidates, not a published stable release. A successful build or offscreen test does not establish interactive usability or beginner comprehension.

| Target | Candidate artifact | Headless package checks | Native walkthrough |
| --- | --- | --- | --- |
| Windows x86_64 | [Download wrapper](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41465977412/artifacts/13153321948) | Passed | Unverified |
| Linux x86_64 | [Download wrapper](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41465977412/artifacts/13153775494) | Passed | Unverified |
| macOS Intel | [Download wrapper](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41465977412/artifacts/13153097385) | Passed | Unverified |
| macOS ARM64 | [Download wrapper](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41465977412/artifacts/13153501193) | Passed | Unverified |

Earlier Linux and Intel macOS demo failures were reproduced before freezing with newer OpenCV wheels. The corrected 4.12.0.88 baseline also [decoded every public fixture on all four targets](https://github.com/ProhibitedTV/LaserAnalysisAI/actions/runs/41465790307). Future codec updates have a separate manual compatibility probe and must still pass full package qualification.

An earlier separate Windows archive from source `94cc088` passed its inner and outer checksum verification and headless package checks. Its native launch produced one LaserLab window, but both screenshot attempts returned `window capture timed out: timed out waiting on channel`, including a fresh-binding retry. No keyboard or pointer inputs were sent, and normal user preferences were unchanged. This does not qualify the current candidates: their native walkthrough and volunteer acceptance remain unverified.

Candidate archives include `candidate-<source revision>` in their names. Check `BUILD-INFO.json` for version, target, source revision and build channel. The bundle contains `SHA256SUMS`; a separate `.zip.sha256` identifies the native archive. Maintainers should verify these before supplying an archive for field testing. If downloading an Actions artifact, its outer wrapper contains the native ZIP and checksum; extract the native ZIP to obtain the app and sample_media folder.

Use a separate candidate folder and the bundled practice demo. Do not request or submit personal recordings for qualification. Follow the [first-user field check](/ProhibitedTV/LaserAnalysisAI/wiki/First-User-Check) and review any support bundle before sharing it.

## What still gates publication

Integration, UI and CI checks must pass before publication. Native capture has repeatedly failed during earlier Windows qualification attempts, and no volunteer pass is inferred. Current observations and remaining criteria are tracked in [#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48), with beginner/comprehension work in [#44](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/44) and [#47](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/47).

Tag builds must match the application version and exact source commit, and stage a draft rather than publishing automatically. The actual draft assets require qualification before promotion; rebuilding after acceptance requires requalification. See the [maintainer release procedure](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/release_qualification.md). Veilbreak contribution permissions and researcher acceptance remain separate work under [#41](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/41).
