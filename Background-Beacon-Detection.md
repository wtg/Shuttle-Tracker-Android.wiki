Official documentation can be found here: https://altbeacon.github.io/android-beacon-library/documentation.html

## Permissions
In order for Android to support background beacon detection, the user must enable permissions for `ACCESS_FINE_LOCATION` and `ACCESS_BACKGROUND_LOCATION`. Users must select "Allow all the time" on the location tracking pop up. For Android 11+/SDK 30+, the user must manually enable "Allow all the time" in the app settings page. For Android 12 and higher (SDK 31+), `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT` permissions must also be enabled.