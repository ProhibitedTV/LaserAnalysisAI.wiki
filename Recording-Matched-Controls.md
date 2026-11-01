# Recording Matched Controls

A control gives a baseline for deciding whether a feature could be explained by the scene, camera, processing, or optics.

## A useful starting setup

- Securely mount a laser pointing at a non-reflective wall or target with an appropriate beam stop. Follow applicable laser safety practices and use trained handling.
- Fix the camera position, focus, exposure, white balance, zoom, frame rate, resolution, and recording codec where possible.
- Record the main optical configuration, and a **matched control** that changes only the variable you plan to test. For example, compare with and without an intermediate optical layer when the change can be made safely.
- Log laser wavelength and reported class/power if known, projected pattern, target surface, room lighting, camera details, distances, and any saturation.
- Repeat controlled captures across sessions; preserve originals and note any conversion or processing.

A different phone, dark-room clip, or unrelated online laser video is not automatically a matched control. LaserLab's bundled fixtures are for testing the software, not evidence about your personal setup.

Generated rotations, shuffles, blanks and synthetic calibration are not empirical controls either. Repeated frames or copies of a video do not establish independent repeats. The development `paired-capture-v2` method requires predeclared, independently acquired matched pairs and justified within-pair exchangeability before reporting inference. Use non-identifying pair IDs; leave assumptions unset when unknown. Analysis can still proceed descriptively. Five pairs is the minimum p-value-resolution rule, not a guarantee of adequate power or optical comparability. See the [technical method notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/statistical_inference.md).

## Common quality problems

In current development source, **Run → Check pair quality** (`pair-quality-v1`) compares declared pairs before analysis: recorded resolution, frame rate, encoding, setup details, copied-source checks, and a small sample of imported frames for approximate clipping/motion. **Unknown** means information is missing; **Mismatch** means a difference or problem needs review. Neither becomes matched automatically. Camera, exposure, focus and compression history are available under advanced capture details. Partly checked capture facts mean unknown; checked means yes and empty means no. Leave unknown settings unset.

The check reads at most three already-imported frames per capture and never reopens the source video. It can miss problems elsewhere, and its approximate warnings are not optical validation. Different brightness or unequal known frame counts/durations remain descriptive. Run offers **Proceed as exploratory** when conditions are unresolved, preserving blind review and withholding inferential claims. Pair Quality details are sealed during review and restored after explicit unblinding. Existing native v0.8.2 downloads do not include it; see the [technical Pair Quality notes](https://github.com/ProhibitedTV/LaserAnalysisAI/blob/main/docs/pair_quality.md).

**Clipped or saturated beam:** white-hot pixels can create artificial edges. Reduce exposure safely or improve capture conditions; never increase exposure by observing the beam directly.

**Changing multiple things at once:** if the camera, wall, exposure, and optics all change, it is difficult to know which change caused a score difference.

**Moving camera:** handheld footage can inflate structure/persistence measurements. Use a stable mount when possible.

**A few frames:** small demonstrations are useful for software smoke tests, not robust research conclusions.

## Safety

Never view a beam directly, point it at people, operate at eye level, or aim at reflective surfaces. Class/power labels entered into the app are not verified safety measurements. The project does not provide instructions for drug use or unsupervised human-subject experimentation.

See [Understanding Results](/ProhibitedTV/LaserAnalysisAI/wiki/Understanding-Results) for what the analysis can conclude.
