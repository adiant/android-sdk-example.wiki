This page describes how to display Adblade's ads using another SDK. If you wish to use Adblade's SDK to render Adblade's ads, then please read our [[Getting started]] guide.

## MoPub

### Add the Adblade SDK to your build

See our [[Getting started]] guide for instructions on including the Adblade SDK in your build.

### Add Adblade's custom event files to your code

If you wish to integrate **Banner** or **Interstitial** ads, create a **com.mopub.mobileads** package in your project. Then, copy to this package [AdbladeBanner.java](https://github.com/adiant/mopub-android-sdk/blob/master/extras/src/com/mopub/mobileads/AdbladeBanner.java) for banner ads or [AdbladeBanner.java](https://github.com/adiant/mopub-android-sdk/blob/master/extras/src/com/mopub/mobileads/AdbladeBanner.java) for banner ads or [AdbladeInterstitial.java](https://github.com/adiant/mopub-android-sdk/blob/master/extras/src/com/mopub/mobileads/AdbladeInterstitial.java) for interstitial ads.

If you wish to integrate **Native** ads, create a **com.mopub.nativeads** package in your project. Then, copy to this package [AdbladeNative.java](https://github.com/adiant/mopub-android-sdk/blob/master/extras/src/com/mopub/nativeads/AdbladeNative.java).

You can integrate all three types of ads, a combination of them, or a single ad type.

### Enable custom events on the MoPub web interface

On the MoPub web interface, create a network with the "Custom Native Network" type. Copy the value from the table below into the "Custom Event Class" field for the type of Adblade ads you want to display.

Ad Type      | Custom Event Class
------------ | ------------------
Banner       | com.mopub.mobileads.AdbladeBanner
Interstitial | com.mopub.mobileads.AdbladeInterstitial
Native       | com.mopub.nativeads.AdbladeNative

Additionally, you must specify your container's ID in the "Custom Event Class Data" field. The contents of the field must be valid JSON. For example, if your container's ID is `12345-0001112220`, then you would enter this into the field:

```json
{"container_id": "12345-0001112220"}
```