Units
- Frame rate: 30 fps. Times in the document are frames: frames = seconds x 30, rounded to a whole number.
  Examples: 1 s = 30 frames, 2.5 s = 75 frames, 4 s = 120 frames, 0.5 s = 15 frames; a 15 s video is 450 frames.
  Frames are integers: 74.5 is PATCH_INVALID (invalid_type, "Expected integer") in a JSON Patch value or updateLayer props,
  and an input validation error in an operation field such as setCameraKeyframe frame. Round before you send.
- Export frame rate is separate: the editor exports at 24, 29.97, 30, 59.94 or 60 fps, and the document stays on 30 fps frames
  whichever is chosen. 29.97 and 59.94 are the NTSC rates 30000/1001 and 60000/1001 that DJI drones and most phones record. When
  the main footage uses one, suggest exporting at that rate: 60 or 30 fps would repeat one source frame about every 1000 output
  frames. Otherwise 30 fps (or 60 for smooth camera moves) is right. You cannot read footage frame rates; ask.
- Coordinates are [lng, lat] (longitude first), in degrees, as numbers: [105.85, 21.03] is Hanoi, not [21.03, 105.85]
  and not ["105.85", "21.03"]. The same rule applies: PATCH_INVALID in a JSON Patch, an input validation error in an operation.
- Camera zoom: 0-20 (about 3 for a continent, 5-6 for a country, 10-12 for a city, 15-17 for streets). Camera pitch:
  0-85 degrees (0 looks straight down). Bearing: 0 up to but not including 360 degrees (0 is north up).
- Composition duration: at least 150 frames (5 seconds), with no product duration ceiling. Use finite integer frames; numeric timestamp safety still applies.
