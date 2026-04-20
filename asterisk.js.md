<html><head></head><body><h1>asterisk.js</h1>
<p>The official bot SDK for <a href="https://asterisk.authsrng.xyz">asterisk</a>. Build bots that can read messages, respond to commands, manage nodes, and more.</p>
<hr>
<h2>installation</h2>
<pre><code class="language-bash">npm install asterisk.js
</code></pre>
<hr>
<h2>quick start</h2>
<pre><code class="language-javascript">const { AsteriskClient } = require('asterisk.js');

const client = new AsteriskClient({ token: 'your-bot-token' });

client.on('ready', () =&gt; {
  console.log(`Logged in as ${client.user.username}`);
});

client.on('message', msg =&gt; {
  if (msg.text === '!ping') msg.reply('pong!');
});

client.login();
</code></pre>
<hr>
<h2>AsteriskClient</h2>
<h3>constructor</h3>
<pre><code class="language-javascript">const client = new AsteriskClient(options);
</code></pre>

option | type | required | description
-- | -- | -- | --
token | string | ✓ | your bot token
prefix | string |   | default command prefix (e.g. !)
autoReconnect | boolean |   | reconnect on disconnect (default: true)


<hr>
<h2>examples</h2>
<h3>welcome bot</h3>
<pre><code class="language-javascript">const client = new AsteriskClient({ token: process.env.BOT_TOKEN });

client.on('userJoin', ({ username }) =&gt; {
  client.send('global', `hey ${username}, welcome to asterisk! 👋`);
});

client.login();
</code></pre>
<hr>
<h3>moderation bot</h3>
<pre><code class="language-javascript">const client = new AsteriskClient({ token: process.env.BOT_TOKEN, prefix: '!' });

const BANNED_WORDS = ['badword1', 'badword2'];
const NODE_ID = 'your-node-id';

client.on('nodeMessage', msg =&gt; {
  if (BANNED_WORDS.some(w =&gt; msg.text.toLowerCase().includes(w))) {
    client.deleteMessage(NODE_ID, msg.id);
    client.sendToNode(NODE_ID, msg.channel, `⚠️ message removed.`);
  }
});

client.addCommand(new Command({
  name: 'kick',
  execute(msg, args) {
    if (!args[0]) return msg.reply('usage: !kick &lt;username&gt;');
    client.kickFromNode(NODE_ID, args[0]);
    msg.reply(`kicked ${args[0]}.`);
  }
}));

client.login();
</code></pre>
<hr>
<h3>poll bot</h3>
<pre><code class="language-javascript">const client = new AsteriskClient({ token: process.env.BOT_TOKEN, prefix: '!' });

client.addCommand(new Command({
  name: 'poll',
  description: 'start a poll',
  execute(msg, args) {
    if (args.length &lt; 2) return msg.reply('usage: !poll &lt;question&gt; | &lt;option1&gt; | &lt;option2&gt;');
    const [question, ...options] = args.join(' ').split('|').map(s =&gt; s.trim());
    const lines = options.map((o, i) =&gt; `${i + 1}. ${o}`).join('\n');
    client.send(msg.channel, `📊 ${question}\n${lines}`);
  }
}));

client.login();
</code></pre>
<hr>
<h2>bot tokens</h2>
<p>To create a bot account, go to your asterisk settings and navigate to <strong>Developer → Bot Tokens</strong>. Generate a token and keep it secret — treat it like a password.</p>
<p>Store tokens in environment variables, never hardcode them:</p>
<pre><code class="language-javascript">// .env
BOT_TOKEN=your-token-here

// bot.js
require('dotenv').config();
const client = new AsteriskClient({ token: process.env.BOT_TOKEN });
</code></pre>
<hr>
<h2>rate limits</h2>
<p>Bots share the same rate limit as regular users: <strong>20 messages per minute</strong> per account. Plan your bot accordingly — if it needs to respond to many events, consider queuing messages.</p>
<hr>
<h2>notes</h2>
<ul>
<li>bots appear with a <code>[BOT]</code> badge in the user list</li>
<li>bots can only send DMs to users they are friends with</li>
<li>bots cannot own more than 2 nodes (same as regular users)</li>
<li>the asterisk.js package and bot token system requires asterisk backend v2.0+</li>
</ul></body></html># asterisk.js

