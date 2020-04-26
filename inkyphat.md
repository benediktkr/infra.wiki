# inkyphat

## Links

* [inkyphat module reference](http://docs.pimoroni.com/inkyphat/#module-inkyphat)
* [Getting started guide](https://learn.pimoroni.com/tutorial/sandyj/getting-started-with-inky-phat): uses the `inky` library and installs via curlbash

## Examples

### Write text 

Uses monospace font

```python3
#!/usr/bin/env python3

from PIL import ImageFont
import inkyphat

if __name__ == "__main__":
    inkyphat.set_colour("red")
    font = inkyphat.ImageFont.truetype(inkyphat.fonts.PressStart2P, 8)
    xy = (10, 10)
    text = "woof woof"
    fill = inkyphat.BLACK
    inkyphat.text(xy, text, fill=fill, font=font)
    inkyphat.show()
```