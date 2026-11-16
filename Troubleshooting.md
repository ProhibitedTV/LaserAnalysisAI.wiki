# Troubleshooting

## Opening a saved experiment in v0.9.3

**Open existing experiment** and **Open Recent** require the complete saved experiment folder containing `manifest.json`. Selecting an empty or unrelated folder shows a recovery message and keeps the previous experiment open. Use **Create / Open** or **Analyze my footage** when starting a new experiment.

If LaserLab reports that a sealed review's saved report could not be read, restore the complete experiment/run files from a backup. Keep the current folder for diagnosis if a complete backup is unavailable. A readable, consistent sealed report is needed to reopen that review while keeping source roles hidden. Help > System Check and Export Support Bundle can provide local diagnostics; inspect them before sharing.

Malformed metadata or report fields also reject the open before changing the current workspace. Current metadata can be opened without an unnecessary rewrite; older metadata may still need a writable location for a required upgrade.

## The desktop app does not start
- Extract the *entire* release archive and keep all its files together.
- Choose the archive for your platform and CPU architecture.
- Releases are currently unsigned. Inspect system security prompts; do not globally disable operating-system protections.
- Check BUILD-INFO.json for the build version and platform.

### Linux v0.9.1 on Ubuntu 24.04

The Linux dashboard uses Qt’s X11 backend. If the app reports that it cannot load the `xcb` platform plugin, install the runtime libraries used in the Ubuntu 24.04 launch check and open LaserLab again.

```bash
sudo apt install libgl1 libxcb-image0 libxcb-shape0 libxcb-render-util0 \
  libxcb-icccm4 libxcb-keysyms1 libxcb-xinerama0 libxkbcommon-x11-0 libxcb-xkb1
```

Package names may differ on other distributions. [Ubuntu XCB packages](https://packages.ubuntu.com/search?arch=amd64&keywords=libxcb&suite=noble)

## The demo cannot find media
Keep the sample_media directory supplied with the extracted archive. The public video fixtures are a practice set, not controlled evidence.

## Video imports but no frames appear
Some OpenCV builds cannot decode every codec. Keep your original, convert a *copy* to an ordinary H.264 MP4 or supported image sequence, and record the conversion in your experiment notes.

## OCR is unavailable
Tesseract is an optional external executable. Its absence should be reported as unavailable rather than silently treated as a failed detection. You can still use non-OCR detectors.

## Analysis appears stuck
Try a quick or baseline sampling profile and a modest frame cap. Wide and exhaustive sweeps can require many image variants and considerable processing. Review the Run estimate.

## I have a problem to report
On supported newer releases, **Help > System Check** and **Export Support Bundle** can generate sanitized diagnostics without source footage. Review even a sanitized bundle before sharing it. Never attach personal footage, full local paths, passwords, or tokens just to report a bug.

v0.9.1 records **filesystem-paths-v2** in diagnostics. It removes full recognized absolute paths and local file URIs, including spaces and private descendants of home/install folders, and re-sanitizes older log masks during export. Ambiguous unquoted paths may remove the rest of an error line. Older native v0.8.2 downloads predate this correction; older shared ZIPs cannot be cleaned retroactively. Redaction is not anonymity: names or other sensitive free text can remain. Inspect both diagnostics.json and laserlab.log before sharing.

Use the [bug report form](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/new/choose) with your OS, version, reproduction steps, expected result, and any safe error output.

For deeper installation and protocol details, see [Researcher Workflow](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/researcher_workflow.md).

## Review export recovery in v0.9.5

Choose a separate folder for review ZIPs. The app protects its saved manifest, analysis runs, imported frames and original captures, including original image-set folders. An experiment/exports/ folder is supported when it lies outside an original source directory.

If writing or replacement fails, an earlier complete ZIP should remain readable. Close any app holding the destination open and retry. If the app says the sealed source map is unavailable or inconsistent, restore the matching saved experiment/run from a backup or choose another experiment. Editing or deleting hidden run files can break blinded review; export stops rather than risking an original capture.
