# Squish

A Mac app for compressing images, video and animation.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/squish-1.png">
  <img src="images/squish-1.webp" alt="A picture before and after Squish, with a line moving between them: 3.1 MB as a PNG, 193 KB as a WebP">
</picture>

Drop images, clips and Lottie files into the same batch and see how much space each export saves. Squish uses fixed quality settings and chooses the output format. Images export as WebP, video defaults to MP4, and clips that need to retain transparency use WebM. Lottie animations can be rendered to video in the same batch. If converting a clip would make it larger, Squish keeps the original.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/squish-thing.png">
  <img src="images/squish-thing.webp" alt="Four images dropped into Squish, compressed, and shown with the space each one saved" width="480">
</picture>

Built with Swift and SwiftUI. Conversion runs locally using FFmpeg, cwebp, pngquant and rlottie. Still in development.

The code is private. See my other projects on [my profile](https://github.com/MrJarrad).
