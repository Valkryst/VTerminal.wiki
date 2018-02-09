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
        final Panel panel = new PanelBuilder().build();

        panel.getScreen().clear('X');
        panel.draw();
    }
}
```

## Code Explanation

```java
final Panel panel = new PanelBuilder().build();
```

This creates a new Panel using the default values.

The default values can be found in the reset function of the [PanelBuilder class](https://github.com/Valkryst/VTerminal/blob/master/src/com/valkryst/VTerminal/builder/PanelBuilder.java)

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