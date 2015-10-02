# OAuth2

## Ablauf des Protokolls

Ablauf nach [RFC6749](http://tools.ietf.org/html/rfc6749):

     +--------+                                  +---------------+
     |        |--(A)-- Authorization Request --->|   Resource    |
     |        |                                  |     Owner     |
     |        |<-(B)------ Access Grant ---------|               |
     |        |                                  +---------------+
     |        |
     |        |         Client Credentials &     +---------------+
     |        |--(C)------ Access Grant -------->| Authorization |
     | Client |                                  |     Server    |
     |        |<-(D)------ Access Token ---------|               |
     |        |      (w/ Optional Refresh Token) +---------------+
     |        |
     |        |                                  +---------------+
     |        |--(E)------ Access Token -------->|    Resource   |
     |        |                                  |     Server    |
     |        |<-(F)---- Protected Resource -----|               |
     +--------+                                  +---------------+

Die Schritte A bis D werden pro Applikation-Device-Tupel nur einmal durchlaufen, also nur dann wenn der User seine frisch installierte App zum ersten mal öffnet. 

Für alle Schritte ist eine Kommunikation über TLS kritisch. In der Entwicklung ist dazu aber nur das activator flag -Dhttps.port=9443 (oder irgendein anderer Port) zu setzen. 

Die Implementierung wurde mit dem "Get access Token"-Feature in Postman 2 getestet.

### Authorization Request (A)
Voraussetzung für eine Autorisierung durch den Autorisierungsserver ist, dass die Applikation (Client) welche sich autorisieren möchte, als Client registriert wurde. Dazu wird der unter `api/oauth2/clients` hinterlegte View verwendet. Die Applikation benötigt für eine Autorisierung die dort gespeicherte Client-Id, das Client-Secret und die Callback-URI, welche bei der Registrierung festgelegt wurde.

Der Authorization Request sollte so aussehen: `https://host:port/api/oauth2/authorize?client_id=fb8ac491-cac9-4cb4-bc4e-bf0445fc4b82&client_secret=a3eab676-d5f9-4f97-8da4-983282a5ee69&response_type=code&redirect_uri=https://die.hinterlegte/uri&state=1279179`

Optional können noch die Parameter `state` und `scope` gegeben werden.

### Access Grant Response (B)
Der Useragent wird dann zunächst zum Login und dann zu einer Consentpage umgeleitet, wo er sein Einverständnis zur Verwaltung seines Profiles durch die Applikation geben darf. Sollten beim einloggen die falschen Credentials eingegeben werden, wird der Client eine Bad-Request-Response erhalten. Wie damit umzugehen ist, liegt im ermessen des Client-Entwicklers.

Anschließend wird der Useragent zur gegebenen `redirect_uri` weitergeleitet, an diese wird ein kurzlebiger Autorisierungs-Code im Parameter `code` angehängt, diese URI sieht im Falle von Postman2 so aus:

`https://www.getpostman.com/oauth2/callback?code=49e729ca-5e20-47fd-aa42-1f4a7016b353&state=1279179`

### Access Token Request (C)

Nun formuliert der Client  einen Access-Token-Request:

`https://host:port/api/oauth2/token?client_id=fb8ac491-cac9-4cb4-bc4e-bf0445fc4b82&client_secret=a3eab676-d5f9-4f97-8da4-983282a5ee69&grant_type=authorization_code&code=49e729ca-5e20-47fd-aa42-1f4a7016b353`

Optional kann hier noch der `scope` angegeben werden.

### Access Token und Refresh Token Response (D)

Der Body der darauffolgenden Response ist nach `application/x-www-form-urlencoded; charset=utf-8` kodiert und enthält unter anderem Access Token und Refresh Token.

`access_token=298f7e87-16b5-4790-893b-a3fcc7039796&token_type=bearer&refresh_token=05af4e7a-986a-4df6-b496-c6bacc29b2e8&expires_in=-1`

_Note: In der aktuellen Konfiguration verfallen die Tokens nicht (expires_in=-1`)._

### API Requests mit Access Token (E)

Der Client kann nun Requests auf geschützte Ressourcen formulieren, dazu wird an die Resource-URI der Access Token angehängt:

`https://host:port/api/posts/13?access_token=7c4c477f-47a2-4249-ad26-1249be91bc52`

### Protected Resource (D)

Als Antwort erhält der Client die geschützte Ressource in Form einer Collection+JSON.

### Token Refreshen

In analoger weise zum __Access Token Request__ (C) kann man den Access Token erneuern. Dazu muss man in diesem Falle `client_id`, `client_secret`, `grant_type=refresh_token` und den `refresh_token` übergeben:

`https://host:port/api/oauth2/token?client_id=fb8ac491-cac9-4cb4-bc4e-bf0445fc4b82&client_secret=a3eab676-d5f9-4f97-8da4-983282a5ee69&grant_type=refresh_token&refresh_token=e57941-dbe124-6fe97a4-ffc16e8-5b5df9`

Die Gültigkeit des Token wird dann verlängert, als Antwort erhält man den Token wie beim Access Token Request als Antwort.



