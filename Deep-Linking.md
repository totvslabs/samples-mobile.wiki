## Login with email/password (send data to Clock-In)

To perform authentication with email and password, you must send some data to Clock-In.

The format must be using URL parameters because Clock-In supports iOS, Android and React Native apps. This is the best option to meet the 3 cases without requiring specific adjustments for the systems/platforms.

```text
clockin://login/oauth2
   ?organization=mycompany
   &environment=headquarters
   &email=user%40mycompany.com
   &password=1a2B3%23
   &appScheme=mycompany
   &appName=My%20App
   &appIdentifier=com.mycompany.app
```

| Parameter | Description | Example |
| - | - | - |
| `organization` | The organization/subdomain of the company. | `mycompany` |
| `environment` | An environment of the organization. | `headquarters` |
| `email` | The e-mail of the user/supervisor. | `user@mycompany.com` |
| `password` | The password of the user/supervisor. | `1a2B3#` |
| `appScheme` | The app protocol to handle the deep linking events. | `mycompany` |
| `appName` | The name that is presented to the user on back button. | `My App` |
| `appIdentifier` | The app id used to open the store page if the user delete the app. | `com.mycompany.app` |


## Clock-In(s) (receiving data from Clock-In app)

After logging in via deep linking, the clock-ins will be stored in a session cache and on the device (two different locations). When the **Back to My App** button is touched, Clock-In will send a list of clock-ins to your application (even if there is only 1 record) and delete those temporary session cache records (they will be kept saved in the device).

Looking to serve all platforms, we chose not use the return with **Result** because it is specific behavior of Android. In addition, React Native does not offer a component for these situations, making it necessary to create a unique logic for Android. In this way, we follow the documentation of React Native and we use navigation between links.

```text
deeplinking://clockin
   ?data=<array_of_clock-ins>
```

The objects in the list have the following parameters inside `data`:

| Parameter | Example |
| - | - |
| `clockinCoordinates` | `"10.0, 10.0"` |
| `clockinCoordinatesAccuracy` | `"20"` |
| `clockinDatetime` | `"2019-02-12T14:11:23.170Z"` |
| `clockinDatetimeStr` | `"2019-02-12T12:11:23.170-02:00"` |
| `clockinMode` | `3` |
| `deviceCode` | `"e92b15c954b35f18"` |
| `deviceSyncHistoryCode` | `"12345678910"` |
| `employeePersonId` | `"11122233344"` |
| `isAutoDateAndTime` | `"true"` |
| `isSelfClockin` | `"true"` |
| `supervisorPersonId` | `"5511900001111"` |

- - -

<p align="center">
[[Português|Deep-Linking_pt]]
</p>