I am using **sass** instead of scss preprocessor. I know that I am a pervert.
Don't forget to install the extension for working with .sass files.

And now a little about the rules that are used to work in the template.

* Style files are composed of chunks, a likeSome.sass and common elements - _likeSome.sass.
* If you want to create a new .sass file, so that it will be as a separate .css file in the result folder, create it without the underscore prefix (LikeMe.sass).
* If you want to create a file that can be connected to other .sass files, create it with the underscore prefix (_LikeMe.sass).

This is necessary in order to separate the common style files, and the style files for a separate connection.

* Custom properties need to be created in the html tag. Don't ask me why, I don't know why the pseudo-class ":root" doesn't work.

Be sure to check the _mixins.sass file! There you will find many useful mixins and features, such as responsive font (supports default font size from browser settings).