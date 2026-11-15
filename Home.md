## How to embed in your profile

```html
<img src="..." width="200px" />
```
You can use the permalink to the file hosted here (with the risk of me changing them in the future) or download them and upload them somewhere yourself (there are tutorials on ao3 on where and how to host your content).

## How to use on tumblr (or any place that doesn't support svg)

You have to convert the file to png (best compromise for color palette and transparency).
- download the badge to your computer
- if you want to change the size, do it now!
  - open it with a text editor
  - change the width and height to the desired size
  - save
- go to `https://www.svgviewer.dev/svg-to-png`
- clic `upload` to choose the badge on your disk
- click `download png` to save the png
- you now have a png that you can use on tumblr

## Make your own badge

You can use the badges provided in this repository as a template and modify it to your own needs. Here is how:
- download the badge to your computer
- open it with a text editor
- make the desired changes
- save
- upload somewhere, after eventually converting it into png, and use it

### Change simple colors (texts, lines, logo)

- locate the element you want to modify
- change the `fill` color, you can use html colors or hexa codes
- change the `stroke` color to change the border color
- change the `stroke-width` value to have a bigger or smaller border

### Change badge color

- if you want a plain color, locate the badge element (a `circle`) and change the `fill` attribute value
- if you want to keep the gradient, modify the `<radialGradient id="badge" >` `stop-color`. You can play with the `stop` elements to add more colors

### Move and resize logo

- locate the logo
- change the svg values: `x` and `y` for location and `width` and `height` for size. `height` should be 2/3 of `width`
- don't touch the `viewBox` or you'll break the logo

### Text

#### Change text

- locate the text you want to change and edit it
- text is centered so it will work without further modification
- unless your new text is too large, then you'll need to learn svg to understant how to move the badge lines (which is not easy) or maybe do it with a svg editor such as Inkscape.

#### Change text size

- locate the text you want to change and edit it
- change the `font-size` value

#### Change font

- either play with the `class` attribute of the text you want to change (if you want to swap for something already defined in the template)
- or modify the font used in the `style` section