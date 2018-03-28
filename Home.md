Welcome to the SN Slack Integration wiki!

# How to use this app?
## The turnkey setup
1. Install this application through the ServiceNow Studio on your instance. 
2. Get a Slack login at "itom.slack.com" and you will starting seeing your open alerts that have severity of "critical" being sent to the #general channel once you login.

## The customized setup
1. Install this application through the ServiceNow Studio on your instance. 
2. Configure your own Slack App (must be an admin of the particular workspace). Within the app, create a "incoming webhook" for a specific channel and also an interactive component, in which the request URL should be "https://YOURINSTANCE.service-now.com/api/x_snc_sn_slack_int/slack_inbound"
3. Go to configuration page under SN Slack Integration and fill in the information for the "webhook URL" and enable the integration
4. You will starting seeing your open alerts that have severity of "critical" being sent to the channel.

# Required Plugins
* Event Management
* Integration Hub