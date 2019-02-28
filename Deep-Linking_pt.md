## Login com e-mail/senha (enviando dados ao Clock-In)

Para realizar a autenticação com e-mail e senha, é necessário enviar alguns dados ao Clock-In.

O formato de envio deve ser por meio de parâmetros de URL pois o Clock-In oferece suporte a apps iOS, Android e React Native. Esta é a melhor opção para atender aos 3 casos sem que sejam necessários ajustes pontuais ou condições específicas para determinado sistema/plataforma.

```text
clockin://login/oauth2
   ?tenant=linking
   &email=user%40mycompany.com
   &password=1a2B3%23
   &appScheme=linking
   &appName=My%20App
   &appIdentifier=ai.carol.linking
```

| Parâmetro | Descrição | Exemplo |
| - | - | - |
| `tenant` | O tenant/subdomínio da empresa. | `mycompany` |
| `email` | O e-mail do usuário/supervisor. | `user@mycompany.com` |
| `password` | A senha do usuário/supervisor. | `MyP455w0Rd` |
| `appScheme` | O scheme do aplicativo utilizado no botão de voltar. | `mycompany` |
| `appName` | O nome do aplicativo que será apresentado no botão voltar. | `My Company` |
| `appIdentifier` | O identificador do aplicativo, utilizado caso o usuário exclua e necessite re-instalar. | `com.mycompany.app` |


## Recebendo as batidas (obtendo dados do Clock-In)

Após o login via deep linking, as batidas serão armazenadas em um cache de sessão e no dispositivo (dois locais distintos). Quando o botão **Voltar ao Meu App** for tocado, o Clock-In enviará uma lista de batidas ao seu aplicativo (mesmo que haja apenas 1 único registro) e apagará esses registros do cache temporário de sessão (eles serão mantidas salvas no device).

Procurando atender a todas as plataformas, optamos por não utilizar o retorno com o **Result** por ser um comportamento específico do Android. Além disso, o React Native não oferece um componente para essas situações, fazendo com que seja necessário criar uma lógica única para o Android. Desta forma, seguimos a documentação do React Native e utilizamos a navegação entre links.

```text
deeplinking://clockin
   ?data=<array_of_clock-ins>

deeplinking://clockin
   ?data=%5B%7B%22clockinCoordinates%22%3A%22-25.4364663%2C-49.2360807%22%2C%22clockinDatetime%22%3A%222019-02-12T14%3A11%3A23.170Z%22%2C%22clockinDatetimeStr%22%3A%222019-02-12T12%3A11%3A23.170-02%3A00%22%2C%22clockinMode%22%3A3%2C%22clockinNSRNumber%22%3A0%2C%22deviceCode%22%3A%22d81f43e777a33d29%22%2C%22employeePersonId%22%3A%224444%22%2C%22clockinImage%22%3A%22%22%2C%22locationCode%22%3A%22%22%2C%22smsSentOnDateTime%22%3A%22%22%2C%22supervisorPersonId%22%3A%225541996556219%22%7D%2C%7B%22clockinCoordinates%22%3A%22-25.4364663%2C-49.2360807%22%2C%22clockinDatetime%22%3A%222019-02-12T14%3A11%3A40.188Z%22%2C%22clockinDatetimeStr%22%3A%222019-02-12T12%3A11%3A40.188-02%3A00%22%2C%22clockinMode%22%3A3%2C%22clockinNSRNumber%22%3A0%2C%22deviceCode%22%3A%22d81f43e777a33d29%22%2C%22employeePersonId%22%3A%224545%22%2C%22clockinImage%22%3A%22%22%2C%22locationCode%22%3A%22%22%2C%22smsSentOnDateTime%22%3A%22%22%2C%22supervisorPersonId%22%3A%225541996556219%22%7D%5D
```

Os objetos da lista possuem os seguintes parâmetros dentro de `data`:

| Parâmetro | Descrição | Exemplo |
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
[[English|Deep-Linking]]
</p>