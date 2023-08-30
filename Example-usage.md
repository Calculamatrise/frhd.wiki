Install frhd:
```
npm install frhd
```

Create a simple example bot:
```js
import { Client } from 'frhd';
const client = new Client();

client.on('ready', () => {
	console.log(`Logged in as ${client.user.username}!`);
});

client.on('trackCommentMention', data => {
	const comment = data.comment;
	if (comment.message.startsWith('ping')) {
		comment.reply('pong');
	}
});

client.login(TOKEN);
```