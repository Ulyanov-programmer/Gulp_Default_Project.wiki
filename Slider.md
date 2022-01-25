The build automatically installs swiper along with the gulp packages and tries to include it.
## I don't need slider
It's not often that I see a site without a slider, but if it's necessary:
1. Delete his connection from package.json via terminal:
<pre>
  npm uninstall swiper
</pre>
2. Remove connect strings in script.js:
<pre>
// sliders //
// You can set your sliders in sliders.js. Try Ctrl + P.
//? Remove this strings if you don't need sliders
import * as sliders from './sliders.js';
let s = sliders
</pre>

## I need slider
Great, because everything is done for you!

The swiper files will be automatically downloaded with gulp-packages and added to the result folder, just connect them (but i already did this in the demo).

### What if i want to add another slider?

* See functions in `gulpData/swiperInit.js`. They check if the files are in node_modules, and if they are, include them to the results folder.
* Change the paths in them so that they look for and include the files you want.
* Install another slider via npm.

### Where can I add and customize my sliders?
This can be done in `#src/scripts/sliders.js`.
For convenience, commonly used options have been added in comments.