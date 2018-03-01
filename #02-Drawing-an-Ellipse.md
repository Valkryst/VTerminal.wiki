# Draw an Ellipse

```java
import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.printer.EllipsePrinter;

import java.awt.*;
import java.io.IOException;

public class Driver {
    public static void main(final String[] args) throws IOException {
        final Screen screen = new Screen();
        screen.addCanvasToFrame();

        final EllipsePrinter printer = new EllipsePrinter();
        printer.setWidth(6);
        printer.setHeight(8);
        printer.print(screen.getTiles(), new Point(10, 10));

        screen.draw();
    }
}

```

## Code Explanation

```java
final EllipsePrinter printer = new EllipsePrinter();
```

This constructs a new [EllipsePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/EllipsePrinter.java). You can view the documentation [here](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/printer/EllipsePrinter.html).

You can reuse the printer, so you won't need to create a new EllipsePrinter every time you want to print a new ellipse.

---

```java
printer.setWidth(6);
printer.setHeight(8);
```

This sets the width and height of the ellipse to be drawn.

---

```java
printer.print(screen.getTiles(), new Point(10, 10));
```

This prints an ellipse to the Screen. The center of the ellipse will be at the cell (10x, 10y) on-screen.

## Result

![](https://i.imgur.com/0HJZQie.png)