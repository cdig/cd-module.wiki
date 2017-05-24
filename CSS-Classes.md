## General
* `.button` - Standard LBS button style.
* `.caption` - For captions on photos, etc.
* `.caution` - Dark red bold text styling for warning statements.
* `.center-text` - sets `text-align: center` on the element.
* `.circle` - Crop the element to a circle (or pill, if rectangular).
* `.framed` - Adds blue border which is typically used on photos.
* `.oval` - Crop the element to an oval (or circle, if square).
* `.width-auto` - Set `width: auto` on the element. Good for images.

## cd-map Labels
Note: These classes only work inside a cd-map.
* `.dark` - For dark grey labels.
* `.light` - Grey background with white text for placing on images.
* `.controls` - Smaller font for control labels like "click and drag".

## Colors
All the [[SCSS Variables]] colors can be used as classes.

If you use the color name as a class, it sets the element's background color. This is great for text bubbles.
```html
<cd-text-bubble class="blue">Blue Background Bubble, Boom!</cd-text-bubble>
```

If you add "-text" to the end of the color name, it'll color the text inside that element.
```html
<p class="orange-text">I'm orange!</p>
```

Hydraulic Pressure colors are also available, but they work a little differently. They only change the text color, and don't have a "-text" in the name. This makes them work well with CSS flow arrows and buttons.
```html
<cd-flow-arrow class="medium-pressure"></cd-flow-arrow>

<div class="high-pressure button">High Pressure, Please!</div>
```

Does something have a default color and you want to remove it? Transparent to the rescue!
```html
<select class="transparent"> ... </select>
```