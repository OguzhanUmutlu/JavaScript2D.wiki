## Creating player

```js
    const player = new Entity(
        new EntityData()
            .setX(0) // spawn position of player
            .setY(0)
            .setModel(new SquareModel(20, 20)) // width, height
    );
```

## Registering player to scene

```js
    scene.addEntity(player);
```

## Storing keys they are held

```js
    const heldKeys = {};
    addEventListener("keydown", key => {
        heldKeys[key.key] = true;
    });
    addEventListener("keyup", key => {
        delete heldKeys[key.key];
    });
```

## Moving player

```js
    setInterval(() => {
        let dx = 0;
        let dy = 0;
        if (heldKeys["w"]) dy--;
        if (heldKeys["a"]) dx--;
        if (heldKeys["s"]) dy++;
        if (heldKeys["d"]) dx++;
        player.x += dx;
        player.y += dy; // simply change player's position
    });
```

## To prevent going outside from canvas

```js
    setInterval(() => {
        let dx = 0;
        let dy = 0;
        if (heldKeys["w"]) dy--;
        if (heldKeys["a"]) dx--;
        if (heldKeys["s"]) dy++;
        if (heldKeys["d"]) dx++;
        player.x += dx;
        player.y += dy;
        if(player.collides(new Vector2(-1, player.y))) player.x = 0;
        if(player.collides(new Vector2(player.x, -1))) player.y = 0;
        if(player.collides(new Vector2(canvas.width, player.y))) player.x = canvas.width - player.model.width;
        if(player.collides(new Vector2(player.x, canvas.height))) player.y = canvas.height - player.model.height;
    });
```