Hier entsteht die Dokumentation unseres allgemeinen API Designs in drei Phasen.

1. Identifikation wichtiger Aspekte/Problemfelder
1. Untersuchung von möglichen Umsetzungen
1. Festlegung unserer jeweiligen Umsetzung

## URLs und Aktionen
Wie benennen wir Ressourcen, welche HTTP Methoden nutzen wir und wie, wie gehen
wir mit Unterressource um, etc

**Welche Namen haben Ressourcen? Plural oder singular?**
Um das URL Format übersichtlich und einfach zu halten, sollte auf plural gesetzt
werden. Also `/posts` und `/posts/42` egal ob auf eine oder mehrere Instanzen
zugegriffen wird.

**Welche HTTP Methoden nutzen wir und wie?**

    GET /posts - Retrieves a list of posts
    GET /posts/42 - Retrieves a specific post
    POST /posts - Creates a new post
    PUT /posts/42 - Updates (replacing) post #42
    PATCH /posts/42 - Partially updates post #42
    DELETE /posts/42 - Deletes post #42

**Wie gehen wir mit Relationen bzw. Subressourcen um?**

    GET /posts/42/comments - Retrieves list of comments for post #42
    GET /posts/42/comments/7 - Retrieves comment #7 for post #42

Kommentare sind logisch gesehen Posts und haben eine normale Post ID. Das
einzige, was sie von normalen Posts unterscheidet sind vorhandene Parent IDs.
Darum ist die Verwendung des Schemas /posts/42/comments/7 nicht sinnvoll.

**Hypermedia**
Standardmäßig werden verknüpfte Ressourcen verlinkt, die per Parameter erweitert
werden können.

```
GET /users/0815

{
    "username": "Bob42",
    "email": "bob@whatever.com",
    "fullName": "Bob Müller_Meier",
    "groups": {
        "href": "http://htwplus.com/blog/api/users/42/groups"
        },
    ...
}
```

```
GET /users/0815?expand=groups

{
    "username": "Bob42",
    "email": "bob@whatever.com",
    "fullName": "Bob Müller_Meier",
    "groups": [
            { "groupname": "groupA", "id": 1, ..},
            { "groupname": "groupB", "id": 2, ..},
            ...
        ],
    ...
}
```

**Bisherige Implementierung**

Request:

        127.0.0.1:9000/api/posts?filter_owner=8&limit=3&fields=id,content,owner&offset=2
Response:

