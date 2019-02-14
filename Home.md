# Description
Unofficial Fortnite client in javascript.

# Installation
```
npm i epicgames-fortnite-client --save
```

# Do you need help?
Check our discord server: https://discord.gg/HxGfuEx

# Example
```javascript
const { Client, EInputType } = require('epicgames-client');
const Fortnite = require('epicgames-fortnite-client');

let client = new Client({
    email: 'EMAIL',
    password: 'PASSWORD'
});

client.init().then(async (success) => {
	
	if(!success)
		throw new Error('Cannot initialize EpicGames launcher.');

	if(!await client.login())
		throw new Error('Cannot login on EpicGames account.');

	let fortnite = await client.runGame(Fortnite);

	let stats = await fortnite.getStatsBR('Kysune', EInputType.MouseAndKeyboard);
	
	console.dir(stats);

});
```