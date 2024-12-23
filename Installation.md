DiscordLab installation is quite simple, doesn't take that much effort and is pretty much like a normal plugin for EXILED.

DiscordLab requires EXILED 8.11.0, but it may work below that version, I have not tested because I can not test. If you do not have EXILED installed, this plugin will not work. First you should grab the latest `DiscordLab.Bot.dll` release from https://github.com/DiscordLabSCP/DiscordLab/releases/latest. After you have got the release, upload it to the Plugins folder in EXILED, and restart/start your server. After this, your configs will generate, so go to EXILED/Configs/7777-config.yml (or whatever your config file is called) and find DiscordLab under there. From there you need to add in your token and guild id.

## What is a token and how do I get it?

A token in this sense is something that allows you to connect to a Discord account (including bot/app accounts) without a username, password and 2fa. This sounds dangerous to give out right? Because it is, you should never give out your Discord bot token or your user account token, and yes, user account tokens exist and if you use Discord, that's how you are logged in, your username and password changes into a token that is then used to connect to Discord.

With this in mind, you need to get your token for a Discord bot. If you don't already have a bot made, go to https://discord.com/developers/applications where you can create your bot. If requested to login, please do so. From here click `New application` in the top right, and give it a name and agree to the ToS, only if you do accept the ToS. After you are inside of your new bot's web page, head to the `Bot` page on the left hand side and click `Reset Token`. You will then be asked to provide authentication if you have 2FA enabled, just complete it and grab the token. After you have it I would recommend saving this in a secure place like a password manager with a secure note feature. Recommended: Scroll down the page and find the `Public bot` option, disable this to avoid people adding your bot to their servers.

After you have the token, put this inside of the `token` config value in the DiscordLab config.

## Inviting the bot to your server

From here you will need to invite the bot to your server(s). Head over to the `OAuth2` page and scroll down until `OAuth2 URL Generator` and select `bot` and `applications.commands` and scroll down further to give your bot any permissions you want, I recommend `Administrator` but it doesn't need that to work. After that, continue scrolling until you get to the bottom and make sure `Integration type` is `Guild Install`. Now copy that generated URL and paste it into your browser, then add the bot to the servers you want.

## Guild ID

Now to get the guild IDs, first you should figure out what your main server is (if you have 2 or more). Once you have found your server, see if you already have developer mode on by right clicking the server and seeing if you have a `Copy Server ID` option then click that and put that in the guild id section. If you do not have that option, Read [this guide](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID) on how to get the option, then just repeat what I said.

## Module Installation

Now you can restart/start your server again and DiscordLab is setup, you can now add modules to the bot via local admin or via the discord bot itself, `discordlab list` in local admin will show you all the currently available modules, `/discordlab list` will do the same thing via the discord bot. As I am writing, you have to type the module exactly for it to install so please make sure you do that.

Once you have found a module or modules you would like to install, you can run `discordlab install` with the module name at the end so `discordlab install DiscordLab.Moderation` as an example, that will install the Moderation module. Same case for the Discord bot command.

You can also install modules directly by getting them through the GitHub releases. After you have installed modules, you will have to restart the server.

