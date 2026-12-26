# Software Portal

One page that links to all of Ian McGonigal's browser apps, with his Patreon and website at the bottom.

Live, once GitHub Pages is on: https://ianmcgo.github.io/Software-Portal/

`index.html` is the whole page. There is no build step.

On a computer the page is a launch console: point at an app to see it on the main screen, click its name or Launch to open it. On phones and tablets every app is a card. The planet and stars are a small WebGL shader; without WebGL the page keeps a plain gradient.

## Add an app

1. Put a screenshot in `img/` as a WebP, about 1100 px wide.
2. Copy one of the `<li class="app">` blocks in `index.html` and change the icon, link, name, image and description. Only the first app should have the class `on`.
3. Update "Seven apps" in the intro line and in the `og:description` tag.

The Michroma and Saira fonts in `fonts/` are under the SIL Open Font License.
