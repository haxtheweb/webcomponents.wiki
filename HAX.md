So your probably here because you've heard about HAX. There's 160+ elements in this repo, but we really only ever talk about HAX. So let's do that now. From the https://github.com/elmsln/lrnwebcomponents/blob/master/elements/hax-body/README.md file you can read about all the nitty gritty details of what our mental model is, what certain elements do in the setup. HAX is designed to be highly modular and disappear in the end. We want content organized with HAX to work with or without HAX.
## Why HAX
- Untether from platform specific logic to increase flexibility and reduce training
- Elements you write to work with HAX work in any platform, with or without HAX; they are written for the web itself
- Unify authoring experience across systems for your end users / content contributors
- Works with any web component library, work the way your team wants
- Design assets can be made HAX capable with minimal effort (just add some schema and fire it in an event when it sets up)

## Element Design principles
- Elements should by in ES module based web components following the specifications outlined on http://webcomponents.org
- Elements should provide CSS variables in order to modify them
- Elements should be semantic (tab-list, action-button, multiple-choice, hero-image, etc) and leverage existing elements when possible
- Elements should be as untethered from platforms as possible to promote decentralization. For example, a image-viewer should be able to work without any externally hosted dependencies. A video player should not require a backend service in order to work. These are not hard rules but will make your life better long term. Obviously a game that records answers or matches opponents would need a back end to function.