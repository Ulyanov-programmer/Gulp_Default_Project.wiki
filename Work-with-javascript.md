Let me explain some details to you.

You can find the scripts along these paths: `#src/scripts`, `#src/scripts/modules`.<br>
Modules are used here, but no one forbids writing your code in conditional script.js.<br>
Some modules are already there and they are connected. You can use them as you see fit. But if you don't use them, remove them and then their connection strings from script.js, like:
<pre>
// modal window //
import ModalWindowMenu from './modules/modalWindow.min.mjs';

new ModalWindowMenu();
</pre>

I tried to describe how each module works in the comments, but you always have the source code.

## I want to create my own module or edit an existing one

Then, in order not to create garbage, enable some options and do your thing in the modules folder.
See [config js-modules](//github.com/Ulyanov-programmer/Default_Project/wiki/Configuring-gulpfile#js-modules).
Remember to link your module to the shared script file, like this:
<pre>
// my module //
import { func, Class, supervar} from './modules/yourmodule.min.mjs'; 
// or './modules/yourmodule.mjs' if you enable including not-minify.

supervar = 4;
new Class();
func();
</pre>