# ITAI-3379 Group 1 — PiCar-X AI Vision and Spoken Scene Description

**Houston City College · Fall 2026**  
**Instructor:** Professor Sitaram Ayyagari

## Team
Oscar Cortez · Aima Ayaz · Nicole Marcial · Liqa Hasan Syed Mohammed Zaidi (Hasan)

## Project summary
This project uses a SunFounder PiCar-X equipped with a Raspberry Pi camera. The final design captures an image, requests a description from a locally installed Ollama vision-language model, and passes the generated description to text-to-speech. The team prepared a final technical report, a 10-slide presentation, and a separate MP4 demonstration featuring the original recorded audio.

The group originally explored grayscale line following, ultrasonic obstacle sensing, steering calibration, obstacle detours, and offline voice control. The team changed direction after repeated integration challenges; the logs do not establish that the PiCar-X reliably returned to its line after an obstacle detour.

## Equipment and software
- SunFounder PiCar-X robot car and Robot HAT hardware
- Raspberry Pi 5-class system with approximately 8 GB RAM
- IMX219 camera
- Python 3.13 on Raspberry Pi OS / Debian Trixie
- Ollama local inference runtime
- Vision-model candidates installed: `llava:7b`, `moondream:1.8b`
- `llama3.2:1b` also installed (text-only; not a vision model)
- eSpeak for text-to-speech integration

**Verification note:** The recorded terminal log lists installed models, but does not conclusively identify which vision model served each capture. The original `vision_talk.py` source file has not yet been deposited in this GitHub folder.

## Evidence from the lab
- Camera initialized repeatedly and recognized the IMX219.
- 14 timed image-description requests: 14.2–17.2 seconds, average 15.54 seconds.
- Responses included a plausible energy-drink description referencing `ZERO`, but some captions were inconsistent.
- Original test videos included the C4 Energy can and a water bottle.
- The terminal also records an eSpeak shell-quoting error after the model returned a caption containing unmatched quotation marks.
- Steering experiment: 17.03 seconds for a circle, measured circle diameter 71 cm. The obstacle-avoidance program logged `FOLLOW → STOP` and did not prove successful line recovery.

## Deliverables
1. **Final Project Technical Report:** corrected Word document, retained in the group's submission package.
2. **Group 1 Final Project Technical Video:** compilation from original PiCar-X clips (audio preserved), submitted as a separate MP4.
3. **PowerPoint:** `ITAI3379_Group1_PiCarX_Final_Presentation.pptx`, created for the final presentation. The editable file is retained in the submission package.
4. **Original application source:** `vision_talk.py` must still be exported from the group's PiCar-X Raspberry Pi and added here before this repo can satisfy the complete-code requirement.

## Project files in this GitHub folder
- [Test results](RESULTS.md)
- [Slide-by-slide presentation outline](PRESENTATION_OUTLINE.md)
- [How to retrieve the real Python source](SOURCE_CODE_REQUIRED.md)

## Documentation and attribution
The final report references SunFounder PiCar-X lesson documentation, Ollama's model catalog, and the group's own terminal logs and recordings. Group screenshots, photographs and video evidence are original class artifacts. The combined four-person portrait is an **edited composite** (Hasan added from a separate classroom photo), not an untouched image of a single exposure. ChatGPT assisted with report and slide drafting, and Claude reviewed an earlier report draft. The team is responsible for confirming the test results and completeness of its code submission.

**Repository placement:** This is an ITAI-3379 project folder within Oscar Cortez's existing GitHub profile repository; it is not a separate repository.
