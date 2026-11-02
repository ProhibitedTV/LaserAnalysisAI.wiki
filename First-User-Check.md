# First-user field check

This voluntary 5–10 minute check targets the **next packaged onboarding build**, now preparing as **0.9.0.dev0**. Existing public v0.8.2 downloads predate the walkthrough and practice banner. Use a maintainer-provided candidate identified by its file hash and source revision; record version, target, build channel and source revision from BUILD-INFO.json, plus Help > About LaserLab. Maintainers should verify checksums before supplying candidates, so the walkthrough requires no command prompt. See [release and candidate status](/ProhibitedTV/LaserAnalysisAI/wiki/Release-Status). Source tests and screenshots do not prove native usability or beginner comprehension.

No Python installation, command prompt, account, API key or internet connection is needed for the bundled sample. Internet is needed only to obtain the app or open optional online guidance. Participation is optional; do not collect or submit new personal footage for this check.

## Try the app

1. Extract the entire candidate archive for your computer. Keep sample_media with the app. Open **LaserLab** (on Windows, **LaserLab.exe**, rather than LaserLabCLI.exe).
2. Find **How it works**, close the walkthrough, and reopen it through **Help > First-time walkthrough**. Does the first screen make sense without reading GitHub?
3. Choose **Run bundled demo** and wait for Review. Confirm the **Practice demo** notice. The public clips are practice fixtures, not a matched scientific experiment.
4. Inspect a proposed shape and an OCR attempt, if available. OCR is a software guess, not proof of a message. In a candidate including merged [PR #64](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/64) (**primary-metric-v1**), incomplete primary OCR should say **Unscored OCR**, while successful empty recognition can show zero; neither validates language. The demo still remains practice footage. Source roles should stay hidden until **Mark review complete** and an explicit **Unblind and compare** action. In candidates including [PR #63](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/63), Review scrolls inside the window: try a shorter window, scroll down to the annotation controls and back up to the review buttons. Record any controls you cannot reach.
5. Choose **Try your own footage**, then cancel the folder dialog. The same demo should remain open. Try again and select a different, empty personal experiment folder. Only then should a recording picker appear; canceling it should add no recording.
6. If you already have authorized recordings, choose **Laser recording** and add a file. Confirm the prompt for **Matched comparison (same setup)**. Unknown equipment details should stay unknown. One matched pair remains descriptive; more frames are not independent repeats. Review Pair Quality before interpreting a real comparison.
7. Reopen the saved demo through **Open existing experiment** or **File > Open Recent**. Its practice label should return. Export a local review ZIP with source media unchecked. Confirm the practice warning in the report and ZIP README.txt. No upload should occur.
8. Open **Help > System Check**. Missing optional Tesseract should be explained as unavailable. Try **Export Support Bundle** locally and inspect diagnostics.json and laserlab.log before sharing. In a candidate including merged [PR #65](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/65), diagnostics identify **filesystem-paths-v2**, and export completion reminds you to review the contents. Path redaction does not guarantee anonymity; remove any remaining private text. For launch, file or codec problems, use [Troubleshooting](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting) or **Help > Report a problem**. Reading guidance requires no GitHub account.
9. If the candidate includes [PR #61](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/61), reopen the unblinded practice demo and choose **Export > Show community data tools > Review local results exchange**. Confirm the practice label and that source hashes/reference IDs default off. Save should require an explicit review acknowledgement; changing an option should clear it. Cancel the preview or destination picker and confirm no export is created. No personal recording or provider submission is needed for this check.
10. Optional online check for a candidate including [PR #62](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/62): under the same community tools, confirm public catalog saving starts off. If you choose to test it, enable saving and explicitly refresh public protocols, then open the saved copy. The picker should identify a saved copy with the same retrieval time and a 24-hour expiry. Turn saving off to stop cache use, or choose **Clear saved catalogs** to remove the saved copies. No personal recordings, provider key or submission are needed; the bundled-demo check still works without internet.

## Tell us what confused you

- What did you expect the app to do?
- Which screen, label or step was confusing?
- Did you practice with the demo or compare your own recordings?
- What would have made the next step clearer?
- Can you distinguish **not tested** from **no signal**? Not tested means the needed measurements/comparison/design were not established; no signal means a supported comparison did not clear its threshold. Neither settles a broader claim about origin or meaning.

Record pass/fail, the exact step, expected behavior and actual behavior. If you choose to report a problem, use the [issue forms](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/new/choose), referencing #48 and the build identifier. Remove private filenames, paths, participant details, personal stories, keys and identifiers from screenshots/diagnostics. Never request or attach volunteers' personal recordings.

## Acceptance boundaries

Maintainers record Python/CI, headless packaging, native visual interaction and willing-volunteer results separately. A platform pass or volunteer result must describe work that actually occurred. Repeated demos, cancellations, failure recovery and preserved personal experiments need explicit checks. Keep #48 open until packaged field acceptance is complete; do not publish a release solely because source tests pass.
