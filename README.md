# Systems and AI Essentials · Worksheet 13A

This repository contains the media outputs for the FFmpeg exercise. The worksheet also asks for a separate learning log covering FFmpeg and qrencode.

## Media

| File | Description | Approximate size |
| --- | --- | --- |
| Nature.mp4 | Source video | 954 KiB |
| Nature_image.jpg | Single frame | 88 KiB |
| Nature.gif | Full GIF | 20 MiB |
| Nature_shortened.gif | Shortened GIF | 11 MiB |
| Nature_smoother.gif | 2 seconds, 10 fps, 320 pixels wide | 1.7 MiB |

## Recreating the outputs

Install FFmpeg first. The following commands use the filenames in this repository and follow the worksheet steps. Output sizes can vary by FFmpeg version.

```sh
ffmpeg -i Nature.mp4 -vframes 1 Nature_image.jpg
ffmpeg -i Nature.mp4 Nature.gif
ffmpeg -i Nature.mp4 -t 2 Nature_shortened.gif
ffmpeg -i Nature.mp4 -t 2 -vf "fps=10,scale=320:-1" Nature_smoother.gif
```

## What I learned

FFmpeg converts and edits audio and video. The duration limit shortens the clip, while the frame rate and scale filters reduce the number and size of frames.

The five steps for learning a tool are

1. Read the documentation and describe its purpose.
2. Find the command pattern.
3. Run the smallest working example.
4. Predict the result, change one thing and compare.
5. Deliberately trigger an error and explain it.

## Common errors

- An unknown output extension prevents FFmpeg from choosing a format. Use a supported extension.
- A misspelled filter name cannot be found. Check the name in the filter documentation.

## Next idea

Try making a GIF that plays forwards and backwards.
