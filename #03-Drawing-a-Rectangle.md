```java
import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.printer.RectanglePrinter;

import java.awt.*;
import java.io.IOException;

public class Driver {
    public static void main(final String[] args) throws IOException {
        final Screen screen = new Screen();
        screen.addCanvasToFrame();

        final RectanglePrinter printer = new RectanglePrinter();
        printer.setHeight(4);
        printer.setWidth(14);
        printer.print(screen.getTiles(), new Point(10, 10));

        screen.draw();
    }
}
```

### Code Explanation

```java
final RectanglePrinter printer = new RectanglePrinter();
```

This constructs a new [RectanglePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/RectanglePrinter.java). You can view the documentation [here](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/printer/RectanglePrinter.html).

You can reuse the printer, so you won't need to create a new RectanglePrinter every time you want to print a new rectangle.

---

```java
printer.setHeight(4);
printer.setWidth(14);
```

This sets the width and height of the rectangle to be drawn.

---

```java
printer.print(screen.getTiles(), new Point(10, 10));
```

This prints a rectangle to the panel. The rectangle's top-left corner will be at the cell (10x, 10y) on-screen.

### Result

![](https://i.imgur.com/RKEK2yA.png)