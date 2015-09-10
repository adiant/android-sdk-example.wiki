This page describes how to display Adblade's ads using another SDK. If you wish to use Adblade's SDK to render Adblade's ads, then please read our [[Getting started]] guide.

## MoPub

### Add the Adblade SDK to your build

See our [[Getting started]] guide for instructions on including the Adblade SDK in your build.

### Add Adblade's custom event files to your code

If you wish to integrate **Banner** or **Interstitial** ads, create a **com.mopub.mobileads** package in your project. Then, copy to this package [AdbladeBanner.java](https://github.com/adiant/mopub-android-sdk/blob/master/extras/src/com/mopub/mobileads/AdbladeBanner.java) for banner ads or [AdbladeBanner.java](https://github.com/adiant/mopub-android-sdk/blob/master/extras/src/com/mopub/mobileads/AdbladeBanner.java) for banner ads or [AdbladeInterstitial.java](https://github.com/adiant/mopub-android-sdk/blob/master/extras/src/com/mopub/mobileads/AdbladeInterstitial.java) for interstitial ads.

If you wish to integrate **Native** ads, create a **com.mopub.nativeads** package in your project. Then, copy to this package [AdbladeNative.java](https://github.com/adiant/mopub-android-sdk/blob/master/extras/src/com/mopub/nativeads/AdbladeNative.java).

You can integrate all three types of ads, a combination of them, or a single ad type.