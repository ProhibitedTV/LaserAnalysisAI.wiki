# Frequently Asked Questions

### Do I need Python or an AI account?
Not for the native desktop download. There is no required cloud account, login, or automatic upload.

### Is LaserLab connected to Veilbreak or Discord?
LaserLab optionally browses Veilbreak's published protocols and experiments using its public **read-only MCP catalog**. It links selected optical metadata to your local experiment as context only, not detector evidence. No Discord connection, automatic upload, or login is required.

Live public catalog and exact-ID reads were verified on November 15, 2026 (America/Denver; November 16 UTC). The current v0.9.5 release includes local title/equipment/tag search, a reported-wavelength filter and paging through all downloaded references. It reads nested optical fields and converts Veilbreak's reported projection distance from feet to meters. Choose **Use selected protocol as reference**, then confirm the local link; reported community settings do not measure or replace your own setup.

The opt-in maintainer probe from [PR #66](https://github.com/ProhibitedTV/LaserAnalysisAI/pull/66) checks both catalogs in one run. It observed nine public protocols and 95 experiments, matching exact-ID lookups and missing-ID errors for both. Counts can change; the output contains compatibility facts, not provider record content or local experiment data.

These features are included in the current v0.9.5 native downloads. A live service check does not establish native/volunteer acceptance, a compatibility guarantee from Veilbreak, or permission to contribute results. [#41](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/41) now contains the prepared coordination questions; no maintainer contact or contribution was sent. See the [integration and compatibility notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/VEILBREAK_INTEGRATION.md) for limits and the opt-in maintainer check.

### How do I get a Veilbreak API key?
**You do not need a key to use LaserLab's public Veilbreak catalog.** If you want one for Veilbreak's separate read-only REST API, choose **Help > Get optional Veilbreak API key** in LaserLab or visit [Veilbreak API Access](https://veilbreak.ai/api-access). Veilbreak asks for an email address; no account is required. Keys expire after 30 days, with one active key per email. LaserLab opens the official page but does not request, receive, or store the key. Never share a key in a bug report or Discord message.

### Can I open public catalog references offline?
v0.9.1 has an optional cache under **Export > Show community data tools**. Saving defaults off. Enable it, then explicitly choose **Browse / refresh** while online to save limited public metadata. **Open saved** reads only the local copy and refuses expired data; it never fetches a replacement automatically. The picker shows retrieval and expiry times, and linking preserves the original retrieval time.

Copies are usable for 24 hours and remain on disk until **Clear saved catalogs** is selected. Turning saving off stops normal cache use. Public titles and equipment labels can still disclose context; per-record license/attribution remains unverified. See the [snapshot boundaries](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/public_catalog_cache.md). Older native v0.8.2 downloads do not include this feature, and it does not authorize contributing results to Veilbreak.

### Can I use a phone recording?
Yes, if it decodes successfully and you can record comparable laser and control footage. A stable mount and fixed exposure/focus improve interpretability.

### Can it decode mysterious symbols?
It can suggest regions and optionally run OCR. The output may be ordinary visual structure or recognition error; the software does not validate meaning or origin.

### Why do I need controls?
Without meaningful matched controls, differences may reflect ordinary camera, surface, laser, or processing artifacts. A compelling-looking image alone is not a statistical comparison.

Generated negatives do not supply recorded controls. In the `paired-capture-v2` method shipped in v0.9.1, one laser video versus one control video remains descriptive: hundreds of frames are not hundreds of independent experiments. Missing controls/designs are **not tested**, and too few independently acquired declared pairs are **insufficient independent samples**, rather than a negative finding. Read [Understanding Results](/ProhibitedTV/LaserAnalysisAI/wiki/Understanding-Results) for the current method and the older native v0.8.2 limitation.

### Why isn't Tesseract giving me text?
Tesseract is optional and may not be installed. The non-OCR detectors still work. See [Troubleshooting](/ProhibitedTV/LaserAnalysisAI/wiki/Troubleshooting).

v0.9.1 uses **primary-metric-v1** to distinguish successful empty recognition from unavailable, failed or null OCR. The latter is **Unscored OCR**. If OCR is the primary metric and an empirical observation is incomplete, its comparison is **not tested**, not a null finding. Older saved reports are reassessed without overwriting originals. Older native v0.8.2 downloads predate this fix; see [Understanding Results](/ProhibitedTV/LaserAnalysisAI/wiki/Understanding-Results).

### What if Review is too tall for my window?
v0.9.1 scrolls the Review page inside the window. Use its outer vertical scrollbar to reach annotations and the filmstrip, then return to the top for the review-complete/unblind buttons. Older native v0.8.2 downloads predate this fix; native and beginner acceptance remains open under [#48](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/48).

### Can I check how often ordinary artifacts trigger the software?
v0.9.1 includes the offline **optical-probes-v1** benchmark: ten synthetic cases with known task-specific truth, original/blur/JPEG probes, hashes and recorded feature/OCR failures. The public demo clips remain demonstration footage, not matched controls. Missing OCR is untested rather than a clean negative, and software-generated fixtures are never independent experimental evidence. See the [benchmark method and reference observations](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/optical_benchmark.md). Older native v0.8.2 downloads do not include its command.

### What if I get no signal?
A null result for the tested metrics and footage is a valuable outcome, not a failure to find something.

### Can I try footage of a physical laser, such as MIT OpenCourseWare?
MIT OpenCourseWare provides Prof. Shaoul Ezekiel's [Fraunhofer Diffraction — Two Slits demonstration](https://ocw.mit.edu/courses/res-6-006-video-demonstrations-in-lasers-and-optics-spring-2008/resources/fraunhofer-diffraction-2014-two-slits/), with an official download link. It demonstrates single- and double-slit diffraction and is a useful optional educational reference. It is not bundled with LaserLab.

For a permitted local educational use, retain the source page and attribution, use a separate experiment, and choose **Footage type > Demo fixture** when adding the capture. An edited teaching video cannot supply independent recordings or matched controls for your own setup. Successfully importing it checks workflow compatibility; validating a measurement requires known reference values, a fixed measurement procedure, an error tolerance chosen in advance, and independently recorded comparison data. Frames from one video do not create independent repetitions.

MIT OCW's terms specify **CC BY-NC-SA 4.0**, including attribution, noncommercial use, and ShareAlike requirements for adaptations. Review the source's notices and [MIT OCW terms](https://ocw.mit.edu/pages/privacy-and-terms-of-use/) before reuse or redistribution. This reference does not imply MIT endorsement of LaserLab or its results.

### Can I compare repeated sessions?
v0.9.1 offers **Compare unblinded sessions** (`session-comparison-v1`) for two to eight local experiments. It distinguishes frame persistence from independently acquired repeats, flags reused sources and missing/incompatible designs, and keeps each session's result separate. Local pre-run commitments and acquisition declarations do not prove independence or preregistration, and no significance is pooled. Export is optional and requires privacy review. Read the [method and compatibility notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/session_comparison.md); older native v0.8.2 downloads do not include the feature.

### Can I share results publicly?
Yes, when lawful and consensual, after carefully reviewing the bundle and any unblinded provenance. Do not post private recordings or identifying information as part of troubleshooting.

### Can I save a smaller summary without recordings or private text?
v0.9.1 offers **Export > Show community data tools > Review local results exchange** after explicit unblinding. It previews a media-free JSON summary with the evidence level, settings, saved quality and limited setup fields. Recorded source hashes and one linked community reference ID default off; changing options requires a fresh review. Consent/privacy acknowledgement is required before saving to a new local file, and a changed experiment requires a new preview.

This is a LaserLab draft format, not a Veilbreak submission or publication permission. No upload occurs. Omitting names does not guarantee anonymity; inspect settings and outcomes too. Older native v0.8.2 downloads do not include this flow. Read the [mapping and privacy boundaries](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/research_exchange.md) before sharing.

### How can I help?
Try a demo, describe a reproducible problem using an [issue template](https://github.com/ProhibitedTV/LaserAnalysisAI/issues/new/choose), or discuss experiment design in [GitHub Discussions](https://github.com/ProhibitedTV/LaserAnalysisAI/discussions).
