```java
import com.valkryst.VTerminal.Screen;
import com.valkryst.VTerminal.printer.ImagePrinter;

import javax.imageio.ImageIO;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.File;
import java.io.IOException;

public class Driver {
    public static void main(final String[] args) throws IOException {
        final Screen screen = new Screen();
        screen.addCanvasToFrame();

        final BufferedImage image = ImageIO.read(new File("C:/Users/Valkryst/Programming/Java/VTerminal/res_test/ImagePrinterTest.png"));

        final ImagePrinter printer = new ImagePrinter(image);
        printer.print(screen.getTiles(), new Point(0, 0));

        screen.draw();
    }
}
```

By default, the [ImagePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/ImagePrinter.java) maps each horizontal pixel to two character cells and each vertical pixel to one character cell.

This scaling can be adjusted by altering the *scaleX* and *scaleY* variables of the ImagePrinter.

### Code Explanation

```java
final BufferedImage image = ImageIO.read(new File("C:/Users/Valkryst/Programming/Java/VTerminal/res_test/ImagePrinterTest.png"));
```

This loads an image into the program.

---

```java
final ImagePrinter printer = new ImagePrinter(image);
```

This constructs a new [ImagePrinter](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/printer/ImagePrinter.java) using the loaded image. You can view the documentation [here](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/printer/ImagePrinter.html).

You can reuse the printer, but only to draw the image that it was created with. So, you won't need to create a new ImagePrinter every time you want to re-draw the same image, but you will need to create a new printer for every new image.

---

```java
printer.print(screen.getTiles(), new Point(0, 0));
```

This prints the image to the panel. The image's top-left corner will be at the cell (10x, 10y) on-screen.

### Result

![](https://i.imgur.com/7MDE242.png)

### Image Used

![](http://i.imgur.com/B3oB4JW.png)