Welcome to the AWSense wiki!

[[AWSense|internal-ref]]

[[AWSense Connect|internal-ref]]

# AWSense Usage: A sensing library for the Apple Watch

AWSense is a library, which makes it easier to access sensors from the Apple Watch within a watch app. If you want to access the sensing data on the phone companion app, have a look at AWSense Connect.

## Setup

### Setup for Heart Rate Recordings

To get started with the heart rate recording, you have to take some steps:

#### Health Kit Capability

1. You have to enable the HealthKit capability for your iOS app and WatchKitApp Extension.
2. You have to add 'healthkit' to your Info.plist under 'Required device capabilities' for your iOS app and WatchKitApp Extension. 

#### Request HealthKit Access

1. Add the following snippet to your AppDelegate of the iOS app (Don't forget to import HealthKit in the AppDelegate). This allows to handle the request for HealthKit access:

   ``` Swift
   func applicationShouldRequestHealthAuthorization(application: UIApplication) {
       let healthStore = HKHealthStore()
       healthStore.handleAuthorizationForExtension {(success, error) -> Void in
           // Add anything you need here after authorization
       }
   }
   ```
2. Now actually perform the request for access with the following Snippet at a suitable point in your iOS app (maybe a request button somewhere):

   ``` Swift
   var healthStore = HKHealthStore()
        
   let dataTypes = Set(arrayLiteral: HKQuantityType.quantityType(forIdentifier: HKQuantityTypeIdentifier.heartRate)!) 
   healthStore.requestAuthorization(toShare: nil, read: dataTypes) {
    success, error in
       // handle the result of the authorization
   }
   ```
3. Set the `NSHealthShareUsageDescription` key in your Info.plist of the iOS app. 

