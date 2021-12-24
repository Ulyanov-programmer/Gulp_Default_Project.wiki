1. Download images (including GIFs).
2. Place them in the `#src/img` folder. Put them in different folders inside #src/img, don't be lazy.
3. After running gulp, you will see that the images in the resulting folder have been compressed and converted to `.webp` format (excluding those that were already .webp or .svg).

> Nice bonus: you don't need to connect .webp images to html yourself, just connect the placed image as usual, and in result folder, compressed and converted to .webp will be connected together.

You can always tweak the compression and conversion in gulpfile.js, see `function images()`.