Welcome to the AWSense wiki!

# Setup

## Setup for heart rate recordings

To get started with the heart rate recording, you have to take some steps:

### Health Kit Capability

1. You have to enable the HealthKit capability for your iOS app and WatchKitApp Extension.
2. You have to add 'healthkit' to your Info.plist under 'Required device capabilities' for your iOS app and WatchKitApp Extension. 

### Request HealthKit access

1. Add the following snippet to your AppDelegate of the iOS app. This allows to handle the request for HealthKit access:

``` Swift
func applicationShouldRequestHealthAuthorization(application: UIApplication) {
    let healthStore = HKHealthStore()
    healthStore.handleAuthorizationForExtensionWithCompletion {(success, error) -> Void in
        // Add anything you need here after authorization
    }
}
```
3. Set the `NSHealthShareUsageDescription` key in your Info.plist of the iOS app. 

