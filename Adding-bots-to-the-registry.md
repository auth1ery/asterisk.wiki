## Adding your bot to the bot registry

Anyone can submit their bot to the official asterisk bot registry. Once approved it shows up in the bots section of every node's discover tab.

---

## Requirements

Before submitting your bot, it must:

- be built with `@auth1ery/asterisk.js`
- have a public GitHub repository with working source code
- have a README explaining what it does and how to set it up
- not spam, abuse, or harass users
- not collect or store user data beyond what's needed to function

---

## How to Submit

1. Fork the [[asterisk repository](https://github.com/auth1ery/asterisk)](https://github.com/auth1ery/asterisk)
2. Open `bots.json` in the root of the repo
3. Add your bot as a new entry at the end of the array:

```json
{
  "id": "yourbotid",
  "name": "your bot name",
  "description": "one sentence description of what it does",
  "author": "your username",
  "package": "your-npm-package",
  "url": "https://github.com/you/your-bot",
  "verified": false
}
```

4. Open a pull request with the title `bot: your bot name`

---

## Fields

| field | required | description |
|---|---|---|
| `id` | ✓ | unique lowercase id, letters and hyphens only, must match your bot's username prefix (e.g. id `mybot` means the bot account is `yourname.bot`) |
| `name` | ✓ | display name shown in the UI |
| `description` | ✓ | short one-sentence description, max 100 chars |
| `author` | ✓ | your asterisk username |
| `package` | | npm package name if published |
| `url` | ✓ | link to source code |
| `verified` | | set by maintainers only, don't set this yourself |

---

## Review Process

Pull requests are reviewed by the asterisk maintainers. We'll check that the bot follows the requirements and the source code looks reasonable. usually reviewed within a few days.

Verified bots get a ✓ badge in the UI after being reviewed and trusted by the community.

---

## Removing your bot

Open a PR removing your entry from `bots.json` or open an issue requesting removal. That's it.