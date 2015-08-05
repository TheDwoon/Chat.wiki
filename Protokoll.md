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

### Client <-> Server

| ID | Parameter | Name |
|:--:|:---------:|:----:|
| 1 | `<timestamp>` | PING |
| 2 | `<timestamp>` | PONG |

### Client --> Server

| ID | Parameter | Name |
|:--:|:---------:|:----:|
| 10 | `<user> <nick> <password>` | AUTH |
| 11 | `<nick>` | RENAME |
| -- |  | REQ_CONVERSATIONS |
| -- | `<conversation> [<password>]` | JOIN |
| -- | `<conversation> <conversation_name> [<password>]` | CREATE |
| -- | `<conversation>` | DELETE |
| -- | `<conversation> <user>` | INVITE |
| -- | `<conversation> <text>` | ACTION |
| -- | `<conversation> <image>` | IMAGE |
| -- | `<conversation> <data>` | FILE |
| -- | `<conversation> <text>` | MESSAGE |

### Client <-- Server

| ID | Parameter | Name |
|:--:|:---------:|:----:|
| -- | `[<reason>]` | KICK |
| -- | `<user> <nick>` | RENAME |
| -- | `<conversation> <conversation_name>` | CONVERSATION_PUBLISH |
| -- | `<conversation> <user> <nick>` | CONVERSATION_JOIN |
| -- | `<conversation> <user> <nick>` | CONVERSATION_PART |
| -- | `<conversation> <text>` | NOTIFICATION |
| -- | `<conversation> <user> <nick> <text>` | ACTION |
| -- | `<conversation> <user> <nick> <image>` | IMAGE |
| -- | `<conversation> <user> <nick> <data>` | FILE |
| -- | `<conversation> <user> <nick> <text>`| MESSAGE |