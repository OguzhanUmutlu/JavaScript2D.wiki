# Simple Player Example

```js
    const entity = new Entity(
        new EntityData()
            .setX(0) // spawn position of player
            .setY(0)
            .setModel(new SquareModel(20, 20)) // width, height
    );
```

## Registering player to scene

```js
    scene.addEntity(entity);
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
        entity.x += dx;
        entity.y += dy; // simply change player's position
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
        entity.x += dx;
        entity.y += dy;
        if(entity.collides(new Vector2(-1, entity.y))) entity.x = 0;
        if(entity.collides(new Vector2(entity.x, -1))) entity.y = 0;
        if(entity.collides(new Vector2(canvas.width, entity.y))) entity.x = canvas.width - entity.model.width;
        if(entity.collides(new Vector2(entity.x, canvas.height))) entity.y = canvas.height - entity.model.height;
    });
```