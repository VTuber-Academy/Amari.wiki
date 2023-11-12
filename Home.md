
<div align=center>
<img src="https://github.com/VTuber-Academy/Amari/assets/77004524/cc90bd0e-88b7-4b13-9c6b-e535f1fcf176" width=1100 />

[![VTuber Academy](https://dcbadge.vercel.app/api/server/vta)](https://discord.gg/vta) ![Uptime Robot status](https://img.shields.io/uptimerobot/status/m795150097-736df5d7df9d0b418c13515a?style=for-the-badge&label=VTA%20Bot%20Status) [![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=VTuber-Academy_Amari&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=VTuber-Academy_Amari)

</div>

## About
The Amari project is a [Node.js](https://nodejs.org) project that uses the [Sapphire Framework](https://www.sapphirejs.dev/) to power the `VTA Bot` used in the [community](https://discord.gg/vta)!

## Installation
1. Run this series of commands:
```bash
git clone https://github.com/VTuber-Academy/Amari.git
cd Amari
pnpm install
```
2. Create a `.env` file inside the `src/` folder and replace the angle brackets with your sensitive information:
```env
DISCORD_TOKEN="<your token here>"
OWNER="<your discord id here, example: 611082638094106635>"

MongoDB_URL="<your mongodb connection string>"
MongoDB_Name="<database to use>"

NODE_ENV="<can be either 'production' or 'development'>"

EdenAI="<your Eden AI key>"
```
3. Inside each folder in `/src`, modify the `manifest.json` to your needs to prove the bot to be functional. (except core)
4. Once the bot is fully configured, run the following commands:
```bash
pnpm watch:start
```

```diff
-Warning! Do not use this command during production, use [`pnpm build` then `pnpm start`] or `pnpm dev` instead!
```

## Creating your own plugins
It is fairly simple! Create a folder inside `src/` and make a manifest.json that has the following keys:
```json
{
        "Name": "Name of your plugin",
	"Description": "Description of your plugin, can be anything really",
	"Version": 1.0,
	"configurationProfiles": {
		"development": {},
		"production": {}
	}
}
```

`configurationProfiles` sets up config.json in the plugin folder based on the `NODE_ENV` in `.env` file. This is handled by the core plugin! To type-safe the json files, create a `config.json` in your plugin folder with one of the configurationProfiles

## Contribution
Mieko Hikari has never contributed on github before so Mieko Hikari is not sure how it works, just make sure to submit an Issue first 👍

## Help
Feel free to contact @miekohikari or @mieneko on discord 💗