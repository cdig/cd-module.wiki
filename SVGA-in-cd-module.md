There are two approaches to embedding an SVGA inside a cd-module. First, we'll look at the new auto-compiling feature for module-specific SVGAs. Second, we'll look at embedding an SVGA from LBS, so that it can be used by multiple modules and offered as standalone content.

<br>

# Auto-Compiling

### Auto-Compile a Brand New SVGA

1. Create a folder named `svga` in your cd-module project root (that is, _right beside_ the `source` folder).

1. Inside this `svga` folder, create a new folder with the name of your SVGA, written in `lowercase-with-dashes` form.

1. Next, `cd` into that folder, run `cdig new`, type `s` for SVGA, then run `cdig clean`. You should be left with a source folder and a resources folder, as normal.

1. Add your `.svg` file to that source folder, as normal.

1. `cd` back to your outer cd-module project folder. Run the `cdig run` command to build your module. This will also build the SVGA, and auto-update when it changes.

1. To load the SVGA into a module page, write an `<object>` tag as normal for SVGA. The file path will be `svga/name-of-svga.html`. For instance:

```html
<object x-autosize data="svga/three-section-valve.html"></object>
```

### Auto-Compile an Existing SVGA

Follow the instructions above, but instead of creating a new SVGA, just move your existing SVGA project folder to the right place. Make sure that project folder is clean (as in `cdig clean`).

<br>

# Embedding from LBS

Start your SVGA as a standalone project. When you're ready, deploy it to LBS. When the Artifact page appears, you'll see a field at the bottom labelled `Embed in a cd-module`. Copy the contents of this field, and use it as the `data` attribute in an <object> in your cd-module:

```html
<object data="https://cdn.lunchboxsessions.com/v4/8be7005e5bd489fda8f9f0ea9c65f0ac.html"></object>
```

### Caveats

* If you see an "Access Denied" or similar error in the browser, or a `403` error in your browser console, that means your LBS cookies have gone stale. Open a new browser window, log in to LBS, open _any_ piece of v4 content, then close that window. Doing this will set some fresh cookies in your browser, and you should be good to load LBS content for 24 hours.
* If you update the SVGA, you need to grab the new embed URL and then update and re-deploy any modules where this SVGA is embedded.

_(It's also possible to embed a cd-module inside a cd-module using this technique. If this is something you'd like to do (eg: for puzzles), I'll figure out how to make it work nicely.)_