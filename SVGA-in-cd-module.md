There are two approaches to embedding an SVGA inside a cd-module. First, we'll look at the new auto-compiling feature for module-specific SVGAs. Second, we'll look at embedding an SVGA from LBS, so that it can be used by multiple modules and offered as standalone content. Finally, we'll see how you configure your embedded SVGA.

<br>

# Auto-Compiling

### Auto-Compile a Brand New SVGA

1. Create a folder named `svga` in your cd-module project root (that is, _right beside_ the `source` folder).

1. Inside this `svga` folder, create a new folder with the name of your SVGA, written in `lowercase-with-dashes` form.

1. Next, `cd` into that folder, run `cdig new`, type `s` for SVGA, then run `cdig clean`. You should be left with a source folder and a resources folder, as normal.

1. Add your `.svg` file to that source folder, as normal.

1. `cd` back to your outer cd-module project folder. Run the `cdig run` command to build your module. This will also build the SVGA, and auto-update when it changes.

1. To load the SVGA into a module page, write an `<object>` tag (more details in the [configuration](#configuration) section below. The file path will be `svga/name-of-svga.html`. For instance:

```html
<object data="svga/three-section-valve.html"></object>
```

### Auto-Compile an Existing SVGA

Follow the instructions above, but instead of creating a new SVGA, just move your existing SVGA project folder to the right place. Make sure that project folder is clean (as in `cdig clean`).

<br>

# Embedding from LBS

Start your SVGA as a standalone project. When you're ready, deploy it to LBS. When the Artifact page appears, you'll see a field at the bottom labelled `Embed in a cd-module`. Copy the contents of this field, and use it as the `data` attribute in an <object> in your cd-module:

```html
<object data="https://cdn.lunchboxsessions.com/v4/8be7005e5bd489fda8f9f0ea9c65f0ac.html"></object>
```

You'll need to update that link whenever the SVGA is updated. It's probably a good idea to keep a list of where each SVGA is used. If you start a list for that purpose (eg: a Google doc), please add a link to it here.

### Caveats

* If you see an "Access Denied" or similar error in the browser, or a `403` error in your browser console, that means your LBS cookies have gone stale. Open a new browser window, log in to LBS, open _any_ piece of v4 content, then close that window. Doing this will set some fresh cookies in your browser, and you should be good to load LBS content for 24 hours.
* If you update the SVGA, you need to grab the new embed URL and then update and re-deploy any modules where this SVGA is embedded.

_(It's also possible to embed a cd-module inside a cd-module using this technique. If this is something you'd like to do (eg: for puzzles), I'll figure out how to make it work nicely.)_

# Configuration

You can add some additional attributes to your <object> tag to configure out the SVGA is displayed and how it behaves.

```html
<object data="svga/my-svga.html" x-autosize x-background="false" x-nav="false"></object>
```

* The `x-autosize` attribute tells the SVGA to automatically resize itself based on its width, preserving the aspect ratio of the SVGA (which is derived from the stage size when exporting from Flash).
  * You can set the width however you want (eg: using the `width` attribute, using CSS, or by putting the SVGA inside a cd-row).
  * The height will be recalculated whenever the window size changes. This should be good enough.
  * When using this property, you should _not_ set the height yourself.
  * If you don't use `x-autosize`, you'll need to set the height or it will default to 150px. I strongly recommend using `x-autosize` rather than setting the height.
* The other `x-` attrs override the SVGA's `config.coffee` file.
  * The above example shows the most common usage, but you could just as easily have `x-background="#F00"` or `x-background="blue"`.
  * You can also tweak the control panel: `x-controlPanel='{ "x":-1, "y":0 }'`. The value must be valid JSON, so you have to use single quotes on the outside and double quotes around each property. Let's say you want the control panel to be at the bottom, with rounded corners, forced into the horizontal arrangement: `x-controlPanel='{ "x":0, "y":0.95, "vertical":false }'`
  * You can also provide your own custom data here, like `x-speed="100"`, and then access that data using the [`Mode` tool](https://github.com/cdig/svga/wiki/Config#custom-options).
