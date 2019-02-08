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
const EGClient = require('epicgames-client').Client;
const Fortnite = require('epicgames-fortnite-client');

let eg = new EGClient({
    email: 'EMAIL',
    password: 'PASSWORD'
});

eg.init().then(async (success) => {
	
	if(!success)
		throw new Error('Cannot initialize EpicGames launcher.');

	if(!await eg.login())
		throw new Error('Cannot login on EpicGames account.');

	let fortnite = await eg.runGame(Fortnite);

	let stats = await fortnite.getStatsBR('Kysune');
	
	console.dir(stats);

});
```