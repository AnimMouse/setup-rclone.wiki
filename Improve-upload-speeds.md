Increase chunk size and upload concurrency, refer to your backend in Rclone documentation.

Be mindful of [GitHub-hosted runners' RAM](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources).

If your runner hangs when running Rclone, it means that you have exhausted all the available memory, cancel the workflow and reduce chunk size and upload concurrency, or separate Rclone runs.

# Examples:
## Google Drive
```yaml
  - run: rclone copy source:sourcepath dest:destpath
    env:
      RCLONE_DRIVE_CHUNK_SIZE: 256M
```
## Azure Blob Storage
```yaml
  - run: rclone copy source:sourcepath dest:destpath
    env:
      RCLONE_AZUREBLOB_CHUNK_SIZE: 64M
      RCLONE_AZUREBLOB_UPLOAD_CONCURRENCY: 64
```
## S3
```yaml
  - run: rclone copy source:sourcepath dest:destpath
    env:
      RCLONE_S3_CHUNK_SIZE: 64M
      RCLONE_S3_UPLOAD_CONCURRENCY: 64
```

# Multiple backends
You can also combine multiple configurations if you are using multiple backends.

## Google Drive and Azure Blob Storage
```yaml
  - run: rclone copy source:sourcepath dest:destpath
    env:
      RCLONE_DRIVE_CHUNK_SIZE: 256M
      RCLONE_AZUREBLOB_CHUNK_SIZE: 64M
      RCLONE_AZUREBLOB_UPLOAD_CONCURRENCY: 64
```