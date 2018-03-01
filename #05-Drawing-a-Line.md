```java
import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.printer.LinePrinter;

import java.awt.*;
import java.io.IOException;

public class Driver {
    public static void main(final String[] args) throws IOException {
        final Screen screen = new Screen();
        screen.addCanvasToFrame();

        final LinePrinter printer = new LinePrinter();
        printer.print(screen.getTiles(), new Point(0, 0), new Point(80, 40));

        screen.draw();
    }
}

```

### Code Explanation

```java
final LinePrinter printer = new LinePrinter();
```

This constructs a new [LinePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/LinePrinter.java). You can view the documentation [here](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/printer/LinePrinter.html).

You can reuse the printer, so you won't need to create a new LinePrinter every time you want to print a new line.

---

```java
printer.print(screen.getTiles(), new Point(0, 0), new Point(80, 40));
```

This prints a line from the point (0x, 0y) to the point (80x, 40y).

### Result

![](https://i.imgur.com/No5ZbVX.png)