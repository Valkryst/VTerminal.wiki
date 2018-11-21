## Hardware/Software

* VTerminal relies on hardware acceleration when rendering, so your graphics settings will affect render times.
    * For example, opening the *NVIDIA Control Panel*'s *Manage 3D Settings* menu and setting *Power management mode* to *Prefer maximum performance* reduced my average render time on the `Rerender_Basic_WorstCase` test from ~600ms to ~100ms on Windows.

## Shaders

Adding or removing a shader to/from a *Tile*/*GraphicTile* causes the ImageCache to re-generate the Tile's sprite. This causes a number of computationally expensive operations to be run.