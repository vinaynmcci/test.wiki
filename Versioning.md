With the new update, notification, features, CricketUI will check GitHub at every startup and compare the current version to the latest release tag. We must be very strict with how we handle versioning and releases. These are my thoughts and partly documentation to how the notifications work.

## Stable releasing

## Stable releasing
```shell
   Application Name = "UI3141-3201"
   tag = "V1.0.0"
```
This shows the application name, version and the tag Stable. This is already done, and nothing new needs to happen. However, after a stable release is made, increment `version` by one and `tag = "git"` to signify development of the next version. This is very important, otherwise things may break in the updater logic.

```shell
   Application Name = "Cricket"
   tag = "V2.0.0"
```
This shows the application name, version and the tag Stable. This is already done, and nothing new needs to happen. However, after a stable release is made, increment `version` by one and `tag = "git"` to signify development of the next version. This is very important, otherwise things may break in the updater logic.