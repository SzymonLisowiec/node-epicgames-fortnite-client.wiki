# Options

- useWaitingRoom [`Boolean`]
- http [`Object`] - settings for library [`request`](https://github.com/request/request)

# Properties

## Generals

- __inventory__ [[`Inventory`](https://github.com/SzymonLisowiec/node-epicgames-fortnite-client/wiki/Inventory)]
- __purchasesHistory__ [`Object`]

## Battle Royale

- __giftsHistory__ [`Object`] - history of sent gifts
- __countOfSentGifts__ [`Integer`]
- __countOfReceivedGifts__ [`Integer`]
- __canSendGifts__ [`Boolean`]
- __canReceiveGifts__ [`Boolean`]
- __usedCreatorTag__ [`Object`]
- __countUsedRefunds__ [`Integer`]
- __countPossibleRefunds__ [`Integer`]

## Save The World

- __PVEBase__ [`Object`]

# Methods

## Generals

### init()
> Initialize client

### login()
> Login to an account.

### setLanguage(language)
> Sets language for client.
* __language__ [`String`] - Language Code Identified e.g. `en-US`, `pl-PL` (or `pl`)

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

### getStatsBR(user, inputType)
> Returns an object of statistics for the Battle Royale mode.
* __user__ [`String`] - account's id or display name
* __inputType__ [[`EInputType`](https://github.com/SzymonLisowiec/node-epicgames-client/wiki/Enums#einputtype)](optional)

### 

Example for `EInputType.MouseAndKeyboard`
```
{
  "defaultduo": {
    "kills": 4,
    "score": 3084,
    "playersOutLived": 1428,
    "matchesPlayed": 59,
    "minutesPlayed": 181,
    "placeTop12": 10,
    "lastModified": "2019-02-06T15:46:58.000Z"
  },
  ...
}
```

### getStoreFeaturedItems()
> Returns list of store featured items

### getStoreDailyItems()
> Returns list of store daily items

### getTournaments()
> Returns an object with list of tournaments and last modified time.

### getPlaylist(onlyActive)
> Returns an object with list of all game modes and last modified time.
- __onlyActive__ [`Boolean`] - set to true if you want get only currently playable game modes.

## Save The World (PVE)

### getNewsPVE()
> Returns an object with list of news for subgame Save The World and last modified time.

### getWorldInfo()
> Returns object with full info about locations, missions etc. You don't need bought subgame Save The World.

## Creative Mode

### getCreativeWorld(code)
> Returns informations about creative world.
* __code__ [`String`] - creative world's share code

### getFavoriteCreativeWorlds()
> Returns list of your creative worlds.