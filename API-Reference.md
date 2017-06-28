This wiki is a technical reference for everything in cd-module. Do a "find on page" in your browser to quickly look things up. If something is missing, let me know!

* [Features](#features)
  * [Dev Mode](#dev-mode)
  * [Focus Mode](#focus-mode)
  * [Print](#print)
  * [SVGA FPS](#svga-fps)
  * [Title & Ending](#title-ending)
  * [Warnings](#warnings)
* [Elements](#elements)
  * [Standard HTML Elements](#standard-html-elements)
  * [`<call-out>`](#call-out)
  * [`<cd-activity>`](#cd-activity)
  * [`<cd-legend>`](#cd-legend)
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
  * [outline](#outline)


<br>

# Features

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

### Focus Mode
When running in [dev mode](#dev-mode), option-click / alt-click on any [cd-main](#cd-main) to hide all other cd-mains. This makes it easy to test responsiveness. Focus Mode adds a query param to the URL, so focus mode is preserved across reloads.

If you're having difficulty option-clicking on certain elements, here are some tips:
* Click on the white background rather than on images
* Click on a neighbouring cd-main, then edit the number in the `?focus-mode=X` query param in the URL.

### Print
There are special CSS rules that apply when a cd-module is printed, which should make it easier to review the module on paper. These rules haven't been updated in years, so if you're planning to do some printing, _caveat emptor!_

### SVGA FPS
When running in [dev mode](#dev-mode), embedded SVGA content will show the **Frames Per Second** faintly in the top left. If the frame rate gets too low, the number will turn red.

> Rule: You are not to release a cd-module that includes any SVGA that shows a red FPS number when tested on the office iPad.

### Title & Ending
Your module's `index.kit` file includes `#title` and `#ending` elements.
* If your module has only one page, you should delete these elements.
* You should not modify the title and ending elements in any other way.
* Their styling is subject to change.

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

### cd-map

#### cd-map Labels
* `dark` - For dark grey labels.
* `light` - Grey background with white text for placing on images.
* `controls` - Smaller font for control labels like "click and drag".


<br>


# Classes

### Alignment Classes
* `center` - Center-aligns inline content.
* `center-text` - Center-aligns inline content.
  * DEPRECATED: use `center` instead.
* `left`   - Left-aligns inline content.
* `right`  - Right-aligns inline content.

### Button Classes
* `button` - Standard LBS button style.
  * Best used on an `<a>`.
  * Consider using the `<button>` element instead.
* `buttons` - Put this on the parent of buttons to make them contiguous.
  * Best used on a `<div>`.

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

### Shape Classes
* `circle` - Crop the element to a circle (or pill, if rectangular).
* `oval` - Crop the element to an oval (or circle, if square).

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

### editable

### hide-loading

### outline
