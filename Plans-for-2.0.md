THIS IS ALL SPECULATIVE / SUGGESTIVE. Discussion is welcomed and requested!

### 2.0 Branch, Backwards Compatible
Work should happen in a branch named `2.0` (or somesuch). It should be completely backwards compatible with existing modules that pull from master, except for intentional breaking changes.

### Non-breaking Changes
* Add support for Gulp, but preserve CodeKit support (don't need to mix-and-match in one module, though). Should allow other JS/CSS/HTML compilers in addition to Coffee/Sass, such as Google Closure, Babel, TypeScript, CLJS, Less, Stylus, etc.
* Aggressively pursue Progressive Enhancement, where the initial time-to-first-page is crushed as far below 1 second as possible.
* Evaluate: new layout primitives, deprecating cd-row / cd-map / center-block / etc. See also, the "breaking" version of this feature.

### Breaking Changes
* Evaluate: removing not-visible pages from the DOM and halting execution of their scripts (might need to establish special APIs around this; thus, breaking change), to see if it helps perf on low-power devices like A5 iPads.
* Evaluate: improved layout primitives, replacing cd-row / cd-map / center-block / etc. See also, the "non-breaking" version of this feature.