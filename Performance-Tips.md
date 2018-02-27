## Shaders

Adding or removing a shader to/from am *Tile*/*GraphicTile* causes the ImageCache to re-generate the Tile's sprite. This causes a number of computationally expensive operations to be run.

## Hardware/Software

* VTerminal relies on hardware acceleration when rendering, so your graphics settings will affect render times.
    * For example, opening the *NVIDIA Control Panel*'s *Manage 3D Settings* menu and setting *Power management mode* to *Prefer maximum performance* reduced my average render time from ~7ms to ~3.5ms on Windows.