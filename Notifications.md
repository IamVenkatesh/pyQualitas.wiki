The helper class has the following static methods to help with the notifications:

1. Slack Notification
2. MS Teams Notification
3. Email Notification

# **Slack Notification**

This can be used to send notifications to slack channels. The following are the pre-requisites to use this method:

* A slack bot with OAuth Token Authentication configured and added to the channel with the following OAuth Scope:

    1. chat:write
    2. files:write

* The App has to be installed on the channel
* The OAuth Token for the Bot has to be stored as an environment variable

Once this is done, the method will read the token from the environment variable based on the environment variable 
name passed as one of the parameter to the function. The function also supports a list of attachments to be 
uploaded along with the notification.

# **MS Teams Notification**

This can be used to send notifications to MS Teams channels. The following are the pre-requisites to use this method:

* An Incoming Webhook URL is configured

Once this is done, the method will use the URL to post the notification to the channel. The default colour for the 
notification is Green. This can be overridden with user's choice of colour.

# **Email Notification**

This can be used to send notifications through Email. The following are the pre-requisites to use this method:

* server: mail server host name
* port: port number
* username: server auth username
* password: server auth password
