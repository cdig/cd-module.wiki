This wiki is a technical reference for everything in cd-module. Do a "find on page" in your browser to quickly look things up. If something is missing, let me know!

* [Features](#features)
  * [Dev Mode](#dev-mode)
  * [Focus Mode](#focus-mode)
  * [Fonts](#fonts)
  * [Piece It Together](#piece-it-together)
  * [Print](#print)
  * [SVGA FPS](#svga-fps)
  * [Title & Ending](#title-ending)
  * [Warnings](#warnings)
* [Elements](#elements)
  * [Standard HTML Elements](#standard-html-elements)
  * [`<call-out>`](#call-out)
  * [`<cd-activity>`](#cd-activity)
  * [`<cd-main>`](#cd-main)
  * [`<cd-map>`](#cd-map)
  * [`<cd-module>`](#cd-module)
  * [`<cd-page>`](#cd-page)
  * [`<cd-row>`](#cd-row)
  * [`<cd-text-bubble>`](#cd-text-bubble)
  * [`<center-block>`](#center-block)
* [Classes](#classes)
  * [Alignment Classes](#alignment-classes)
  * [Button Classes](#button-classes)
  * [Color Classes](#color-classes)
  * [Float Classes](#float-classes)
  * [Shape Classes](#shape-classes)
  * [Special Classes](#special-classes)
* [Attributes](#attributes)
  * [editable](#editable)
  * [hide-loading](#hide-loading)
  * [legend](#legend)
  * [outline](#outline)



<br>

# Features

<br>

### Dev Mode
Dev mode can be activated in several ways:
* When the URL contains a port (eg: `localhost:3000`)
* When a `?dev=true` query param is added to the URL.
* When `window.config.dev` is set to `true`.
  * Please don't do this. It's only for advanced debugging.

There are several special features of cd-module available during development.
* The [Editor](#editable) is available.
* [Focus Mode](#focus-mode) is available.
* [SVGA FPS](#svga-fps) is displayed.
* [Warnings](#warnings) are displayed.
* The right-click context menu is only available in dev mode.

<br>

### Focus Mode
When running in [dev mode](#dev-mode), option-click / alt-click on any [cd-main](#cd-main) to hide all other cd-mains. This makes it easy to test responsiveness. Focus Mode adds a query param to the URL, so focus mode is preserved across reloads.

If you're having difficulty option-clicking on certain elements, here are some tips:
* Click on the white background rather than on images
* Click on a neighbouring cd-main, then edit the number in the `?focus-mode=X` query param in the URL.

<br>

### Fonts
In your cd-module, there's a file [`source/styles/fonts.scss`](https://github.com/cdig/cd-module-starter/blob/v4/dist/source/styles/fonts.scss), with a bunch of import statements for various fonts, most of which are commented out.

* Uncomment the fonts you want to use.
* Apply fonts in your HTML as a class:

```html
<div class="lato-heavy">I'm Lato Heavy</div>
<div class="lato-medium-italic">I'm Lato Medium Italic</div>
<div class="quicksand">I'm Quicksand (Regular)</div>
<div class="rock-salt">I'm Rock Salt</div>
<div class="varela-round">I'm Varela Round (Regular)</div>
```

* The file name of the font is the class name you should use.
  * If a font name ends with `-regular`, you can optionally omit or include that part of the name in the class.
* Fonts are inherited, so you should apply them to a common ancestor rather than individually to each child.
* There is a small cost to each additional font family you include in your module, so please only uncomment the fonts you are going to use.

<br>

### Piece It Together
TODO

<br>

### Print
There are special CSS rules that apply when a cd-module is printed, which should make it easier to review the module on paper. These rules haven't been updated in years, so if you're planning to do some printing, _caveat emptor!_

<br>

### SVGA FPS
When running in [dev mode](#dev-mode), embedded SVGA content will show the **Frames Per Second** faintly in the top left. If the frame rate gets too low, the number will turn red.

> Rule: You are not to release a cd-module that includes any SVGA that shows a red FPS number when tested on the office iPad.

<br>

### Title & Ending
Your module's `index.kit` file includes `#title` and `#ending` elements.
* If your module has only one page, you should delete these elements.
* You should not modify the title and ending elements in any other way.
* Their styling is subject to change.

<br>

### Warnings
When [dev mode](#dev-mode) is active, your HTML will be scanned for common errors. If any are found, a notice will be displayed in the center of the viewport, and details about the error will be logged to the console.

To quickly find the erring element, you can expand the console error message and then right click an element in the list.
* Safari: Right click and choose "Scroll Into View"
* Chrome: Right click and choose "Reveal in Elements Panel", then look up the hierarchy to figure out which cd-page you're on.

Here are a few examples of errors caught by the Warnings feature.
* All cd-pages must have an id
* Each id must be unique
* Each activity must have a unique name
* Don't put images, objects, or videos directly in cd-row — wrap them in a div



<br>

# Elements

<br>

### Standard HTML Elements
Custom styling is added to certain standard elements.
* `<a>` - Inline block in LBS blue with an underline.
* `<button>` - Styled to match the [button class](#button-classes).
  * The button behaviour needs to be defined by JS.
* `<center>`, `<left>`, `<right>` - Block with top & bottom margin that sets text alignment.
  * `<left>` and `<right>` are non-standard, so we fake them into existence.
* `<em>` - Bold and italic.
* `<iframe>`, `<object>` - Max-height of 90% of the viewport height.
* `<h1>` - Lato Black font in LBS blue, extra letter spacing, reduced line height, center-aligned, block with top & bottom margin.
* `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>` - Center-aligned block with top & bottom margin.
* `<hr>` - 1.5px silver line.
  * If you place the `<hr>` as a direct child of a cd-main, it'll add `4vw` of top & bottom margin. This is great for breaking up subsections within a densely-packed cd-main.
* `<html>` - Extensively customized to establish overall page style.
* `<ol>`, `<ul>` - Extensively customized to support responsiveness and nesting. Limited to standard column width, with top & bottom margin.
* `<p>` - Limited to standard column width, with top & bottom margin.

<br>

### call-out
Call-outs are used inside of a [cd-map](#cd-map) to add interactive annotation. The `<call-out>` element appears as a little pulsating circle that, when hovered or tapped, reveals its child content in a pop-over box.

```html
<cd-map>
  <img src="image/schematic.jpg">
  <call-out left class="cylinder">Cylinder</call-out>
</cd-map>
```

You can put styled HTML elements inside the call-out, and they _should_ work just fine. In this example, there's a heading and a paragraph inside the call-out.

```html
<cd-map>
  <img src="image/schematic.jpg">
  <call-out top class="pump-relief">
    <h3>Pump and Relief Valve</h3>
    <p>What it says on the tin.</p>
  </call-out>
</cd-map>
```

* You must specify a position attribute on the call-out element: `top`, `left`, `right`, or `bottom`.
* The call-out point is positioned just like any other cd-map element — using the `left` and `margin-top` CSS properties. You can use the [Editor](#editable) to position the call-out.

<br>

### cd-activity
Puzzles, quizzes, and games are all wrapped in a `<cd-activity>` element. The activity must have:
* a unique `name` attribute. If you reuse a name, you'll get a warning.
* a `points` attribute. The standard number of points is 100.
* a `type` attribute, specifying which kind of activity or game this is.

```html
<cd-activity name="NAME" points="100" type="TYPE">
  <!-- Activity content -->
</cd-activity>
```

<br>

### cd-main
This element marks a major unit of content within a [cd-page](#cd-page).
You may include as many `<cd-main>` elements within the page as you'd like,
to break up the flow of the page into nice units.

* cd-main establishes the main column of your content. Typically, the content of your module will go inside the `<cd-main>` element.
  * You are also free to place content outside of the `<cd-main>` element. This can be used to create full-width "hero" content, which will stretch edge-to-edge on mobile.
  * It's also sometimes useful to put the `<h1>` page titles above the first `<cd-main>`
* cd-main must always be a direct child of a [cd-page](#cd-page).

<br>

### cd-map
cd-map uses a few CSS tricks to make HTML content emulate the scaling behaviour of a vector graphic. You use a single background img, and then add a bunch of `pin`ned images and text positioned against the background.

```html
<cd-map>
  <img src="pump.png">
  <img pin class="heat-lines" src="image/heat-lines.png">
  <div pin="right" class="text">The pump is hot!</div>
</cd-map>
```

#### cd-map `pin`
The `pin` attribute makes an element absolutely positioned within cd-map,
and gives that element helpful default values.
* The (optional) values of the `pin` attribute are used to set the registration/origin point. You can use any combination of X and Y values: `left`, `center`, `right`, and `top`, `center`, `bottom`. The default (when no value is given) is `center`, which applies to both x and y.
* `pin`ned elements are positioned using CSS.
  * Use the [editable](#editable) attribute to position the elements.
  * Use the `width` CSS property with a `%` value to set the size of `pin`ned images.
  * Don't apply any other CSS to cd-map items.

#### cd-map Responsive Text
By default, when the viewport is narrower than the [main column width](#cd-main), the font size of the cd-map scales with the width of the viewport.
* To customize this, set a different `font-size` for your individual cd-map items.
* To disable this, add the `no-scale` attribute to the `<cd-map>`.
* If the cd-map is inside a [cd-row](#cd-row), the font size will double when the cd-row switches to column layout. To disable this, add the `no-col` attribute to the `<cd-map>`. `no-col` and `no-scale` are redundant, so only use the one that's appropriate for your situation.

#### cd-map Padding
If you aren't using a background image, or if your background image is insufficiently large, you will need to manually set the height of the cd-map. You do this using `padding-top`, as a percentage. Just guess and check until you find a nice value.

```scss
cd-map {
  padding-top: 55%;
}
```

#### cd-map Labels
* `dark` - For dark grey labels.
* `light` - Grey background with white text for placing on images.
* `controls` - Smaller font for control labels like "click and drag".

<br>

### cd-module
TODO

<br>

### cd-page
TODO

<br>

### cd-row
TODO

<br>

### cd-text-bubble
TODO

<br>

### center-block
TODO



<br>

# Classes

<br>

### Alignment Classes
* `center` - Center-aligns inline content.
* `center-text` - Center-aligns inline content.
  * DEPRECATED: use `center` instead.
* `left`   - Left-aligns inline content.
* `right`  - Right-aligns inline content.

<br>

### Button Classes
* `button` - Standard LBS button style.
  * Best used on an `<a>`.
  * Consider using the `<button>` element instead.
* `buttons` - Put this on the parent of buttons to make them contiguous.
  * Best used on a `<div>`.

<br>

### Color Classes
These are applied as background colors. To use them on text, add `-text` to the end of the color name.
* `white`, `black`
* `silver`, `grey`, `smoke` - Blue-tinted shades of grey.
* `red`, `orange`, `yellow`, `green`, `blue`, `indigo`, `violet` - LBS-standard primaries.
  * `blue` is LBS blue, not CDIG blue.
* `cdig-blue` - Ah, there it is!
* `navy`, `maroon`, `teal`, `mint`, `pink`, `brown` - Weird extra LBS colors.
* `light-green`, `light-blue`, `dark-blue` - cd-module colors from long, long ago.
* `transparent` - Used to kill a default background color.

These are applied as text colors. To use them on backgrounds, add `-bg` to the end of the color name.
* `atmospheric-pressure`, `no-pressure`, `low-pressure`, `medium-pressure`, `high-pressure`, `vacuum-pressure`
* `electric`, `magnetic`

<br>

### Shape Classes
* `circle` - Crop the element to a circle (or pill, if rectangular).
* `oval` - Crop the element to an oval (or circle, if square).

<br>

### Special Classes
* `caption` - For styled text that sits nicely under an image, video, or object.
  * Best used on a `<div>`.
* `caution` - Bold red text for warning statements.
  * Best used on an `<em>`.
* `formula` - Inline-block navy text for science & math formulae.
  * Best used on a `<span>`.
  * The inline-block means it won't break when wrapping.
* `framed` - Adds a grey border to images.
  * Best used on an `<img>`, `<video>`, or `<object>`.
  * Under normal circumstances, the frame is created using an **outline**. Outlines don't occupy space, which allows the frame to be cut-off by the edge of the screen if the image is full-width. However, outlines don't support border-radius, so when you use `framed` along with `circle` or `oval`, it'll use a real **border** instead of an outline. If you encounter other cases where `framed` is interacting badly with other styling, please report it.



<br>

# Attributes

<br>

### editable
The `editable` attribute activates the [Editor](https://github.com/cdig/editor) for that element.

You use `margin-top` and `left` to position graphical elements within the map,
using units that are a percentage of the size of the map.

These values don't even need to be typed-in by hand.
You can use the [Editor](https://github.com/cdig/editor) to do your layout visually,
and then just copy-paste the output into your stylesheet.

<br>

### hide-loading
The `hide-loading` attribute makes an element `display: none` while the cd-module is loading. The element is unhidden after all HTML finishes downloading, but not necessarily after scripts, styles, images, videos, or objects have finished (i.e. when `DOMContentLoaded` fires).

<br>

### legend
The legends (aka color keys) are popup panels that show the meaning of hydraulic and electrical colors. You add the `hydraulic-legend` or `electrical-legend` attribute to a button, and the rest is automatic. For convenience, just copy these examples.

```
<center><button hydraulic-legend>Hydraulic Color Key</button></center>

<center><button electrical-legend>Electrical Color Key</button></center>
```

* You are free to change the text in the button.
* You can change or remove the `<center>` if you'd prefer a different placement.

<br>

### outline
To debug the size and position of an element, add the `outline` attribute.

```html
<div outline>
  Where am I?
</div>
```

* `outline` adds a magenta outline to the element.
* You can add it to as many elements as you need.
* It only shows up in [Dev Mode](#dev-mode).
* It's very, very helpful for building a [Piece It Together](#piece-it-together).
