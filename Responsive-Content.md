We have some graphical content — eg: an image, an embedded SVGA, a cd-map — that needs to be entirely visible on screen at all times. In order to make this happen, we need it to be responsive in two dimensions:

1. It needs to shrink when *width-constrained*.
2. It needs to shrink when *height-constrained*.

We'll satisfy these one at a time.

### Width-constrained

The content is probably already set up to resize itself when width-constrained. If not, the following CSS will probably do the trick:

```scss
.my-content {
  width: 100%;
}
```

It doesn't need to be that exact rule. Feel free to use whatever tricks you need to make it shrink to fit when width-constrained, with one exception: don't use `max-width`.

### Height-constrained

Once you have your content resizing when width-constrained, you can add a specific `max-width` rule to make it resize when height-constrained.

```scss
.my-content {
  width: 100%; // or whatever
  max-width: 75vh;
}
```

We're using `vh` units, which are based on the height of the browser viewport on a scale of 0 to 100. They're like `%` units, but more reliable (since they aren't affected by any other CSS rules).

We're also using `max-width`, not `height` or `max-height`. This is subtle — for most types of graphical content, if you change the width, then the height will also change to preserve the aspect ratio. But if you change both the width and the height, it'll stop trying to preserve the aspect ratio and you'll get a stretched image, or other weird behaviour.

By setting `max-width: 75vh`, we're telling the browser to shrink the width if it's wider than 75% of the height of the window.

We arrived at the number `75vh` by doing a bit of math. Let's say our content is naturally 800x600. To figure out the right vh number to use, just divide the height by the width and multiply by 100 — `600 / 800 = 0.75 * 100 = 75`. This gives us the aspect ratio, which is what we use for the `max-width`.

*Note: I might have the math wrong on this, since I haven't tested this recently. The 75vh will be correct for either an 800x600 image or a 600x800 image — but I can't remember which. The current example is based on my best guess, but if it doesn't work when you try it, try the reciprocal.. and let me know!*

### Tweaking

You probably don't want your content to exactly fit within the height — you probably want a bit of extra padding. To get that, I recommend just guessing and lowering the max-width by a few.

```scss
.my-content {
  width: 100%;
  max-width: 70vh;
}
```

When your content shrinks due to constrained height, it might leave some unwanted space beside it. You probably want to add some auto margins to account for that.

```scss
.my-content {
  width: 100%;
  max-width: 70vh;
  margin: 0 auto;
}
```

Finally, this technique won't work in all cases, or it might be buggy — especially on mobile. The `vh` unit is still a little quirky on Android, but it's better than nothing. If you find a case where it's not working as you'd like, or if it doesn't work on a certain piece of content, sound the Ivan alarm!