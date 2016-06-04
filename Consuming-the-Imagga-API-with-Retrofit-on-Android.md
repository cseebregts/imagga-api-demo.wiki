## Overview

In this tutorial, we will step through consuming the [Imagga API](http://docs.imagga.com/#api-endpoints) on Android using [Retrofit](https://github.com/square/retrofit).

Retrofit is one of the most popular HTTP Client Library for Android and makes it easy to consume RESTful Web Services.

To serialize and deserialize JSON data in Retrofit, we will use the [Gson converter](https://github.com/square/retrofit/tree/master/retrofit-converters/gson).

All the code for this tutorial is on Github: https://github.com/cseebregts/imagga-api-demo/

## Setup

Add Internet permissions to your `AndroidManifest.xml` file:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    <uses-permission android:name="android.permission.INTERNET" />
</manifest>
```
Add the following to your `app/build.gradle` file:
```gradle
dependencies {
    compile 'com.squareup.retrofit2:retrofit:2.0.2'
    compile 'com.squareup.retrofit2:converter-gson:2.0.2' 
}
```

## Using Retrofit

To use Retrofit we need to create the following:
* POJO's of all JSON data retrieved from the server.
* An interface which defines the required Imagga API endpoints.
* An instance of Retrofit.

The [next post](https://github.com/cseebregts/imagga-api-demo/wiki/Consuming-the-tagging-endpoint) will explain how to consume the [tagging](http://docs.imagga.com/#tagging) endpoint by illustrating these concepts.
 