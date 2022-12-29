# **`𝙻𝚘𝚌𝚊𝚝𝚒𝚘𝚗 𝚃𝚛𝚊𝚌𝚔𝚒𝚗𝚐`** 🧭

| `**Contents**`|
| ------------- |
| [`Setup`](https://github.com/devrath/Distance-Tracker/blob/main/README.md#%F0%9D%9A%82%F0%9D%9A%8E%F0%9D%9A%9D-%F0%9D%9A%84%F0%9D%9A%99-) |
| [`About permissions used in the app for location tracking`](https://github.com/devrath/Distance-Tracker/blob/main/README.md#%F0%9D%99%B0%F0%9D%9A%8B%F0%9D%9A%98%F0%9D%9A%9E%F0%9D%9A%9D-%F0%9D%9A%99%F0%9D%9A%8E%F0%9D%9A%9B%F0%9D%9A%96%F0%9D%9A%92%F0%9D%9A%9C%F0%9D%9A%9C%F0%9D%9A%92%F0%9D%9A%98%F0%9D%9A%97%F0%9D%9A%9C-%F0%9D%9A%9E%F0%9D%9A%9C%F0%9D%9A%8E%F0%9D%9A%8D-%F0%9D%9A%8F%F0%9D%9A%98%F0%9D%9A%9B-%F0%9D%9A%9D%F0%9D%9A%91%F0%9D%9A%8E-%F0%9D%9A%8A%F0%9D%9A%99%F0%9D%9A%99-%F0%9D%9A%8F%F0%9D%9A%98%F0%9D%9A%9B-%F0%9D%9A%95%F0%9D%9A%98%F0%9D%9A%8C%F0%9D%9A%8A%F0%9D%9A%9D%F0%9D%9A%92%F0%9D%9A%98%F0%9D%9A%97-%F0%9D%9A%9D%F0%9D%9A%9B%F0%9D%9A%8A%F0%9D%9A%8C%F0%9D%9A%94%F0%9D%9A%92%F0%9D%9A%97%F0%9D%9A%90-) |
| [Getting current users location](https://github.com/devrath/Distance-Tracker/blob/main/README.md#%F0%9D%99%B6%F0%9D%9A%8E%F0%9D%9A%9D%F0%9D%9A%9D%F0%9D%9A%92%F0%9D%9A%97%F0%9D%9A%90-%F0%9D%9A%8C%F0%9D%9A%9E%F0%9D%9A%9B%F0%9D%9A%9B%F0%9D%9A%8E%F0%9D%9A%97%F0%9D%9A%9D-%F0%9D%9A%9E%F0%9D%9A%9C%F0%9D%9A%8E%F0%9D%9A%9B-%F0%9D%9A%95%F0%9D%9A%98%F0%9D%9A%8C%F0%9D%9A%8A%F0%9D%9A%9D%F0%9D%9A%92%F0%9D%9A%98%F0%9D%9A%97-) |
| [Locate the current user](https://github.com/devrath/Distance-Tracker/blob/main/README.md#%F0%9D%99%BB%F0%9D%9A%98%F0%9D%9A%8C%F0%9D%9A%8A%F0%9D%9A%9D%F0%9D%9A%8E-%F0%9D%9A%9D%F0%9D%9A%91%F0%9D%9A%8E-%F0%9D%9A%8C%F0%9D%9A%9E%F0%9D%9A%9B%F0%9D%9A%9B%F0%9D%9A%8E%F0%9D%9A%97%F0%9D%9A%9D-%F0%9D%9A%9E%F0%9D%9A%9C%F0%9D%9A%8E%F0%9D%9A%9B-) |
| [Service to track the users moment in background](https://github.com/devrath/Distance-Tracker/blob/main/README.md#%F0%9D%9A%82%F0%9D%9A%8E%F0%9D%9A%9B%F0%9D%9A%9F%F0%9D%9A%92%F0%9D%9A%8C%F0%9D%9A%8E-%F0%9D%9A%9D%F0%9D%9A%98-%F0%9D%9A%9D%F0%9D%9A%9B%F0%9D%9A%8A%F0%9D%9A%8C%F0%9D%9A%94-%F0%9D%9A%9E%F0%9D%9A%9C%F0%9D%9A%8E%F0%9D%9A%9B%F0%9D%9A%9C-%F0%9D%9A%96%F0%9D%9A%98%F0%9D%9A%96%F0%9D%9A%8E%F0%9D%9A%97%F0%9D%9A%9D-%F0%9D%9A%92%F0%9D%9A%97-%F0%9D%9A%8B%F0%9D%9A%8A%F0%9D%9A%8C%F0%9D%9A%94%F0%9D%9A%90%F0%9D%9A%9B%F0%9D%9A%98%F0%9D%9A%9E%F0%9D%9A%97%F0%9D%9A%8D-%EF%B8%8F) |



## `𝚂𝚎𝚝-𝚄𝚙` 👣

🔰 `Steps for creating a debug key for map-API`
```java
* Get the package name from your manifest
* Get the SHA-1 certificate fingerprint from your application(You can use GradleTasks -> android -> siginingReport)
* There is a useful link to generate the SHA-1 key(https://stackoverflow.com/a/68728675/1083093)
* Place the SHA Keys: https://console.cloud.google.com/google/maps-apis/credentials?project=distance-tracker-369716
* Enable google maps SDK for Android and get the key, Useful link(https://developers.google.com/maps/documentation/android/start#get-key)
* Then add a string resource(SECRET.xml) in project location SRC -> DEBUG -> RES -> VALUES -> SECRET.XML and the key
* <resources><string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">dddsdjbeioudhqweuhd8</string></resources>
```   

🔰 `Steps for creating a release key for map-API`
```java
* Generate a keystore file by entering the proper credentials
* Use the keystore file to generate the SHA-1 key 
* COMMAND➜ keytool -list -v -keystore /Users/devrath/keys/Keystore -alias AliasName
* Useful link:➜ How to get API key: https://developers.google.com/maps/documentation/android/start#get-key 
* Place the SHA Keys: https://console.cloud.google.com/google/maps-apis/credentials?project=distance-tracker-369716
* Then add a string resource(SECRET.xml) in project location SRC -> RELEASE -> RES -> VALUES -> SECRET.XML and the key
* <resources><string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">SHJJS8s8shhdsdssdss</string></resources>
```  

🔰 `Create firebase account`
```java
* Since the project uses firebase to register crashes we need to create a firebase account.
* Place the google-services.json in the project app level.
```  
## **`𝙰𝚋𝚘𝚞𝚝 𝚙𝚎𝚛𝚖𝚒𝚜𝚜𝚒𝚘𝚗𝚜 𝚞𝚜𝚎𝚍 𝚏𝚘𝚛 𝚝𝚑𝚎 𝚊𝚙𝚙 𝚏𝚘𝚛 𝚕𝚘𝚌𝚊𝚝𝚒𝚘𝚗 𝚝𝚛𝚊𝚌𝚔𝚒𝚗𝚐`** 🔑
▪️ In android sharing user location is very delicate so a series of permissions need to be provided from user </br>
▪️ There are two scenarios to handle when it comes to runtime permissions `ACCESS_FINE_LOCATION`, `ACCESS_BACKGROUND_LOCATION`</br>

```xml
<!--
DESCRIPTION: -> The permission ACCESS_FINE_LOCATION is needed to get the user's location from the device
RUNTIME-PERMISSION: -> Needed
-->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<!--
DESCRIPTION: -> The permission ACCESS_BACKGROUND_LOCATION is needed from android-10 and above in older version its by default provided
RUNTIME-PERMISSION: -> Needed
-->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
<!--
DESCRIPTION: -> The permission FOREGROUND_SERVICE is needed to display the foreground notification as a service
RUNTIME-PERMISSION: -> Not needed
-->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```

<div align="center">
  
`Runtime Permission` | `Background tracking permission` |
--- | --- |
<img src="https://github.com/devrath/Distance-Tracker/blob/main/Assets/ScreenGif/RuntimePermission.gif" width="160" height="330"/> | <img src="https://github.com/devrath/Distance-Tracker/blob/main/Assets/ScreenGif/BackgroundPermission.gif" width="160" height="330"/> |
  
</div>

## **`𝙶𝚎𝚝𝚝𝚒𝚗𝚐 𝚌𝚞𝚛𝚛𝚎𝚗𝚝 𝚞𝚜𝚎𝚛 𝚕𝚘𝚌𝚊𝚝𝚒𝚘𝚗`** 🌍
* We use [_**fused-location-provider**_](https://developers.google.com/location-context/fused-location-provider) to get the current location of the user 
* In earlier API's it was very complex to get user's current location. With the fused location provider encapsulates all the logic and provides the current location from the user 
* In our app we request the last known position of the user in certain intervals of time and get the specific `lat/lng` for that location.
* So, the entire journey we get a list of `lat/lng` and we draw a `polyline` for complete list creating a `path` 

## **`𝙻𝚘𝚌𝚊𝚝𝚎 𝚝𝚑𝚎 𝚌𝚞𝚛𝚛𝚎𝚗𝚝 𝚞𝚜𝚎𝚛`** 🌀
* Once the map is loaded, We can access the Location button on the map and by simulating a click action on the map, we and redirect the camera to the user location.

<div align="center">
  
`Locating user` |
--- |
<img src="https://github.com/devrath/Distance-Tracker/blob/main/Assets/ScreenGif/locating_user.gif" width="160" height="330"/> |
  
</div>

  
## **`𝚂𝚎𝚛𝚟𝚒𝚌𝚎 𝚝𝚘 𝚝𝚛𝚊𝚌𝚔 𝚞𝚜𝚎𝚛𝚜 𝚖𝚘𝚖𝚎𝚗𝚝 𝚒𝚗 𝚋𝚊𝚌𝚔𝚐𝚛𝚘𝚞𝚗𝚍`** ☂️
* When we require tracking the user journey we need to use the fused location service continously at certain intervals of time and get the `lat/lng` position of the user
* This tracking needs to happen continously regards of application is in foreground or background. In this scenario we need to use a foreground service to run the location mechanish continously which also require a notification to be shown on the app tray which displays distance travelled.
* When new location update is available, we need to add that location to the list of locations maintained as live data in the service.
* We observe the live data from the fragment and update the map `polyline` and `camera position` accordingly.