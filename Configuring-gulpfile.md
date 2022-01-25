It would be strange if the assembly of the project could not be customized, right?

In fact, the build should work fine without customization, but if you're so curious...<br>
Okay, go in the `gulpfile.js`.


### Slider
The collector automatically tries to connect the [swiper](https://swiperjs.com/), and if it was installed via npm (it is installed with gulp packages by default),, it will connect its files to the result folder.
If you need to automatically connect a different slider,
* See functions in `gulpData/swiperInit.js`.
They check if there are files in node_modules, and if they are, connect them to the result folder.
* Change the paths in them so that they look for and include the necessary files.

### Ts-Modules
They contain the code necessary for the work of many features. You can find them here: `#src/scripts/modules`.

You can also use non-minified versions of them, see the `gulpData/someScripts.js` and think about what you could do with the strings:
<pre>
// minimizing. Delete if you want to see not-minify files.
  .pipe(terser({
    ecma: 2016,
    safari10: true,
  }))
</pre>

### Images
You can change the image compression settings, as well as convert files to other formats.
* Find `gulpData/images.js`.
* Configure. Also you can to configure image conversion, find the libsquoosh plugin settings:
  <pre>
  .pipe (lp.squoosh ({
      webp: {},
      avif: {},
    }))
  </pre>
</pre>
