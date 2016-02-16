# Feed refresh

To refresh the feed two options will be implemented:
* fetch (UIBackgroundModes) to update the feed every 24 hours
* pushnotification to send the request to update from the server

After refreshing the feed and possible download of a new episode, a local Push notificatin will be shown to the user that a new item is available.