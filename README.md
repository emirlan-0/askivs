# askiVS

askiVS turns an Android camera feed into a moving grid of characters. Point the camera at an object with a clear silhouette and switch between classic ASCII, binary digits, and outlines to see which details survive. [Download the Android demo](https://github.com/emirlan-0/askivs/releases/tag/v0.1.0-demo)

## From pixels to characters

The renderer divides the frame into cells and samples their brightness. In the classic style, a cell's brightness selects a glyph from a sequence ranging from a space to a dense character. The renderer draws from a glyph atlas. Changing the column count changes the amount of detail the grid can carry. Inverting brightness reverses the mapping.

The Kotlin app uses CameraX for capture, Jetpack Compose for controls, and Media3 with an OpenGL shader for video processing. Processing runs on the device.

## Try the demo

- Switch among nine styles while keeping the camera still to compare their output.
- Record up to 30 seconds of processed video or save a single frame as a PNG.
- Open a video from the gallery, adjust the effect, and export an MP4.

The release contains a version 0.1.0 debug APK for Android 10 or later. Its SHA-256 checksum is on the download page. The app controls are in Russian.

[Back to the portfolio](https://github.com/emirlan-0)
