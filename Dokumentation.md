# <a id="start"></a>Projektsteckbrief

**Projekttitel:** GameTracker

**Projektnutzen:**
<br>
GameTracker soll eine Webanwendung sein, in der Nutzer Videospiele entdecken und eine persönliche Liste unabhängig von bestehenden Verkaufsplattformen erstellen können. Damit erhalten die Nutzer eine zentrale, plattformunabhängige Übersicht ihrer Videospiele. Zusätzlich können sie in der Anwendung stöbern, um neue Spiele zu entdecken, und durch eigene Rezensionen anderen Nutzern eine Orientierungshilfe bieten.

**Zielgruppe:**
<br>
Menschen jeder Altersklasse, die gerne Videospiele spielen und den Überblick behalten möchten. Die Seite kann zum einen genutzt werden, um eine Sammlung nicht gespielter Spiele zu erstellen oder aber auch um eine Übersicht über die eigene Sammlung zu behalten. 

**Teammitglieder:**
- David Czekalla
- Mareike Chudaska 
- Zakaria Bettahar

**Funktionalitäten:**
| Bereich | Funktionalität |
| ------ | ------ | 
| Startseite/ Übersicht | Auflistung aller eingepflegter Spiele (mit Such- und Filterfunktionen) |
| Nutzerverwaltung | Registrierung, Login, Nutzerprofil verwalten, Übersicht der Spiele auf der Merkliste |
| Detailseite der Produkte | Details zum Spiel (Titel, Kurzbeschreibung, Genre, ...), Review von Nutzern zum Spiel |
| Content Management | Einpflegen von neuen Produkten, bearbeiten von existierenden Produkten (nur für Redakteure der Seite) |

**Verantwortungsbereiche:** 
| Verantwortlicher | Backend | Frontend | 
| ------ | ------ | ------ |
| David Czekalla | <ul><li>Such- und Filterfunktionalitäten</li><li>Rezensionen</li><ul> | <ul><li>Startseite</li></ul> |
| Zakaria Bettahar | <ul><li>Account</li><li>Admin</li></ul> | <ul><li>Registrierung</li><li>Login</li><li>Profil</li><li>Profil bearbeiten</li><ul> 
| Mareike Chudaska | <ul><li>Game</li></ul> | <ul><li>Detailseite</li><li>Spiel einpflegen/ bearbeiten</li></ul> |

