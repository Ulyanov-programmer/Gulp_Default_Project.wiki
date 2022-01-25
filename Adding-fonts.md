1. Download fonts in `.ttf` or `.otf` format (theoretically, gulp should convert other font files as well, but I haven't tested it).
2. Delete the `.gitkeep` file from the `#src/fonts` folder, do not feel sorry for it, it was created in order to delete it.
3. Add the downloaded font files to the `#src/fonts` folder.
4. Your fonts (if all goes well) will automatically be included in css.
If the font had all metadata in its name (i.e. it was called, for example: FontName-BoldItalic), the font style, weight and postfix for use in the code will be automatically determined.
5. After running the gulp, you should look into the `#src/stylus/_fonts.styl` file and check the accuracy of the settings for the connected fonts, as well as set up convenient names there for use in the code.

You see something similar to this:
![howFontsIncludes](img/fonts.png)

Customize it (if necessary) according to the template:
`FontCodeName/FontFileName/FontWeight/FontStyle`

Yes, i'm using a mixin to connect.









