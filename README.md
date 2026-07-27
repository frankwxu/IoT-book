# Hands-on IoT Digital Forensics: Companion Resources

This repository accompanies *Hands-on IoT Digital Forensics: Open-Source Tools, Techniques, and Case Studies*. It supports the book's hands-on workflows with downloadable-resource guidance, publication updates, and errata.

The book remains the authoritative source for each workflow. Before using a dataset or command, read the relevant chapter for its scope, preparation, validation steps, and evidentiary limitations.

## Start Here

- [Resources](#resources) lists the downloadable practice images and evidence files referenced in the book.
- [Chapter slide decks](PPTs/) provides selected presentation files for classroom or self-study use.
- [Echo lab data](echo_lab_data/) provides selected artifacts for Echo Show hands-on exercises.
- [Errata and updates](ERRATA.md) records confirmed corrections and explains how to report a possible issue.
- Use [GitHub Issues](../../issues/new?template=errata.md) to report a correction, request supplementary material, or suggest a clarification.

## Current Release Scope

The initial public release provides documentation, links to resources already identified in the manuscript, selected chapter slide decks, and selected Echo lab data used by the book's hands-on examples. It does not include every local development file, raw acquisition artifact, new script, or reusable SQL example. Materials outside this release require separate validation, privacy review, licensing review, and hosting decisions before distribution.

Some linked images and archives are hosted by third parties. Their availability, access requirements, filenames, and license terms may change. Download a working copy, verify it against a published hash when one is supplied, and stop if the result does not match the expected value.

## Resources

The relevant chapter remains the authoritative source for preparing, extracting, validating, and interpreting each resource. A listed external link does not guarantee availability or permission to redistribute the material. No expected hash is implied where this guide states that none is recorded.

### Chapter 2: Foundational Practice Materials

- **Basic Computer Skills for Digital Forensics materials:** [digital-forensics-lab](https://github.com/frankwxu/digital-forensics-lab). This repository supplies the broader practice context for the Chapter 2 exercises.
- **`Ch01InChap01.dd`:** [download](https://www.dropbox.com/s/hw23q14vzsykyup/Ch01InChap01.dd?dl=1). This practice image accompanies *Guide to Computer Forensics and Investigations*. No expected hash is recorded in the book.
- **CFReDS data-leakage image:** download `cfreds_2015_data_leakage_pc.7z.001`, `.002`, and `.003` from the [CFReDS archive directory](https://cfreds-archive.nist.gov/data_leakage_case/images/pc/), then extract the `.001` part to obtain `cfreds_2015_data_leakage_pc.dd`. No expected hash is recorded in the book.
- **USB carving archive:** [`120M.7z`](https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/usb_image/120M.7z). The expected SHA-256 is `2d2a3d93c9ec65bcad9f89c9894429ea72caa8add07726a3b96ec9a6ab6a58ce`.

### Chapter 5: Echo Show Image

- **Echo Show eMMC archive:** [TeraCloud source](https://miya.teracloud.jp/share/11d1e631cf6f8456) or [Google Drive source](https://drive.google.com/file/d/1R6y2hvrHx2hs01QtKEqtKFMyxUnwSiKm/view?usp=sharing). The book identifies the archive as an `EMMC_8GTF4R_ROM1_*.7z` package. After extraction, the expected MD5 of the lab image is `b58fa04967161c158723c7b00a636533`.

### Chapter 15: Eufy HomeBase Image

- **Eufy HomeBase 2 eMMC archive:** [Google Drive source](https://drive.google.com/file/d/1H2pHr2IsgaJrRvuJSIa5Cujz5orWR4dy/view?usp=sharing). The expected MD5 of the acquired image is `0336a1bc9848d90425dad98b5390b585`.

### Chapter 19: DJI Android Logical Image

- **`Android_Logical.zip`:** [Google Drive source](https://drive.google.com/file/d/1EO0goJccZCV1HDGcG60-J_DmVUlaetXd/view?usp=sharing) or [Dropbox source](https://www.dropbox.com/s/0d21nfd3wxfvfls/Android_Logical.zip). No expected hash is recorded in the book.

### Chapter 20: DJI Raw microSD Image

- **`df048_internal_microSD.001`:** [Dropbox source](https://www.dropbox.com/s/6qghgnkhe7a8wga/df048_internal_microSD.001). The expected MD5 is `08cf90ed4d61e232959b568a8fe5aee6`.

### Chapter 21: DJI EWF Image

- **`DF048.E01`:** [Dropbox source](https://www.dropbox.com/s/3srna99g65poavo/DF048.E01). The expected MD5 is `d1651cfacd5b1827e337ad0a826002ae`.

### Included Local Materials

The `PPTs/` directory includes selected chapter slide decks. The `echo_lab_data/` directory includes selected Echo Show artifacts used for instructional exercises. These files are provided as companion teaching materials, not as a complete raw evidence release; use the relevant book chapter to understand each file's context, limitations, and interpretation.

#### Chapter Slide Decks

- [Chapter 3, part 1: Echo Show case-study device overview and evidence model](PPTs/ch03-echo-show-case-study-device-overview-and-evidence-model-part-01.pptx)
- [Chapter 3, part 2: Echo Show case-study device overview and evidence model](PPTs/ch03-echo-show-case-study-device-overview-and-evidence-model-part-02.pptx)
- [Chapter 4: Echo Show acquisition](PPTs/ch04-echo-show-acquisition.pptx)
- [Chapter 5: Mounting and verifying a forensic image](PPTs/ch05-mounting-and-verifying-a-forensic-image.pptx)
- [Chapter 6: Extracting operating-system and device artifacts](PPTs/ch06-extracting-operating-system-and-device-artifacts.pptx)
- [Chapter 7: Extracting user and account artifacts](PPTs/ch07-extracting-user-and-account-artifacts.pptx)
- [Chapter 8: Network and Bluetooth artifact analysis](PPTs/ch08-network-and-bluetooth-artifact-analysis.pptx)
- [Chapter 9: Web activity artifact analysis](PPTs/ch09-web-activity-artifact-analysis.pptx)
- [Chapter 10: Photo recovery and data carving](PPTs/ch10-photo-recovery-and-data-carving.pptx)
- [Chapter 11: Video playback artifact analysis](PPTs/ch11-video-playback-artifact-analysis.pptx)
- [Chapter 12: Phone communication artifact analysis](PPTs/ch12-phone-communication-artifact-analysis.pptx)
- [Chapter 13: Audio playback artifact analysis](PPTs/ch13-audio-playback-artifact-analysis.pptx)
- [Chapter 14, part 1: Eufy Doorbell and HomeBase case-study overview and acquisition](PPTs/ch14-eufy-doorbell-and-homebase-case-study-overview-and-acquisition-part-01.pptx)
- [Chapter 14, part 2: Eufy Doorbell and HomeBase case-study overview and acquisition](PPTs/ch14-eufy-doorbell-and-homebase-case-study-overview-and-acquisition-part-02.pptx)
- [Chapter 14, part 3: Eufy Doorbell and HomeBase case-study overview and acquisition](PPTs/ch14-eufy-doorbell-and-homebase-case-study-overview-and-acquisition-part-03.pptx)
- [Chapter 15, part 1: Mounting and examining the Eufy HomeBase image](PPTs/ch15-mounting-and-examining-the-eufy-homebase-image-part-01.pptx)
- [Chapter 15, part 2: Mounting and examining the Eufy HomeBase image](PPTs/ch15-mounting-and-examining-the-eufy-homebase-image-part-02.pptx)
- [Chapter 16, part 1: Eufy event history artifacts](PPTs/ch16-eufy-event-history-artifacts-part-01.pptx)
- [Chapter 16, part 2: Eufy event history artifacts](PPTs/ch16-eufy-event-history-artifacts-part-02.pptx)
- [Chapter 17: Eufy HomeBase and client-device communication](PPTs/ch17-eufy-homebase-and-client-device-communication.pptx)
- [Chapter 18: Eufy HomeBase activity logs](PPTs/ch18-eufy-homebase-activity-logs.pptx)
- [Chapter 19: DJI Mavic Air mobile-app artifacts](PPTs/ch19-dji-mavic-air-mobile-app-artifacts.pptx)
- [Chapter 20: Examining the DJI Mavic Air internal microSD image, raw format](PPTs/ch20-examining-the-dji-mavic-air-internal-microsd-image-raw-format.pptx)
- [Chapter 21: Examining the DJI Mavic Air microSD image in Expert Witness Format](PPTs/ch21-examining-the-dji-mavic-air-microsd-image-in-expert-witness-format.pptx)

#### Echo Lab Data

- [Chapter 6: Operating-system and device artifacts](echo_lab_data/ch06-extracting-operating-system-and-device-artifacts/)
- [Chapter 7: User and account artifacts](echo_lab_data/ch07-extracting-user-and-account-artifacts/)
- [Chapter 8: Network and Bluetooth artifacts](echo_lab_data/ch08-network-and-bluetooth-artifact-analysis/)
- [Chapter 9: Web activity artifacts](echo_lab_data/ch09-web-activity-artifact-analysis/)
- [Chapter 10: Photo recovery and data carving](echo_lab_data/ch10-photo-recovery-and-data-carving/)
- [Chapter 11: Video playback artifacts](echo_lab_data/ch11-video-playback-artifact-analysis/)
- [Chapter 12: Phone communication artifacts](echo_lab_data/ch12-phone-communication-artifact-analysis/)
- [Chapter 13: Audio playback artifacts](echo_lab_data/ch13-audio-playback-artifact-analysis/)

## Reproducibility and Evidence Handling

These materials are instructional examples, not evidence from an active investigation. Work from a copy, preserve the original download, record tool versions and commands, and distinguish direct observations from inferences. Do not treat a sample artifact, a path, or a workflow as proof that another device or case will produce the same result.

## License

Unless a file states otherwise, original documentation and examples in this repository are licensed under the [Creative Commons Attribution 4.0 International License](LICENSE). The book text, linked third-party resources, and any later dataset release are excluded unless explicitly marked as covered.

## Contributions and Corrections

Please use the errata issue template to include the book edition or repository version, chapter or section, a reproducible description, the proposed correction, and supporting context. Confirmed changes are recorded in [ERRATA.md](ERRATA.md).
