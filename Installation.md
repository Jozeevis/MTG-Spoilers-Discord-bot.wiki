# Installation
## Prerequisites
- [[Node|https://nodejs.org/en/]] (I have version 14.11.0, but the LTS version 14.17.0 should probably work as well)

## Registering the bot for Discord
Go to [[Discord developer dashboard|https://discord.com/developers/applications]], login with your discord account, and create a new application

Most of the basic info you fill in there will only show up in the portal for your own administration, and doesn't really have to do with the working of the bot itself.
After you've done that you can go to the Bot tab on the left and click 'Add Bot'. You can give it a name and a picture, which is how it will show up in Discord itself.
More importantly under the name on the Bot tab, you'll find the token, you'll want to copy that.

## Setting up the project
If you haven't downloaded the code from github yet, do so now.
In the root of the project (on the same level as the 'bot.ts' file), create a new file with the filename 'auth.json'.
Put the following into that file:

`{ "token": "[YOUR TOKEN HERE]" }`

Replace the [YOUR TOKEN HERE] with the token you copied from the discord developer dashboard and save the file.
Note: do not remove the "" around the token!

## Adding the bot to your Discord server
Go back to the [[Discord developer dashboard|https://discord.com/developers/applications]], go to the application you made, and click on the OAuth2 tab on the left.
On that page, you'll want to check the box 'bot' under 'scopes' and 'Send messages' under 'bot permissions', and after clicking those you should see a url generated at the bottom of the 'scope' box.
if you go to that url, you'll get redirected to a discord screen where you can invite your bot to a server you have the rights to.

## Building and running the bot
Go to the root of your project in a commandline (same level where the 'bot.ts' file resides).
Run the command 'npm i' to install the dependencies for the project.
Then run the command 'npm run build' to compile the typescript (.ts) files to javascript (.js) files, which can be run directly.
This will create a /build directory directly under the root of the project, go there.
In there, run the command 'node bot.js', and your bot will be running!

You can use the '!ping' command in your Discord server to check if the bot is running correctly, if it responds it's working correctly.
Make sure the channel you're typing commands in is visible to the bot, you can double check in Discord this by making sure it shows up on the user list to the right, if not you might need to adjust some roles on your server!