If the terminal is updating slowly and you're using a large (>10,000 variations) number of characters with different fore/background colors and horizontal/vertical flip settings, then try increasing the size of your Panel's ColoredImageCache.

Here's an example of how to use a ColoredImageCache which will allow for up to 50,000 cached images:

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
        builder.setImageCache(new ColoredImageCache(font, 50_000));

        final Panel panel = builder.build();
    }
}
```



    