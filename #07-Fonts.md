A Font is comprised of an image file and a text file that tells the [FontLoader](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/font/FontLoader.java) how to split-up the image file into individual character images.

### Creating a Font

Only mono-space and square fonts will render correctly.

Ensure the font png image uses a transparent background with white characters. The program relies on this and unintended behavior could occur with any other settings.

* Download and install [BMFont](http://www.angelcode.com/products/bmfont/).
* Under *Options->Font Settings*
    * Font: Specify whichever font you want to use.
    * Charset: Unicode
    * Size (px): Set this to whichever size you desire.
    * Match char height: Disabled
        * This isn't a requirement, you could leave it Enabled.
    * Height %: 100
    * Enable Bold and/or Italic if you want to.
    * Output invalid char glyph: Enabled
    * Do not include kerning pairs: Enabled
        * Regardless of what you set this to, VTerminal ignores all kerning information in the outputted **.fnt* file.
    * Render from TrueType outline: Enabled
    * TrueType hinting: Enabled
    * Font smoothing: Enabled
         * This may lead to some *very* strange rendering issues on smaller size fonts, so it may be beneficial to disable this.
    * Super sampling: Disabled
    * Outline Thickness: 0
    * **Note: There are no hard and fast rules for these settings, you may need to mess around a bit to get your exported font to look good.**
* Under *Options->Export Options*
    * All padding/spacing settings must be set to zero.
    * Force offsets to zero: Enabled
    * Width: 2048
        * This may need to be adjusted based on the font size that you choose.
    * Height: 1024
        * This may need to be adjusted based on the font size that you choose.
    * Bit depth: 32
    * Ignore the ARGB fields and their Invert check-boxes.
    * Preset: White text with alpha
    * Font descriptor: Text
    * Textures: png
* On the right-hand side of the screen, click every box, so that they're all solid green.
* Do *Options->Save bitmap font as...* and save your font. This will generate a png and fnt file.

### Common Errors

* The bitmap of the font must have 32 bit depth.
    * Lower bit depths cause issues with the color-swapping algorithm used to color Tiles.
* Your exported font may have aliasing on the characters. Open the resulting *.png* image in the editing program of your choice, then add a layer below the main image and fill it with black. If there are semi-transparent pixels on the sides of your characters, then you should play around with the settings until they go away.
    * Aliasing on the font characters can cause issues with the image manipulation algorithms in the *ImageCache* class.