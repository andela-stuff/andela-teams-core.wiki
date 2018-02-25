# Slack Integration

This document briefly explains how this project integrates with [Slack](https://slack.com/).

## Why Slack Integration

Slack integration is needed to perform core operations like
* Create, update, delete public and private channels
* Invite people to channels
* Send automated messages to team members

## How to Integrate with Slack

There are 2 main ways to integrate with Slack: [Slack Apps](https://api.slack.com/slack-apps) and [Custom Integrations](https://api.slack.com/custom-integrations).

#### [Slack Apps](https://api.slack.com/slack-apps)

A Slack app is the recommended way to integrate with Slack. Your Slack app can contain different kinds of integrations, including [bots](https://api.slack.com/bot-users) and [slash commands](https://api.slack.com/slash-commands), which this project utilizes (we currently don't have slash commands but that will be implemented in the near future, if needed).

When our Slack app is installed by an authorized personnel, 2 tokens will be generated: `OAuth Access Token` which is the access token derived from the authorized user that installed the app, and `Bot User OAuth Access Token` which is the access token for the bot contained in our Slack app (which we shall call *app bot*).

`OAuth Access Token` will be stored in the environment variable `SLACK_USER_TOKEN` (`process.env.SLACK_USER_TOKEN`), and will also be accessible from the app's config object by calling `config.SLACK_USER_TOKEN`.

`Bot User OAuth Access Token` will be stored in the environment variable `SLACK_BOT_TOKEN` (`process.env.SLACK_BOT_TOKEN`), and will also be accessible from the app's config object by calling `config.SLACK_BOT_TOKEN`.

Just like for user users, Slack also assigns member IDs to app bots. We will also need to get the Slack-assigned member ID of our app bot and store it in the environment variable `SLACK_BOT_ID` (`process.env.SLACK_BOT_ID`), which will also be accessible from the app's config object by calling `config.SLACK_BOT_ID`.

Currently, a user is more powerful than a bot, and can do everything (as long as they are adequately authorized). So, to create channels, we will be using the `SLACK_USER_TOKEN`.

After a channel is created, we will invite our app bot to the channel using its ID `SLACK_BOT_ID`. Afterwards, our app bot will be just like any other member of the channel, and can interact with other channel members.

App bots cannot create channels, and cannot set channels' purposes and topics, but they are excellent when it comes to sending very beautifully-formatted messages with fancy buttons. So, for sending messages with advanced formatting and fancy buttons, we will be using the `SLACK_BOT_TOKEN`.

Note that our app bot will be given the display name `@Andela Teams`.

#### [Custom Integrations](https://api.slack.com/custom-integrations)

A custom integration isn't the recommended way to go but we use it because the bot created in a custom integration (which we shall call *custom bot*) is currently more powerful than the app bot. A custom bot can set the `topic` and `purpose` of a channel, which an app bot currently cannot do. See comparison between custom bot and app bot [here](https://api.slack.com/bot-users#bot_methods).

To see how a custom bot is created, navigate to [https://api.slack.com/custom-integrations](https://api.slack.com/custom-integrations), and find the section __Listen for and respond to messages with a bot user__. Under that section, you will find the button `Set up a bot user` which will take you to a page where you can set up your custom bot.

When the custom integration is saved, an API token will be generated for our custom bot. This token will be stored in the environment variable `SLACK_CUSTOM_BOT_TOKEN` (`process.env.SLACK_CUSTOM_BOT_TOKEN`), and will also be accessible from the app's config object by calling `config.SLACK_CUSTOM_BOT_TOKEN`.

Just like for user users, Slack also assigns member IDs to custom bots. We will also need to get the Slack-assigned member ID of our custom bot and store it in the environment variable `SLACK_CUSTOM_BOT_ID` (`process.env.SLACK_CUSTOM_BOT_ID`), which will also be accessible from the app's config object by calling `config.SLACK_CUSTOM_BOT_ID`.

After a channel is created, we will invite our custom bot to the channel using its ID `SLACK_CUSTOM_BOT_ID`. Afterwards, our custom bot will be just like any other member of the channel, and can interact with other channel members.

Custom bots cannot create channels but can set channels' purposes and topics. So, for for setting a channel's purpose and topic, we will be using the `SLACK_CUSTOM_BOT_TOKEN`.

Note that our app bot will be given the display name `@Andela Teams Admin`.

#### Workflow:
* Use the user token to create a channel.
* Use the user token to invite the app and custom bots.
* Use the custom bot token to set channel's purpose and topic.
* Use the app bot token when posting fancy messages.

#### [Node Slack SDK](https://github.com/slackapi/node-slack-sdk)

To make requests to the Slack API a little easier, and to reduce the number of Slack-related tests we have to do, we will be using the [Node Slack SDK](https://github.com/slackapi/node-slack-sdk).

## Making the Slack App Distributable

## Resources

These are some relevant resources to look at:

* [Slack API](https://api.slack.com/)

* [Node Slack SDK](https://github.com/slackapi/node-slack-sdk)

-----

* [Slack API Tutorials](https://api.slack.com/tutorials)

* [Building a Slack Bot with Node.js and Chuck Norris Super Powers](https://scotch.io/tutorials/building-a-slack-bot-with-node-js-and-chuck-norris-super-powers)

* [Create a custom Slack slash command with Node.js and Express](https://scotch.io/tutorials/create-a-custom-slack-slash-command-with-nodejs-and-express)

* [Building a Slack Bot with Modern Node.js Workflows](https://scotch.io/tutorials/building-a-slack-bot-with-modern-nodejs-workflows)

-----

* [Slack Web API](https://api.slack.com/web)

* [Slack Web API Methods](https://api.slack.com/methods)

* [Build Slack Apps Here](https://api.slack.com/apps)
