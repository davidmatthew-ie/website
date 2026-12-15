---
title: Getting Started with Verovio, the Music Notation Engraving Library
date: 2026-12-15
slug: music-notation-with-verovio
description: How to get started with Verovio, a powerful and open-source library for engraving music notation.
tags: ['x', 'JavaScript', 'MEI', 'Music']
---

In this tutorial we'll look at how to get started with <a href="https://www.verovio.org/index.xhtml" target="_blank">Verovio</a>, a powerful and open-source library for engraving music notation. Specifically, we'll be looking at its JavaScript build (compiled via <a href="https://webassembly.org/" target="_blank">Web Assembly</a>) so we can create a simple web app for viewing musical scores.

**Intended audience:** beginner to intermediate web developers with an interest in music notation.

## Setup

We won't use any framework here, but unlike the <a href="https://book.verovio.org/first-steps/" target="_blank">official Verovio tutorial</a>, we will use a build step to better simulate how Verovio might be used in a production environment.

### Verovio with Vite

We'll pair Verovio with Vite, and we'll stick with vanilla JavaScript. We'll manually install Vite rather than use its associated `vanilla` template, as we'd just end up deleting most of it. If you're following along, create a folder named `verovio-tutorial` and `cd` into it:

```bash
mkdir verovio-tutorial && cd verovio-tutorial
```