The official bot SDK for [[asterisk](https://asterisk.authsrng.xyz/)](https://asterisk.authsrng.xyz). Build bots that can read messages, respond to commands, manage nodes, and more.

---

## installation

```bash
npm install asterisk.js
```

---

## quick start

```javascript
const { AsteriskClient } = require('asterisk.js');

const client = new AsteriskClient({ token: 'your-bot-token' });

client.on('ready', () => {
  console.log(`Logged in as ${client.user.username}`);
});

client.on('message', msg => {
  if (msg.text === '!ping') msg.reply('pong!');
});

client.login();
```

---

## AsteriskClient

### constructor

```javascript
const client = new AsteriskClient(options);
```

| option | type | required | description |
|---|---|---|---|
| `token` | string | ✓ | your bot token |
| `prefix` | string | | default command prefix (e.g. `!`) |
| `autoReconnect` | boolean | | reconnect on disconnect (default: `true`) |

---

### methods

#### `client.login()`
Connects to asterisk and begins receiving events.

```javascript
client.login();
```

---

#### `client.send(channel, text)`
Sends a message to a global channel.

```javascript
client.send('global', 'hello everyone!');
client.send('gaming', 'anyone playing anything?');
```

| param | type | description |
|---|---|---|
| `channel` | string | one of `global`, `debate`, `gaming`, `music`, `memes` |
| `text` | string | message content (max 2000 chars) |

---

#### `client.sendDM(username, text)`
Sends a direct message to a user. The bot must be friends with the user.

```javascript
client.sendDM('someuser', 'hey, just a heads up!');
```

---

#### `client.sendToNode(nodeId, channel, text)`
Sends a message to a node channel.

```javascript
client.sendToNode('a1b2c3', 'general', 'hello node!');
```

---

#### `client.deleteMessage(nodeId, messageId)`
Deletes a message in a node. The bot must own the node.

```javascript
client.deleteMessage('a1b2c3', 'msg-id-here');
```

---

#### `client.kickFromNode(nodeId, username)`
Kicks a user from a node the bot owns.

```javascript
client.kickFromNode('a1b2c3', 'baduser');
```

---

#### `client.banFromNode(nodeId, username)`
Bans a user from a node the bot owns.

```javascript
client.banFromNode('a1b2c3', 'baduser');
```

---

#### `client.getProfile(username)`
Fetches a user's profile. Returns a promise.

```javascript
const profile = await client.getProfile('someuser');
console.log(profile.bio);
```

Returns:
```json
{
  "username": "someuser",
  "color": "#a0c4ff",
  "bio": "hi im someuser",
  "status": "online"
}
```

---

#### `client.setStatus(status)`
Sets the bot's status.

```javascript
client.setStatus('online');   // green
client.setStatus('away');     // yellow
client.setStatus('busy');     // red
client.setStatus('invisible'); // hidden
```

---

### events

Register events with `client.on(event, handler)`.

---

#### `ready`
Fired when the bot connects and is ready.

```javascript
client.on('ready', () => {
  console.log('bot is online');
});
```

---

#### `message`
Fired when a message is sent in a global channel.

```javascript
client.on('message', msg => {
  console.log(`${msg.username}: ${msg.text}`);
});
```

The `msg` object:

| field | type | description |
|---|---|---|
| `id` | string | message id |
| `username` | string | sender's username |
| `color` | string | sender's color |
| `text` | string | message content |
| `channel` | string | channel name |
| `timestamp` | number | unix timestamp |
| `replyTo` | object \| null | message being replied to |
| `fileUrl` | string \| null | attached file url |
| `msg.reply(text)` | function | reply to this message |

---

#### `dm`
Fired when the bot receives a direct message.

```javascript
client.on('dm', msg => {
  console.log(`DM from ${msg.from}: ${msg.text}`);
  msg.reply('got your message!');
});
```

---

#### `nodeMessage`
Fired when a message is sent in a node the bot is a member of.

```javascript
client.on('nodeMessage', msg => {
  console.log(`[${msg.nodeId}/#${msg.channel}] ${msg.username}: ${msg.text}`);
});
```

---

#### `userJoin`
Fired when a user joins the server.

```javascript
client.on('userJoin', ({ username }) => {
  client.send('global', `welcome, ${username}!`);
});
```

---

#### `userLeave`
Fired when a user leaves the server.

```javascript
client.on('userLeave', ({ username }) => {
  console.log(`${username} left`);
});
```

---

#### `disconnect`
Fired when the bot disconnects.

```javascript
client.on('disconnect', () => {
  console.log('disconnected');
});
```

---

## commands

asterisk.js has a built-in command handler for convenience.

```javascript
const { AsteriskClient, Command } = require('asterisk.js');

const client = new AsteriskClient({ token: 'your-bot-token', prefix: '!' });

client.addCommand(new Command({
  name: 'ping',
  description: 'check if the bot is alive',
  execute(msg, args) {
    msg.reply('pong!');
  }
}));

client.addCommand(new Command({
  name: 'say',
  description: 'make the bot say something',
  execute(msg, args) {
    msg.reply(args.join(' '));
  }
}));

client.login();
```

### Command options

| option | type | description |
|---|---|---|
| `name` | string | command name (without prefix) |
| `description` | string | short description |
| `aliases` | string[] | alternate names |
| `execute(msg, args)` | function | handler, `args` is `string[]` |

---

## examples

### welcome bot

```javascript
const client = new AsteriskClient({ token: process.env.BOT_TOKEN });

client.on('userJoin', ({ username }) => {
  client.send('global', `hey ${username}, welcome to asterisk! 👋`);
});

client.login();
```

---

### moderation bot

```javascript
const client = new AsteriskClient({ token: process.env.BOT_TOKEN, prefix: '!' });

const BANNED_WORDS = ['badword1', 'badword2'];
const NODE_ID = 'your-node-id';

client.on('nodeMessage', msg => {
  if (BANNED_WORDS.some(w => msg.text.toLowerCase().includes(w))) {
    client.deleteMessage(NODE_ID, msg.id);
    client.sendToNode(NODE_ID, msg.channel, `⚠️ message removed.`);
  }
});

client.addCommand(new Command({
  name: 'kick',
  execute(msg, args) {
    if (!args[0]) return msg.reply('usage: !kick <username>');
    client.kickFromNode(NODE_ID, args[0]);
    msg.reply(`kicked ${args[0]}.`);
  }
}));

client.login();
```

---

### poll bot

```javascript
const client = new AsteriskClient({ token: process.env.BOT_TOKEN, prefix: '!' });

client.addCommand(new Command({
  name: 'poll',
  description: 'start a poll',
  execute(msg, args) {
    if (args.length < 2) return msg.reply('usage: !poll <question> | <option1> | <option2>');
    const [question, ...options] = args.join(' ').split('|').map(s => s.trim());
    const lines = options.map((o, i) => `${i + 1}. ${o}`).join('\n');
    client.send(msg.channel, `📊 ${question}\n${lines}`);
  }
}));

client.login();
```

---

## bot tokens

To create a bot account, go to your asterisk settings and navigate to **Developer > Bot Tokens**. Generate a token and keep it secret, treat it like a password.

Store tokens in environment variables, never hardcode them:

```javascript
// .env
BOT_TOKEN=your-token-here

// bot.js
require('dotenv').config();
const client = new AsteriskClient({ token: process.env.BOT_TOKEN });
```

---

## rate limits

Bots share the same rate limit as regular users: **20 messages per minute** per account. Plan your bot accordingly, if it needs to respond to many events, consider queuing messages.

---

## notes

- bots appear with a `[BOT]` badge in the user list
- bots can only send DMs to users they are friends with
- bots cannot own more than 2 nodes (same as regular users)
- the asterisk.js package and bot token system requires the latest version of the asterisk backend