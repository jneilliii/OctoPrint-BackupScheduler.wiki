You can have backup files copied over to other folders by using the following event subscription in config.yaml. To find out more about event subscriptions check [here](https://docs.octoprint.org/en/master/events/index.html). This could be helpful if you have a NAS mounted to a folder on your OctoPrint server.

```
events:
    subscriptions:
    -   command: cp "{path}" "/pat/to/destination/{name}"
        event: plugin_backup_backup_created
        type: system
```