1. Download images (including GIFs).
2. Place them in the `#src/img` folder. Put them in different folders inside `#src/img`, don't be lazy.
3. After running gulp, you will see that the images in the resulting folder have been compressed and converted to `.webp` and `.avif` formats (excluding those that were already .webp or .svg, maybe .avif, but i haven't checked).

> Nice bonus: you don't need to connect .webp and .avif images to html yourself, just connect the your image as usual, and compressed and converted to new formants images will be connected together in a html.

You can always tweak the compression and conversion in gulpfile.js, see `gulpData/images.js`.