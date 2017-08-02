```java
try {
    final Font font = FontLoader.loadFontFromJar("Fonts/DejaVu Sans Mono/20pt/bitmap.png", "Fonts/DejaVu Sans Mono/20pt/data.fnt", 1);
    final Panel panel = new PanelBuilder().setFont(font).build();

    Thread.sleep(50);
    panel.getCurrentScreen().clear('X');
    panel.draw();
} catch (final IOException | InterruptedException | URISyntaxException e) {
    e.printStackTrace();
}
```

1. Load a Font to use with the Panel.
2. Sleep for 50ms to give the Panel time to show up on-screen.
3. Print an 'X' in every character cell on the Panel.
4. Redraw the Panel.