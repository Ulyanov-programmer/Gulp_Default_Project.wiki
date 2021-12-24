The assembly automatically tries to connect the swiper.
## I don't need slider
Swiper is not necessary to install, but if you don't need it:
1. Rewrite connect strings in index.html:
<pre>
@@include('_head.htm', {
"title": "Main",
// set on false, default is true.
'swiper': false,
})
</pre>
2. Remove connect strings in script.js:
<pre>
// sliders //
import * as sliders from './sliders.js';
</pre>

## I need slider
If you still need it, install swiper via npm.:
* Call the terminal.
* Making sure that the path in it goes to your project. 
* Enter: `npm install swiper` or `& npm install swiper`.

If installed correctly, running gulp will add its files to the results folder.

### What if i want to add another slider?
The collector automatically tries to connect the swiper, and if it was installed via npm, it will connect its files to the results folder. If you need to automatically connect another slider:

* See `setupSwiperJs` and `setupSwiperCss` Functions. They check if the files are in node_modules, and if they are, connect them to the results folder.
* Change the paths in them so that they look for and include the files you want.
* Install another slider via npm.

### Where can I add and customize my sliders?
This can be done in `#src/scripts/sliders.js`.
For convenience, commonly used options have been added in comments.