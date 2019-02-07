__This object is extended by [`Communicator\Status`](https://github.com/SzymonLisowiec/node-epicgames-client/wiki/Communicator%5CStatus) from [`node-epicgames-client`](https://github.com/SzymonLisowiec/node-epicgames-client).__

## Properties

- __fortnite__ [`Object`] - properties for game
  - __basic_info__ [`Object`] - object with e.g. home base rating for PVE subgame
  - __lfg__ [probably `BigInteger`]
  - __subgame__ [`Integer`] - representing subgame e.g. Battle Royale. In future I will add enumerators for this property.
  - __in_unjoinable_match__ [`Boolean`]
- __party_join_data__ [`Object`] - informations needed to join into party
  - __party_id__ [`String`]
  - __party_type_id__ [`Integer`]
  - __access_key__ [`String`]
  - __app_id__ [`Integer`]
  - __build_id__ [`String`]
  - __party_flags__ [`Integer`]
  - __not_accepting_reason__ [`String`]
  - __source__ [`Object`]
    - __account_id__ [`String`]
    - __display_name__ [`String`]
    - __platform__ [`String`]

## Methods

### joinToParty()
> Joining to party