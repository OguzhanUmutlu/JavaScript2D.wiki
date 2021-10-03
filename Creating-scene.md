## Creating canvas tag

```html
<canvas style="outline: black 3px solid;" id="canvas" width="500" height="500"></canvas>
```

*****

## Creating scene in pure.js

```html
<script>
    const canvas = document.getElementById("canvas");
    const scene = new Scene(canvas);
</script>
```

*****

## Creating scene in node.js

```js
const { createCanvas } = require("canvas");
const canvas = createCanvas(500, 500);
const scene = new Scene(canvas);
```