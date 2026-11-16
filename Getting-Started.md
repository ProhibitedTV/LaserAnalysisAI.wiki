# Getting Started

LaserLab is designed for curious first-time users as well as people doing repeatable optical experiments.

## 1. Install

Open [GitHub Releases](https://github.com/ProhibitedTV/LaserAnalysisAI/releases) and choose the archive matching your system: Windows x64, Linux x64, Intel macOS, or Apple Silicon macOS (when an archive is available for that release). **Extract the complete archive**, not just the executable; keep its sample_media folder beside the app.

Launch LaserLab.exe (Windows), LaserLab (Linux), or LaserLab.app (macOS). Native bundles do not require a separate Python installation. They are currently unsigned, so review any operating-system security prompt carefully.

## 2. Try the bundled demo

Select **Run bundled demo** (in some development versions this is named **Try sample demo**). The demo checks that the analysis workflow, fixtures, and reports work.

**Important:** bundled public optical clips are educational fixtures, **not a scientifically matched laser/control pair**. Interesting demo detections should never be used as experimental evidence.

## 3. Create a real experiment

Under **Setup**, create or open an experiment folder. In **Add Capture**:
1. Add your recorded laser footage or image folder. Choose its true source role.
2. Add a matched control recorded with nearly identical camera settings, surface, angle, illumination, and beam geometry. See [Recording Matched Controls](/ProhibitedTV/LaserAnalysisAI/wiki/Recording-Matched-Controls).
3. Enter known capture details truthfully. Unknown is better than guessing.
4. Choose an **Analysis Plan** suited to your data: diffraction, speckle, OCR/symbol recovery, or a general anomaly scan.

A source role is used by the software for blinding; labeling a recording "laser" does not itself verify the hardware or any scientific hypothesis.

## 4. Run, inspect, compare

Go to **Run**, review quality warnings and estimate the work, then run the analysis. In **Review**, examine images, crops, and proposed candidate regions **without** seeing source attribution. Save notes before revealing the roles.

v0.9.1 and later have **Run → Check pair quality** (`pair-quality-v1`). It puts mismatches and missing details first, with **Matched**, **Mismatch**, and **Unknown** statuses. Run rechecks the declared pairs and offers **Proceed as exploratory** or **Cancel** when details are unresolved; exploratory analysis withholds significance claims. Consistent checks do not validate the experiment. This feature is not in older native v0.8.2 downloads. See [Recording Matched Controls](/ProhibitedTV/LaserAnalysisAI/wiki/Recording-Matched-Controls) for the limits.

After inspection, **Mark review complete**, then explicitly **Unblind and compare**. Review the matched-control statistics and caveats. An OCR fragment is a detector output, not decoded language.

In v0.9.1 and later using `paired-capture-v2`, one laser video and one comparison video remain descriptive; extra frames are not independent repeats. Inferential results require at least five truthfully declared independent matched pairs and a justified exchangeable design. Five is a minimum p-value-resolution rule, not a power guarantee. Missing controls/designs show **not tested**, and too few pairs show **insufficient independent samples**. Older native v0.8.2 downloads retain the older method. Read [Understanding Results](/ProhibitedTV/LaserAnalysisAI/wiki/Understanding-Results) before interpreting significance.

## 5. Share only if you choose

Use **Export** for a blinded review bundle or a more complete report. Check that it contains no personal or restricted information before distributing. LaserLab is local-first and does not automatically upload your recordings.

Continue with [Understanding Results](/ProhibitedTV/LaserAnalysisAI/wiki/Understanding-Results), or check [Troubleshooting](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting).

## First launch in v0.9.5

The v0.9.5 desktop release includes the walkthrough, plain-language recording labels, a fresh practice folder for each demo, and **Try your own footage**. If you want to help test this flow, use the first-user checklist and record where you got stuck. [First-user field check](/ProhibitedTV/LaserAnalysisAI/wiki/First-User-Check) · [Acceptance tracking](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48)

You can learn the app without Python, an API key, a Veilbreak login, or specialized research training. Start with **Run bundled demo** to see what the controls do; then use **Analyze my footage** when you have recordings to examine. The app creates/opens a local experiment folder, then prompts you to pick footage.

For actual research, **recordings need a fair comparison**. A matched comparison means a second recording using the same camera, surface, focus, exposure, angle, and similar lighting, changing only the variable being studied where safe. The demo clips help you practice using the software but are not suitable matched scientific controls.

Under **Setup > Add Capture**, the recording-role menu uses friendly names like **Laser recording** and **Matched comparison (same setup)**. If you add a laser recording, LaserLab suggests the matched comparison as your next recording. Choose the role that truthfully describes the file.

There is a **How it works** button on the first screen and a **Help > First-time walkthrough** menu item. You may continue with the advanced controls when ready; the beginning steps do not change the blinding or evidence requirements.

Each demo runs in a new practice folder. Its practice label stays visible during review and in saved reports and exported ZIP files. When you choose **Try your own footage**, select a separate personal experiment folder before choosing a recording. Canceling keeps the demo open. A folder already marked as a demo cannot receive personal recordings through this shortcut.

## Reopen saved work

Choose **Open existing experiment** or **File > Open Recent** for a saved folder containing `manifest.json`. In v0.9.5, a missing folder, invalid metadata or unreadable sealed review shows recovery guidance and keeps the previous experiment open. Use **Create / Open** to create a new experiment. Keep the complete experiment/run files together and restore damaged saved files from a backup.
