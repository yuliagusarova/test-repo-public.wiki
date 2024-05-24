How to start scraping messages into Linked Helper?
If you have a campaign that sends messages, then there is nothing you need to do, messaging history is automatically scraped either from the Basic / Premium LinkedIn or from Sales Navigator / Recruiter inbox when Linked Helper is about to send a message or when it's checking for replies.
If you don't have a campaign and want to get messaging history from profiles you didn't interact with via Linked Helper, simply create a campaign using 'Scrape messaging history' template:


Please note that:
only PRO license allows you to download messaging history into a CSV file or send it to web hook;
messaging history is scraped only once, it is not auto-updated every time you start chatting manually with a person processed in the campaign;
chats with several participants are not scraped;
to scrape or update messaging history of a recent chat, you need to add a profile to the Queue (or retry it if it was already processed) and start the campaign;
Linked Helper scrapes chats only from the platform on which a profile is being processed in case (when scraping during messaging) or from which a profile was collected (in case of https://support.linkedhelper.com/hc/en-us/articles/9025165336978 action); to get messages from other platforms, you can add extra https://support.linkedhelper.com/hc/en-us/articles/9025165336978 actions, install https://support.linkedhelper.com/hc/en-us/articles/9002026071698, and change the platform of the following 