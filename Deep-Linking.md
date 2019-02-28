## Login with email/password (send data to Clock-In)

To perform authentication with email and password, you must send some data to Clock-In.

The format must be using URL parameters because Clock-In supports iOS, Android and React Native apps. This is the best option to meet the 3 cases without requiring specific adjustments for the systems/platforms.

```text
clockin://login/oauth2
   ?tenant=linking
   &email=user%40mycompany.com
   &password=1a2B3%23
   &appScheme=linking
   &appName=My%20App
   &appIdentifier=ai.carol.linking
```

| Parameter | Description | Example |
| - | - | - |
| `tenant` | The tenant/subdomain of the company. | `mycompany` |
| `email` | The e-mail of the user/supervisor. | `user@mycompany.com` |
| `password` | The password of the user/supervisor. | `MyP455w0Rd` |
| `appScheme` | The app protocol to handle the deep linking events. | `mycompany` |
| `appName` | The name that is presented to the user on back button. | `My Company` |
| `appIdentifier` | The app id used to open the store page if the user delete the app. | `com.mycompany.app` |


## Clock-In(s) (receiving data from Clock-In app)

After logging in via deep linking, the clock-ins will be stored in a session cache and on the device (two different locations). When the **Back to My App** button is touched, Clock-In will send a list of clock-ins to your application (even if there is only 1 record) and delete those temporary session cache records (they will be kept saved in the device).

Looking to serve all platforms, we chose not use the return with **Result** because it is specific behavior of Android. In addition, React Native does not offer a component for these situations, making it necessary to create a unique logic for Android. In this way, we follow the documentation of React Native and we use navigation between links.

```text
deeplinking://clockin
   ?data=<array_of_clock-ins>

deeplinking://clockin?data=%5B%7B"name"%3A"Maria%20Eduarda"%2C"data"%3A%7B"clockinCoordinates"%3A%7B"lat"%3A37.4220129%2C"long"%3A-122.084005%2C"formatted"%3A"37.4220129%2C-122.084005"%7D%2C"clockinDatetime"%3A"2019-02-28T13%3A18%3A35.389Z"%2C"clockinDatetimeStr"%3A"2019-02-28T10%3A18%3A35.389-03%3A00"%2C"clockinMode"%3A3%2C"clockinNSRNumber"%3A0%2C"deviceCode"%3A"f8b7d6adac165d04"%2C"employeePersonId"%3A"8989"%2C"clockinImage"%3A""%2C"locationCode"%3A""%2C"smsSentOnDateTime"%3A""%2C"supervisorPersonId"%3A"furtado.bruno%40totvs.com"%7D%7D%5D
```

The objects in the list have the following parameters inside `data`:

| Parameter | Example |
| - | - |
| `clockinCoordinates` | `{ "lat": 10.0, "long": "10.0", "formatted": "10.0, 10.0" }` |
| `clockinDatetime` | `"2019-02-12T14:11:23.170Z"` |
| `clockinDatetimeStr` | `"2019-02-12T12:11:23.170-02:00"` |
| `clockinMode` | `3` |
| `clockinNSRNumber` | `0` |
| `deviceCode` | `"e92b15c954b35f18"` |
| `employeePersonId` | `"11122233344"` |
| `clockinImage` | |
| `locationCode` | |
| `smsSentOnDateTime` | |
| `supervisorPersonId` | `"5511900001111"` |

- - -

<p align="center">
[[Português|Deep-Linking_pt]]
</p>