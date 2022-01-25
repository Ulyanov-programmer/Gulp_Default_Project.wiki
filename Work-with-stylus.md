I am using [**stylus**](https://stylus-lang.com/). I know that i am a pervert.<br>
Don't forget to install the extension for working with `.styl` files, i recommend the following:
<br>

Stylus for VSCode:
<a href='https://marketplace.visualstudio.com/items?itemName=sysoev.language-stylus'>
<img src="img/stylus.png" width=50px alt='stylus' />
</a>
<br>
Great formatter:
<a href='https://marketplace.visualstudio.com/items?itemName=thisismanta.stylus-supremacy'>
<img src="img/supremacy.png" width=50px alt='supremacy' />
</a>

---

And now a little about the rules that are used to work in the template.

* Style files are composed of chunks, a **likeSome.styl** and common elements - **_likeSome.styl**.
* If you want to create a new .styl file, so that it will be as a separate .css file in the result folder, create it without the underscore prefix (**LikeMe.styl**).
* If you want to create a file that can be connected to other .styl files, create it with the underscore prefix (**_LikeMe.styl**).

This is necessary in order to separate the common style files, and the style files for a separate connection.

* Custom properties need to be created in the **html selector**. Don't ask me why, i don't know why the pseudo-class ":root" doesn't work.

Be sure to check the _mixins.styl file! There you will find many useful mixins and features, such as responsive font (supports default font size from browser settings).