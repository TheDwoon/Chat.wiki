### Tokens
 * `<user>`:**String** Eindeutiger Name.
 * `<nick>`:**String** Angezeigter Name.
 * `<password>`:**String** Das Passwort für den *user*.
 * `<conversation>`:**String** Eindeutiger Bezeichner für die Konversation.


### Client -> Server

| ID | Arguments | Name |
| :-: |:--------:|:-----:|
| 1 | `<user> <nick> <password>` | AUTH |
| 2 | `<nick>` | RENAME | 
| 10 | `<conversation> <image>` | IMAGE |
| 11 | `<conversation> <data>` | FILE |
| 12 | `<conversation> <text>` | MESSAGE |


### Server -> Client

| ID | Arguments | Name |
| :-: |:--------:|:-----:|
| 13 | `<conversation> <text>` | NOTIFICATION |
| 20 | `<conversation> <nick> <image>` | IMAGE |
| 21 | `<conversation> <nick> <data>` | FILE |
| 22 | `<conversation> <nick> <text>`| MESSAGE |

