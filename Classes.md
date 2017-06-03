## General
* `button` - Standard LBS button style.
* `caption` - For captions on photos, etc.
* `caution` - Dark red bold text styling for warning statements.
* `center-text` - sets `text-align: center` on the element.
* `circle` - Crop the element to a circle (or pill, if rectangular).
* `framed` - Adds blue border which is typically used on photos.
* `inbl` - `display: inline-block`, which is great for text that should wrap together (like formulae).
* `oval` - Crop the element to an oval (or circle, if square).
* `width-auto` - Set `width: auto` on the element. Good for images.

## cd-map Labels
Note: These classes only work inside a cd-map.
* `dark` - For dark grey labels.
* `light` - Grey background with white text for placing on images.
* `controls` - Smaller font for control labels like "click and drag".

## Colors
All the following colors are available as classes.
```
white, silver, grey, smoke, black
red, orange, yellow, green, blue, indigo, violet
navy, maroon, teal, mint, pink, brown
light-green, light-blue, dark-blue
transparent
```

These colors set the element's background color. This is great for text bubbles.
```html
<cd-text-bubble class="blue">Blue Background Bubble, Boom!</cd-text-bubble>
```

If you add "-text" to the end of the color name, it'll color the text inside that element.
```html
<p class="orange-text">I'm orange!</p>
```

Hydraulic Pressure colors are also available, but they work a little differently. They only change the text color, and don't have a "-text" in the class name.
```html
<div class="high-pressure">High Pressure Text, Please!</div>
```

Does something have a default color and you want to remove it? Transparent to the rescue!
```html
<select class="transparent"> ... </select>
```