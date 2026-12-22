---
layout: default-layout
title: LicenseManager - Dynamsoft Capture Vision Android Edition API Reference
description: The class LicenseManager of Dynamsoft Capture Vision Android provides a set of APIs to manage SDK licensing.
keywords: license manager, Java, Kotlin
needGenerateH3Content: true
needAutoGenerateSidebar: true
noTitleIndex: true
---
 
# LicenseManager

The `LicenseManager` class provides a set of APIs to manage SDK licensing.

## Definition

*Namespace:* com.dynamsoft.license

*Assembly:* DynamsoftCaptureVisionBundle.aar

```java
class LicenseManager
```

## Methods

| Method | Description |
| ------ | ----------- |
| [`initLicense`](#initlicense) | Initializes the license for the application using a license key. |
| [`setDeviceFriendlyName`](#setdevicefriendlyname) | Assigns a distinctive name to the device, correlating it with its UUID. |
| [`getDeviceUUID`](#getdeviceuuid) | Returns the unique identifier of the device. |
| [`isInitLicenseFinished`](#isinitlicensefinished) | Returns whether the license initialization is finished. |

### initLicense

Initializes the license for the application using a license key.

```java
public static void initLicense(final String license, @Nullable final LicenseVerificationListener listener);
```

**Parameters**

`[in] license`: The license key to be used for initialization.

`[in] listener`: A listener object of `LicenseVerificationListener` to monitor the license activation status.

**Kotlin example**

```kotlin
LicenseManager.initLicense(key) { isSuccess, error ->
    if (!isSuccess) {
        error?.printStackTrace()
    }
}
```

**Deprecated overload**

The overload that takes an Android `Context` is deprecated. Use `initLicense(license, listener)` for new code and omit the `context` argument when migrating.

```java
@Deprecated
public static void initLicense(String license, Context context, LicenseVerificationListener listener);
```

### setDeviceFriendlyName

Assigns a distinctive name to the device, correlating it with its UUID.

```java
static void setDeviceFriendlyName(String name);
```

**Parameters**

`[in] name`: The name of the device.

> [!NOTE]
> Starting with Dynamsoft Capture Vision Bundle v3.6.1000 and Dynamsoft Barcode Reader Bundle v11.6.1000, the maximum length of the name string is 64 characters; allowed characters are letters (a–z, A–Z), digits (0–9), hyphen (-), underscore (_), and period (.), and the string must start and end with a letter or digit.

### getDeviceUUID

Returns the unique identifier of the device.

```java
static String getDeviceUUID(){}
```

**Return Value**

The unique identifier of the device.

### isInitLicenseFinished

Returns whether the license initialization is finished.

```java
static boolean isInitLicenseFinished();
```
