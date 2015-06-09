# Goals for 2.0
Here are the planned goals for a new version of cd-module (and related systems). If you are reading this, and you have specific goals of your own for a next major version of this tech, please add them in a new section here. If you have individual feature requests, open an issue and assign it to the "2.0" milestone.

## Progressive Enhancement
We need to minimize the time delay before the page is rendered and fully interactive. Rather than blocking the visibility of the page until all content is downloaded, we should load only the minimum of bytes at the minimum of latency needed to display a page (or two) of content. We already serve static HTML (latency win), but we've done a terrible job of handling script concatenation (caching fail), a terrible job of triggering when scripts run (time-to-interactive fail), and we load all images up-front (initial payload fail). Worst of all, the 3 terribles (*wink*) I just listed affect each other in awful ways, and conspire together to create an experience of utter not-good-at-all-ness. Below, let's list specific changes that would improve the situation.

* End goal: no preloader for modules — time to an interactive page is to be ~500ms
* Split scripts and styles into smaller, cache-friendly bundles
* Load scripts deferred
* Lazy load images based on scroll position
* Adapt frameworks and scripts to work assuming an async/lazy page environment
* Load scripts for activities on-demand
* Don't make assumptions about the size/layout of the module as a whole — restrict scripts to working within a page, with appropriate guarantees about when page assets become available

## More/Better Design Abstraction
Now that we've made a bunch of modules, it's time to pave the cow paths (which is *totally* not how I view the content team…). For the general case, I'd like the layout and visual style of modules to be as automatic as possible, for two reasons. Firstly, to accelerate the creation process. Secondly, to make it easier to revise the design of modules in the future.

* A strong standard for colour themes
* A strong standard for sizes, rhythms, etc

## Integration
Modules work well as standalone, isolated pieces of content, but that's not the ambition. We want modules to be aware of their surroundings, and both pull in elements of their environment, and offer aspects of themselves for outside use.

* Support for standardized metadata (title, description, icon, etc) that can be automatically discovered and used in menus, link previews, etc
* A standard for GUI elements provided by the environment (eg: an LBS header and footer that bookends the module, or a floating HUD provided by a launcher — NOT baked into the module itself)
* Tight integration with Hyperzine as a source of media assets
    * If we're using JS to lazy-load media, that's a good hook for adding extra control over how the media gets loaded (eg: you supply a normal relative URL that refers to a piece of media included in the module bundle, but it has query params that the JS can use to change the URL dynamically, to load a particular version from Hyperzine, perhaps using versioning rules like Bower)
* Tight integration with the data lake / scoring services for storing and displaying facts from the user's history