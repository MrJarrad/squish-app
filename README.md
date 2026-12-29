# Squish

A Mac app that converts and compresses images, video and animation into smaller files.

![Squish with five sample images loaded, showing the size of each one](images/squish.png)

Drop images, clips and Lottie files into the same batch and see how much space each export saves. Squish handles the format choices. Images come out as WebP. Video comes out as MP4 unless it needs to keep a transparent background, in which case it exports as WebM. Lottie animations can be rendered to video in the same pass.

The quality settings are fixed, so there’s nothing to adjust for each file. If converting a video would make it bigger, Squish keeps the original instead, and it never deletes the files you started with.

The app is built with Swift and SwiftUI and runs FFmpeg, cwebp and pngquant on the Mac, so nothing has to be uploaded. Lottie files go through a fast renderer called rlottie, with a second one for files that contain images or that rlottie can’t read. Still in development.

The code is private. See my other tools on [my profile](https://github.com/MrJarrad).
