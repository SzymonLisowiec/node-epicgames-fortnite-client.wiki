```javascript
const fortnite = await eg.runGame(Fortnite);
const br = await fortnite.runSubGame(ESubGame.Creative);
```

## Properties

- __name__ [`String`]
- __inventory__ [[`Inventory`](https://github.com/SzymonLisowiec/node-epicgames-fortnite-client/wiki/Inventory)]

## Methods

### getCreativeWorld(code)
> Returns informations about creative world.
* __code__ [`String`] - creative world's share code

### getFavoriteCreativeWorlds()
> Returns list of your creative worlds.