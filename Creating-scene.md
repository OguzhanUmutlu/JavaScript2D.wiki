## Creating canvas tag

```html
<canvas style="outline: black 3px solid;" id="canvas" width="500" height="500"></canvas>
```

*****

## Creating scene

```html
<script>
    const canvas = document.getElementById("canvas");
    const scene = new Scene(canvas);
</script>
```