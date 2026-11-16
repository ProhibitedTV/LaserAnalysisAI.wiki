# First-user field check

This voluntary 5–10 minute check uses the **published v0.9.5 desktop release**. Record the version, target, build channel and source revision from `BUILD-INFO.json`, plus the version shown under Help > About LaserLab. Maintainers verify the checksums before supplying the archive, so the walkthrough requires no command prompt. [Download v0.9.5](https://github.com/ProhibitedTV/LaserAnalysisAI/releases/tag/v0.9.5) · [Qualification status](/ProhibitedTV/LaserAnalysisAI/wiki/Release-Status)

No Python installation, command prompt, account, API key or internet connection is needed for the bundled sample. Internet is needed only to obtain the app or open optional online guidance. Participation is optional; do not collect or submit new personal footage for this check.

## Try the app

1. Extract the entire release archive for your computer. Keep sample_media with the app. Open **LaserLab** (on Windows, **LaserLab.exe**, rather than LaserLabCLI.exe).
2. Find **How it works**, close the walkthrough, and reopen it through **Help > First-time walkthrough**. Does the first screen make sense without reading GitHub?
3. Choose **Run bundled demo** and wait for Review. Confirm the **Practice demo** notice. The public clips are practice fixtures, not a matched scientific experiment.
4. Inspect a proposed shape and an OCR attempt, if available. OCR is a software guess, not proof of a message. Incomplete primary OCR should say **Unscored OCR**, while successful recognition that finds no text can show zero. The demo remains practice footage. Source roles should stay hidden until **Mark review complete** and an explicit **Unblind and compare** action. Try a shorter window, scroll down to the annotation controls and back up to the review buttons. Record any controls you cannot reach.
5. Choose **Try your own footage**, then cancel the folder dialog. The same demo should remain open. Try again and select a different, empty personal experiment folder. Only then should a recording picker appear; canceling it should add no recording.
6. If you already have authorized recordings, choose **Laser recording** and add a file. Confirm the prompt for **Matched comparison (same setup)**. Unknown equipment details should stay unknown. One matched pair remains descriptive; more frames are not independent repeats. Review Pair Quality before interpreting a real comparison.
7. Reopen the saved demo through **Open existing experiment** or **File > Open Recent**. Its practice label should return. Export a local review ZIP with source media unchecked. Confirm the practice warning in the report and ZIP README.txt. No upload should occur.
8. Open **Help > System Check**. Missing optional Tesseract should be explained as unavailable. Try **Export Support Bundle** locally and inspect diagnostics.json and laserlab.log before sharing. Export completion should remind you to review the contents. Path redaction does not guarantee anonymity; remove any remaining private text. For launch, file or codec problems, use [Troubleshooting](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting) or **Help > Report a problem**. Reading guidance requires no GitHub account.
9. Reopen the unblinded practice demo and choose **Export > Show community data tools > Review local results exchange**. Confirm the practice label and that source hashes/reference IDs default off. Save should require an explicit review acknowledgement; changing an option should clear it. Cancel the preview or destination picker and confirm no export is created. No personal recording or provider submission is needed for this check.
10. Optional online check: under the same community tools, confirm public catalog saving starts off. If you choose to test it, enable saving and explicitly refresh public protocols, then open the saved copy. The picker should identify a saved copy with the same retrieval time and a 24-hour expiry. Turn saving off to stop cache use, or choose **Clear saved catalogs** to remove the saved copies. No personal recordings, provider key or submission are needed; the bundled-demo check still works without internet.

## Task-completion check

For v0.9.5, try closing the dashboard while the bundled demo is still running. It should stay open and ask you to wait. Once the task finishes, closing should work normally; reopen the saved demo through **File > Open Recent**. If the demo finished before you tried closing, record that the busy-close check was not exercised.

## Saved-experiment recovery check

For the v0.9.5 saved-experiment check, leave the demo open, choose **Open existing experiment**, and select a separate empty test folder. LaserLab should explain that this is not a saved experiment and keep the demo open. The selected folder should remain empty. **Create / Open** and **Analyze my footage** are the choices for starting a new experiment.

## Review-export recovery check

For v0.9.5, use the practice demo to save a review ZIP into a separate export folder. Save to the same ZIP again and confirm replacement when prompted. The resulting ZIP should open and contain report.html and README.txt. Exporting into an experiment/exports/ folder is supported.

If saving reports a write or replacement error, an earlier complete ZIP should remain readable. Close any app holding the destination open and retry. The exporter should refuse destinations inside saved analysis runs, imported frames or original image-set folders, and refuse the manifest or original recording itself. Record the error and choose a separate export folder; use practice data for any failure checks.

## Tell us what confused you

- What did you expect the app to do?
- Which screen, label or step was confusing?
- Did you practice with the demo or compare your own recordings?
- What would have made the next step clearer?
- Can you distinguish **not tested** from **no signal**? Not tested means the needed measurements/comparison/design were not established; no signal means a supported comparison did not clear its threshold. Neither settles a broader claim about origin or meaning.

Record pass/fail, the exact step, expected behavior and actual behavior. If you choose to report a problem, use the [issue forms](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/new/choose), referencing #48 and the build identifier. Remove private filenames, paths, participant details, personal stories, keys and identifiers from screenshots/diagnostics. Never request or attach volunteers' personal recordings.

## Acceptance boundaries

[#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48) is the canonical field-acceptance issue. Onboarding #44 and results-language #47 were closed as duplicates after their exact remaining criteria were transferred to #48, still unchecked. A tester must complete the native demo and explain demo versus real comparison and the meaning of a null result; no such result is inferred from source tests.

Maintainers record Python/CI, headless packaging, native visual interaction and willing-volunteer results separately. A platform pass or volunteer result must describe work that actually occurred. Repeated demos, cancellations, failure recovery and preserved personal experiments need explicit checks. Keep #48 open until packaged field acceptance is complete; do not publish a release solely because source tests pass.
