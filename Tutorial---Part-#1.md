# Display a Terminal Window

```java
import com.valkryst.VTerminal.Panel;
import com.valkryst.VTerminal.builder.PanelBuilder;
import com.valkryst.VTerminal.font.Font;
import com.valkryst.VTerminal.font.FontLoader;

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
            panel.getScreen().clear('X');
            panel.draw();
    }
}
```

## Code Explanation

```java
final Font font = FontLoader.loadFontFromJar("Fonts/DejaVu Sans Mono/20pt/bitmap.png",
                                             "Fonts/DejaVu Sans Mono/20pt/data.fnt",
                                             1);
```

This loads a font, supplied by VTerminal, from within the Jar file. You can view the method documentation [here](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/font/FontLoader.html#loadFont-java.lang.String-java.lang.String-int-).

---

```java
final PanelBuilder builder = new PanelBuilder();
builder.setFont(font);
final Panel panel = builder.build();
```

This constructs a new [Panel](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/Panel.html) using the default values along with the font we've loaded.

The default values can be found in the reset function of the [PanelBuilder class](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/builder/PanelBuilder.java).

---

```java
Thread.sleep(50);
```

This causes the program to, for the most part, stop running for ~50 milliseconds. We need to give the Panel some time to show up on-screen before we start working with it, or else you'll run into a mess of exceptions.

If you have any exceptions from the code before the Panel shows up on-screen, then try increasing this value in increments of 50 or 100.

---

```java
panel.getScreen().clear('X');
```

This clears (fills) the [Screen](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/component/Screen.java) on the [Panel](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/Panel.java) with 'X' characters.

---

```java
panel.draw();
```

This redraws the Panel.

## Result

![](http://i.imgur.com/8Z6r6Bu.png)