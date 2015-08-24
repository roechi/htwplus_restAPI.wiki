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

### Authorization Request
Vorraussetzung für eine Autorisierung durch den Autorisierungsserver ist, dass die Applikation (Client) welche sich autorisieren möchte, als Client registriert wurde. Dazu wird der unter `api/oauth2/clients` hinterlegte View verwendet. Die Applikation benötigt für eine Autorisierung die dort gespeicherte Client-Id, das Client-Secret und die Callback-URI, welche bei der Registrierung festgelegt wurde.

Der Authorization Request sollte so aussehen: `https://host:port/api/oauth2/authorize?client_id=fb8ac491-cac9-4cb4-bc4e-bf0445fc4b82&client_secret=a3eab676-d5f9-4f97-8da4-983282a5ee69&response_type=code&redirect_uri=https://die.hinterlegte/uri`

Optional können noch die parameter `state` und `scope` gegeben werden.

### Access Grant
Der Useragent wird dann zunächst zum Login und dann zu einer Consentpage umgeleitet, wo er sein Einverständnis zur Verwaltung seines Profiles durch die Applikation geben darf.

Anschließend wird der Useragent zur gegebenen `redirect_uri` weitergeleitet, an diese wird ein kurzlebiger Autorisierungs-Code im Parameter `code` angehängt.

