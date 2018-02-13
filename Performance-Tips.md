Anytime there is a large number (>200) new unique characters to render, where none of the new characters exist in the image cache, you may notice a short render delay.

Each of the new characters may need to have their fore/background colors changed, horizontal/vertical flips applied, and then the result needs to be converted from a BufferedImage into a VolatileImage before being placed into the cache. These operations may only take a fraction of a millisecond, but they can add up to cause a noticeable delay when re-drawing a screen.

It's recommended that you pre-load characters into the cache if you know they will be used. If you don't do this, then VTerminal will load them on-demand. Although this should only be necessary in extreme situations.

Pre-loading can be done using the [loadIntoCache](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/misc/ImageCache.html#loadIntoCache-com.valkryst.VTerminal.AsciiCharacter-) function of the [ImageCache](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/misc/ImageCache.java) class.

## Shaders

Adding or removing a shader to/from am *AsciiCharacter*/*AsciiTile* causes the ImageCache to re-generate the sprite of the object. This causes a number of computationally expensive operations to be run.

I advise you to use shaders sparingly and with some forethought because they can, and will, affect your render performance.

## Hardware/Software

* VTerminal relies on hardware acceleration when rendering, so your graphics settings will affect render times.
    * For example, opening the *NVIDIA Control Panel*'s *Manage 3D Settings* menu and setting *Power management mode* to *Prefer maximum performance* reduced my average rendr time from ~7ms to ~3.5ms.