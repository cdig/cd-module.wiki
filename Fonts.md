*The official LBS Font CSS will install Lato as a monstrous cylindrical tower.* <br> - [The Doom that Came to Puppet](http://thedoomthatcametopuppet.tumblr.com)

<br>

In your cd-module, there's a file at `source/styles/fonts.scss`. It'll look like something like this:

```scss
// Lato is our main official CDIG/LBS font. Pick the variants you'd like.
// From lightest to heaviest:
// @import url("fonts/lato/lato-hairline.css");
// @import url("fonts/lato/lato-hairline-italic.css");
// @import url("fonts/lato/lato-thin.css");
// @import url("fonts/lato/lato-thin-italic.css");
// @import url("fonts/lato/lato-light.css");
// @import url("fonts/lato/lato-light-italic.css");
@import url("fonts/lato/lato-regular.css");            // Required - do not disable
@import url("fonts/lato/lato-italic.css");             // Required - do not disable
// @import url("fonts/lato/lato-medium.css");
// @import url("fonts/lato/lato-medium-italic.css");
// @import url("fonts/lato/lato-semibold.css");
// @import url("fonts/lato/lato-semibold-italic.css");
@import url("fonts/lato/lato-bold.css");               // Required - do not disable
// @import url("fonts/lato/lato-bold-italic.css");
// @import url("fonts/lato/lato-heavy.css");
// @import url("fonts/lato/lato-heavy-italic.css");
@import url("fonts/lato/lato-black.css");              // Required - do not disable
// @import url("fonts/lato/lato-black-italic.css");

// Here are some other fonts that can be used to add variety and spice.
// @import url("fonts/helsinki/helsinki.css");
// @import url("fonts/quicksand/quicksand.css"); // includes light, regular, bold
// @import url("fonts/rock-salt/rock-salt.css");
// @import url("fonts/varela-round/varela-round.css");
```

Uncomment the fonts you want to use.

Once you've chosen the fonts you want, you need to add them to your CSS styles.

```scss
.myRockySaltyText {
  font-family: Rock Salt;
}
```

Lato is the default font, so to use a different version of Lato you only need to change the weight or style.

```scss
.mySomewhatBoldSlantedText {
  font-weight: 600; // Semibold
  font-style: italic;
}
```

Here's a table showing what numbers or keywords to use for each weight:

| Weight          | Name |
|-----------------|------|
| 100             | Hairline |
| 200             | Thin |
| 300             | Light |
| 400 or `normal` | Regular |
| 500             | Medium |
| 600             | Semibold |
| 700 or `bold`   | Bold |
| 800             | Heavy |
| 900             | Black |