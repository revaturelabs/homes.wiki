## 1. Overview
Slack integration into homes is established by a microservice developed to handle all Slack API calls. THe Slack service is a spring boot application composed of rest controllers for executing Slack API methods and a helper class to provide proper parameters for the Slack API methods. In practice, the Slack service offers the ability to create, update and delete a channel, authentication for users using Oauth2 and automatic email invitations to new users of homes. In addition, Slack service enables messaging to channels and users.

## 2. Example API Call
```
	@PostMapping("update/{complex}/{unit}/{new-name}")
	public String updateUnit(@PathVariable("complex") String complex, 
			@PathVariable("unit") String unit, @PathVariable("new-name") String newName) {
		String channelName = complex + unit;
		String channelId = helper.getChannelId(channelName);
		String url = "https://slack.com/api/channels.rename?token=" + 
			Helper.slackProps.get("client_token") + "&channel=" + channelId + 
			"&name=" + newName;
		
		String response = restTemplate.getForObject(url, String.class);
		return response;
	}
```
In the above example a new name is passed to change a current Slack channel name. To make the call a post request is sent to https://slack.com/api/channels.rename passing the user's token, the channel id and the new name as parameters.