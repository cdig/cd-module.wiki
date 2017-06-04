### Table of Contents
- [Color Key Legend](#color-key-legend)
- [Text Bubbles](#text-bubbles)
- [Blinking Caution Sign](#blinking-caution-sign)
- [Et Tu, Q?](#et-tu-q)
- [cd-page](#cd-page)
- [cd-main](#cd-main)
- [cd-map](#cd-map)
- [cd-row](#cd-row)
- [call-out](#call-out)

Other components documented elsewhere: [Piece It Together](https://github.com/cdig/piece-it-together).

<br>

## Color Key Legend

```html
<div class="center-text"><cd-pressure-legend-btn class="new-button">Hydraulic Color Key</cd-pressure-legend-btn></div>

<div class="center-text"><cd-electrical-legend-btn class="new-button">Electrical Color Key</cd-electrical-legend-btn></div>
```

<br>

## Text Bubbles
```html
<cd-text-bubble class="red">Text in here goes in a red bubble.</cd-text-bubble>
```

Color as you wish with the [background color classes](css-classes#colors).

<br>

## Blinking Caution Sign
```svg
<svg class="caution-sign" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="260px" height="280px" viewBox="0 0 260 280" style="max-width:100%"><style>@keyframes caution{from{fill:#FC0}to{fill:#F90}}</style><path style="animation:caution .5s ease-out infinite alternate" fill="#FB0" stroke="#000" stroke-width="6" d="M25,225 C11,225 5,215 12,203 L117,21 C124,9 135,9 142,21 L247,203 C254,215 248,225 234,225 Z"></path><g fill="#000"><path d="M143,158 L116,158 L113,58 L147,58"></path><circle cx="130" cy="188" r="20"></circle><text font-family="Lato" font-size="40" font-weight="bold" x="130" y="275" text-anchor="middle">
  CAUTION!
</text></g></svg>
```

The root `<svg>` node has a `caution-sign` class so that you can target it with your CSS (for positioning and sizing and such). If you do need to resize it, you should still keep the existing `width` and `height` attributes on the svg, since they're needed for fallback in IE.

Speaking of fallback in IE, this sign might not blink in some versions of IE — this is a deliberate tradeoff. It should still be a nice vivid orange, just without the animation.

You are encouraged to tweak it to suit your needs, or to request changes to this original. Suggestions for tweaks:

1. Change the "CAUTION!" text
2. Change the animating colors by editing the bit that says

        @keyframes caution{from{fill:#FC0}to{fill:#F90}}

<br>

## Et Tu, Q?
This is the newest version of the Q&A activity. Follow the technical instructions below, and the writing guidelines for questions [found here](https://github.com/cdig/lunchboxsessions/wiki/Writing-Standards#multiple-choice-questions).

To use it, copy this HTML template. Be sure to give the activity a unique `name`.

```html
<cd-activity name="NAME" points="100" type="Et Tu, Q?">
  <h4 class="question blue-text">
    QUESTION
  </h4>
  <div class="subtitle grey-text"><!-- Dynamic --></div>
  <div class="answers">
    <label><input type="checkbox" x-correct>
      CORRECT ANSWER
    </label>
    <label><input type="checkbox">
      ANSWER
    </label>
    <label><input type="checkbox">
      ANSWER
    </label>
  </div>
  <button>Submit</button>
</cd-activity>
```

Inside the question `<h4>` block, you can put whatever HTML you want — text, images, etc.

You can have as many answers as you want. Inside the answer `<label>` block, you can put plain text or HTML. If you're putting HTML in your answer, wrap your answer in a div, like so:

```
<label><input type="checkbox">
  This plain text answer doesn't need a div.
</label>
<label><input type="checkbox">
  <div>This <b>HTML</b> answer needs to be wrapped in a div.</div>
</label>
<label><input type="checkbox">
  <div><img src="this-image-needs-to-be-wrapped-too.jpg"></div>
</label>
```

If there's more than one correct answer (marked with the `x-correct` attribute), you get the "Select all correct answers" behaviour. The answers will be shuffled, except when the first answer is "True" or if there's a "no-shuffle" attribute added to the answers block, like so:

```html
<div class="answers" no-shuffle>
```

You can style any of the elements however you want. You can add new classes, but don't delete any of the existing classes since they're used by JS. Here's the recommended way to style an answer.

```html
<label class="my-custom-answer"><input type="checkbox" x-correct>
  Note the class on the label, which you can use from CSS.
</label>
```

If you want to have an image off to the left like in the old Q&A activity, just put the activity inside a cd-row. Note that there's now a `row="1/3"` on the `cd-activity` tag.

```html
<cd-row>
  <div row="1/2">
    <img src="path/to/image.svg">
  </div>
  <cd-activity row="1/3" name="q-what-is" points=200 type="Et Tu, Q?">
    <!-- same as above -->
  </cd-activity>
</cd-row>
```

Et Tu, Q? is part of the cd-module project itself, so if you'd like to file issues for it or consult the source code, just [head on over](https://github.com/cdig/cd-module).

<br>

## cd-page
This custom element is the highest-level grouping of content within a module.
Your module will have a `source/pages` folder.
Each file in this folder will have exactly one `<cd-page>` element that wraps all the page contents.
You'll import all of these page files into the `<body>` of the `index.kit` for your module.

```html
<cd-page id="my-amazing-page">
  <!-- page content -->
</cd-page>
```

**Requirements:**
* You must give each page an `id`, which must be unique within the module.
* The page file should have the same name as the `id` of the `<cd-page>`.

**Behaviour:**
The default styling creates a centred column with lots of top and bottom margin, with a nice shadow poking out from the corners to establish the vertical flow of the module. The ID is used for the title of the page in the Page Switcher, and the filename for Page Audio.

### Standalone
If you're creating a standalone animation-in-a-module, you'll probably only have one cd-page, so it should get some special styling. You can use the `standalone` class in this situation.

```html
<cd-page id="my-animation" class="standalone">
```

<br>

## cd-main
This standard element marks a major unit of content within a page.
You may include as many `<cd-main>` elements within the page as you'd like,
to break up the flow of the page into nice units.
Most of the content of your module — text, images and games — will go inside the `<cd-main>` element.
But you are also free to place content outside of the `<cd-main>` element.
This can be used to create full-width "hero" content, which will stretch edge-to-edge on mobile.
This is a great way to showcase beautiful photos.

```html
<cd-page id="my-amazing-page">
  <cd-main>
    <!-- content -->
  </cd-main>
  
  <img src="image/hero.png">
  
  <cd-main>
    <!-- content -->
  </cd-main>
  
</cd-page>
```

**Requirements:**
* The cd-main element must be a direct child of a cd-page.

<br>

## cd-map

Perfectly scalable layouts, responsive both horizontally and vertically. It works beautifully with the [Editor](https://github.com/cdig/editor).

### Motivation

With an uncanny mixture of padding, width, margin, absolute positioning, and magic,
cd-map gives you graphical CSS layouts that look and behave like a real vector graphic, or a photo.
They scale up and down perfectly, keeping everything in exact proportion.

You get to control how text is handled. By default, it does not scale (because that'd be silly),
but rather slides around on the image, to fit in the most comfortable location at any size. If you wanna cheese your way to an SVG-like behaviour, simply throw a `scale-text` attr on the map itself.

Using cd-map, you can even make content that is vertically-responsive, that scales down or up
based on the amount of available height, in addition to being perfectly horizontally responsive.

And of course, you can use CSS breakpoints to dynamically switch layouts,
CSS animations and transitions to move things around,
and whatever hand-written styling you'd like to spice things up.

### Markup

```html
<cd-map>
  <img src="background.png">
  <img pin         class="wellhead"    src="image/wellhead.png">
  <img pin         class="valve1"      src="image/hamer-valve.png">
  <img pin         class="valve2"      src="image/hamer-valve.png">
  <img pin         class="quintuplex"  src="image/quintuplex.png">
  <div pin="right" class="text">This is the pumping circuit.</div>
</cd-map>
```

Most commonly, you'll use a single background element like an img or object,
and a bunch of `pin`ned images and text positioned against the background.

#### pin

The `pin` attribute makes an element absolutely positioned within cdMap,
and gives that element helpful default values.
You can override these defaults with [your own values](#styling) as needed.

#### pin valves

The (optional) values of the `pin` attribute are used to set the registration/origin point:
When the content moves and scales, it'll scale relative to this point.
You can use any combination of X and Y values: `left`, `center`, `right`, and `top`, `middle`, `bottom`.
The default (when no value is given) is `top left`.
Most of the time, you only need to adjust the registration point for elements that don't scale,
like text or flow content.

```html
  <!-- These three are the same -->
  <img pin            class="" src="">
  <img pin="top left" class="" src="">
  <img pin="left top" class="" src="">
  
  <!-- These three are the same -->
  <img pin="top"        class="" src="">
  <img pin="top center" class="" src="">
  <img pin="center top" class="" src="">
  
  <!-- These two are the same -->
  <img pin="center"        class="" src="">
  <img pin="center center" class="" src="">
  
  <!-- These are invalid -->
  <img pin="top top"    class="" src="">
  <img pin="left right" class="" src="">
```

#### editable

The `editable` attribute activates the [Editor](https://github.com/cdig/editor) for that element.

```html
  <img editable pin="right" class="" src="">
````

### Styling

```scss
cd-map {
  .wellhead {
    left: 14.55%;
    margin-top: 24.66%;
    width: 11.45%;
  }
  
  .valve1 {
    margin-top: 21.75%;
    left: 33.75%;
    width: 2.6%;
  }

  .valve2 {
    margin-top: 22%;
    left: 40.25%;
    width: 2.6%;
  }

  .quintuplex {
    margin-top: 25.35%;
    left: 79.9%;
    width: 20.98%;
  }
}
```

#### Styling Items in The Map

*These styles rules apply to direct children of the map.
Deeper descendants can be styled however you want.*

You use `margin-top` and `left` to position graphical elements within the map,
using units that are a percentage of the size of the map.

These values don't even need to be typed-in by hand.
You can use the [Editor](https://github.com/cdig/editor) to do your layout visually,
and then just copy-paste the output into your stylesheet.

You can use any other hand-written CSS that you want.

To size these elements, you should add a `width`.
For images, make the `width` a percentage (proportional to the width of the map).
For text, set the `width` using `em` units, and optionally add the `scale-text` attribute to the `<cd-map>` itself for responsive text.
Use z-index for stacking, or backgrounds, border-radius, you name it.

#### Styling The Map Itself

If you aren't using a background element, or if your background element is insufficiently large, you will need to manually set the height of the cd-map.
You do this using `padding-top`, as a percentage of the width.
That gives you a scalable map that preserves aspect ratio.

```scss
cd-map {
  padding-top: 55%;
}
```

...Just guess and check until you find a nice value.


<br>

## cd-row
`<cd-row>` uses flexbox to create a dynamic multi-column layout. In this example, the three images will all appear side-by-side.

```html
<cd-row>
  <img src="image/puppy-1.jpg">
  <img src="image/puppy-2.jpg">
  <img src="image/puppy-3.jpg">
</cd-row>
```

Quick thing to note (which will be explained later): currently having a video inside of cd-row requires that video to be embedded within a div in order to work inside of IE.

#### Attributes

**Container — X Alignment:**
These attributes are applied to the cd-row element directly, and determine what happens when the items in the row aren't wide enough to occupy all available space in the row.

Example: `<cd-row row="space-between">`<br>
Default: `center`

Attribute     | Visual  | Description
-------------:|:-------:|------------------
center        | -abc-   | Items in the center, extra space on both sides.
left          | abc-    | Items to the left, extra space at the right.
right         | -abc    | Items to the right, extra space at the left.
space-around  | -a-b-c- | Extra space evenly split between items and around the outside.
space-between | a-b-c   | Extra space evenly split between items, but not around the outside.


<br><br>
**Container — Height & Y Alignment:**
These attributes are applied to the cd-row element directly, and determine what happens when the items in the row have differing heights. In pretty much all cases, the cd-row takes the height of the tallest element.

Example: `<cd-row row="top">`<br>
Default: `center`, or `top` if the cd-row has `class="text"`

Attribute | Description
---------:|------------------
center    | Items aligned at their vertical centers, ragged at the top and bottom. Good for rows of graphics.
top       | Items aligned at the top, ragged at the bottom. Good for rows of paragraphs.
bottom    | Items aligned at the bottom, ragged at the top.
baseline  | Items aligned at their text baseline. Good for single words of text.
stretch   | The height of row contents is stretched, matching the largest item. Good for boxes with a background color.


<br><br>
**Item — Width:**
These attributes are applied to the row items individually, and control their widths.

Example: `<div row="Sx">`<br>
Default: `1x`

Attribute                               | Description
---------------------------------------:|------------------
1x 2x 3x 4x 5x                          | Dynamic widths. These sizes specify how wide the item should be, relative to an item that's "1x". Items will then be scaled to fit in the available space. For instance, if you have one item that's 2x and one item that's 3x, it'll be like you've used a 5-column grid.
1/2 1/3 2/3 1/4 2/4 3/4 1/5 2/5 3/5 4/5 | Fractional widths. These sizes FORCE the item to be a certain fraction of the width of the cd-row. By using these sizes, you can have a row that doesn't use all the available width. This is desirable if you're using any of the fancy container sizing options described above. You can also make a row that's too wide — don't do this. To avoid rounding errors, it's better to use the dynamic widths if you're going to have content that actually fills the row.
Sx                                      | Content-based width. This one is very powerful. Rather than sizing based on the available space, this row item will take its width from its own content. This sizing rule works great with dynamic widths, and *sometimes* works okay with fractional widths (though you might risk the row becoming too wide).


<br><br>
**Item — Height & Y Alignment:**
These attributes are applied to the row items individually, and control their vertical size and positioning.

Example: `<div row="top">`<br>
Default: `center`

Attribute | Description
---------:|------------------
center    | The item's center is aligned with the center of the row's height.
top       | The item's top is aligned with the top of the row's height.
bottom    | The item's bottom is aligned with the bottom of the row's height.
baseline  | The item is aligned at the row's text baseline.
stretch   | The height of the item is stretched, matching the height of the row. If the item is the tallest in the row, then this (usually) has no effect.


<br><br>
**Item — Ordering:**
These attributes let you arrange the row items in a different order than they appear in your HTML. If two items have the same order, they'll take their order from the HTML.

Example: `<div row="2nd">`<br>
Default: `1st`

Attribute | Description
---------:|------------------
1st       | First (Default)
2nd       | Second
3rd       | Third
4th       | Fourth
5th       | Last

<br>

## call-out

Call-outs are used inside of a [cd-map](https://github.com/cdig/cd-map) to add interactive annotation. The `<call-out>` element appears as a little pulsating circle that, when hovered or tapped, reveals its child content in a pop-over box.

In this example, when you hover over the call-out, the word "Cylinder" will appear in a pop-over box to the left of the call-out circle.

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
    <p>These appear to be fine, so the problem is probably in a part of the system that appears to be broken.</p>
  </call-out>
</cd-map>
```

**Requirements:**
* You **must** specify **one** position attribute on the call-out element: `top`, `left`, `right`, or `bottom`. These attributes do not take a value.

**Behaviour:**
The call-out point is positioned just like any other cd-map element — using the `left` and `margin-top` CSS properties. You can use the Editor to position the call-out.