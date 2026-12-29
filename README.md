# Squish

A Mac app for compressing images, video and animation.

![Squish with five sample images loaded, showing the size of each one](images/squish.png)

Drop images, clips and Lottie files into the same batch and see how much space each export saves. Squish uses fixed quality settings and chooses the output format. Images export as WebP, video defaults to MP4, and clips that need to retain transparency use WebM. Lottie animations can be rendered to video in the same batch. If converting a clip would make it larger, Squish keeps the original.

Built with Swift and SwiftUI. Conversion runs locally using FFmpeg, cwebp, pngquant and rlottie. Still in development.

The code is private. See my other projects on [my profile](https://github.com/MrJarrad).
