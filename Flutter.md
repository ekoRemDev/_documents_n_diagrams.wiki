
## CLI tips
flutter build apk --split-per-abi

flutter run release

# Flutter web
flutter build web

flutter config --enable-web

flutter config --no-enable-web


# Connect devices via LAN
* connect device
* get ip address of devices

* -> adb
* -> adb tcpip 5555
* -> adb connect 192.168.0.100
* -> flutter devices
  * SM A510F • 192.168.0.100:5555 • android-arm • Android 7.0 (API 24)
  *  adb logcat -s Unity ActivityManager PackageManager dalvikvm DEBUG

### Clear All Shared Preferences
prefs.clear()





* Stateless Widget
* Stateful Widget
  * Dynamic
  * State might change during lifetime of the widget and the widget changes when user interacts
  * Widget State is stored in a State Object
  * Stateful Widget has its Own Lifecycle
    * initState() : calls this method once for each object is created
    * SetState() : it is called when developer wants to change the internal state of widget
* Inherited Widget
* Keys : 
  * Value Key
  * Object Key
  * Unique Key
  * Global Key
* Element : element is created by a widget. Elements are expensive to create. If it's possible, they should be reused.  Each element has its own Life-cycle
  * mount
  * Activate
  * Update
  * Deactivate
  * Unmounted

##Test in Flutter

* Unit Test
  * if function works as expected
   1. control flutter_test dependency under dev_dependencies
* Widget Test
  * Testing individual widget 
* Integration Test
  * Testing whole app. Using whole app as a user and control everything works as expected.