Next, initialise the project with `npm` (if you don't already have node/npm installed, <a href="https://nodejs.org/en/download" target="_blank">head on over here</a>):

```bash
npm init
```

When prompted, set the `type` to `module` and the entry point to `index.html` (Vite will figure these bits out anyway, but it's good practice). Then add your Vite scripts like so:

```json
{
  "scripts": {
    "start": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

We haven't installed either Vite or Verovio yet, so let's add both now:

```bash
npm install vite verovio
```

### HTML Boilerplate

The last piece before we jump into the JavaScript is the `index.html` file. We can keep this very simple. Just ensure you have a div with `id="app"`, and that the script is set to `type="module"`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Verovio Tutorial</title>
</head>
<body>
  <div id="app"></div>
  <script type="module" src="./script.js"></script>
</body>
</html>
```

## Loading a Score

Now on to the `script.js` file. At the top we need two imports: the first is the modularised Web Assembly build of Verovio, and the second is the toolkit class we need to interact with it.

```js
import createVerovioModule from 'verovio/wasm';
import { VerovioToolkit } from 'verovio/esm';
```

### The Module and Toolkit

The toolkit is essentially our interface to the functionality offered by Verovio, but to use it we first need to ensure the module it depends on is available. This module loads asynchronously, so we need to use `await` when assigning it to a variable. That way, once the variable is passed to the `VerovioToolkit` constructor, we can be confident it's fully loaded.

You can test this by removing the `await` keyword, in which case an error (to the effect that `VerovioModule.cwrap is not a function` or something similar) will appear in the console. For increased robustness, we'll wrap our code in a `try...catch` block, which is generally recommended when working with asynchronous requests.

```js
// Load the Verovio module and set up the toolkit.
let verovioModule, verovioToolkit;
try {
  verovioModule = await createVerovioModule();
  verovioToolkit = new VerovioToolkit(verovioModule);
} catch(err) {
  console.error(err);
}
```

### Fetching the File

Next, we're going to fetch a score file from a URL. We'll use the default score that Verovio provides as an example: Schubert's **Der Lindenbaum**. This will be in the <a href="https://music-encoding.org/" target="_blank">Music Encoding Initiative</a> (MEI) format, the XML-based format Verovio was primarily designed to work with. Again, we'll wrap a `try...catch` block around our async requests.

```js
// Fetch an example score and get its markup (i.e. MEI XML).
let score;
try {
  // Use the fetch API to retrieve the score.
  const response = await fetch('https://www.verovio.org/examples/downloads/Schubert_Lindenbaum.mei');  

  // If we don't get an ok (i.e. 200) response, manually throw an error.
  if (!response.ok) throw new Error(`Response status: ${response.status}`);

  // Now request the text (MEI XML) of the response, another async call.
  score = await response.text();

} catch(err) {
  console.error(err);
}
```

A couple of things worth pointing out here: a fetch response usually requires a manual check to ensure a `200` (i.e. successful) response, as a `404` or `500` error doesn't automatically activate the `catch` block. Hence the `if (!response.ok) throw new Error`. Once the response is deemed successful, we can then make a request for the actual text of the response, which is an additional async call (which is why the second `await` is required).

## Rendering to SVG

If you log the score to the console at this point (and ignore the myriad `@accid`-related warnings), you'll see something like the following:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<?xml-model href="https://www.music-encoding.org/schema/3.0.0/mei-all.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
<?xml-model href="https://www.music-encoding.org/schema/3.0.0/mei-all.rng" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<mei xmlns="http://www.music-encoding.org/ns/mei" xmlns:xlink="http://www.w3.org/1999/xlink"
    meiversion="3.0.0">
  <meiHead>
    <fileDesc>
      <titleStmt>
        <title>Der Lindenbaum</title>
          <respStmt>
            <persName role="composer">Franz Schubert</persName>
            <!-- etc -->
```

This is the XML content of the MEI file, and our job now is to display this on the page. It's not much use to us in its current form, so we need Verovio to transform it into something the browser can render natively.

Verovio does this by transforming the MEI to SVG (Scalable Vector Graphics, <a href="/generative-art-javascript-svg/" target="_blank">a favourite of mine as it happens</a>). First we load the score into the toolkit, call the `renderToSVG` method, and then set the resulting SVG as the inner HTML of the `<div>` we set up earlier.

```js
// Load the XML score into Verovio.
verovioToolkit.loadData(score);

// Convert the XML to SVG.
const svg = verovioToolkit.renderToSVG();

// Append the SVG to the page.
document.getElementById('app').innerHTML = svg;
```

As you can see, we have the score displaying now, but we still have some work to do to get it sized appropriately.

<iframe height="600" style="height: 600px" class="codepen" scrolling="no" title="Verovio Tutorial Part 1" src="https://codepen.io/editor/davidmatthew/embed/preview/01a274d4-4c3b-7252-a592-d803bb5b572c?default-tab=result&editable=true&theme-id=-2" frameborder="no" loading="lazy" allowtransparency="true">
  See the Pen <a href="https://codepen.io/editor/davidmatthew/pen/01a274d4-4c3b-7252-a592-d803bb5b572c">
  Verovio Tutorial Part 1</a> by David Matthew (<a href="https://codepen.io/davidmatthew">@davidmatthew</a>)
  on <a href="https://codepen.io">CodePen</a>.
</iframe>

## Tweaking the Options

This is where Verovio's options come in, and there are quite a number on offer (212 to be specific). Log the following to the console and you'll see the full range, along with their default values:

```js
console.log(verovioToolkit.getDefaultOptions());
```

When looking through the options, it would seem at first glance that the `pageWidth` should be our focus. This is set to `2100` by default, the equivalent pixel width of an A4 page in portrait aspect. So unless you're viewing the score on a large monitor, it will scroll off the page on the right. We want it to equal the browser's viewport width, whatever that happens to be.

We could work out the containing element's dimensions (minus margins, padding etc) and pass them to the `pageWidth` option, but there's a simpler way. If we activate the `svgViewBox` option, toggling it to `true`, this will automatically size the score to the width of its parent. 

```js
verovioToolkit.setOptions({
  svgViewBox: true
});
```

Just be sure to insert the above before calling the `renderToSVG` method, and you should see the score adapt to the size of the viewport as intended.

<iframe height="600" style="height: 600px" class="codepen" scrolling="no" title="Verovio Tutorial Part 2" src="https://codepen.io/editor/davidmatthew/embed/preview/01a27945-b417-7bb7-96c9-eedeb60fa032?default-tab=result&editable=true&theme-id=-2" frameborder="no" loading="lazy" allowtransparency="true">
  See the Pen <a href="https://codepen.io/editor/davidmatthew/pen/01a27945-b417-7bb7-96c9-eedeb60fa032">
  Verovio Tutorial Part 2</a> by David Matthew (<a href="https://codepen.io/davidmatthew">@davidmatthew</a>)
  on <a href="https://codepen.io">CodePen</a>.
</iframe>

Now, *true* responsiveness, i.e. re-flowing the bars of music for the most optimal experience on a given device (taking into account not just its width but its height), is more involved, but definitely possible. It's a little beyond the scope of this introductory tutorial, but feel free to further probe and play with the available options if you're so inclined.

## Summary

In this quick tutorial we covered how to get Verovio up and running on the web, its modern, asynchronous setup and how it loads and renders MEI markup as SVG. But there's so much more to explore, so if you're interested in a deeper dive I'd recommend taking a look at <a href="https://book.verovio.org/" target="_blank">the official reference book on the Verovio website</a>.
