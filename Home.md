## How to embbed in your profile

```html
<img src="url.svg" width="200px" />
```

<img src="https://github.com/Lulantis/ao3-badges/blob/0112430bdad819b533e40482e7ca6990085bb564/badges/i-was-there-for-beta.svg" width="200px" />

## How to use on tumblr (or any place that doesn't support svg)

You have to convert the file to png (best compromise for color palette and transparency).
- download the badge to your computer
- if you want to change the size, do it now!
  - open it with a text editor
  - change the width and height to the desired size
  - save
- go to `https://svgtopng.com/`
- choose the badge on your disk
- click `convert`
- click `save`
- your now have a png that you can use on tumblr

## Make your own badge

You can use the badges provided in this repository as a template and modify it to your own needs. Here is how:
- download the badge to your computer
- open it with a text editor
- make the desired changes
- save
- upload somewhere, after eventually converting it into png, and use it

### Change logo color

- locate the logo
- change the `fill` color, you can use html colors or hexa codes
- change the `stroke` color to change the border color
- change the `stroke-width` value to have a bigger or smaller border

Example, for a white logo with no border
```svg
<path d="m370.16 ..." fill="white" stroke="none" stroke-width="0"/>
```

### Move and resize logo

- locate the logo
- change the svg values: `x` and `y` for location and `width` and `height` for size. `height` should be 2/3 of `width`
- don't touch the `viewBox` or you'll break the logo
