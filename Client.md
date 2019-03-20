## Options

- useWaitingRoom [`Boolean`]
- useCommunicator [`Boolean`]
- http [`Object`] - settings for library [`request`](https://github.com/request/request)

## Properties

- __inventory__ [[`Inventory`](https://github.com/SzymonLisowiec/node-epicgames-fortnite-client/wiki/Inventory)]
- __purchasesHistory__ [`Object`]
- __giftsHistory__ [`Object`] - history of sent gifts
- __countOfSentGifts__ [`Number`]
- __countOfReceivedGifts__ [`Number`]
- __canSendGifts__ [`Boolean`]
- __canReceiveGifts__ [`Boolean`]
- __usedCreatorTag__ [`Object`]
- __countUsedRefunds__ [`Number`]
- __countPossibleRefunds__ [`Number`]
- __vbucks__ [`Number`]

## Methods

### runSubGame(subGame)
> Runs subgame e.g. Battle Royale.
* __subGame__ [[`ESubGame`](https://github.com/SzymonLisowiec/node-epicgames-fortnite-client/wiki/Enums#esubgame)] - subgame e.g. `ESubGame.BattleRoyale`

### setLanguage(language)
> Sets language for client.
* __language__ [`String`] - Language Code Identified e.g. `en-US`, `pl-PL` (or `pl`)

### refreshBasicData()
> Refreshing all basic data. You can use this after change client's language.

### refreshStoreCatalog()
> Refreshing fortnite store catalog.