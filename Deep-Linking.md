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

deeplinking://clockin
   ?data=%5B%7B%22clockinCoordinates%22%3A%22-25.4364663%2C-49.2360807%22%2C%22clockinDatetime%22%3A%222019-02-12T14%3A11%3A23.170Z%22%2C%22clockinDatetimeStr%22%3A%222019-02-12T12%3A11%3A23.170-02%3A00%22%2C%22clockinMode%22%3A3%2C%22clockinNSRNumber%22%3A0%2C%22deviceCode%22%3A%22d81f43e777a33d29%22%2C%22employeePersonId%22%3A%224444%22%2C%22clockinImage%22%3A%22%22%2C%22locationCode%22%3A%22%22%2C%22smsSentOnDateTime%22%3A%22%22%2C%22supervisorPersonId%22%3A%225541996556219%22%7D%2C%7B%22clockinCoordinates%22%3A%22-25.4364663%2C-49.2360807%22%2C%22clockinDatetime%22%3A%222019-02-12T14%3A11%3A40.188Z%22%2C%22clockinDatetimeStr%22%3A%222019-02-12T12%3A11%3A40.188-02%3A00%22%2C%22clockinMode%22%3A3%2C%22clockinNSRNumber%22%3A0%2C%22deviceCode%22%3A%22d81f43e777a33d29%22%2C%22employeePersonId%22%3A%224545%22%2C%22clockinImage%22%3A%22%22%2C%22locationCode%22%3A%22%22%2C%22smsSentOnDateTime%22%3A%22%22%2C%22supervisorPersonId%22%3A%225541996556219%22%7D%5D
```

The objects in the list have the following parameters inside `data`:

| Parameter | Description | Example |
| - | - | - |
| `clockinCoordinates` | | `{ "lat": 10.0, "long": "10.0", "formatted": "10.0, 10.0" }` |
| `clockinDatetime` | | `2019-02-12T14:11:23.170Z` |
| `clockinDatetimeStr` | | `2019-02-12T12:11:23.170-02:00` |
| `clockinMode` | | `3` |
| `clockinNSRNumber` | | `0` |
| `deviceCode` | | `e92b15c954b35f18` |
| `employeePersonId` | | `11122233344` |
| `clockinImage` | | |
| `locationCode` | | |
| `smsSentOnDateTime` | | |
| `supervisorPersonId` | | `5511900001111` |

- - -

<p align="center">
[[Português|Deep-Linking_pt]]
</p>