Let me explain some details to you.

You can find the scripts along these paths: `#src/scripts` and `#src/scripts/modules`.<br>
Modules are used here, but no one forbids writing your code in conditional script.js or script.ts.<br>
Some modules are already there and they are connected. You can use them as you see fit. But if you don't use them, remove them and then their connection strings from a script file, like:
<pre>
Delete some like this
// fsnavmenu //
import FsNavmenu from './modules/fsNavmenu.js';

new FsNavmenu(
  '#burgerButton',
  '.fullscreen-navmenu',
)
FsNavmenu.fsNavmenuActiveClass = 'active'
FsNavmenu.burgerActiveClass = 'active'
</pre>

## Where is my documentation?

I use TSDoc for this (however comments from script files and non-compressed modules will be moved to the result folder).
The documentation mainly deals with class constructors and arguments, which you can see when creating classes from modules.

## I want to create my own module or edit an existing one
Okay, just create a `.ts` or `.js` file in the `#src/scripts/modules` folder. <br>
I recommend looking [at this](//github.com/Ulyanov-programmer/Default_Project/wiki/Configuring-gulpfile#Ts-modules).
Remember to link your module to the shared script file, like below:
<pre>
// my module //
import { yourFunc, yourClass, supervar} from './modules/yourmodule.js'; 

supervar = 4;
new yourClass();
yourFunc();
</pre>
Don't ask me why you need to connect .js. 