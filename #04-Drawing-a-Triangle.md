# Draw a Triangle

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

        final TrianglePrinter printer = new TrianglePrinter();
        printer.print(panel, points);

        panel.draw();
    }
}
```

The [TrianglePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/TrianglePrinter.java) is a wrapper around the [LinePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/LinePrinter.java). This means that the TrianglePrinter calls the LinePrinter to draw each side of the triangle onto the screen.

Because of this reliance on the LinePrinter, the TrianglePrinter may not output results as well as you may expect from a more specific mathematical triangle drawing algorithm.

## Code Explanation

```java
final Point[] points = new Point[] {
    new Point(20, 2),
    new Point(2, 20),
    new Point(2, 10)
};
```

This constructs an array of three points. Each of these points represents one point of the triangle.

---

```java
final TrianglePrinter printer = new TrianglePrinter();
```

This constructs a new [TrianglePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/TrianglePrinter.java). You can view the documentation [here](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/printer/TrianglePrinter.html).

You can reuse the printer, so you won't need to create a new TrianglePrinter every time you want to print a new triangle.

---

```java
printer.print(panel, points);
```

This prints a triangle to the panel using the array of points we created.

## Result

![](http://i.imgur.com/p4nzXdM.png)