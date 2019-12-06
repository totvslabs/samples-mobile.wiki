## Login com e-mail/senha (enviando dados ao Clock-In)

Para realizar a autenticação com e-mail e senha, é necessário enviar alguns dados ao Clock-In.

O formato de envio deve ser por meio de parâmetros de URL pois o Clock-In oferece suporte a apps iOS, Android e React Native. Esta é a melhor opção para atender aos 3 casos sem que sejam necessários ajustes pontuais ou condições específicas para determinado sistema/plataforma.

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

| Parâmetro | Descrição | Exemplo |
| - | - | - |
| `organization` | A organização/subdomínio da sua empresa. | `mycompany` |
| `environment` | Um ambiente da organização. | `headquarters` |
| `email` | O e-mail do usuário/supervisor. | `user@mycompany.com` |
| `password` | A senha do usuário/supervisor. | `1a2B3#` |
| `appScheme` | O scheme do aplicativo utilizado no botão de voltar. | `mycompany` |
| `appName` | O nome do aplicativo que será apresentado no botão voltar. | `My App` |
| `appIdentifier` | O identificador do aplicativo, utilizado caso o usuário exclua e necessite re-instalar. | `com.mycompany.app` |


## Recebendo as batidas (obtendo dados do Clock-In)

Após o login via deep linking, as batidas serão armazenadas em um cache de sessão e no dispositivo (dois locais distintos). Quando o botão **Voltar ao Meu App** for tocado, o Clock-In enviará uma lista de batidas ao seu aplicativo (mesmo que haja apenas 1 único registro) e apagará esses registros do cache temporário de sessão (eles serão mantidas salvas no device).

Procurando atender a todas as plataformas, optamos por não utilizar o retorno com o **Result** por ser um comportamento específico do Android. Além disso, o React Native não oferece um componente para essas situações, fazendo com que seja necessário criar uma lógica única para o Android. Desta forma, seguimos a documentação do React Native e utilizamos a navegação entre links.

```text
deeplinking://clockin
   ?data=<array_of_clock-ins>
```

Os objetos da lista possuem os seguintes parâmetros dentro de `data`:

| Parâmetro | Exemplo |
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
[[English|Deep-Linking]]
</p>