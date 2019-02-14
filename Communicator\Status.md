__This object is extended by [`Communicator\Status`](https://github.com/SzymonLisowiec/node-epicgames-client/wiki/Communicator%5CStatus) from [`node-epicgames-client`](https://github.com/SzymonLisowiec/node-epicgames-client).__

## Properties

- __fortnite__ [`Object`] - properties for game
  - __basicInfo__ [`Object`] - object with e.g. home base rating for PVE subgame
  - __lfg__ [probably `BigInteger`]
  - __subGame__ [`Integer`] - representing subgame e.g. Battle Royale. In future I will add enumerators for this property.
  - __inUnjoinable_match__ [`Boolean`]
- __partyJoinData__ [`Object`] - informations needed to join into party
  - __partyId__ [`String`]
  - __partyTypeId__ [`Integer`] - e.g. Battle Royale have `286331153`
  - __accessKey__ [`String`]
  - __appId__ [`Integer`]
  - __buildId__ [`String`]
  - __partyFlags__ [`Integer`]
  - __notAcceptingReason__ [`String`]
  - __source__ [`Object`]
    - __accountId__ [`String`]
    - __displayName__ [`String`]
    - __platform__ [`String`]

## Methods

### joinToParty()
> Joining to party