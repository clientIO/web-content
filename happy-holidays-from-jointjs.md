---
source: https://www.jointjs.com/blog/happy-holidays-from-jointjs
generated: 2026-12-25
format: markdown
---

We built a small interactive scene where glowing ornaments are JointJS elements, and branches of a tree are diagram links. It’s created with the open-source version of the JointJS library ([@joint/core](https://www.npmjs.com/package/@joint/core)), fits any screen, and showcases some cool JointJS features in a fun, Christmasy way.

Drag an ornament to send a flash down the Christmas tree, or switch how the links/connections are drawn, and see how much joy and beauty you can get with a few lines of JointJS.

[Open the JointJS holiday card](https://changelog.jointjs.com/gallery/happy-holidays-2026/) and see it yourself.

## About the Happy Holidays card

The whole scene is a small JointJS app of under 300 lines of code. A few of the JointJS features it uses:

- **Custom shapes.** The star on top of the tree is a dia.Element defined with SVG markup and calc() path attributes, so it’s scaled perfectly at any screen size.
- **Links, connectors, and routers.** The tree is created with links. Use the *Links* switch in the top left corner to change the routing. You can pick straight lines, smooth curves, or rounded metro-style steps.
- **Animated tokens.** Sparks travel along links with sendToken(). Click an ornament and a flash of light will run to it down the path from the star.
- **Interaction and transitions.** Drag any ornament (node), let go, and the node will spring back with an elegant, elastic transition().
- **Fireworks.** Press *Celebrate,* and see beautiful fireworks particles as JointJS elements.

## How the sparks animation works

Sending a token along a link is really simple with JointJS:

```
const spark = V('circle', { r: 3.6, fill: '#fff7d6' }).node;

link.findView(paper).sendToken(spark, { duration: 480, direction: 'forward' }, () => {
    // the spark has arrived, so light up the ornament
});
```

Chain a few of these one after another and you will get the “light the tree” cascade that can be seen when the card loads.

## Simple and elegant styling

Sparks and pulses are created with CSS. Classes are added to elements through `attrs`, so styling can be changed by simply changing the CSS class.

The paper itself fills 100% of the window. Calling `transformToFitContent()` rescales the whole scene whenever the window is resized, so the card will look great on desktop, tablet, and mobile sizes.

## Build your own diagramming Christmas card

The card is built with the open-source version of JointJS. If you’re building a full diagramming app and need palettes, inspectors, selection, undo and redo, and more, take a look at JointJS+; it will do the heavy lifting for you.

- Explore [JointJS](https://www.jointjs.com) and the [documentation](https://docs.jointjs.com).
- Browse more [demos](https://www.jointjs.com/demos).
- Start a [30-day JointJS+ trial](https://www.jointjs.com/free-trial).

Happy holidays, and happy diagramming in 2027!