Create your own rclone.conf, paste your JSON key in `service_account_credentials`.

```ini
[google-drive]
type = drive
scope = drive
team_drive = 
service_account_credentials = 
```

And use that rclone.conf in setup-rclone.