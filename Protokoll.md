### Allgemein

Der Chat verwendet ein binäres Protokoll, um die Daten so effizient wie möglich zu übertragen. Ein Paket besteht hierbei aus einer ID (int32), einer Länge (int32) und den binären Daten (byte[]). Zuerst wird die ID empfangen, anschließend die Länge der binären Daten. Die Länge beinhaltet somit **nicht** die vorangestellte ID, sondern gibt nur die Größe des Byte-Arrays an. 

```
----------------------------------------------------
| ID (int32) | Länge (int32) | Daten (byte[Länge]) |
----------------------------------------------------
```

Die ID des Paketes wird ausschließlich zur Identifikation benutzt. Sie wird verwendet um die ausführende Einheit für das Paket zu ermitteln.

### Parameter 

| Parameter | Typ | Beschreibung |
|:--------- |:---:|:-------------|
| `<user>` | String | Eindeutiger Name. |
| `<nick>` | String | Angezeigter Name. |
| `<password>` | String | Das Passwort |
| `<conversation>` | String | Eindeutiger Bezeichner für die Konversation. |
| `<conversation_name>` | String | Angezeigter Name. |
| `<image>` | `<int> <int> <int[]>` | Zuerst wird die Breite, dann die Höhe übertragen. Das Int-Array enthält die RGB Werte zeilenweise. |

*Parameter in [] sind optional und können weggelassen werden.*

### Bereiche 

| Bereich | Verwendung |
|:-------:|:-----------|
| [0, 100) | Server |
| [100, 150) | Nutzer - Client |
| [150, 200) | Nutzer - Server
| [200, 250) | Konversation - Client |
| [250, 300) | Konverstaion - Server |

### Client <-> Server

| ID | Parameter | Name |
|:--:|:---------:|:----:|
| 1 | `<timestamp>` | PING |
| 2 | `<timestamp>` | PONG |

### Client --> Server

| ID | Parameter | Name |
|:--:|:---------:|:----:|
| 100 | `<user> <nick> <password>` | AUTH |
| 101 | `<nick>` | RENAME |
| 102 | `<user>` | REQ_PROFILE |
|  |  |  |
| 200 |  | REQ_CONVERSATIONS |
| 201 | `<conversation>` | REQ_CONVERSATION_INFO |
| 202 | `<conversation> <messagecount>` | REQ_MESSAGES |
|  |  |  |
| 212 | `<conversation> <conversation_name> [<password>]` | CREATE |
| 213 | `<conversation> [<password>]` | JOIN |
| 214 | `<conversation>` | DELETE |
| 215 | `<conversation>` | PART |
| 216 | `<conversation> <user>` | INVITE |
|  |  |  |
| 220 | `<conversation> <text>` | ACTION |
| 221 | `<conversation> <image>` | IMAGE |
| 222 | `<conversation> <data>` | FILE |
| 223 | `<conversation> <text>` | MESSAGE |

### Client <-- Server

| ID | Parameter | Name |
|:--:|:---------:|:----:|
| 199 | `[<reason>]` | KICK |
| 151 | `<user> <nick>` | RENAME |
| 152 | `<user> <nick> <image>` | USER_PROFILE | 
|  |  |  |
| 262 | `<conversation> <conversation_name>` | CONVERSATION_PUBLISH |
| 263 | `<conversation> <user> <nick>` | CONVERSATION_JOIN |
| 265 | `<conversation> <user> <nick>` | CONVERSATION_PART |
|  |  |  |
| 270 | `<conversation> <user> <nick> <timestamp> <text>` | ACTION |
| 271 | `<conversation> <user> <nick> <timestamp> <image>` | IMAGE |
| 272 | `<conversation> <user> <nick> <timestamp> <data>` | FILE |
| 273 | `<conversation> <user> <nick> <timestamp> <text>`| MESSAGE |
| 274 | `<conversation> <timestamp> <text>` | NOTIFICATION |