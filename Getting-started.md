# Get the SDK

Currently, the SDK's binaries are hosted on GitHub.

## Gradle

Add the SDK's GitHub Maven repository to your project:

```groovy
repositories {
    maven {
        url 'https://github.com/adiant/android-sdk-example/raw/master/releases'
    }
}
```

And add the SDK's **aar** to your project's dependencies

```groovy
dependencies {
    compile 'com.adiant.android.ads:ads:1.0.0@aar'
}
```

## Maven

Add the SDK's GitHub Maven repository to your project:

```xml
<repositories>
    <repository>
        <id>adiant-ads-repo</id>
        <url>https://github.com/adiant/android-sdk-example/raw/master/releases</url>
    </repository>
</repositories>
```

And add the SDK's **aar** to your project's dependencies

```xml
<dependencies>
    <dependency>
        <groupId>com.adiant.android.ads</groupId>
        <artifactId>ads</artifactId>
        <version>1.0.0</version>
        <type>aar</type>
    </dependency>
</dependencies>
```

# Integration

The easiest type of ad to integrate is [[Banner ads]].

The SDK also supports [[Interstitial ads]] and [[Native ads]].