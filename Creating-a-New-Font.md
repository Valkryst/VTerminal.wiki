Only monospace and square fonts will render correctly.

Ensure the font png image uses a transparent background with white characters. The program relies on this and unintended behaviour could occur with any other settings.

---

* Download and install [BMFont](http://www.angelcode.com/products/bmfont/).
* Under *Options->Font Settings*
    * Font: Specify whichever font you want to use.
    * Charset: Unicode
    * Size (px): Set this to whichever size you desire.
    * Match char height: Enabled
    * Height %: 100
    * Enable Bold and/or Italic if you want to.
    * Output invalid char glyph: Enabled
    * Do not include kerning pairs: Enabled
    * Render from TrueType outline: Enabled
    * TrueType hinting: Enabled
    * Font smoothing: Disabled
    * Super sampling: Disabled
    * Outline Thickness: 0
* On the right-hand size of the screen, check every box. They should all be solid green.
* Under *Options->Export Options*
    * All padding/spacing settings must be set to zero.
    * Force offsets to zero: Enabled
    * Width: 2048
        * This may need to be adjusted based on the font size that you choose.
    * Height: 1024
        * This may need to be adjusted based on the font size that you choose.
    * Bit depth: 32
    * Ignore the ARGB fields and their Invert checkboxes.
    * Preset: White text with alpha
    * Font descriptor: Text
    * Textures: png
* Do *Options->Save bitmap font as...* and save your font. This will generate a png and fnt file.