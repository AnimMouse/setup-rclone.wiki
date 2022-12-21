This is the content of `${{ secrets.RCLONE_CONFIG }}` rclone.conf file used for testing setup-rclone.
You need to setup this secret if you fork, develop, and test this action in order to pass the test.

```ini
[rclone-test-remote]
type = http
url = https://beta.rclone.org/test/
```

In Base64
```
W3JjbG9uZS10ZXN0LXJlbW90ZV0KdHlwZSA9IGh0dHAKdXJsID0gaHR0cHM6Ly9iZXRhLnJjbG9uZS5vcmcvdGVzdC8=
```