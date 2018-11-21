## Shaders

Adding or removing a shader to/from am *Tile*/*GraphicTile* causes the ImageCache to re-generate the Tile's sprite. This causes a number of computationally expensive operations to be run.

## Hardware/Software

* VTerminal relies on hardware acceleration when rendering, so your graphics settings will affect render times.
    * For example, opening the *NVIDIA Control Panel*'s *Manage 3D Settings* menu and setting *Power management mode* to *Prefer maximum performance* reduced my average render time from ~7ms to ~3.5ms on Windows.

## Java System Properties

Use of these settings can greatly decrease render times if used correctly.

Settings may vary from machine to machine, but I have personally seen render times drop from ~600ms to ~100ms (when running the Rerender_Basic_WorstCase test) by disabling the D3D flag on my Windows machine.

* -Dsun.java2d.d3d=false
    * Disables the Java 2D system's use of Direct3D.
    * [Reference documentation.](https://docs.oracle.com/javase/8/docs/technotes/guides/2d/flags.html#d3d)