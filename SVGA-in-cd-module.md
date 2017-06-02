New in v4, SVGAs can be automatically compiled and prepared for your module, making it much easier to build animation-rich lessons.

## When Should I Do This?

Right off the bat, you have a big decision to make:

_Is this SVGA unique to this module? Or is it shared by several modules, or also published standalone?_

* If this SVGA is a module-specific one-off, you'll benefit from the new auto-compiling! Yay!
* If this SVGA is meant to be used in several places, you'd probably be better off creating the SVGA as a standalone first, and then linking it into the module.
* You're not locked into an either-or situation — there's a nice way to switch between compiling inside a module, and compiling standalone, when you're ready to get a little more advanced. (If you want to learn this, ask Ivan to show you)

## Creating a New Auto-Compiling SVGA Inside a Module

1. Create a folder named `svga` in your cd-module project root (that is, _right beside_ the `source` folder).

1. Inside this `svga` folder, create a new folder with the name of your SVGA, written in `lowercase-with-dashes` form.

1. Next, `cd` into that folder, run `cdig new`, type `s` for SVGA, then run `cdig clean`. You should be left with a source folder and a resources folder, as normal.

1. Add your `.svg` file to that source folder, as normal.

1. `cd` back to your outer cd-module project folder. Run the `cdig run` command to build your module. This will also build the SVGA, and auto-update when it changes.

1. To load the SVGA into a module page, write an `<object>` tag as normal for SVGA. The file path will be `svga/name-of-svga.html`. For instance:

```html
<object x-autosize data="svga/three-section-valve.html"></object>
```

That's it, that's all.

## Loading a Standalone SVGA Into a Module

Start your SVGA as a standalone project. When you're ready, deploy it to LBS. When the Artifact page appears, you'll see a field at the bottom labelled `Embed in a cd-module`. Copy the contents of this field, and use it as the `data` attribute in your object. For instance:

```html
<object data="https://cdn.lunchboxsessions.com/v4/8be7005e5bd489fda8f9f0ea9c65f0ac.html"></object>
```

#### Caveats

* You need to be logged-in to LBS in whatever browser you're using. If you see an "Access Denied" or similar error in the browser, or a `403` error in your browser console, that means you aren't logged in.
* If you update the SVGA, you need to grab the new embed URL and then update (and re-deploy) and modules where this SVGA is embedded.

It's also possible to embed a cd-module inside a cd-module using this technique. If this is something you'd like to do (eg: for puzzles), I'll figure out how to make it work nicely.