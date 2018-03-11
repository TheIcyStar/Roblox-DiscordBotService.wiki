Welcome to the Roblox-DiscordBotService wiki!

Here's an example JSON response of a plain message that you would send to the bot.

`{
	"key": "API_KEY",
	"messageType": "plaintext",
	"channel": "botspam",
	"message": {
		"text": "Hello world!"
	}
}`
<IMAGE OF RESULT HERE>

If you want to get fancy, you can use a different message type. This can be expanded with the bot's code, but there's a default that lets you have a bit more formatting.

`{
	"key": "API_KEY",
	"messageType": "playerProfile",
	"channel": "feedbackLogs",
	"message": {
		"title": "Crossroads feedback"
		"text": "Game's real good but there's not enough fish in it. Something something Text Here"
		"playerName": "OnlyTwentyCharacters"
		"playerId": 28969907
		
	}
}`

<IMAGE EXAMPLE OF THIS>
The player profile image is fetched from roblox with the playerId. Make sure that this is correct.