# Detection

To do blink detection, run the following command from your command prompt

```bash
blink detect input [output]
```

`input` can be the path to a video file, or the camera index of a webcam. The camera index starts at 0, so this is the most likely usage, unless you have multiple webcams attached to your computer.

`output` is optional, and should be a path where the video with the detection annotations will be saved.

A typical use case will be:

```bash
blink detect 0 output.mpg
```