# Draw a Line

```java
import com.valkryst.VTerminal.Panel;
import com.valkryst.VTerminal.builder.PanelBuilder;
import com.valkryst.VTerminal.font.Font;
import com.valkryst.VTerminal.font.FontLoader;
import com.valkryst.VTerminal.printer.TrianglePrinter;

import java.awt.Point;
import java.io.IOException;
import java.net.URISyntaxException;

public class Driver {
    public static void main(final String[] args) throws IOException, URISyntaxException, InterruptedException {
        final Font font = FontLoader.loadFontFromJar("Fonts/DejaVu Sans Mono/20pt/bitmap.png",
                                                     "Fonts/DejaVu Sans Mono/20pt/data.fnt",
                                                     1);

        final PanelBuilder builder = new PanelBuilder();
        builder.setFont(font);
        final Panel panel = builder.build();

        Thread.sleep(50);

        final Point[] points = new Point[] {
                new Point(20, 2),
                new Point(2, 20),
                new Point(2, 10)
        };

        final LinePrinter printer = new LinePrinter();
        printer.print(panel, 0, 0, 80, 24);

        panel.draw();
    }
}
```

There are multiple methods for drawing a line, so the simple one-liner shown above is not the only way of drawing a line.

I encourage you to look at the [documentation](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/LinePrinter.java) for alternative *print* functions.

## Code Explanation

```java
final LinePrinter printer = new LinePrinter();
```

This constructs a new [LinePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/LinePrinter.java). You can view the documentation [here](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/printer/LinePrinter.html).

You can reuse the printer, so you won't need to create a new LinePrinter every time you want to print a new line.

---

```java
printer.print(panel,  0, 0, 80, 24);
```

This prints a line from the point (0x, 0y) to the point (80x, 24y).

## Result

![](http://i.imgur.com/UQ0gjJE.png)