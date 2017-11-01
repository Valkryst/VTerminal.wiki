A shader, in the case of VTerminal, is an implementation of either the *[Shader](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/shader/Shader.html)* or *[CharShader](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/shader/character/CharShader.html)* interfaces. In the *run* function of a Shader there is an algorithm that takes in a BufferedImage, alters the image, then returns the altered image.

Shaders can be added to individual *[AsciiCharacter](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/shader/character/AsciiCharacter.html)* and *[AsciiTile](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/shader/character/AsciiTile.html)* objects or to every *AsciiCharacter* of an *[AsciiString](https://valkryst.github.io/VTerminal/com/valkryst/VTerminal/shader/character/AsciiString.html)* through the use of helper functions in the *AsciiString* class.

There are many shaders supplied with VTerminal and they can, in many cases, be mixed and matched to produce a wide variety of effects. You can even create your own shaders with ease by implementing either the *Shader* or *CharShader* class and writing your own algorithm in the *run* function.

## *Shader* vs *CharShader*

* Shader
    * Can be used with *AsciiCharacter* and *AsciiTile* objects.
    * Can be used with other shaders.
* CharShader
    * Can only be used with *AsciiCharacter* objects.
    * Cannot be used with other *CharShader* shaders, but can be used with other non-*CharShader* shaders.

## Sample Shaders

This image may not include every currently available shader.

![](https://i.imgur.com/OaevHkv.png)