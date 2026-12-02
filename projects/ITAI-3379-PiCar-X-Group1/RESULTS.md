# Group 1 PiCar-X — Test Results

These are **observations from the terminal transcript**, not inferred successes.

| Measurement or test | Recorded outcome | Interpretation |
|---|---|---|
| Grayscale line tracking | High sensor values sometimes produced STOP; low readings produced FORWARD | Line threshold and alignment were problematic |
| Steering-circle time | 17.03 s | Measured on the classroom robot |
| Turning-circle diameter | 71 cm | Approximately 35.5 cm radius |
| Straight-line speed | 26 cm/s reported by test script | Experimental conditions not fully documented |
| Obstacle program | `obstacle -- detour LEFT` then `FOLLOW → STOP` | Does **not** demonstrate a completed detour and line return |
| Voice control | Wake word detected; some directional words recognized, other transcriptions incorrect | Not reliable for navigation |
| Camera | IMX219 registered in libcamera logs | Camera connection verified |
| Ollama | `llava:7b`, `llama3.2:1b`, `moondream:1.8b` listed as installed | The run-specific vision model remains unverified |
| Vision inference | 14 timed image descriptions | Range 14.2–17.2 s; average 15.54 s |
| Example response | `energy drink ... ZERO` | Plausible description, not independently tied to an archived image frame |
| Example response | `iced tea ... Zero` | Shows inconsistent categorization |
| Speech integration | `tts.say(sentence)` reached; one logged `Unterminated quoted string` error | Some audio behavior requires code inspection; see original recordings |

## Source media
- `7312.mp4`: team/laptop/robot work
- `7324.mp4`: C4 can test
- `7325.mp4`: closer C4 can test
- `7326.mp4`: water bottle test
- `7327.mp4`: alternate water-bottle view

The original MP4 recordings should remain in the course submission alongside the final Word report and slides. The terminal transcript is `PiCarX_Terminal.pdf` (15 pages).

**Reporting rule:** We do not call the old navigation experiment successful. The code and unaltered recordings are the source of truth for final speech verification.
