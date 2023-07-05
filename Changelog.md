## v0.1 (not publicly released)
- Proof of concept.

## v0.2 - July 3, 2023
- First GitHub release.
- Switched from reading dB values to Linear audio values, allowing for a much cleaner, and more accurate picture reproduction, which still could only be read from sample data export text files from *Audacity*.
- Added vertical and horizontal offset settings.

## v1
- First full number release!
- Added support for reading `.wav` audio clips alongside text file dumps.
- Now requires PySoundFile library for reading from `.wav` files.
- Can read and produce multiple images from one audio clip, in a batch sequence. (Versions prior could only do one image per run.)
- Can support almost every sample rate (audio) and framerate (image sequence).
- (Almost) fixed image slanting issue, by adding a toggle (`SlantCorrection`) to enable or disable a correction adjustment. 
- Added values to set directories for inputs and outputs.
- Added basic image processing (Tinting, toning, and levels adjustment.).
- Minor improvements.