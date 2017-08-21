Components are parts of a GUI, such as buttons, combo boxes, progress bars, etc... that can be placed on a Screen.

Components should *not* be directly added/removed to/from a Screen, they should be added/removed by using the Panel's addComponent, addComponents, removeComponent, and removeComponents functions. 

If you do not use the Panel's add/remove functions, then the component may not function correctly.