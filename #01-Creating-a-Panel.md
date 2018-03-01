# Display a Terminal Window

```java
import com.valkryst.VTerminal.Screen;

import java.io.IOException;

public class Driver {
    public static void main(final String[] args) throws IOException {
        final Screen screen = new Screen();
        screen.addCanvasToFrame();
    }
}
```

## Code Explanation

```java
final Screen screen = new Screen();
```

This creates a new Screen using the default dimensions and font.

---

```java
screen.addCanvasToFrame();
```

This adds the Screen to a Frame and displays it on the screen.

## Result

![](https://i.imgur.com/FkEQqFF.png)