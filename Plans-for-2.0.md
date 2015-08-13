THIS IS ALL SPECULATIVE / SUGGESTIVE. Discussion is welcomed and requested! Various points listed below are sometimes mutually-exclusive, and we should heavily debate the best approach.

### 2.0 Branch, Backwards Compatible
Work should happen in a branch named `2.0` (or somesuch). It should be completely backwards compatible with existing modules that pull from master, except for intentional breaking changes. To port an existing module to 2.0, you'll switch bower to pull down the 2.0 branch. After 2.0 is done, it can be merged into master. Any modules that won't be updated for 2.0 should be switched to pull from a legacy 1.0 branch that builds on the commit right before the 2.0 merge (used for critical fixes). These legacy modules should be seen as a toxic hellstew waiting to happen, but, them's the breaks.

### Potential Non-Breaking Changes
* Allow other JS/CSS/HTML compilers in addition to Coffee/Sass, such as Google Closure, Babel, TypeScript, CLJS, Less, Stylus, etc.
* Aggressively pursue Progressive Enhancement, where the initial time-to-first-page is crushed as far below 1 second as possible. Scripts that build-up fancy behaviour run after there's already content on the page. These scripts should be idempotent, so that pages/content can be freely added or removed at any time. These scripts should be well-targeted, so that non-module content can be dynamically added in and around module content, without conflict.
* New layout primitives, deprecating cd-row / cd-map / center-block / etc. See also, the "breaking" version of this feature.
* Aggressively pursue better HTTP performance — better use of cache-friendly modules, balanced against the benefits of concat+min. Likewise, pursue CDN support.
* Consider using [Duo](http://duojs.org) instead of Bower
* Better page locking. Activities should lock on themselves (rather than the cd-page they're inside of). You should be able to move the lock point. You should be able to create a lock point and trigger, which can be controlled from module code (eg: you have to click a button 5 times to unlock the next bit of content — not something that warrants a full cd-activity).

### Potential Breaking Changes
* Add support for Gulp, and kill the dependency on CodeKit.
* Remove not-visible pages from the DOM and halt execution of their scripts (might need to establish special APIs around this; thus, breaking change), to see if it helps perf on low-power devices like A5 iPads.
* Improve layout primitives, replacing cd-row / cd-map / center-block / etc. See also, the "non-breaking" version of this feature.