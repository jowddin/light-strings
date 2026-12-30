# Light Strings

Hold up your hands and strings of light join your fingertips. Touch your thumb to any finger to play that string.

![Light Strings demo](preview.png)

## What it does

- Finds up to two hands with your camera, 21 points on each hand
- Joins matching fingertips with glowing strings that bend and shake
- Plays a different note for each finger when you pinch
- Shows the number of hands, the gesture, the finger spread and the FPS
- Has three colour sets, a hidden-camera view and a save picture button
- Has a demo that works without a camera

## Run it

Open the live page over `https`, press **Start camera** and allow the camera.

## How it is made

One file, `index.html`, with plain HTML, CSS and JavaScript.
Hand tracking uses [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) by Google.
The video is processed on your device. It is never recorded or uploaded.

To change colours or notes, edit part 1, **SETTINGS**, at the top of the script.
