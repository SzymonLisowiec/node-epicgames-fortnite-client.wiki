## Options

- use_waiting_room [`Boolean`]
- http [`Object`] - settings for library [`request`](https://github.com/request/request)

# Methods

## Generals

### init()
> Initialize client

### login()
> Login to an account.

### setLanguage(language)
> Sets language for client.
* __language__ {_string_} - Language Code Identified e.g. `en-US`, `pl-PL` (or `pl`)

### getSubgames()
> Returns an object with all subgames (e.g. Battle Royale, Save The World, Creative) and last modified time.

### getRawBasicData()
> Returns all basic data. That informations are received while start game.

### refreshBasicData()
> Refreshing all basic data. You can use this after change client's language.

### getStoreCatalog()
> Returns raw fortnite store catalog (items possible to buy e.g. starter kit, battle pass)

## Battle Royale (BR)

### getNewsBR()
> Returns an object with list of news for subgame Battle Royale and last modified time.

### getStatsBR(id[, time='alltime'])
> Returns an object of statistics for the Battle Royale mode. An object is divided on platforms with objects, which is divided on game's modes (solo/duo/squad).
* __id__ {_string_} - account's id or display name
* __time__ {_string_} - `weekly` or `alltime`

### getStoreFeaturedItems()
> Returns list of store featured items

### getStoreDailyItems()
> Returns list of store daily items

### getTournaments()
> Returns an object with list of tournaments and last modified time.

### getAllGameModes()
> Returns an object with list of all game modes and last modified time.

## Save The World (PVE)

### getNewsPVE()
> Returns an object with list of news for subgame Save The World and last modified time.

### getWorldInfo()
> Returns object with full info about locations, missions etc. You don't need bought subgame Save The World.

## Creative Mode

### getCreativeWorld(code)
> Returns informations about creative world.
* __code__ {_string_} - creative world's share code

### getFavoriteCreativeWorlds()
> Returns list of your creative worlds.