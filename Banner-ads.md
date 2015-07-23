# Banner ads

Add an **AdView** element to your layout XML. Add the **adiant** namespace as well.

```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:adiant="http://schemas.android.com/apk/res-auto"
<!-- ... -->
    <com.adiant.android.ads.AdView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/adViewBannerAd"
        adiant:adunitid="7730-1157985988"
        adiant:adtype="BANNER_468_60" />
<!-- ... -->
```

Get a reference to the AdView element, give it your ad unit ID, and load an ad:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    // load banner ad
    final AdView adView = (AdView) findViewById(R.id.adViewBannerAd);
    adView.loadAd();

    // rest of your code ...
}
```