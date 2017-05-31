You can use them in your stylesheets like so:

```scss
.my-thing {
  color: $red;  // $red is a variable
  
  @media (max-width: $iPhoneLandscape) {  // $iPhoneLandscape is a variable
    display: none;
  }
}
```

Colors are given in HSL to encourage tweaking. How does that work? Well, instead of using the variable directly, you'd copy-paste the actual HSL values on this wiki page, paste them into your stylesheet, and tweak them to find just the right color for your needs. In short, use the variable when you want to stick with the standard value (and get auto updates when that value changes), or copy-paste the value to make your own customizations.

Don't forget, you can use these colors in HTML as [[CSS Classes]], too.

## Variables

```scss
// SIZES
$maxPageWidth: 64rem;
$maxLineLength: 42em;
$iPadLandscape: 1024px;
$iPadPortrait: 768px;
$iPhoneLandscape: 667px;
$iPhonePortrait: 375px;

// LBS COLORS
$silver: hsl(210,  12%, 80%); // #c6ccd2
$grey:   hsl(210,   9%, 52%); // #7a8590
$smoke:  hsl(210,  12%, 26%); // #3a424a

$red:    hsl(  2,  75%, 53%); // #e1332d
$orange: hsl( 25, 100%, 59%); // #ff852e
$yellow: hsl( 43, 100%, 50%); // #ffb700
$green:  hsl(130,  85%, 35%); // #0da527
$blue: 	 hsl(223,  45%, 45%); // #3f5ca6
$indigo: hsl(270,  50%, 58%); // #945ec9
$violet: hsl(330,  55%, 50%); // #c63980

$teal:   hsl(180, 100%, 29%); // #009494
$mint:   hsl(153,  80%, 41%); // #15bc71
$pink:   hsl(357, 100%, 75%); // #ff8086
$brown:  hsl( 23,  40%, 46%); // #a46a46
$navy:   hsl(235,  52%, 22%); // #1b2055
$maroon: hsl(359,  65%, 40%); // #a82426

$transparent: transparent;

// HYDRAULIC PRESSURE COLORS
$atmospheric-pressure: #00F;
$no-pressure: #00F;
$low-pressure: #FF0;
$medium-pressure: #F70;
$high-pressure: #F00;
$vacuum-pressure: #F0F;

// ELECTRICAL COLORS
$electric: #00DAFF;
$magnetic: #8D02FF;

// UI COLORS
$newButtonBlue: hsl(220, 55%, 55%);
$newButtonBlueHover: hsl(220, 55%, 52%);
$newButtonBlueActive: hsl(180, 100%, 32%);

// OTHER COLORS
$dark-blue: #0045AF;
$light-blue: #0084AF;
$light-green: #99ff66;

```