**THIS DOCUMENT IS INCOMPLETE AND SHOULD NOT BE TRUSTED, YET**

#### How to do cd-map

1. Resize your view to either 320px wide (iPhone 5), or right above the breakpoint where we switch from column to row (667px - iPhone 6 Landscape), whichever size shows your map at the smallest.
2. Throw the outline attr on your cd-map element: `<cd-map outline>`.
3. You want the purple debug box to completely enclose your map and all text. If necessary, add padding to the sides of your map in the SCSS using % units, to create more space for your text.
4. If you're using `less-scale` or `no-scale`, set your pin="x y" attrs to pin the spot that shouldn't move with respect to the background image (the opposite side/corner will grow/shrink with respect to the image).
5. Position your elements using the editor. Repeat steps 3 to 5 as needed.
6. Remove the outline and editable attrs.


#### How to use floats

If you have an image that you want to put beside some text, a cd-row is often overkill. Just give the image a class `float-left` or `float-right`. Note that, in the HTML source, the image comes before the thing(s) it's supposed to sit next to. If there's something that needs to come after the floating image, you can give it the class `clear`. If the floating image is blowing out of a container (like a cd-text-bubble), give the container element a `contain-float` class.


#### How to do cd-row
