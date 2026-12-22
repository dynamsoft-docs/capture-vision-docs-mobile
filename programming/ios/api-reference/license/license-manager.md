---
layout: default-layout
title: DSLicenseManager - Dynamsoft Capture Vision iOS Edition API Reference
description: The class DSLicenseManager of Dynamsoft Capture Vision iOS provides a set of APIs to manage SDK licensing.
keywords: license manager, objective-c, swift
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
---

# DSLicenseManager

The `DSLicenseManager` class provides a set of APIs to manage SDK licensing.

## Definition

*Assembly:* DynamsoftCaptureVisionBundle.xcframework

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
@interface DSLicenseManager:NSObject
``` 
2. 
```swift
class LicenseManager : NSObject
```

## Methods

| Method | Description |
| ------ | ----------- |
| [`initLicense`](#initlicense) | Initializes the license for the application using a license key. |
| [`setDeviceFriendlyName`](#setdevicefriendlyname) | Assigns a distinctive name to the device, correlating it with its UUID. |
| [`getDeviceUUID`](#getdeviceuuid) |  Get the unique identifier of the device. |

### initLicense

Initializes the license for the application using a license key.

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
+ (void)initLicense:(NSString* )license verificationDelegate:(nullable id<DSLicenseVerificationListener> _Nullable)delegate;
```
2. 
```swift
class func initLicense(_ license: String, verificationDelegate delegate: LicenseVerificationListener?)
```

**Parameters**

`license`: The license key to be used for initialization.

`delegate`: An delegate object of `DSLicenseVerificationListener` to monitor the license activation status.

### setDeviceFriendlyName

Assigns a distinctive name to the device, correlating it with its UUID.

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
+ (void)setDeviceFriendlyName:(NSString *)name;
```
2. 
```swift
class func setDeviceFriendlyName(_ name: String)
```

**Parameters**

`name`: A string representing the device which is easier to recognize than its UUID.

> [!NOTE]
> Starting with Dynamsoft Capture Vision Bundle v3.6.1000 and Dynamsoft Barcode Reader Bundle v11.6.1000, the maximum length of the name string is 64 characters; allowed characters are letters (a–z, A–Z), digits (0–9), hyphen (-), underscore (_), and period (.), and the string must start and end with a letter or digit.

### getDeviceUUID

Get the unique identifier of the device.

<div class="sample-code-prefix"></div>
>- Objective-C
>- Swift
>
>1. 
```objc
+ (nullable NSString *)getDeviceUUID;
```
2. 
```swift
class func getDeviceUUID() -> String?
```

**Return Value**

The unique identifier of the device.
