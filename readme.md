# nooodL GitHub Pages — fixed root package

Upload ALL files in this folder directly to the repository root (same level as index.html).

Important: this package deliberately uses NO `assets/` folder. Every path in index.html and learning.html points directly to lowercase filenames at the repository root, which matches GitHub Pages' case-sensitive filesystem.

Expected root files:
- index.html
- learning.html
- nooodl-wordmark.png
- nooodl-n-icon.png
- gps.jpg
- chip.jpg
- phone-cost.jpg
- touchscreen.mp4

After upload, check that the GitHub repository's index.html contains `src="gps.jpg"`, NOT `src="assets/gps.jpg"`.
