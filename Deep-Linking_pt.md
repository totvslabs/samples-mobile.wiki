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

deeplinking://clockin?data=%5B%7B"name"%3A"Maria%20Eduarda"%2C"data"%3A%7B"clockinCoordinates"%3A%7B"lat"%3A37.4220129%2C"long"%3A-122.084005%2C"formatted"%3A"37.4220129%2C-122.084005"%7D%2C"clockinDatetime"%3A"2019-02-28T13%3A18%3A35.389Z"%2C"clockinDatetimeStr"%3A"2019-02-28T10%3A18%3A35.389-03%3A00"%2C"clockinMode"%3A3%2C"clockinNSRNumber"%3A0%2C"deviceCode"%3A"f8b7d6adac165d04"%2C"employeePersonId"%3A"8989"%2C"clockinImage"%3A""%2C"locationCode"%3A""%2C"smsSentOnDateTime"%3A""%2C"supervisorPersonId"%3A"furtado.bruno%40totvs.com"%7D%7D%5D
```

Os objetos da lista possuem os seguintes parâmetros dentro de `data`:

| Parâmetro | Exemplo |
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
[[English|Deep-Linking]]
</p>