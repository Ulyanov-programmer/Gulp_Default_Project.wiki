It would be strange if the assembly of the project could not be customized, right?

In fact, the build should work fine without customization, but if you're so curious...<br>
Okay, go in the `gulpfile.js`.


### Slider
The collector automatically tries to connect the [swiper](https://swiperjs.com/), and if it was installed via npm, it will connect its files to the result folder.
If you need to automatically connect a different slider,
* See the `setupSwiperJs` and `setupSwiperCss` functions.
They check if there are files in node_modules, and if they are, connect them to the result folder.
* Change the paths in them so that they look for and include the necessary files.

### Js-Modules
They contain the code necessary for the work of many features, such as a filter and a modal window. You can find them here: `#src/scripts/modules`.

By default, it doesn't make sense to edit them or add new ones, since they are not tracked.
To change this, see the `watchFIles` function and uncomment one line there.

You can also use non-minified versions of them, see the `scripts` function and think about what you could do with the strings:
<pre>
// if you want to see not-minify .mjs modules
// .pipe (dest (paths.build.scriptModules))
</pre>

### Images
You can change the image compression settings, as well as convert files to other formats.
* Find the function `images`.
* To configure compression, find the settings for the Imagemin plugin:
<pre>
.pipe (lp.imagemin ({
    progressive: true,
    svgoPlugins: [{removeViewBox: false}],
    interlaced: true,
    optimizationLevel: 3,
  }))
</pre>

* To configure image conversion, find the libsquoosh plugin settings:
<pre>
.pipe (lp.squoosh ({
    webp: {},
  }))
</pre>