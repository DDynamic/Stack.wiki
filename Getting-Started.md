## Getting Started
The easiest way to get started with Stack is to deploy the bot to Heroku using the button below.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

1. Deploy the app to heroku using the button above. If you are using the free plan, you will want to [verify your Heroku account](https://devcenter.heroku.com/articles/account-verification).
2. Create a new app with a bot user on the [discord developer website](https://discordapp.com/developers/applications/me). Copy the **bot user's token**.
3. Invite the bot to your server. Go to the following URL after replacing the `Client ID`. [https://discordapp.com/api/oauth2/authorize?client_id=**REPLACE**&permissions=8&scope=bot](https://discordapp.com/api/oauth2/authorize?client_id=CLIENTID&permissions=8&scope=bot)
4. Go to your app's `Config vars` and add in a `TOKEN` key with the value of your bot user's token. Under Resources, disable the web dyno and enable the worker dyno.
6. Run `s! help` on your server.

To add/edit commands, use [Medis](https://github.com/luin/medis) to login to Heroku Redis. You can find the credientials on the Heroku Redis add-on page in your Dyno's dashboard.