```
{
  "collection": {
    "version": "1.0",
    "href": "http://127.0.0.1:9000/api/posts?filter_owner=8&limit=8&fields=id,content,owner&offset=2",
    "links": [
      {
        "href": "http://127.0.0.1:9000/api/posts?filter_owner=8&limit=8&fields=id,content,owner&offset=2",
        "rel": "self"
      }
    ],
    "items": [
      {
        "href": "http://127.0.0.1:9000/api/posts/31",
        "data": [
          {
            "name": "content",
            "prompt": "Content",
            "value": "Request: GET /api/users?a=we&b=bb%20aa&a=lll&c[]=3&c[]=4\\\nError: @6mlnnnjlb: Execution exception in D:\\\\Programming\\\\Web\\\\htwplus_restAPI\\\\app\\\\util\\\\JsonCollectionUtil.java:147"
          },
          {
            "name": "id",
            "prompt": "Id",
            "value": 31
          },
          {
            "name": "owner_id",
            "prompt": "Owner_id",
            "value": 8
          }
        ],
        "links": [
          {
            "href": "http://127.0.0.1:9000/api/users/8",
            "rel": "owner"
          }
        ]
      },
      {
        "href": "http://127.0.0.1:9000/api/posts/32",
        "data": [
          {
            "name": "content",
            "prompt": "Content",
            "value": "Request: GET /api/users?a=we&b=bb%20aa&a=lll&c[]=3&c[]=4\\\nError: @6mlnoc9lc: Execution exception in D:\\\\Programming\\\\Web\\\\htwplus_restAPI\\\\app\\\\util\\\\JsonCollectionUtil.java:145"
          },
          {
            "name": "id",
            "prompt": "Id",
            "value": 32
          },
          {
            "name": "owner_id",
            "prompt": "Owner_id",
            "value": 8
          }
        ],
        "links": [
          {
            "href": "http://127.0.0.1:9000/api/users/8",
            "rel": "owner"
          }
        ]
      },
      {
        "href": "http://127.0.0.1:9000/api/posts/33",
        "data": [
          {
            "name": "content",
            "prompt": "Content",
            "value": "Request: GET /api/users?a=we&b=bb%20aa&a=lll&c[]=3&c[]=4\\\nError: @6mlnogn89: Execution exception in D:\\\\Programming\\\\Web\\\\htwplus_restAPI\\\\app\\\\util\\\\JsonCollectionUtil.java:147"
          },
          {
            "name": "id",
            "prompt": "Id",
            "value": 33
          },
          {
            "name": "owner_id",
            "prompt": "Owner_id",
            "value": 8
          }
        ],
        "links": [
          {
            "href": "http://127.0.0.1:9000/api/users/8",
            "rel": "owner"
          }
        ]
      },
    ],
    "queries": [
      {
        "href": "http://127.0.0.1:9000",
        "rel": "first",
        "data": [
          {
            "name": "filter_owner",
            "prompt": "Filter_owner",
            "value": "8"
          },
          {
            "name": "limit",
            "prompt": "Limit",
            "value": "8"
          },
          {
            "name": "fields",
            "prompt": "Fields",
            "value": "id,content,owner"
          }
        ]
      }
    ],
    "template": {
      "data": [
        {
          "name": "content",
          "prompt": "Content",
          "value": "The Content."
        },
        {
          "name": "id",
          "prompt": "Id",
          "value": "8"
        }
      ]
    },
    "error": {}
  }
}
´´´
    
    
### Repräsentationsformat

#### Collection+Json

Als mögliches Repräsentationsformat haben wir Collection+JSON untersucht. Dieses
Format bietet die Möglichkeit das Lesen, Schreiben und Abfragen von "Items" in
Collections zu standardisieren. D.h. das dieses Format einheitliche
Restriktionen vorschreibt, welche bei der Kommunikation zwischen Client und
Server einzuhalten sind. Nach ersten Recherchen haben wir jedoch festgestellt,
dass seitens des Play-Frameworks keine Klassen/Bibliotheken zur Arbeit mit
Collection+JSON existieren. Eine eigene Implementierung könnte möglicherweise zu
viel Zeit beanspruchen...

## Versionierung

Wir benutzen keine Versionierung, da HTW Plus bislang zu klein dafür ist und nur
wir die API benutzen werden. Außerdem bringt Versionierung weitere Probleme mit
sich... Auf die API wird über den Unterordner /api zugegriffen und nicht per
Subdomain, weil es mehr Aufwand wäre die Subdomains zu pflegen.

    plus.f4.htw-berlin.de/api/users/...

## filtern, sortieren, suchen & pagination

Um die URL kompakt und sauber zu halten wäre eine Möglichkeit, das Filtern und
CO über Parameter zu lösen.

#### filtern & co

    GET /users?sort=name&direction=asc
    GET /posts?since=YYYY-MM-DDTHH:MM:SSZ
    GET /users?semesters<=2
    GET /users?where=semesters gte 2
    
**bisher implementiert**

Alle Filter, Sortierungen & co lassen sich nur auf freigegebene Felder anwenden.
- Filtern nach feldern:
        GET /users?filter_first_name=Fritz
    Filtert nach Benutzern mit dem Vornamen "Fritz". Felder nach denen gefiltert
    werden soll, werden als GET-Pramaeter mit dem Prefix "filter_" angegeben.

- Filtern nach Feldern die selbst Resourcen sind:
        GET /posts?filter_owner=8
    Filtert nach Posts dessen Besitzer die ID 8 haben. Wenn nach Feldern
    gefiltert wird, die BaseModel implementieren, wird nach der ID gefiltert,
    sonst nach der String-Repräsentation.
    
- Mehrere Werte:
        GET /posts?filter_owner=8&filter_owner=9
    Filtert nach Posts deren Besitzer die ID 8 oder 9 ist.

- Mehrere Felder:
        GET /posts?filter_owner=8&filter_account=9
    Filtert nach Posts deren Besitzer die ID 8 haben und die auf das Profiel von
    dem Benutzer mit der ID 9 gemacht wurden.
    
- Mehrere Felder und Wete:
        GET /posts?filter_owner=8&filter_owner=9&account=10
    Filtert nach Posts deren Besitzer die ID 8 oder 9 haben und die auf das
    Profiel von dem Benuter mit der ID 10 gemacht wurden
    
- Sortierung:
        GET /posts?order_by=content
    Sortiert die Posts absteigend nach dem Inhalt.


- Felder selektierung
        GET /posts?fields=owner,content
    EWenn nicht alle Felder gefordert sind, kann man diese über den "fields"-
    parameter selektieren. Die Felder werden durch Komma getrennt angegeben.

#### pagination

    GET /posts?page=3&per_page=100
    GET /posts?offset=10&limit=10

possible `rel` values ([link header](http://www.w3.org/wiki/LinkHeader)): `next,
last, first, prev`

**bisher implementiert**

- Offset
        GET /posts?offset=3
    Überspringt die ersten 3 Posts

- Limit
        GET /posts?limit=5
    Es werden nur die ersten 5 Posts geliefert

- Offset & Limit
        GET /posts?offset=3&limit=5
    Es werden 3 Posts übersprungen und ab dort die nächsten 5 Posts geliefert

Von den Links wird bislang nur "self" und "first" angegeben

## Login / Authentifizierung

* Cookie
* Token
* Session
* basic access authentication (HTTP headers)
curl -u "username" plus.f4.htw-berlin.de/api/

## Fehlerbehandlung HTTP status codes

Statt nur 200 und 500 sollten wir mehr der über 70 verfügbaren status codes nutzen.

200 – OK – alles läuft  
201 – OK – neue Ressource erstellt  
204 – OK – Ressource erfolgreich gelöscht  

304 – Not Modified

400 – Bad Request  
401 – Unauthorized  
403 – Forbidden  
404 – Not found  
422 – Unprocessable Entity  

500 – Internal Server Error

**error payloads**

Man könnte die status codes per JSON ergänzen.

```
{
  "errors": [
   {
    "userMessage": "sorry, the requested resource does not exist",
    "internalMessage": "no post found in the database",
    "code": 34,
    "more info": "http://htwplus.com/blog/api/v1/errors/12345"
   }
  ]
}
```

## HTTP headers

content-type (JSON, XML, etc)  

X-Rate-Limit-Limit, X-Rate-Limit-Remaining, X-Rate-Limit-Reset (Zugriffsbegrenzung)  

Last-Modified (caching ...)  