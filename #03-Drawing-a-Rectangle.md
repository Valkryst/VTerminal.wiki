# Draw a Rectangle

```java
import com.valkryst.VTerminal.Panel;
import com.valkryst.VTerminal.builder.PanelBuilder;
import com.valkryst.VTerminal.font.Font;
import com.valkryst.VTerminal.font.FontLoader;
import com.valkryst.VTerminal.printer.RectanglePrinter;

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

        final RectanglePrinter printer = new RectanglePrinter();
        printer.setHeight(4);
        printer.setWidth(14);
        printer.print(panel, new Point(10, 10));

        panel.draw();
    }
}
```

## Code Explanation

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
printer.print(panel, new Point(10, 10));
```

This prints a rectangle to the panel. The rectangle's top-left corner will be at the cell (10x, 10y) on-screen.

## Result

![](http://i.imgur.com/ZYjpDsM.png)