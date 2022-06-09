# Android SDK

## Table of Content

### Trackier Android SDK Integration

* [Add Trackier SDK to your app](#qs-add-trackier-sdk)
    * [Add the SDK using gradle](#qs-add-sdk-gradle)
    * [Add the latest version of Trackier SDK as a dependency](#qs-add-latest-version-sdk)
    * [Adding Android install referrer to your app](#qs-add-install-referre)
    * [Add required permissions](#qs-add-request-permissions)
    * [Getting Google Advertising ID](#qs-getting-gaid)
* [Implement and initialize the SDK](#qs-implement-trackier-sdk)
    * [Retrieve your dev key](#qs-retrieve-dev-key)
    * [Initialize the SDK](#qs-initialize-trackier-sdk)
    * [Associate User Info during initialization of sdk](#qs-assosoiate-user-info)
* [Defer Start Sdk](#qs-defer-start-sdk)
* [Disable Organic Tracking](#qs-disable-orgainic-tracking)
* [Track Events](#qs-track-event)
    * [Retrieve Event Id from dashboard](#qs-retrieve-event-id)
    * [Track Simple Event](#qs-track-simple-event)
    * [Track with Currency & Revenue Event](#qs-track-event-with-currencey)
    * [Add custom params with event](#qs-add-custom-parms-event)
* [Track Uninstall](#qs-track-uninstall)
* [Proguard Settings](#qs-progaurd-trackier-sdk)

## <a id="qs-add-trackier-sdk"></a>Integrate Trackier SDK to your app

### <a id="qs-add-sdk-gradle"></a>Add the SDK using Gradle
<p>Add the code below to Module level app build.gradle before dependencies</p>

```gradle
  repositories {
    mavenCentral() //Please add this code to your module level build.gradle
  }
```
Below are the for screenshot reference.

Screenshot[1]

<img width="1000" alt="Screenshot 2022-06-08 at 12 52 39 PM" src="https://user-images.githubusercontent.com/16884982/172559795-3aa499b7-71e6-4f6f-bf31-eba69c477276.png">


## <a id="qs-add-latest-version-sdk"></a>Add the latest version of Trackier SDK as a dependency

You can find the latest version [here](https://search.maven.org/artifact/com.trackier/android-sdk)

```gradle 
  implementation 'com.trackier:android-sdk:1.6.21' //Add this Trackier SDK dependency in the build.gradle
```
Also, please check the screenshot[2] in the below section for reference.

## <a id="qs-add-install-referre"></a>Adding Android install referrer to your app

Add the Android Install Referrer as a dependency. You can find the latest version [here](https://search.maven.org/artifact/com.trackier/android-sdk)

```gradle 
  dependencies {
    // make sure to use the latest SDK version:
    // https://mvnrepository.com/artifact/com.trackier/android-sdk   
  
    implementation 'com.trackier:android-sdk:1.6.21' //Add this Trackier SDK dependency in the build.gradle
    implementation 'com.android.installreferrer:installreferrer:2.2' //Add this install referrer dependency in the build.gradle
  }
```

Sync the project to retrieve the dependencies – see the following screenshot.

Screenshot[2]

<img width="1000" alt="Screenshot 2022-06-08 at 1 55 36 PM" src="https://user-images.githubusercontent.com/16884982/172569412-c37873d4-f582-429f-bfdc-db134602c905.png">


## <a id="qs-add-request-permissions"></a>Add required permissions

Trackier SDK need the following below permission in the manifest.xml. 

Please add the below permission in your app project manifest.xml. if they are not added.

```java 
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

  <!-- Optional : -->
  <uses-permission android:name="android.permission.READ_PHONE_STATE" />
```

Below are the Screenshot for the reference

Screenshot[3]

<img width="1000" alt="Screenshot 2022-06-08 at 2 47 52 PM" src="https://user-images.githubusercontent.com/16884982/172580625-ca43dd96-15bf-4240-a539-2b594463101a.png">


## <a id="qs-getting-gaid"></a> Getting Google Advertising ID

Trackier SDK need the advertising id from the application. 

For achieving this, you need to add some line of code in the build.gradle and also in Manifest.xml for read the Advertising id from the application which is mentioned below

- Add the google advertising id dependency in your app **build.gradle**

```gradle
dependencies {
  // This can be added where the SDK dependency has been added
  implementation 'com.google.android.gms:play-services-ads-identifier:18.0.1'
}
```
Below are the Screenshot for the reference

ScreenShot[4]

<img width="1000" alt="Screenshot 2022-06-08 at 3 39 19 PM" src="https://user-images.githubusercontent.com/16884982/172591377-241c4847-104e-4e11-b1a7-5d8cbb632056.png">


- Update your Android Manifest file by adding the following permission. This is required if your app is targeting devices with android version 12+

```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
```

- Add meta data inside the application tag (If not already added)
```xml
<meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" /> //Add this meta-data in the manifest.xml under Application tag.
```
Below are the screenshot of application tag in manifest.xml for the reference

Screenshot[5]

<img width="1000" alt="Screenshot 2022-06-08 at 4 16 40 PM" src="https://user-images.githubusercontent.com/16884982/172598171-2f16460b-9376-40ad-b13d-6be226754aa9.png">


## <a id="qs-implement-trackier-sdk"></a>Integrate and Initialize the Trackier SDK

### <a id="qs-retrieve-dev-key"></a>Retrieve your dev key

For initialising the Trackier SDk. First, We need to generate the Sdk key from the Trackier MMP panel.

Following below are the steps to retrieve the development key:-

-
-
-

After follow all steps, Your SDK key look like the below screenshot

Screenshot[6]

<img width="1000" alt="Screenshot 2021-08-03 at 3 13 00 PM" src="https://user-images.githubusercontent.com/34488320/127995061-b9cd8899-7236-441c-b594-3ce83aa54c0b.png">

### <a id="qs-initialize-trackier-sdk"></a>Integrate the Trackier SDK in the Native Application

<p>We recommend initializing the SDK inside the app’s global application class. This allows the SDK to
initialize in all scenarios, including deep linking.

For initializing the sdk in your app project. Add the initialize function code in the global application class. 

If your project app does not have application class in your project. Follow the below steps

- Create a new class that extends the `Application`
- Open the `AndroidManifest.xml` file of your project app and find the `<application>` elements
- Add the attribute `android:name` and set it to the name of your new application class.

In our Trackier example app, we use `Application` class named as `MainApplication`.

We configured the manifest file as like mentioned in below:-

```  
  <application
        android:name=".MainApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Exampleappjava">

        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />

        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

``` 

After following the above steps, you need to add the following code in the `onCreate()` method.


  #### Java

```java 

import com.trackier.sdk.TrackierSDK;
import com.trackier.sdk.TrackierSDKConfig;

public class MainApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        final String TR_DEV_KEY  = "XXXXXXX-XXXX-XXXX-80e3-5938fadff"; //Please pass your Development key here.

        /*While Initializing the Sdk, You need to pass the three parameter in the TrackierSDKConfig.
         * In First argument, you need to pass context of the application
         * In second argument, you need to pass the Trackier SDK api key
         * In third argument, you need to pass the environment which can be either "development", "production" or "testing". */
        TrackierSDKConfig sdkConfig = new TrackierSDKConfig(this, TR_DEV_KEY,"development");
        TrackierSDK.initialize(sdkConfig);
    }

}
  
```
Screenshot for the above initializing code:-

Screenshot[7]

<img width="1000" alt="Screenshot 2022-06-09 at 1 04 05 AM" src="https://user-images.githubusercontent.com/16884982/172702379-45d55946-bb5f-491d-a0c2-277000a3b7c4.png">

<p>
Important: it is crucial to use the correct dev key when initializing the SDK. Using the wrong dev key or an
incorrect dev key impact all traffic sent from the SDK and cause attribution and reporting issues.
</p>

  #### Kotlin

<p>We recommend initializing the SDK inside the app’s global application class. This allows the SDK to
initialize in all scenarios, including deep linking.

For initializing the sdk in your app project. Add the initialize function code in the global application class. 

If your project app does not have application class in your project. Follow the below steps

- Create a new class that extends the `Application`
- Open the `AndroidManifest.xml` file of your project app and find the `<application>` elements
- Add the attribute `android:name` and set it to the name of your new application class.

In our Trackier example app, we use `Application` class named as `MainApplication`.

We configured the manifest file as like mentioned in below:-

```  
  <application
        android:name=".MainApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Exampleappkotlin">

        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />

        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

``` 

After following the above steps, you need to add the following code in the `onCreate()` method.

```kotlin 

import android.app.Application
import com.trackier.sdk.TrackierSDK
import com.trackier.sdk.TrackierSDKConfig

class MainApplication : Application() {


    override fun onCreate() {
        super.onCreate()

        val TR_DEV_KEY: String = "xxxx-xx-4505-bc8b-xx" //Please pass your Development key here.

        /*While Initializing the Sdk, You need to pass the three parameter in the TrackierSDKConfig.
            * In First argument, you need to pass context of the application
            * In second argument, you need to pass the Trackier SDK api key
            * In third argument, you need to pass the environment which can be either "development", "production" or "testing". */
        val sdkConfig = TrackierSDKConfig(this, TR_DEV_KEY, "development")
        TrackierSDK.initialize(sdkConfig)
    }
}
 


```

<p>
Important: it is crucial to use the correct dev key when initializing the SDK. Using the wrong dev key or an
incorrect dev key impact all traffic sent from the SDK and cause attribution and reporting issues.
</p>



## <a id="qs-assosoiate-user-info"></a>Assosiate User Info during initialization of sdk

To assosiate Customer Id , Customer Email and Customer additional params during initializing sdk 

---
  #### Java
___
```java 
  TrackierSDK.setUserId("XXXXXXXX");
  TrackierSDK.setUserEmail("abc@gmail.com");
  TrackierSDK.initialize(sdkConfig);
```

---
  #### Kotlin
___
```kotlin 
  TrackierSDK.setUserId("XXXXXXXX")
  TrackierSDK.setUserEmail("abc@gmail.com")
  TrackierSDK.initialize(sdkConfig)
```

### Note 
For additional user details , make a mutable map and pass it in setUserAdditionalDetails function.


<!-- --- -->
  <!-- #### Java
___
```java 
val userAdditionalDetails: MutableMap<String,Any> = mutableMapOf()
userAdditionalDetails.put("userMobile",99XXXXXXXX)
TrackierSDK.setUserAdditionalDetails(userAdditionalDetails)	
``` -->
---
  #### Kotlin
___
```kotlin 
  val userAdditionalDetails: MutableMap<String,Any> = mutableMapOf()
  userAdditionalDetails.put("userMobile",99XXXXXXXX)
  TrackierSDK.setUserAdditionalDetails(userAdditionalDetails)	
```

* The first method is to associate  user Id in which .
* The second method  is to associate user email in which .


You can also associate additional details by making a mutable map where . and the pass reference in  TrackierSDK’s setUserAdditionalDetails method.

## <a id="qs-defer-start-sdk"></a>Defer SDK start
### To defer sdk start
---
  #### Java
___
```java 
  sdkConfig.setManualMode(true);
  TrackierSDK.setLocalRefTrack(true,"_");
  TrackierSDK.initialize(sdkConfig);
```

---
  #### Kotlin
___
```kotlin 
  sdkConfig.setManualMode(true)
  TrackierSDK.setLocalRefTrack(true,"_")
  TrackierSDK.initialize(sdkConfig)
```

* Set manual mode to true by passing true boolean value to setManualMode.
* The second method  is to associate user email in which .

Note:- Make sure to take EXTERNAL_STORAGE_READ permission before enabling this feature. For reference you can see [example directory](https://github.com/trackier/android_sdk/tree/master/TrackierSDK/example-app-kotlin)

Now you can explicitly fire Install whenever desired,

---
  #### Java
___
```java 
  TrackierSDK.fireInstall();
```

---
  #### Kotlin
___
```kotlin 
  TrackierSDK.fireInstall()
```
## <a id="qs-disable-orgainic-tracking"></a>Disable Organic Track 
#### To disable organic track pass true boolean to disableOrganicTracking method of sdk config 

---
  #### Java
___
```java 
   TrackierSDKConfig sdkConfig = TrackierSDKConfig(this, TR_DEV_KEY, "production");
   sdkConfig.disableOrganicTracking(true);
   TrackierSDK.initialize(sdkConfig);
```

---
  #### Kotlin
___
```kotlin 
   val sdkConfig = TrackierSDKConfig(this, TR_DEV_KEY, "production")
   sdkConfig.disableOrganicTracking(true)
   TrackierSDK.initialize(sdkConfig)
```

## <a id="qs-track-event"></a>Track Events

<a id="qs-retrieve-event-id"></a>Retrieve Event Id from dashboard
<br></br>
<img width="1725" alt="Screenshot 2021-08-03 at 3 25 55 PM" src="https://user-images.githubusercontent.com/34488320/127996772-5e760e26-addc-499b-a7c6-de3ef2d0288c.png">


### <a id="qs-track-simple-event"></a>Track Simple Event

---
  #### Java
___
```java 
  TrackierEvent event = new TrackierEvent(TrackierEvent.LEVEL_ACHIEVED);
  event.param1 = "Level 10";
  TrackierSDK.trackEvent(event);
```

---
  #### Kotlin
___
```kotlin 
  val event = TrackierEvent(TrackierEvent.LEVEL_ACHIEVED)
  event.param1 = "Level 10"
  TrackierSDK.trackEvent(event)
```

* Argument in Trackier event class is event Id which you want to call event for.
* You can associate inbuilt params with the event , in-built param list are below:-  orderId, revenue, currency, param1, param2, param3 ,param4, param5, param6, param7, param8, param9, param10

### <a id="qs-track-event-with-currencey"></a>Track with Currency & Revenue Event
---
  #### Java
___
```java 
  TrackierEvent event = new TrackierEvent(TrackierEvent.PURCHASE);
  event.param1 = "Praram Name";
  event.revenue = 2.5;
  event.currency = "USD";
  TrackierSDK.trackEvent(event);

```

---
  #### Kotlin
___
```kotlin 
  val event = TrackierEvent(TrackierEvent.PURCHASE)
  event.param1 = "Praram Name"
  event.revenue = 2.5
  event.currency = "USD"
  TrackierSDK.trackEvent(event)
```

### <a id="qs-add-custom-parms-event"></a>Add custom params with event


---
  #### Kotlin
___
```kotlin 
  val eventCustomParams: MutableMap<String,Any> = mutableMapOf()
  eventCustomParams.put("customParam1",XXXXX)
  eventCustomParams.put("customParam2",XXXXX)
  event.ev = eventCustomParams  
  TrackierSDK.trackEvent(event)
```

* First create a mutable map
* Pass its reference to event.ev param of event
* Pass event reference to trackEvent method of TrackerSDK


## <a id="qs-track-uninstall"></a>Track Uninstall 

--- 
  #### Java 
---
```java 
  private FirebaseAnalytics mFirebaseAnalytics; 
  FirebaseAnalytics mFirebaseAnalytics = FirebaseAnalytics.getInstance(this); 
  mFirebaseAnalytics.setUserProperty("ct_objectId", Objects.requireNonNull(TrackierSDK.getTrackierId())); 
``` 
 
* Add the above code to your app to set up a common identifier. 
* Set the `app_remove` event as a conversion event in Firebase. 
* Use the Firebase cloud function to send uninstall information to Trackier MMP. 
* You can find the support article [here](https://help.trackier.com/support/solutions/articles/31000162841-android-uninstall-tracking). 


## <a id="qs-progaurd-trackier-sdk"></a>Proguard Settings 

If your app is using proguard then add these lines to the proguard config file 

``` 
  -keep class com.trackier.sdk.** { *; }
  -keep class com.google.android.gms.common.ConnectionResult {
      int SUCCESS;
  }
  -keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {
      com.google.android.gms.ads.identifier.AdvertisingIdClient$Info getAdvertisingIdInfo(android.content.Context);
  }
  -keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {
      java.lang.String getId();
      boolean isLimitAdTrackingEnabled();
  }
  -keep public class com.android.installreferrer.** { *; }
```


