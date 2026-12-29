# Reassemble Yourself: Revealing a Portrait Through Gesture

**How can two hands change the way we see ourselves?**

At first, you see your face in a live camera feed. Bring both hands into view and the portrait separates into tiles. Each tile still holds a moving piece of you. Open your fingers or turn your wrist and the pieces change again.

[Download the TouchDesigner project (187 MB)](https://github.com/fwang20060226-glitch/Reassemble-Yourself-Revealing-a-Portrait-Through-Gesture/raw/refs/heads/main/Gesture_Portrait_Restored_Music.1.toe) · [Cloning with Git LFS](#cloning-with-git-lfs)

## Try it with a webcam

Open `Gesture_Portrait_Restored_Music.1.toe` in TouchDesigner, allow camera access and start the timeline. Open the viewer for `/project1/EXPERIENCE`.

1. Face the camera and wait for the first prompt.
2. Raise one hand on the **left side of the screen**, then the other on the **right**. Follow the image on screen to tell which side is which.
3. Keep your face and both hands visible for about two seconds. The full image will fade into the tiled portrait.

| Where your hand appears | Open or close thumb and index finger | Turn your hand |
| --- | --- | --- |
| Screen left | Resize the tiles | Tilt the tiles |
| Screen right | Shift between squares, circles, diamonds and hexagons | Rotate the tiles |

Try holding one hand still while moving the other. Press **R** with TouchDesigner in focus to replay the introduction.

## From fingertips to pixels

[MediaPipe for TouchDesigner](https://github.com/torinmb/mediapipe-touchdesigner) tracks the face and hands. In `PORTRAIT_LAB/gesture_driver`, Python measures the distance and angle between each thumb and index fingertip. A GLSL shader samples the webcam image across a grid, keeping the face recognizable as the geometry changes. Four circular details draw attention to the eyes, nose and mouth.

## Why I slowed the reveal

My first version opened straight into the effect. A small movement could change several things before I understood what I had done. I softened the response and introduced one hand at a time. The pause with both hands in view gives the participant a moment to see their whole face before it comes apart.

I wanted someone to be able to repeat a tiny gesture, watch what changed and then try it with the other hand. That discovery is the part of the portrait I care about most.

## Setup notes

- **Environment** — TouchDesigner 2025.33230 on Windows, with the MediaPipe component by torinmb (v0.6.0).
- **Optional sound** — The original installation used `Exploration_Ambient.wav`, which is not included. Turn off **Music** on `/project1/BACKGROUND_MUSIC` for a silent session, or choose your own audio in `ambient_loop`.

### Cloning with Git LFS

The direct download above works without Git. To clone the repository, install [Git LFS](https://git-lfs.com/) and run the following commands.

~~~sh
git lfs install
git clone https://github.com/fwang20060226-glitch/Reassemble-Yourself-Revealing-a-Portrait-Through-Gesture.git
cd Reassemble-Yourself-Revealing-a-Portrait-Through-Gesture
git lfs pull
~~~
