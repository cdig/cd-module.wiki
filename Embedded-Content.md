Here's how you embed content from other sources into your cd-module.

<br>

### Embedding an SVGA

Just load the HTML file for the SVGA inside an object tag.

```html
<object data="animations/my-svga.min.html" x-autosize x-background="false" x-nav="false"></object>
```

* Remember to run `gulp deploy` on your SVGA before adding it to a module. It should have a `.min.html` extension.
* For now, don't put SVGAs in the `pages` folder — use `animations` or some other folder.
* The optional `x-autosize` attribute tells the SVGA to automatically resize itself based on its width, preserving the aspect ratio of the SVGA (which is derived from the stage size when exporting from Flash).
  * You can set the width however you want. The SVGA size will be updated whenever the window is resized.
  * When using this property, you should _not_ set the height yourself.
  * If you don't use `x-autosize`, you'll need to set the height or it will default to 150px.
* The other `x-` attrs override the SVGA's `config.coffee` file.
  * The above example shows the most common usage, but you could just as easily have `x-background="#F00"` or `x-background="blue"`.
  * You can also tweak the control panel: `x-controlPanel='{ "x":-1, "y":0 }'`. The value must be valid JSON, so you have to use single quotes on the outside and double quotes around each property. Let's say you want the control panel to be at the bottom, with rounded corners, forced into the horizontal arrangement: `x-controlPanel='{ "x":0, "y":0.95, "vertical":false }'`
  * You can also provide your own custom data here, like `x-quality="fantastic"`, and then access that data using the [`Mode` tool](https://github.com/cdig/svga/wiki/Config#custom-options).
* You must not have `type="image/svg+xml"` on your object tags. This causes crashes.
* Don't put fallback content like "Your browser does not support SVG" inside the object tag.

<br>

### Embedding content from other modules
You might, for instance, want to share an image between two modules. One module would include the image, and then the second module would link directly to the image. That way, the user would only need to download the image once, and then it'd be in their cache when they loaded the 2nd module. That'd be most kind of us to do.

The reason we don't do this is that it'd be too fragile. If you changed something about the image and forgot to check both places, you'd have silently broken some content. So for now, we just duplicate like crazy to avoid breaking things. It's fine.


<br>

### Embedding a Youtube video
Don't. This is a privacy hole.

<br>

### Embedding content hosted anywhere other than our S3 server
Double don't. This is a security hole.