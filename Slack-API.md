# OverView
 Before integrating Slack into the application it was necessary to create a Slack App and attach it to a Slack Team in order to access the Slack API. Slack integration for homes was handled through Oauth2 and HTTP requests to the Slack API. Through Ouath2, an access token is obtained from slack allowing our application to make requests to slack on behalf of the user.

## Slack Oauth2
![](https://a.slack-edge.com/bfaba/img/api/slack_oauth_flow_diagram@2x.png)

In the above diagram, the work flow for Oauth2 with Slack is displayed. To begin Oauth2 the user must be redirected to https://slack.com/oauth/authorize to approve the application and scopes must be specified for what the application is allowed to do on the user's behalf. A URL redirect must be provided to the Slack App for where the user is sent after approving the application. Once returned to our application a code parameter must be retrieved and sent to https://slack.com/api/oauth.access using a POST request with additional parameters client id and client secret from our Slack App. On success, a JSON is returned containing an access_token that can be used to send requests to the Slack API for the user. From here we have logged a user in through Slack and send them into our main application distinguishing if they are a manager or resident based on their role in the Slack Team.

## Slack Methods
* [channels.invite](https://api.slack.com/methods/channels.invite): method used to invite a user to a slack channel
* [channels.create](https://api.slack.com/methods/channels.create): method used to create a slack channel
* [channels.list](https://api.slack.com/methods/channels.list): method used to retrieve channel ids for other slack methods
* [channels.archive](https://api.slack.com/methods/channels.archive): method used to remove a channel from use and store it.
* [channels.rename](https://api.slack.com/methods/channels.rename): method used to rename a channel
* [channels.kick](https://api.slack.com/methods/channels.kick): method used to kick a user from a channel
* [chat.postMessage](https://api.slack.com/methods/chat.postMessage): method used to send a message to a channel
* [users.list](https://api.slack.com/methods/users.list): method used to find a user's Slack id
* [users.admin.invite](https://github.com/ErikKalkoken/slackApiDoc/blob/master/users.admin.invite.md) : method used to invite a user to the Slack Team
* [users.info](https://api.slack.com/methods/users.info): method used to retrieve user info
* [conversations.open](https://api.slack.com/methods/conversations.open): method used to open or retrieve a direct message channel
* [conversations.open](https://api.slack.com/methods/mpim.open): method used to open or retrieve a group message channel