# Draw an Ellipse

```java
import com.valkryst.VTerminal.Panel;
import com.valkryst.VTerminal.builder.PanelBuilder;
import com.valkryst.VTerminal.font.Font;
import com.valkryst.VTerminal.font.FontLoader;
import com.valkryst.VTerminal.printer.EllipsePrinter;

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

        final EllipsePrinter printer = new EllipsePrinter();
        printer.setWidth(6);
        printer.setHeight(8);
        printer.print(panel, new Point(10, 10));

        panel.draw();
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
printer.print(panel, new Point(10, 10));
```

This prints an ellipse to the panel. The center of the ellipse will be at the cell (10x, 10y) on-screen.

## Result

![](http://i.imgur.com/cUpMYzK.png)