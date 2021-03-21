You can have backup files copied over to other folders by using the following event subscription in config.yaml. To find out more about event subscriptions check [here](https://docs.octoprint.org/en/master/events/index.html). With a symlink/mount to a NAS this will allow for direct transfer of backup files as they are completed to your mounted folder. 

Linux
```
events:
    subscriptions:
    -   command: cp "{path}" "/path/to/destination/{name}"
        event: plugin_backup_backup_created
        type: system
```

Windows
```
events:
    subscriptions:
    -   command: copy "{path}" "c:\path\to\destination\{name}"
        event: plugin_backup_backup_created
        type: system
```