[Nach Oben](#start)
***

## Funktionale Anforderungen
| Bezeichner | Name der Anforderung | Kurzbeschreibung | Priorität | Akteure/Rollen |
| ------ | ------ | ------ | ----- | ------ |
| A1 | Registrierung | Ein Besucher der Seite soll ein eigenes Nutzerkonto anlegen können | hoch | User | 
| A2 | Login | Ein registrierter Nutzer/Redakteur soll sich einloggen können | hoch | User/Admin | 
| A3 | Profil bearbeiten | Ein registrierter und eingeloggter Nutzer soll seine Nutzerdaten bearbeiten können | mittel | User/Admin | 
| A4 | Profil löschen | Ein registrierter und eingeloggter Nutzer soll sein Nutzerkonto löschen können | mittel | User/Admin | 
| A5 | Profilseite | Es soll eine Seite existieren, welche die Profilinformationen anzeigen kann. Diese soll die in Anforderungen A5.1 - A5.4 aufgelisteten Funktionen erfüllen | hoch | Webapp |
| A5.1 | Profilinformationen | Ein Nutzer soll seine Accountinformationen einsehen können (z.B. Benutzername und E-Mail Adresse) | hoch | User/Admin |
| A5.2 | Merkliste | Ein Nutzer soll seine Merkliste betrachten können | hoch | User/Admin |
| A5.3 | Spiel von Profil entfernen | Ein Nutzer soll in der Profilseite die Spiele von seiner Liste entfernen können | mittel | User/Admin | 
| A5.4 | Spiele auf der Merkliste genauer betrachten | Nutzer sollen durch Klicken auf ein Spiel in der Merkliste die Detailseite betrachten können | niedrig | User/Admin | 
| B1 | Spiel einpflegen | Es soll ein Formular existieren, mit dem ein Redakteur ein neues Spiel anlegen kann. | hoch | Admin |
| C1 | Übersicht  |Ein Nutzer soll eine Übersicht über alle vorhandenen Spiele erhalten. Diese befinden sich auf der Startseite/ Homeseite. Die Einträge enthalten nicht alle Informationen zu den Spielen, sondern bieten lediglich eine Übersicht. | hoch | User/Admin | 
| C2 | Detailseite erreichen | Ein Nutzer soll durch Klicken auf ein Spiel in der Startseite die Detailseite eines Spiels erreichen können | hoch | User/Admin |
| C3 | Suche | Ein Nutzer soll auf der Startseite die Spiele nach bestimmten Kriterien durchsuchen können (Titel, Entwickler) | mittel | User/Admin |
| C4 | Filter | Ein Nutzer soll auf der Startseite die Spiele nach bestimmten Kriterien filtern können (Plattform, Genre) | mittel | User/Admin | 
| D1 | Detailseite | Zu jedem Spiel soll eine Detailseite existieren, die den Nutzern eine Übersicht über ein bestimmtes Spiel geben soll. Zusätzlich enthält die Detailseite die Reviews von Nutzern zu dem Spiel. | hoch | User/Admin | 
| D2 | Spielinformationen | Nutzer können auf der Detailseite alle eingepflegten Informationen zu einem Spiel einsehen können | hoch | User/Admin |
| D3 | Spiel zu Merkzettel hinzufügen | Nutzer sollen auf der Detailseite direkt ein Spiel zu ihrer Merkliste hinzufügen können, wenn dieses noch nicht hinzugefügt wurde. | hoch | User/Admin |
| D4 | Spiel von Merkzettel entfernen | Nutzer sollen auf der Detailseite ein Spiel von der Merkliste entfernen können, wenn sich dieses darauf befindet | mittel | User/Admin |
| E1 | Review hinterlassen | Nutzer sollen auf der Detailseite eine Rezension zu einem Spiel hinterlassen können. Diese Rezension enthält eine kurze Überschrift, einen Rezensionstext und eine Bewertung von 1-10. Redakteure können keine Rezension hinterlassen. | mittel | User | 
| E2 | Review bearbeiten | Wenn ein User eine Rezension zu einem Spiel hinterlassen hat, soll dieser diese bearbeiten können | mittel | User | 
| E3 | Review löschen | Ein User soll seine Rezension zu einem Spiel löschen können | mittel | User |
| F1 | Spiel bearbeiten | Redakteure sollen auf der Detailseite einen Button klicken können, um so ein Spiel bearbeiten zu können. | mittel | Admin |
| F2 | Spiel löschen | Wenn ein Spiel bearbeitet wird soll es möglich sein, das Spiel stattdessen zu löschen. | mittel | Admin | 

Es wird ersichtlich, dass im Rahmen dieses Projekts hauptsächlich zwei Rollen existieren, die des Nutzers und die des Redakteurs. Nutzer und Redakteure können viele gleiche Funktionen ausführen, die hauptsächlichen Unterschiede sind, dass Redakteure für die Pflege der Spiele verantwortlich sind und diese einpflegen, bearbeiten und löschen können. Nutzer können dies nicht, jedoch können sie Rezensionen zu Spielen hinterlassen, diese bearbeiten oder löschen. 

[Nach Oben](#start)
***

## Fachmodell UML-Diagramm 

//TODO 

[Nach Oben](#start)
***
## Oberflächenkonzept

![Advanced Webengineering - Rahmen 1](https://github.com/user-attachments/assets/d86c0b58-17a9-4fb8-ad73-7bcebd029d06)

// TODO Bessere Auflösung

[Nach Oben](#start)