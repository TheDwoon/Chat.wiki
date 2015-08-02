### Allgemein

Der Chat verwendet ein binäres Protokoll, um die Daten so effizient wie möglich zu übertragen. Ein Paket besteht hierbei aus einer ID (int32), einer Länge (int32) und den binären Daten (byte[]). Zuerst wird die ID empfangen, anschließend die Länge der binären Daten. Die Länge beinhaltet somit **nicht** die vorangestellte ID, sonder gibt nur die Größe des Byte-Arrays an. 

```
----------------------------------------------------
| ID (int32) | Länge (int32) | Daten (byte[Länge]) |
----------------------------------------------------
```

Die ID des Paketes wird ausschließlich zur Identifikation benutzt. Sie wird verwenden um die ausführende Einheit für das Paket zu ermitteln.

### Tokens
 * `<user>`:**String** Eindeutiger Name.
 * `<nick>`:**String** Angezeigter Name.
 * `<password>`:**String** Das Passwort für den *user*.
 * `<conversation>`:**String** Eindeutiger Bezeichner für die Konversation.
 * `<conversation_name>`:**String** Angezeigter Name.

### Client <-> Server

| ID | Arguments | Name |
|:--:|:---------:|:----:|
| 1 | `<timestamp>` | PING |
| 2 | `<timestamp>` | PONG |

### Client --> Server

| ID | Arguments | Name |
|:--:|:---------:|:----:|
| 10 | `<user> <nick> <password>` | AUTH |
| 11 | `<nick>` | RENAME |
| -- | `<conversation> <text>` | NOTIFICATION |
| -- | `<conversation> <image>` | IMAGE |
| -- | `<conversation> <data>` | FILE |
| -- | `<conversation> <text>` | MESSAGE |

### Client <-- Server

| ID | Arguments | Name |
|:--:|:---------:|:----:|
| -- | `<conversation> <conversation_name>` | CONVERSATION_JOIN |
| -- | `<conversation> <nick>` | CONVERSATION_PART |
| -- | `<conversation> <text>` | NOTIFICATION |
| -- | `<conversation> <nick> <image>` | IMAGE |
| -- | `<conversation> <nick> <data>` | FILE |
| -- | `<conversation> <nick> <text>`| MESSAGE |
