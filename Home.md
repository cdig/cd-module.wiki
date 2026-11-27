### cd-module v4.1 Developer Documentation

*This page is a technical reference for everything in cd-module. Do a "find on page" in your browser to quickly look things up. If something is missing, let me know!*

<br>

> **[Recent Changes](#recent-changes)**

<br>

* [Files & Folders](#files--folders)
  * [Project Structure](#project-structure)
  * [Hashes & Caches](#hashes--caches)
* [Features](#features)
  * [Comments](#comments)
  * [Dev Mode](#dev-mode)
  * [Focus Mode](#focus-mode)
  * [Print](#print)
  * [SVGs with Custom Fonts](#svgs-with-custom-fonts)
  * [Title, Ending, Byline](#title-ending-byline)
  * [Warnings](#warnings)
  * [Units](#units)
* [SVGA](#svga)
  * [SVGA Auto-Compiling](#svga-auto-compiling)
  * [SVGA Embedding from LBS](#svga-embedding-from-lbs)
  * [SVGA Configuration](#svga-configuration)
  * [SVGA HUD](#svga-hud)
* [Components](#components)
  * [Caution Sign](#caution-sign)
  * [Choice Words](#choice-words)
  * [Piece It Together](#piece-it-together)
  * [Q&A](#qa)
  * [Locking](#locking)
* [Elements](#elements)
  * [Standard Element Styling](#standard-element-styling)
  * [HTML Comments](#html-comments)
  * [`<call-out>`](#call-out)
  * [`<cd-activity>`](#cd-activity)
  * [`<cd-main>`](#cd-main)
  * [`<cd-map>`](#cd-map)
  * [`<cd-module>`](#cd-module-wrapper)
  * [`<cd-page>`](#cd-page)
  * [`<cd-row>`](#cd-row)
  * [`<cd-text-bubble>`](#cd-text-bubble)
  * [`<center-block>`](#center-block)
  * [`<dfn>`](#dfn)
  * [`<html>` element](#html-element)
  * [`<inline-answer>`](#inline-answer)
  * [`<side-scroller>`](#side-scroller)
  * [`<small-row>`](#small-row)
  * [`<video>`](#video)
* [Classes](#classes)
  * [Alignment Classes](#alignment-classes)
  * [Button Classes](#button-classes)
  * [Color Classes](#color-classes)
  * [Flip Classes](#flip-classes)
  * [Float Classes](#float-classes)
  * [Font Classes](#font-classes)
  * [Hide Classes](#hide-classes)
  * [Shape Classes](#shape-classes)
  * [Situation-Specific Classes](#situation-specific-classes)
  * [Special Classes](#special-classes)
* [Attributes](#attributes)
  * [editable](#editable)
  * [em-width](#em-width)
  * [hide-loading](#hide-loading)
  * [lbs-link](#lbs-link)
  * [legend](#legend)
  * [no-more-lookie-inside](#no-more-lookie-inside)
  * [outline](#outline)
* [Adventure](#adventure)
* [Miscellaneous](#miscellaneous)


<br><br>

# Files & Folders

<br>

### Project Structure
To get started with a new or existing cd-module, follow the [Content Lifecycle](https://github.com/cdig/docs/wiki/Content-Lifecycle) docs.

Inside your cd-module project folder, you'll find a bunch of different files and subfolders, depending on which `cdig` commands you've run. Here are the files and folders you'll be working with directly:

* The `source` folder is where you'll build your module.
  * The only stuff that should go inside the `source` folder is stuff that's actually used by the module.
  * Files like `my-page-OLD-VERSION.html` or `notes.txt` should be stored in the `resources` folder.
* The `resources` folder is where you'll put files that are related to the production of your module, but aren't actually used in the module itself.
* The `svga` folder is where you'll add child SVGA projects that should be auto-compiled as part of this module. See the section on [SVGA](#svga) below for more info.

Here's a list of all the files that might appear, with brief details about what they do:
```
your-project-folder
├─ cdig.json             # Metadata used by the cdig tool
├─ deploy                # Compiled files used to upload the module to S3 & LBS
├─ node_modules          # Dependencies used to compile the module
├─ package.json          # Metadata used to download node_modules
├─ public                # Compiled files used to develop & preview the module
├─ resources             # Author files that aren't used in the module
├─ source                # Author files that are compiled into the module
│  ├─ index.kit          # The main file that assembles all module HTML
│  └─ pages              # Source files for individual module pages
│     └─ objectives.html # Starter page generated when creating a new module
├─ svga                  # SVGA projects auto-compiled into this module
└─ yarn.lock             # Metadata used to download node_modules
```

<br>

### Hashes & Caches

When you `cdig deploy` your module to the web, a sophisticated optimization process takes place.

1. Every file in your compiled module (`public` folder) is scanned.
2. Files are renamed to a unique "hash" name based on the exact byte-by-byte contents of the file. Eg: `0a31e6292acc9d8f9f87eea371c85969.jpg`
3. The `cdig` tool checks if a file with this hash already exists on LBS.
4. If not, the file is uploaded.

This means that if you use the same file in two different projects, it's only going to be uploaded once to LBS, _even if the filename is different_.

When the user loads your module, these files are downloaded with caching set very far into the future (at least 1 year). This means that if you use the same file in two different projects, and the user looks at both of them within their 1 year subscription, they'll only have to download the file once.

So in v4, the more we share identical files between modules, the faster it is to upload, and the faster LBS will be for users.

One last tip: Here's a great way to make sure you're sharing identical files between modules. When you optimize your files by following the [Asset Optimization](https://github.com/cdig/docs/wiki/Asset-Optimization) guide, rename the file to include a `.min` segment in the name, like this: `myfile.min.jpg`. That way, when you go to use the file in the future, you don't accidentally re-optimize it, which would subtly change the data in the file, which would cause the file to have a different hash, which destroys the benefits outlined above.


<br><br>

# Features

<br>

### Comments
When previewing a cd-module Artifact on LunchBox Sessions, you can now add comments!
* Double-click on any cd-main to create a new comment.
  * If you're not sure where the cd-mains are, hold the option/alt key to turn on Focus Mode, which will show cd-mains in yellow.
* Comments support Markdown.
  * You can make text *italic* by writing it with asterisks or underscores `*like this*` or `_like this_`
  * You can make text **bold** by writing it with two of them `**like this**` or `__like this__`
  * You can make text `quoted` by writing it with backticks `` `like this` ``
  * You can make text [into a link](#) by writing it `[like this](cdiginc.com)`
  * Other Markdown tags _might_ not work, but I won't stop you from trying!
* When you're done writing your comment, hit return, escape, or click outside the comment to save it.
* Comments sync automatically. New comments by others will appear on the page after a brief delay.
* You can edit your own comments. To delete a comment, delete all the text.
* Comments are associated with each Artifact version — newly deployed versions start off blank, and comments on old versions of Artifacts will live on until those versions are eventually deleted.

<br>

### Dev Mode
Dev mode can be activated in several ways:
* When the URL contains a port (eg: `localhost:3000`)
* When a `?dev=true` query param is added to the URL.
* When `window.config.dev` is set to `true`
  * Please don't do this. It's only for advanced debugging.

There are several special features of cd-module available during development.
* The [Editor](#editable) is available.
* [Focus Mode](#focus-mode) is available.
* The [SVGA HUD](#svga-hud) is displayed.
* [Warnings](#warnings) are displayed.
* The right-click context menu is only available in dev mode.

<br>

### Focus Mode
You can option-click / alt-click on any [cd-main](#cd-main) to hide all other cd-mains. This makes it easy to test the responsive layout at different screen widths, without the browser scrolling away from the section you want to test. Focus Mode adds a query param to the URL, so the focussed section is preserved across reloads.

Focus mode used to be a developer-only feature, but it's now been improved and turned into a user-facing feature. You can read more about it here: [[https://www.lunchboxsessions.com/help/how-to-i-link-to-a-specific-section-of-a-lesson]]

<br>

### Print
There are special CSS rules that apply when a cd-module is printed, which should make it easier to review the module on paper. These rules haven't been updated in years, so if you're planning to do some printing, _caveat emptor!_

<br>

### SVGs with Custom Fonts
Normally, SVG files can't use custom fonts like Lato. However, when the `cdig` tool compiles your cd-module, it will inject some special code into each of your SVG images to let them load custom fonts.

This is awesome, but there are a few things you need to be aware of.

#### Use an `<object>` Tag
When using an SVG in your module, if you want the custom fonts to work properly, you have to embed it with an object tag, like `<object data="image/my-graphic.svg"></object>` and not `<img src="image/my-graphic.svg">`

Also, the same `<object>` tag restrictions that apply to SVGA reuse applies to SVG reuse — see [the note about hashes](#use-a-hash-for-reuse).

#### Only Certain Fonts
You can only use the following fonts and weights in your graphic:

* Architect's Daughter — Regular
* Helsinki — Regular
* Lato — Regular
* Lato — Italic
* Lato — Bold
* Rock Salt — Regular

Note that you can't use Lato Bold Italic, and you can't use any other font in Italic or Bold.

If you want to use a font that's not listed here, talk to Ivan.

#### It's Fallback Time
If you try to use a font that isn't supported, or if (say) something goes wrong and the font doesn't work, your graphic might look fine on your machine. However, when you test it on a PC or iOS, you'll see the fallback font — Times. Your only _sign of_ whether it worked or not is _the Times_.

#### Don't Be a Flash in the Pan
Use Illustrator, and [follow the guidelines](https://docs.google.com/document/d/1eAgSHQpCJVOGu61R5tbCGVrvexb93W7A_zngpyi0A70/edit?ts=5bdce141#)


<br>

### Title, Ending, Byline
Your module's `index.kit` file includes `#title`, `#ending`, and `#byline` elements.
* You should not modify the title or ending elements.
* Edit the byline to reflect how you'd like to be credited for the module.
* If your module has only one page, you should delete these elements.
* Styling is subject to change.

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

### Units

In a cd-module every version of the three choices learners have(Imperial, SI, and Bar) have to be written by hand.

To do this in a cd-module label each version with an attribute unique to the three unit selection options, `lbs-imperial`, `lbs-si`, or `lbs-bar`.

This is what it looks like:
```html
<p>Max pressure is
	<span lbs-imperial>3000 psi</span>
	<span lbs-si>2000 kPa</span>
	<span lbs-bar>1000 bar</span>.
</p>
```

If an element is identical in both metric systems you can use both attributes:

```html
<span lbs-si lbs-bar>20 cm</span>
```

This works for any element in cd-module pages:

```html
<div lbs-imperial>
	<h1>This entire section is:</h1>
	<p>Imperial Units<p>
</div>
<div lbs-si>
	<h1>This entire section is:</h1>
	<p>SI/Metric Units<p>
</div>
<div lbs-bar>
	<h1>This entire section is:</h1>
	<p>Bar/Metric Units<p>
</div>
<div lbs-imperial lbs-si>
	<h1>This entire section is:</h1>
	<p>Imperial Units and SI/Metric Units<p>
</div>
```

This also works with custom html elements, note that each has to be set up independently:

```
<inline-answer lbs-imperial answer="3000" unit="psi"></inline-answer>
<inline-answer lbs-si answer="2000" unit="kPa"></inline-answer>
<inline-answer lbs-si lbs-bar answer="80" unit="cm"></inline-answer>
```

#### Units for SVGA in cd-modules

Every SVGA is told by the cd-module page what the users unit preference so you don’t have to worry about anything other than updating the SVGA drawing and code(please refer to the SVGA wiki for drawing and code instructions). 

#### Debugging

The same parameters appended to the end of your project in SVGA work for cd-module as well, just use `?units=imperial`, `?units=si`, or `?units=bar` to force the page to load to the variation you want to see. This is useful for local builds where we have no way of reading the users profile from the live site.


<br><br>

# SVGA
Here are some details about SVGAs when embedded into a cd-module.

<br>

### SVGA Auto-Compiling
Auto-compiling is new in v4, and is the recommended way to compile SVGAs for a cd-module. The only times it won't work are:
* if the SVGA needs to be used in multiple cd-modules, or
* if the SVGA needs to be used standalone.

In those cases, you'll need to follow [Embedding from LBS](#svga-embedding-from-lbs).

#### Auto-Compile a Brand New SVGA

1. Create a folder named `svga` in your cd-module project root (that is, next to the `source` folder).
1. Inside this `svga` folder, create a new folder with the name of your SVGA, written in `lowercase-with-dashes` form.
1. Next, `cd` into that folder, run `cdig new`, type `s` for SVGA, then run `cdig clean`. You should be left with a source folder and a resources folder, as normal.
1. Add your SVG file to that source folder, as normal.
1. `cd` back to your outer cd-module project folder. Run the `cdig run` command to build your module. This will also build the SVGA, and auto-update when it changes.
1. To load the SVGA into a module page, write an `<object>` tag (more details in the [configuration](#svga-configuration) section below. The file path will be `svga/name-of-svga.html`. For instance:

```html
<object data="svga/three-section-valve.html"></object>
```

#### Auto-Compile an Existing SVGA
Follow the instructions above, but instead of creating a new SVGA, just move your existing SVGA project folder to the right place. Make sure that project folder is clean (as in `cdig clean`).

<br>

### SVGA Embedding from LBS
Start your SVGA as a standalone project. When you're ready, deploy it to LBS. When the Artifact page appears, there'll be a text field with a special URL for embedding. Copy the contents of this field, and use it as the data attribute of an object in your cd-module:

```html
<object data="lbs://my-svga"></object>
```

* The cd-module will embed whichever artifact version of the SVGA is marked as current.
* Embedded SVGAs will fail to load in dev, due to security restrictions that prevent LBS-hosted content from being loaded outside LBS. You can put the SVGA project folder inside your cd-module project folder for development, and then separate them when you're done.
* If you try to load an SVGA that doesn't exist on LBS (eg: if you didn't deploy it yet) or if you use an invalid data attribute (eg: if you put `.html` at the end), the auto-embed will fail. When you deploy the cd-module to LBS and preview it, you'll see 404 errors in your console with URLs like `EMBEDDED-SVGA-NOT-FOUND` followed by the data attributes you used.

<br>

### SVGA Configuration
You can add attributes to your `<object>` to configure the SVGA.

```html
<object em-width="10" data="svga/my-svga.html" x-background="false" x-settings="false"></object>
```

* You can set the width however you want — using `width`, `em-width`, or by putting the SVGA inside a cd-row.
  * You should not set the height.
* Attributes like `x-background` or `x-settings` override the values set in the SVGA's `config.coffee` file.
  * For a full list of options, see the [config.coffee](https://github.com/cdig/svga/wiki#configcoffee) section in the SVGA docs.
  * You can also provide your own custom data here, like `x-speed="100"`, and then access that data in your SVGA code using the [Mode](https://github.com/cdig/svga/wiki#custom-config-with-mode) tool.

#### Use a Hash for Reuse

If you're using the same SVGA in more than one place in your module, you need to make sure each of them has a unique `data` value. You can do this by adding a "hash" to the end of the path, like so:

```html
<!-- On the "intro" page -->
<object data="svga/my-svga.html"></object>

<!-- On the "review" page -->
<object data="svga/my-svga.html#review"></object>
```

<br>

### SVGA HUD
When running in [dev mode](#dev-mode), embedded SVGA content will show [the HUD](https://github.com/cdig/svga/wiki#hud) faintly in the top left.


<br><br>

# Components

<br>

### Caution Sign

Copy-paste one of these into your module.

WITH TEXT:
```svg
<svg width="260px" height="280px" viewBox="0 0 260 280" class="caution-sign" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><style>@keyframes caution{from{fill:#FC0}to{fill:#F90}}</style><path style="animation:caution .5s ease-out infinite alternate" fill="#FB0" stroke="#000" stroke-width="6" d="M25,225 C11,225 5,215 12,203 L117,21 C124,9 135,9 142,21 L247,203 C254,215 248,225 234,225 Z"></path><g fill="#000"><path d="M143,158 L116,158 L113,58 L147,58"></path><circle cx="130" cy="188" r="20"></circle><text font-family="Lato" font-size="40" font-weight="bold" x="130" y="275" text-anchor="middle">
  CAUTION!
</text></g></svg>
```

NO TEXT:
```svg
<svg width="260px" height="230px" viewBox="0 0 260 230" class="caution-sign" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><style>@keyframes caution{from{fill:#FC0}to{fill:#F90}}</style><path style="animation:caution .5s ease-out infinite alternate" fill="#FB0" stroke="#000" stroke-width="6" d="M25,225 C11,225 5,215 12,203 L117,21 C124,9 135,9 142,21 L247,203 C254,215 248,225 234,225 Z"></path><g fill="#000"><path d="M143,158 L116,158 L113,58 L147,58"></path><circle cx="130" cy="188" r="20"></circle></g></svg>
```

* To resize the sign, change the width and height attributes. It's on you to preserve the aspect ratio - it doesn't have to be exact, but try to stay within 10%.
* This sign might not blink in some versions of IE. It should still be a nice vivid orange, just without the animation.
* You are encouraged to tweak it to suit your needs, or to request changes to this original. Suggestions for tweaks:
  1. Change the "CAUTION!" text
  2. Change the animating colors by editing the bit that says
      ```css
      @keyframes caution{from{fill:#FC0}to{fill:#F90}}
      ```
      
<br>

### Choice Words

For an example of this game type, see the [Compare Two Systems](https://www.lunchboxsessions.com/materials/positive-non-positive-pumping/compare-two-systems-puzzle) puzzle.

```html
<cd-activity name="example-game" points="100" type="choice-words">
  <p>
    Choice words is a very simple game type. You should be able to use it
    anywhere that you have paragraphs of text. Within your paragraph, you
    can wrap individual <select>words</select> or <select>short phrases</select>
    with a select element.
  </p>

  <p>
    When the game runs, it will find all the select <select>elements</select>
    inside the game, and turn them all into blank select boxes. When the learner
    clicks on one of them, they'll see a list of all <select>choices</select>
    sorted alphabetically.
  </p>

  <p>
    Answers are marked correct in groups of 3, to limit the utility of brute-forcing.
    You can also add a wrong-answer tag anywhere inside the activity to provide some
    red herrings to throw off the learner.
  </p>

  <wrong-answer>banana</wrong-answer>
  <wrong-answer>voltage</wrong-answer>

  <img src="example-of-an-image.jpg">

  <p>
    This game is very simple, and you should be able to mix it in to your regular
    lesson content or make standalone puzzles out of it. You can put unrelated
    stuff, like images or cd-rows, inside the game and they should all work fine.
    If they don't, then don't!
  </p>

  <p>
    I recommend wrapping <select>nouns</select>, since that seems to make the game
    the most fun.
  </p>
</cd-activity>
```

<br>

### Piece It Together

```html
<cd-activity name="squeeze-manifold-pit" points="100" type="piece-it-together">
  <cd-map>
    <img src="image/squeeze-manifold.png">
    
    <img pin piece         class="wellhead"   src="image/wellhead.png">
    <img pin piece="valve" class="valve1"     src="image/hamer-valve.png">
    <img pin piece="valve" class="valve2"     src="image/hamer-valve.png">
    <img pin piece="wrong" class="puppy"      src="image/puppy.png">
    
    <div pin piece text    class="t-port">T-Port</div>
    <div pin target text   class="t-port">T-Port</div>
  </cd-map>
</cd-activity>
```

* Set up your [cd-activity](#cd-activity) as normal with `type="piece-it-together"`
* Put a [cd-map](#cd-map) inside the activity, and lay out your graphics and text however you wish.
* For each piece that should be draggable in the game, add a `piece` attribute.
  * If you want two elements to be interchangeable, give them matching values, like `piece="valve"` for all the valves.
  * If you want a piece to be unused, mark it with `piece="wrong"`
  * If you want to tweak the layout using [editable](#editable), remove the `piece` attribute temporarily. I just like to do a quick multiple-cursor selection of all the `piece`s, and replace them with `editable`s. Don't worry if your HTML says something like `editable="valve"`, that won't break anything.
* If the piece is just text (rather than an image), add the `text` attribute. The text will be wrapped in a padded box, to make it easier for smartphone users.
  * The default background color for `text` pieces is off-white, but you can easily override that using a color class.
  * If you want to make a drop target for your text, duplicate the text piece element and change the word `piece` to `target`. This is experimental, so ask Ivan for help if this doesn't work nicely for you. For an example of this feature, check the EHC Valves lesson.
  * To make all the text pieces the same size, add some CSS like:
    ```css
    [text] {
      min-width: 10em;
      text-align: center;
    }
    ```
    If adding this CSS makes your pieces panel look messed up, just refresh the page.
* The game creates the pieces panel for you, so bear in mind that it's going to get prepended to your activity (before the cd-map).
* Piece it together CAN NOT be used with an SVGA as a background element! (This is because of a load-time race condition between PIT and SVGA. Robyn, quit trying to make this happen. It will randomly load incorrectly.)

<br>

### Q&A
Copy this HTML template, give it a unique name (in accordance with [cd-activity](#cd-activity)) and away you go.

```html
<cd-activity name="NAME" points="100" type="Et Tu, Q?">
  <h4 class="question">
    QUESTION
  </h4>
  <div class="subtitle"><!-- Dynamic --></div>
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

Mark the correct answers with the `x-correct` attribute. If there's more than one correct answer, you get the "Select all correct answers" behaviour.

You can have as many answers as you want. Inside the answer `<label>` block, you can put plain text or HTML. If you're putting HTML in your answer, wrap your answer in a div, like so:

```html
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

The answers will be shuffled, except when the first answer is "True" or if there's a "no-shuffle" attribute added to the answers block, like so:

```html
<div class="answers" no-shuffle>
```

* If you put anything inside the answers block (eg: cd-rows, to better organize your image-based answers), you must also disable shuffling, since the the shuffling will demolish your customizations. If you forget to do this, you'll get a warning.
* If your answers are short (less than 120 characters total across all answers), the Q&A will use a "short-answer" layout, with the answers appearing as `inline-block` elements. If you have more than 120 characters across all your answers, the Q&A will use a "long-answer" layout, with the answers appearing as `block` elements. You can force the layout one way or the other by adding an `x-short` or `x-long` attribute to the `<div class="answers">` element.
* Writing guidelines for questions [found here](https://github.com/cdig/docs/wiki/Writing-Standards#multiple-choice-questions).
* You can add a `show-answer` attribute to put the Q&A activity in a mode that just shows the correct answer, useful for answer keys. Eg: `<cd-activity type="Et Tu, Q?" show-answer ...></cd-activity>`


<br><br>
### Locking
This is in beta, at best.
<br>
Locking can be applied to content within a cd-module. It removes all of the rest of the cd-main until the user causes the content to unlock. See: Power Amplification Card Puzzles. You can use cd-activities and svgas to lock content.

#### Setup 

1. Grab a copy of `activities.coffee` and `activities.scss` from an existing locking cd-module, and put it into your project. The coffee file goes inside of source/pages, and the scss can go into pages/styles, or just stay inside of pages.


##### cd-activity Locking

2. Skip to the bottom of activities.coffee, and follow the pattern to enter your locking cd-activities/svgas. E.g. If you want to lock at this cd-activity, `<cd-activity name="azipod1-1" points="100" type="Et Tu, Q?">` , add `setupActivity("azipod1-1")` to the setup. 

#### svga
Will fill in info here as soon as I remember where I have used this.

<br><br>

##### SVGA Locking

# Elements

<br>

### Standard Element Styling
Custom styling is added to certain standard elements.
* `<a>` - Inline block in LBS blue with an underline.
  * For info on linking to other content on lbs, see [lbs-link](#lbs-link)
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
* `<ol>`, `<ul>` - Extensively customized to support responsiveness and nesting. Limited to standard column width, with top & bottom margin.
  * `<ol>` in particular is super heavily customized. If you encounter weirdness when putting nested HTML elements inside the `<li>`s, it might help to wrap them with a div: `<li><div>My stuff is <em>awesome!</em></li>`
  * If you need to start an ordered list somewhere other than one, use `<ol style="counter-reset: item 3">` (this is zero based, so the displayed number will be 2 in this example.) 
* `<p>` - Limited to standard column width, with top & bottom margin.
* `<table>` — There's a bunch of styling applied to the table, tr, th, and td elements, so that your tables will look quite nice by default (which is normally a pain to do on your own).

<br>

### HTML Comments
You can add comments to your module HTML, like so:

```html
<!-- This is a comment -->

<!--
This comment spans multiple lines.
You can use longer comments to explain tricky things.
-->
```

You should use comments freely for whatever uses you desire. Comments are stripped out of the module when it is deployed, so don't worry about nefarious users seeing your random musings.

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

* You must specify a position attribute on the call-out element: `top`, `left`, `right`, or `bottom`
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
  * You are also free to [place content outside of the `<cd-main>` element](#content-outside-cd-main).
* cd-main must always be a direct child of a [cd-page](#cd-page).
* You can use the [`no-more-lookie-inside`](#no-more-lookie-inside) attribute to set a custom cutoff point for Look Inside previews.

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

#### cd-map Labels
Apply these classes to the [pin](#cd-map-pin)ned items.
* `controls` - Smaller font for control labels like "click and drag", in smoke.
* `dark` - Sets the text color to smoke.
* `label` or `light` - For placing text on images. Grey background, white text, slight text shadow, padding, center-alignment.

Note: Don't use them with call-outs.

#### cd-map Responsive Text
By default, when the screen is narrower than the [main column width](#cd-main), the font size of the cd-map scales with the width of the viewport.
* By default, this font scaling is 1:1 with the size of the screen — when the screen is half as big, the font is half the size. This works great with full-width images.
* If the responsive scaling effect is too dramatic (for instance, if the image isn't full-width, or if the text becomes too small to read after a while), you can apply the `less-scale` attribute: `<cd-map less-scale>`
* To disable the scaling effect entirely, use the `no-scale` attribute: `<cd-map no-scale>`
* If the cd-map is inside a [cd-row](#cd-row), the font size will automatically double when the cd-row switches to column layout, since this tends to produce a great result. To disable this, add the `no-col` attribute to the `<cd-map>`.
  * You can mix `no-col` and `less-scale`.
  * `no-col` and `no-scale` are redundant, so only use the one that's appropriate for your situation.
* You can do some fine-tuning by setting a desired `font-size` in the CSS for your individual cd-map items. This doesn't affect their scaling behaviour, but it does make them bigger or smaller overall.

#### cd-map Padding
If you aren't using a background image, or if your background image is insufficiently large, you will need to manually control the size of the cd-map. You do this using `padding`, as a percentage. Just guess and check until you find a nice value.

Expanding the size of a cd-map:

```scss
cd-map {
  padding-top: 15%;
  padding-left: 13%;
  padding-right: 23%;
  padding-bottom: 45%;
}
```

Establishing the size of a cd-map that has no background image:

```scss
cd-map {
  padding-top: 55%;
}
```

#### Using `outline` to help size a cd-map

1. Resize your view to either 320px wide (iPhone 5), or right above the breakpoint where we switch from column to row (667px - iPhone 6 Landscape), whichever size makes your map the smallest.
2. Throw the `outline` attr on your cd-map element: `<cd-map outline>`.
3. You want the purple debug box to completely enclose your map and all text. If necessary, add padding to the sides of your map in SCSS using `%` units, to create more space for your text.
4. If you're using `less-scale` or `no-scale`, set your pin="x y" attrs to pin the spot that shouldn't move with respect to the background image (the opposite side/corner will grow/shrink with respect to the image).
5. Position your elements using `editable`. Repeat steps 3 to 5 as needed.
6. Remove the `outline` and all `editable` attrs.

#### Troubleshooting an SVG in a cd-map being too small in Column view
Robyn, did you use Illustrator to create and export the image? Illustrator likes to export with responsive checked. This removes the width and height from the svg. Solution: Uncheck "Responsive" in the svg export dialogue box.

<br>

### `<cd-module>` wrapper
You'll see this in your web inspector. It's just a wrapper element that encloses everything from the [title](#title-ending-byline) to the [ending](#title-ending-byline), and all the [pages](#cd-page) in between. It establishes a bit of a styling "safety net" for the pages, containing absolutes and floats.

<br>

### cd-page
This custom element is the highest-level grouping of content within a module.
Your module will have a `source/pages` folder.
Each file in this folder will have exactly one `<cd-page>` element that wraps all the page contents.
You'll import all of these page files into the `index.kit` for your module.

```html
<cd-page id="my-amazing-page">
  <!-- page content -->
</cd-page>
```

* You must give each page an `id`, which must be unique within the module.
* The page file should have the same name as the `id` of the `<cd-page>`

#### Content Outside `cd-main`
Most of the time, the `cd-page` element will have [`cd-main`](#cd-main) elements as children, since the `cd-main` establishes the main column of the page.

But sometimes, it's nice to put other elements directly inside the cd-page, around or in between `cd-main`s.
This can be used to create extra large "hero" content.

```html
    ...
  </cd-main>
  
  <img src="beautiful-landscape.jpg">

  <cd-main>
    ...
```

Images, videos, and animations look great as direct children of the page — they get a bit of their own spacing, and may appear slightly larger than they would inside a `cd-main`.

* If you'd like to have this content go all the way edge-to-edge on the screen, apply the [full class](#full).
  * Beware of using this with [cd-map](#cd-map), since it has some font scaling rules that assume it's not stretching edge-to-edge at large window sizes.
* Content outside a `<cd-main>` gets a little extra space above and below it. To remove this space, add the [`no-top-pad` and/or `no-bottom-pad` classes](#no-top-pad-and-no-bottom-pad).
* It's sometimes useful to put the `<h1>` page titles above the first `<cd-main>`, for a bit of extra breathing room.

<br>

### cd-row
`<cd-row>` uses flexbox to create a dynamic multi-column layout.

#### cd-row Row X-Alignment
These attributes are applied to the `<cd-row>` element directly, and determine what happens when the items in the row aren't wide enough to occupy all available space in the row.

Modes: `row` and `col`<br>
Example: `<cd-row row="space-between" col="left">`<br>
Default: `row="center" col="center"`

Attribute     | Visual  | Description
-------------:|:-------:|------------------
center        | -abc-   | Items in the center, extra space on both sides.
left          | abc-    | Items to the left, extra space at the right.
right         | -abc    | Items to the right, extra space at the left.
space-around  | -a-b-c- | `row` only! Extra space evenly split between items and around the outside.
space-between | a-b-c   | `row` only! Extra space evenly split between items, but not around the outside.

#### cd-row Row Height & Y-Alignment
These attributes are applied to the `<cd-row>` element directly, and determine what happens when the items in the row have differing heights.

Modes: `row` only<br>
Example: `<cd-row row="top">`<br>
Default: `center`

Attribute | Description
---------:|------------------
center    | Items aligned at their vertical centers, ragged at the top and bottom. Good for rows of mixed text and graphics.
top       | Items aligned at the top, ragged at the bottom. Good for rows of text.
bottom    | Items aligned at the bottom, ragged at the top. Good for rows of graphics with captions.
baseline  | Items aligned at their text baseline. Good for rows of single words of text.
stretch   | The height of row contents is stretched, matching the largest item. Good for rows of colored boxes (like [cd-text-bubble](#cd-text-bubble)) with roughly equal amounts of text.

#### cd-row Item Width
These attributes are applied to the row items individually, and control their widths.

Modes: `row` and `col`<br>
Example: `<cd-row><div row="1/2" col="2/3">`<br>
Default: Automatic content-based width. This row item's width will depend on the natural size of the item's content. The item may grow or shrink depending on the available space.

Attribute                                | Description
----------------------------------------:|------------------
n/1 n/2 n/3 n/4 n/5 n/6 n/7 n/8 n/16 ... | Fractional widths. These sizes force the item to be a certain fraction of the width of the cd-row. By using these sizes, you can have a row that doesn't use all the available width — this is fine. You can also make a row that's too wide — don't do this.

#### cd-row Item Height & Y Alignment
These attributes are applied to the row items individually, and control their vertical size and positioning.

Modes: `row` only<br>
Example: `<div row="top">`<br>
Default: `center`

Attribute | Description
---------:|------------------
center    | The item's center is aligned with the center of the row's height.
top       | The item's top is aligned with the top of the row's height.
bottom    | The item's bottom is aligned with the bottom of the row's height.
baseline  | The item is aligned at the row's text baseline.
stretch   | The height of the item is stretched, matching the height of the row. If the item is the tallest in the row, then this (usually) has no effect.

#### cd-row Item Ordering
These attributes let you arrange the row items in a different order than they appear in your HTML. If two items have the same order, they'll take their order from the HTML. `3rd` is the default, so use `1st` or `2nd` to pull something to the front, or `4th` or `5th` to push something to the end.

Modes: `row` and `col`<br>
Example: `<div row="2nd">` or `<div col="4th">`<br>
Default: `3rd`

Attribute | Description
---------:|------------------
1st       | First
2nd       | Second
3rd       | Third (Default)
4th       | Fourth
5th       | Last

#### cd-row Other

See also the [text class](#text).

<br>

### cd-text-bubble

```html
<cd-text-bubble class="red">Text in here goes in a red bubble.</cd-text-bubble>
```
* Color as you wish with the [background color classes](#color-classes).
* The text color will be set automatically to white or black, whichever is easier to read.

#### Speech Bubbles!

````html
<cd-text-bubble class="bottom speech billy">
  <div>There will be math. Oh yes, there will be math.</div>
</cd-text-bubble>
````

* Add the `speech` class to a `cd-text-bubble` to make it a speech bubble.
* Add a `top`, `left`, `right`, or `bottom` class to point a stem off that side of the bubble.
    * The stems are a half triangle. If you want to flip that half triangle, apply a `flip-x` or `flip-y` class to the `cd-text-bubble`, and then another `flip-x` or `flip-y` to the bubble's content.
* To color the speech bubble, use the appropriate character name. Don't use the color name, because we might change a character's color in the future. Here's the [Google Doc](https://docs.google.com/document/d/1Yp1vXVimVnKMawnrw3YCk1riW9JKff5J-BmQi1Hzc1k/edit) if you can't remember who is who.
    * **benjamin**  is purple
    * **billy**     is blue
    * **dimitri**   is yellow
    * **frank**     is forest green
    * **kevin**     is light brown
    * **hank**      is navy
    * **jj**        is teal
    * **john**      is mint
    * **morty**     is orange
    * **nathan**    is smoke
    * **pat**       is green
    * **ruth**      is light-blue
    * **sophie**    is rose
    * **treebeard** is brown
* The text needs to be wrapped with a `<div>` or `<p>` something — any container will work. Otherwise, the text will end up as the same color as the bubble background.

<br>

### center-block
Put one or more block-level elements inside a center-block. They'll be centered if they're smaller than the screen width. If they're larger, text will wrap, but it'll be left-aligned. This is generally nicer for paragraphs than traditional center alignment.
```html
<center-block>
  <p>This text is short. It's centered.</p>
  <p>
    This text is much longer.
    If it's wider than the width of the screen,
    it'll be wrapped and left-aligned.
    That looks nice.
  </p>
</center-block>
```

<br>

### `<dfn>`
This element is used for terms that should appear in our glossary.

```html
<p>May the <dfn>force</dfn> be with you.</p>
```

* Treat it like Wikipedia. Don't wrap every instance of a term with `<dfn>`, just the first instance, or the next instance if it's been a while since the last instance.
* Terms will get a bit of special styling to make them stand out. For now, it's blue text.
* In the future, terms will be turned into links that open the glossary. Glossary entries may link back to the page(s) where you used `<dfn>`.

<br>

### `<html>` element
Extensively customized to establish overall page style. Things that might noticeably affect your module will be listed here.

* A boatload of media queries slightly, gradually ramp up the font size as the screen width increases, from `17px` for devices smaller than 1000px wide, up to `24px` for devices larger than 2350px wide.
* The tap highlight color for smartphones is a very transparent white.
* The line-height is ~10% larger than normal.

<br>

### `<inline-answer>`
A handy little activity that you can use in a cd-map or right inside your paragraph text. The learner will need to type in an answer, then click a "submit" button.

```html
<inline-answer label="Radio Moscow" hint="---.-" unit="Hz" answer="123.4"></inline-answer>

<inline-answer label="Radio Free" type="text" hint="-o--o-" answer="London"></inline-answer>

<inline-answer hint="--" answer="42"></inline-answer>
```

* `answer` is the correct answer.
* `hint` is required. It shows the user the shape of the expected answer. Please use dashes for letters and numbers, with an optional decimal dot. You can also insert some correct letters/numbers in the hint pattern, like in the second example above.
* `label` is an optional text label that will appear over the input field. Most useful when the inline-answer is inside a cd-map.
* `type` is an optional setting to adjust the algorithm that checks whether an answer is correct.
    * "number" (default) — converts the input and answer from String to Number, and then compares them for equality. (This *might* cause weirdness with some decimal numbers, so watch out for that.)
    * "text" — case-insensitive text matching.
    * "exact" — case-sensitive text matching.
* `unit` is an optional unit of measurement that appears next to the input field.
* You can add a `show-answer` attribute to put the inline answer in a mode that just shows the correct answer, useful for answer keys. Eg: `<inline-answer show-answer ...></inline-answer>`

<br>

### `<small-row>`
This is a lightweight alternative to [cd-row](#cd-row), with a few key differences. Let's start with an example.

```html
<small-row row="top">
  <div row="1/3"><p class="caption">Diesel engine converts chemical energy to rotational energy</p></div>
  <div row="1/3"><p class="caption">Pump converts rotational energy to a combination of kinetic and potential energy</p></div>
  <div row="1/3"><p class="caption">Motor converts the kinetic/potential energy combination back to rotational energy</p></div>
</small-row>
```

`small-row` has a few notable differences from cd-row:

* small-row does not switch to a column layout on narrow screens
* the font size inside row items is slightly smaller
* the row item element must be a div with no classes
* you can use a small-row inside a cd-row or cd-text-bubble
* does not support the [text class](#text)

It supports many of the same attributes as `cd-row`:

* [Row X-Alignment](#cd-row-row-x-alignment)
* [Row Height & Y-Alignment](#cd-row-row-height--y-alignment)
* [Item Width](#cd-row-item-width)
* [Item Height & Y-Alignment](#cd-row-item-height--y-alignment)

Please only use small-row in situations where cd-row absolutely does not work, and you can't find a nicer alternative. It's a special purpose tool meant for special situations, not a general layout tool for everyday use.

<br>

### `<side-scroller>`
We sometimes want a way to say, "This element _has_ to be a certain minimum width, and so on narrow screens, we want it to scroll side to side". Enter the `<side-scroller>`:

```html
<side-scroller>
  <table em-width="50">
    ...
  </table>
<side-scroller>
```

* Put one thing inside the side-scroller, and give it an em-width. Fingers crossed, it'll always been exactly that wide, but it'll scroll sideways on small screens.
* On iOS, Android, and Macs with trackpads, there's no UI hint that the item can be scrolled sideways. On Windows and Macs with mice, there will probably be a horizontal scroll bar at the bottom.
* This custom element is experimental, so please ask for help using it if it doesn't work as expected.

<br>

### `<video>`
Here's primer on how to use videos (such as those rendered by Chris) in our HTML media.

If your video is big, long, and beautiful, or if it has any sound, you should upload & embed it from Vimeo — [follow these directions](#vimeo). On the other hand, if your video is short and small — more like a GIF than a movie — continue reading.

The standard pattern for embedding a looping video is as follows.

```html
<video src="video/my-video.mp4" autoplay controls loop muted playsinline></video>
```

* Like images, videos need to be sized appropriately (roughly 1.2 times the biggest display size) and compressed as much as possible (just to the point where gross artifacts become clearly visible).
  * It's worth reviewing the docs on [Asset Optimization](https://github.com/cdig/docs/wiki/Asset-Optimization).
* The `autoplay` attribute will both preload the video and automatically start playing it.
  * If you're using `autoplay`, it's best to use the `muted` attribute as well, or else it might not autoplay on some mobile devices.
* The `controls` attribute will show browser controls for the video. If you don't include it, the video may or may not have controls, depending on the browser.
* The `loop` attribute will.. you know.
* The `playsinline` attribute tells mobile devices not to open the video up in a fullscreen window when played.
*  The poster attribute will let you specify an image to show until the video is played. This is nice to use when the video isn't set to `autoplay`.
    ```html
    <video src="video/my-video.mp4" poster="image/my-video-preview.png"></video>
    ```


<br><br>

# Classes

<br>

### Alignment Classes
Yay, it's like Web 1.0 all over again. Sigh.
```html
<div class="left">"Purple chips are pretty good."</div>
<div class="right"><em>Prime Minister Ivan</em></div>
```
* `center` - Center-aligns inline content.
* `center-text` - Center-aligns inline content.
  * DEPRECATED: use `center` instead.
* `left`   - Left-aligns inline content.
* `right`  - Right-aligns inline content.

<br>

### Button Classes
You probably won't ever need to make buttons, unless you're doing some custom scripting.
```html
<div class="buttons">
  <a class="button">FEED ME YOUR CLICKS</a>
  <a class="button">NO, FEED ME</a>
</div>
```
* `button` - Standard LBS button style.
  * Best used on an `<a>`
  * Consider using the `<button>` element instead.
* `buttons` - Put this on the parent of buttons to make them contiguous.
  * Best used on a `<div>`

<br>

### Color Classes
You can see the background or text color using these classes.
```html
<cd-text-bubble class="yellow orange-text">
  I'm damned impossible to read :(
</cd-text-bubble>
```

These are applied as background colors. To use them on text, add `-text` to the end of the color name.
* `white`, `black`
* `silver`, `grey`, `smoke` - Blue-tinted shades of grey.
* `red`, `orange`, `yellow`, `green`, `blue`, `indigo`, `violet` - LBS-standard primaries.
  * `blue` is LBS blue, not CDIG blue.
* `cdig-blue` - Ah, there it is!
* `off-white` - A nice super-silver. Good for subtle backgrounds.
* `navy`, `maroon`, `teal`, `mint`, `pink`, `brown` - Weird extra LBS colors.
* `light-green`, `light-blue`, `dark-blue` - Weird extra cd-module colors.
* `transparent` - Used to kill a default background color.

These are applied as text colors. To use them on backgrounds, add `-bg` to the end of the color name.
* `atmospheric-pressure`, `no-pressure`, `low-pressure`, `medium-pressure`, `high-pressure`, `vacuum-pressure`
* `electric`, `magnetic`

See also: the LBS Wiki [page on colors](https://github.com/cdig/docs/wiki/Colors), which gives the hsl/hex values for each color.

<br>

### Flip Classes
These wicked cool flip wizards are here to knock off your socks and upturn your stocks!

```html
<img class="flip-x" src="now-i-am-looking-the-other-way.jpg">
<p class="flip-y">UPSIDE DOWN TEXT</p>
```

* `flip-x` flips the element horizontally
* `flip-y` flips the element vertically
* `flip-xy` flips along both axes, which is equivalent to a 180° rotation

* These dolphin-cool flipper doodles use the CSS `transform` property, so you might have issues if you combine them with other things that do transforms. If that even becomes a problem, just wrap a div around your thing and flip that.
* You might also have problems if you flip something that isn't rectangular (for instance, a wrapped inline element), because then it might cover up some other element. That happens because CSS transforms don't affect the layout position of the element, just the rendered position. Not likely something you'll ever run into, but if you do, do a kickflip off it and call Ivan over to grind it down.

<br>

### Float Classes
Floats are standard part of CSS/HTML layout. If you've never worked with them before, you're probably best to not use them, since they're very powerful but also very difficult to use, unless you're confident in your understanding of the way HTML is rendered.
```html
<p class="contain-float">
  This text will flow around the example image.
  It looks rather nice, especially when the surrounding text is quite long.
  <img class="float-left" src="example.jpg">
  You generally want to have some text above the image, and quite a bit of text after the image.
  If you're looking for examples where floats are useful, I'd be happy to provide some.
  That said, in general, cd-row is a much richer tool and you should stick with it.
</p>
```
* `float-left`, `float-right` - When an element is floated, it's pulled out of normal flow, and pushed to either the left or right edge of a containing element. Inline elements (like text) will flow around the floating element.
* `clear-float` - You can "clear" an element, which forces it to come after any floating elements.
* `contain-float` - You can also set a parent of a floating element to "contain" the floating element. If you _don't_ do this, the floating element might poke out the bottom of the parent. The contain uses `overflow: hidden`, so it might cause some unexpected side effects. Use only when necessary.

<br>

### Font Classes

#### Semantic Fonts
The most common case for using a custom font is to give your text a hand-written look.
There are two handy classes you can use to accomplish this effect:

```html
<p class="handwriting">Looks like it was written in pen/pencil.</p>
<p class="felt">Looks like it was written with a felt marker.</p>
```

We call these classes _semantic_ because you aren't picking a particular font to use,
you're just picking the meaning that the font should convey.
If you come up with an idea for a new semantic font we should have (eg: a "danger" font, or a "heavy duty" font, etc)
find a font that you'd like to use for that purpose and let Ivan know.

#### Custom Fonts
If you want to use a specific font, the following fonts are available:

* architects-daughter
* helsinki
* lato-black
* lato-black-italic (†)
* lato-bold
* lato-bold-italic (†)
* lato-hairline
* lato-hairline-italic (†)
* lato-heavy
* lato-heavy-italic (†)
* lato-italic
* lato-light
* lato-light-italic (†)
* lato-medium
* lato-medium-italic (†)
* lato-regular (†)
* lato-semibold
* lato-semibold-italic (†)
* lato-thin
* lato-thin-italic (†)
* rock-salt

Note: fonts marked with a (†) are not yet available (as of May, 2023). Check back in a few weeks.

Apply fonts in your HTML as a class:

```html
<div class="helsinki">I'm Helsinki</div>
<div class="lato-heavy">I'm Lato Heavy</div>
```

* Fonts are inherited, so you should apply them to a common ancestor rather than individually to each child.
* For the fonts that come in a "bold" weight, you don't need to use the (eg) `quicksand-bold` class, you can just use (eg) `quicksand` and a `<b>` element.

<br>

### Hide Classes
When you have some HTML you'd like to have.. you know.. "disappear"..

```html
<p class="hide-row">Small screens are the best!</p>
<p class="hide-col">Large screens are the best!</p>
```

* `hide-row` - This element will be hidden when in the wide row-oriented layout (computers and tablets).
* `hide-col` - This element will be hidden when in the narrow column-oriented layout (phones).

Now, it might be tempting to use these classes to overcome the pains of responsive design — just build two versions of your content, one for small screens, a separate one for large screens. For instance, you might duplicate the HTML for a cd-map, so that you can lay them out differently for each screen size. **You are expressly forbidden from doing this. Do not put duplicated content in your HTML.** You should only use these classes to hide an unimportant element when it doesn't make sense in one layout, or causes a problem.

* Very Good: Hiding a character image because it juxtaposes weirdly with adjacent images on phones
* Good: Swapping to a closely-cropped version of an image on phones because it's otherwise too hard to see an important detail
* Neutral: Showing a long paragraph on big screens, and switching to a shortened paragraph on phones
* Bad: Having an `<h1>` inside a cd-row on large screens, and switching to a different `<h1>` outside the cd-row on phones
* Very Bad: Two different layouts for the same cd-map

<br>

### Shape Classes
The shape classes use CSS to crop an image or element to a certain shape. We only have a few shapes for now, but more advanced shapes (triangles, paths) are possible if there's a desire to use them.

<br>

#### circle & oval
```html
<img class="circle" src="square-image.png">
<img class="oval" src="rectangular-image.png">
```
* `circle` - Crop the element to a circle (or pill, if rectangular).
* `oval` - Crop the element to an oval (or circle, if square).
* Best used on images and videos. Also usable on colored boxes like [cd-text-bubble](#cd-text-bubble), though beware that contents might get cut off.

<br>

#### small-circle
Small circle is a special circle class used for numbering things.

```html
<p><span class="small-circle">1</span> Do this stuff first.</p>
<p><span class="small-circle">2</span> Do this stuff second.</p>
```

You can customize the text and background colors.

```html
<span class="small-circle red white-text">500</span> This error code means the server exploded.
```

Small circles work great inside [small-rows](#small-row), but you need to give their div an em-width. We've found that `3.5` works best on both wide and narrow screens.

```html
<small-row>
  <div em-width="3.5">
    <span class="small-circle">3</span>
  </div>
  <div>
    In matters of topsy-turveydom, this is the number of little maids from school.
  </div>
</small-row>
```

<br>

### Situation-Specific Classes
Some classes only have their effect when used in a particular place, or when combined in a particular way.

<br>

#### cd-map labels
For info on the classes `controls`, `dark`, `label`, `light`, see [cd-map Labels](#cd-map-labels).

<br>

#### full
Only applies to content that's [outside a `<cd-main>`](#content-outside-cd-main).
This class makes the content go fully edge-to-edge, which looks absolutely gorgeous for images and artwork that have a high width-to-height ratio.

```html
    ...
  </cd-main>
  
  <img class="full" src="beautiful-landscape.jpg">

  <cd-main>
    ...
```

* Images with a high width-to-height ratio can be annoying on phones. It's recommended that you use the [hide classes](#hide-classes) to switch to a more closely-cropped image, or a different image that serves the same function, for small screens.
* Beware of using this with [cd-map](#cd-map), since it has some font scaling rules that assume it's not stretching edge-to-edge at large window sizes.

<br>

#### `no-top-pad` and `no-bottom-pad`
Only applies to content that's [outside a `<cd-main>`](#content-outside-cd-main).
Normally, these elements are given a bit of extra top and bottom space.
These classes remove that space.

```html
    ...
  </cd-main>
  
  <img class="no-top-pad no-bottom-pad" src="beautiful-landscape.jpg">

  <cd-main>
    ...
```

<br>

#### text
Only applies to [`<cd-row>`](#cd-row). This class makes the row items equal width and top-aligned.

```html
<cd-row class="text">
  <div><p>I'm a column of text that will look nice next to these other columns.</p></div>
  <div><p>I'm another column of text that will look nice next to these other columns.</p></div>
  <div><p>I'm yet another column of text that will look nice next to these other columns.</p></div>
</cd-row>
```

The above example, which uses `class="text"`, is equivalent to the following example that doesn't.

```html
<cd-row row="top">
  <div row="1/3"><p>I'm a column of text that will look nice next to these other columns.</p></div>
  <div row="1/3"><p>I'm another column of text that will look nice next to these other columns.</p></div>
  <div row="1/3"><p>I'm yet another column of text that will look nice next to these other columns.</p></div>
</cd-row>
```

<br>

### Special Classes
These classes are one-offs that don't fit into a broader category.

<br>

#### caption
For styled text that sits nicely under an image, video, or object.
```html
<img src="blah.png">
<div class="caption">A wild Blah in its natural habitat.</div>
```
* Best used on a `<div>`
* Captioned text should always be under the image, not above.

<br>

#### caution
Bold red text for warning statements.
```html
<p class="caution">Never tell me the odds!</p>
```
* Best used on an `<em>` or `<p>`
* Since red-green color blindness is common, it's best to use the [caution sign](#caution-sign) in conjunction with this class.

<br>

#### formula
Inline-block navy text with an off-white background and a bit of padding, for science & math formulae.
```html
<p>The most trite example of a formula is <span class="formula">e = mc<sup>2</sup></span>, also known as "Rolly's Theorem" (calculus joke, move along).</p>
```
* Best used on a `<span>`
* The inline-block means it's less likely to break when wrapping.

<br>

#### framed
Adds a grey border to images.
```html
<img class="framed" src="caravaggio.jpg">
```
* Best used on an `<img>`, `<video>`, or `<object>`
* Under normal circumstances, the frame is created using an **outline**. Outlines don't occupy space, which allows the frame to be cut-off by the edge of the screen if the image is full-width. However, outlines don't support border-radius, so when you use `framed` along with `circle` or `oval`, it'll use a real **border** instead of an outline. If you encounter other cases where `framed` is interacting badly with other styling, please report it.

<br>

#### inbl
Gives the element `display: inline-block`, which is useful as a gentle way to discourage text wrapping without the nasty side effects of `white-space: nowrap`.
```html
<span class="inbl">123 456.78 lbs</span>
```
* In paragraphs, use this on numbers with spaces as thousands-separators, numbers with units, and other cases where text needs to hold together.
* When the text is floating off on its own, or for actual math formulas, it's better to use the [formula](#formula) class.
* You can use `"inline-block"` instead of `"inbl"` if you prefer.

<br>

#### narrative-speech

* This feature is intended for adventure style cd-module projects.

* There should be two <div> tags nested within another <div> tag. The parent tag uses the class narrative-speech. E.g.

```html
<div class="narrative-speech">
  <div class="billy">Billy</div>
  <div class="general">So it's your first day on the job. Congratulations!<br>We've had a pump failure on the HPU for our hydraulic    press and we need a replacement ASAP.</div>
</div>
```

* Using the example above, the author of the project declares two SCSS classes, (billy and general), within the stylesheet. The author will have to set the background-color and border-color properties, but positioning properties are taken care of by narrative-speech. E.g.

```scss
.billy{
  background-color: #3F5CA6;
  border-color: #3F5CA6;
}
.general{
  background-color: #363A49dd;
  border-color: #363A49;
}
```

<br>

#### strike
Adds a ~~line-through / strike-through~~ to the text.
```html
<p class="strike">Strike 1</p>
<p class="strike">Strike 2</p>
<p>Third time's the charm!</p>
```

<br>

#### vimeo
If your video is big, long, and beautiful, or if it has any sound, you should upload & embed it from Vimeo, following the directions below. On the other hand, if your video is short and small — more like a GIF than a movie — read the instructions under the [`<video>` element](#video) above.

If you've never uploaded a video to Vimeo before, talk to Chris or Ivan for a primer.

To embed an existing video from Vimeo in your cd-module, you first need to grab the URL of the uploaded video. It'll look something like this:

```
https://vimeo.com/252541214/1b70577eb9
```

The first number in the URL is the _video ID_, and the second (hex) number is the _hash ID_.

Copy-paste the following embed code into your module, and replace `VIDEO_ID` and `HASH_ID` with the values from the URL.

```
<div class="vimeo"><iframe src="https://player.vimeo.com/video/VIDEO_ID?h=HASH_ID&color=374D90&title=0&byline=0&portrait=0&dnt=1" frameborder="0" allowfullscreen></iframe></div>
```

* If you do not see the HASH_ID in the URL for your video, ask Ivan for help.
* This won't work in dev — for security reasons, Vimeo embeds will only load when running right on the LBS site.
* If you put the `framed` class on the video, you're going to get white "pixel cracks" between the frame and the video, depending on the size of your browser window. This is unavoidable, so I recommend not using a frame.
* If you put the video inside a cd-row, you probably don't need to wrap it with a div — the `<div class="vimeo">` can be a direct child of the cd-row. If you have trouble sizing it, you can try putting `em-width` or `row` attributes on that div, or you can try wrapping it with a div and putting those attributes on there. Try it, see what works, and replace this long bullet point with some better advice, yo.

<br><br>

# Attributes

<br>

### editable
When running in [dev mode](#dev-mode), the `editable` attribute activates the [Editor](https://github.com/cdig/editor) for that element.
```html
<cd-map>
  <div pin editable>I'm draggable!</div>
</cd-map>
```
Use the [Editor](https://github.com/cdig/editor) to do your [cd-map](#cd-map) layout,
and then just copy-paste the output into your stylesheet.

<br>

### em-width
The `em-width` attribute is (along with [cd-row](#cd-row)) one of the most powerful ways to control the size of elements in your module.

```html
<p em-width="24">This is a paragraph that'll wrap to a nice, narrow column.<p>
<img em-width="16" src="this-image-will-be-a-good-size.png">
<cd-row>
  <div em-width="10">
    You can use em-width to set the size of your cd-row items!
  </div>
  <div em-width="20" row="1/2">
    If you set both em-width and row, em-width will probably win.
  </div>
</cd-row>
<cd-map em-width="16">
  <img src="map.png">
  <div pin class="thing">
    You can use em-width to constrain the size of cd-map.
    Apply it to the map, or a parent element of the map,
    and not to the background image/object inside the map.
    Be sure to test carefully and apply no-scale if needed.
  </div>
</cd-map>
```

* The unitless number you set as `em-width` will be used to set the element's `width` CSS property, using `rem` units.
* A `max-width: 100%` rule will also be applied.
  * This gives the `em-width` a bit of a "try to be this large, but shrink if you need to" behaviour.
  * This plays nicely with width-constraining layout tools like [cd-row](#cd-row).
* `em-width` applies uniformly in both wide and narrow layouts. Due to the [HTML element](#html-element)'s slight, gradual decrease of font size as the screen width decreases, `em-width` works great for sizing things that should only slightly adapt to the change in screen size. Examples of this include character graphics and short [cd-text-bubbles](#cd-text-bubble). It's often best to give them an `em-width` and otherwise leave their size unconstrained — for instance, if they're in a cd-row, you don't need to worry about setting `row="1/2" col="2/5"`-type rules for them.

<br>

### hide-loading
The `hide-loading` attribute makes an element `display: none` while the cd-module is loading.
```html
<div hide-loading>
  I'm broken until everything has loaded — probably because I require JavaScript for part of my setup.
</div>
```
The element is unhidden after all HTML finishes downloading and scripts begin to execute (i.e. when `DOMContentLoaded` scripts fire), but not necessarily after styles, images, videos, or objects have loaded.

<br>

### lbs-link
The `lbs-link` attribute allows you to link to other parts of the LBS site.

```html
<p>
  Take a look at our session on
  <a lbs-link="explore/hydraulics/fixed-variable-displacement-pumps">Fixed & Variable Displacement Pumps</a>
</p>
```

The path that you use comes from the URL of the page you want to link to — it's everything after the `.com`. You're best off opening the page you want to link to in your browser, and then copying that part of the URL.

* You can link to Sessions (like the example above), Materials (including quizzes), or other parts of the site.
* Make sure to test that your link works as expected. If your link is visible to public users (eg: if it's in the free preview part of a lesson), check that it works in a reasonable way for people...
  * who are not logged-in (eg: that it directs them to the `/login` login/singup page, not an error page)
  * who do not have a paid account (eg: that it directs them to the `/join` membership enrollment page, not an error page)
* By using this special attribute rather than a standard link, we get a handful of extra safety and analytics features.
For example, we can easily figure out if renaming a session will break any existing links in our content, since we'll be tracking where all these special links are used.
  * Note that this isn't an automatic process, so if you are aware of an lbs-link that might be broken, please check and change it.
* If you need to link to content outside of LBS...
  * Tell Ivan
  * Use a regular `href` attribute rather than the special `lbs-link` attribute.
  * If you want it to open in a new window, add these `target` and `rel` attributes to your link: `<a target="_blank" rel="nofollow noopener noreferrer" href="THE URL">`
  * If you want it to open in the same window, use this `rel` attribute: `<a rel="nofollow external" href="THE URL">`

<br>

### legend
The legends (aka color keys) are popup panels that show the meaning of hydraulic and electrical colors. You add the `hydraulic-legend` or `electrical-legend` attribute to a button, and the rest is automatic. For convenience, just copy these examples.
```html
<center><button hydraulic-legend>Hydraulic Color Key</button></center>
```
```html
<center><button electrical-legend>Electrical Color Key</button></center>
```
* You are free to change the text in the button.
* You can change or remove the `<center>` if you'd prefer a different placement.

<br>

### no-more-lookie-inside
Use this attribute to set where the free Look Inside preview will end, with [cd-main](#cd-main)-level granularity.

```html
...

</cd-main>

<cd-main no-more-lookie-inside></cd-main>

<cd-main>

...
```

* You _must_ use this attribute on a [cd-main](#cd-main), exactly as written in this example.
  * No extra spaces, nothing inside the cd-main.
  * The cd-main has to follow all the usual rules that apply to a cd-main.
* Alternatively, you can use the number field when editing a Material to set the length of the Look Inside preview to a desired number of cd-pages.
  * The cd-main method overrides the cd-page method.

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


<br><br>
# Adventure
## Structure
Adventures are built off of CD-module. Create a single html page, and make sure to give the cd-page an id of "adventure". This is a special id with special powers. Each cd-main in that page will become a single "page", gone through in the order you list in the html.

### Can I...?
We *think* you can do anything in an Adventure that you can do in a cd-main, so this would include incorporating video, Piece It Together, Choice Words, & more. Please add notes here as you learn more about what works and what doesn't.

#### Successfully used!
* SVGA
* cd-map

### Inline Answers in Adventures
Inline answers do not render properly when the parent `<cd-main>` is set to `display: none;`. The work-around for this is to add the `adventure-forced-ia-reload` attribute to any parent `<cd-main>` with `<inline-answer>` tags within, doing this will force the elements to recalculate their width styles when the parent `<cd-main>` becomes visible.

```
<cd-main id="someAdventureSlide" adventure-forced-ia-reload>
   <cd-map>
      <inline-answer label="Radius" hint="-.--" unit="in" answer="1.78"></inline-answer>
   </cd-map>
</cd-main>
```


### Sample Adventure html Page
```
<cd-page id="adventure">
  
  <cd-main>
    
    <img src="images/first-day.png">
    
  </cd-main>
  <cd-main>
    
    <cd-map>
      <img src="images/jungle.png">
      <img editable pin="bottom" class="pg11-guys" src="images/pg11.svg">
    </cd-map>
    
  </cd-main>
  <cd-main>
    
    <object data="svga/pg29.html"></object>
    
  </cd-main>
  
</cd-page>
```
<br><br>

# Miscellaneous
## CDIG Terminal Commands
* `cdig` or 'cdig help' will display all of the valid cdig commands. 
  * `cdig help dev` will display all of the flags you can add to your commands
* Translation Commands
  * `cdig scan` to compare translation versions
  * `cdig watch -l es`
  * `cdig deploy -l es`

# Recent Changes

<br>

### 2023-03-20
* LBS now supports [Comments](#comments) when previewing a cd-module Artifact.

<br>

### 2022-06-19
* Added [Kevin, Sophie, and Frank](#speech-bubbles)

<br>

### 2022-03-29
* When embedding a [Vimeo](#vimeo) video, you now need to include a special _hash ID_.

<br>

### 2021-04-21
* [Inline Answer](#inline-answer) now lets you choose whether to use case-sensitive or case-insensitive matching.

<br>

### 2020-07-10
* [Choice Words](#choice-words) now supports `<wrong-answer>`s, and will mark answers as correct in groups of three.


<br>

### 2020-05-14
* [Choice Words](#choice-words) is a new, very simple game type.

<br>

### 2020-03-11
* [Focus Mode](#focus-mode) is now a user-facing feature.

<br>

### 2019-08-27
* Added a `show-answer` attribute to [Q&A](#q--a).

<br>

### 2019-08-22
* Added a `show-answer` attribute to [inline-answer](#inline-answer).

<br>

### 2019-06-25
* Added [inbl](#inbl) class.

<br>

### 2018-12-05
* Added info about external links to [lbs-link](#lbs-link).

<br>

### 2018-11-16
* You can now make your [cd-text-bubble](#cd-text-bubble) into a [speech bubble](#speech-bubbles)!

<br>

### 2018-11-09
* Added support for [SVGs with Custom Fonts](#svgs-with-custom-fonts)

<br>

### 2018-05-01
* Added the [`<inline-answer>`](#inline-answer) element.

<br>

### 2018-02-22
* Added the [`no-more-lookie-inside`](#no-more-lookie-inside) attribute for setting a custom split point for Look Inside previews.

<br>

### 2018-01-24
* Added support for [embedding Vimeo videos](#vimeo).

<br>

### 2018-01-02
* Embedded SVGAs now require a unique `data` attribute. If you don't do this, you'll get a warning in dev. For more info, see the note at the end of the [SVGA Configuration](#svga-configuration) section.
* Embedded SVGAs from LBS will now auto-update.

<br>

### 2017-12-13
* Bugfix: Limit the maximum font size of cd-map with [`less-scale`](#cd-map-responsive-text).
* Add a warning about using the [full class](#full) with cd-map.

<br>

### 2017-12-08
* Added [small-circle](#small-circle) shape class.