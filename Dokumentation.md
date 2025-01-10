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
| Nutzerverwaltung | Registrierung, Login, Nutzerprofil verwalten, Übersicht + Unlisting der Spiele auf der Merkliste |
| Detailseite der Produkte | Details zum Spiel (Titel, Kurzbeschreibung, Genre, ...), Hinzufügen zur Merkliste, Review von Nutzern zum Spiel |
| Content Management | Einpflegen von neuen Produkten, bearbeiten von existierenden Produkten (nur für Redakteure der Seite) |

**Verantwortungsbereiche:** 
| Verantwortlicher | Backend | Frontend | 
| ------ | ------ | ------ |
| David Czekalla | <ul><li>Such- und Filterfunktionalitäten</li><li>Review</li><ul> | <ul><li>Startseite</li></ul> |
| Zakaria Bettahar | <ul><li>Account</li></ul> | <ul><li>Registrierung</li><li>Login</li><li>Profil</li><li>Profil bearbeiten</li><ul> 
| Mareike Chudaska | <ul><li>Game</li></ul> | <ul><li>Detailseite</li><li>Spiel einpflegen/ bearbeiten</li></ul> |

[Nach oben](#start)
***

## Funktionale Anforderungen 
| Bezeichner | Name der Anforderung | Kurzbeschreibung | Priorität | Akteure/Rollen |
| ------ | ------ | ------ | ----- | ------ |
| A1 | Registrierung | Ein Besucher der Seite soll ein eigenes Nutzerkonto anlegen können | hoch | Nutzer | 
| A2 | Login | Ein registrierter Anwender soll sich einloggen können | hoch | Nutzer/Redakteur |
| A3 | Logout | Ein eingeloggter Anwender soll sich ausloggen können | hoch | Nutzer/Redakteur | 
| A4 | Profil bearbeiten | Ein Anwender soll seine Nutzerdaten bearbeiten können | mittel | Nutzer/Redakteur | 
| A5 | Profil löschen | Ein Anwender soll sein Nutzerkonto löschen können | mittel | Nutzer/Redakteur | 
| A6 | Profilseite | Ein Anwender sollte seine Profilinformationen in einer Seite anzeigen können. Diese soll die in Anforderungen A5.1 - A5.4 aufgelisteten Funktionen erfüllen | hoch | Nutzer/Redakteur |
| A6.1 | Profilinformationen | Ein Anwender soll seine Accountinformationen einsehen können (z.B. Benutzername und E-Mail Adresse) | hoch | Nutzer/Redakteur |
| A6.2 | Merkliste | Ein Anwender soll seine Merkliste betrachten können | hoch | Nutzer/Redakteur |
| A6.3 | Spiel von Profil entfernen | Ein Anwender soll in der Profilseite die Spiele von seiner Liste entfernen können | mittel | Nutzer/Redakteur | 
| A6.4 | Spiele auf der Merkliste genauer betrachten | Anwender sollen durch Klicken auf ein Spiel in der Merkliste die Detailseite betrachten können | niedrig | Nutzer/Redakteur | 
| B1 | Spiel einpflegen | Es soll ein Formular existieren, mit dem ein Redakteur ein neues Spiel anlegen kann. | hoch | Redakteur |
| B2 | Spiel bearbeiten | Redakteure sollen auf der Detailseite einen Button klicken können, um so ein Spiel bearbeiten zu können. | mittel | Redakteur |
| B3 | Spiel löschen | Wenn ein Spiel bearbeitet wird soll es möglich sein, das Spiel stattdessen zu löschen. | mittel | Redakteur | 
| C1 | Übersicht  | Ein Anwender soll eine Übersicht über alle vorhandenen Spiele erhalten. Diese befinden sich auf der Startseite/ Homeseite. Die Einträge enthalten nicht alle Informationen zu den Spielen, sondern bieten lediglich eine Übersicht. | hoch | Nutzer/Redakteur | 
| C2 | Detailseite erreichen | Ein Anwender soll durch Klicken auf ein Spiel in der Startseite die Detailseite eines Spiels erreichen können | hoch | Nutzer/Redakteur |
| C3 | Suche | Ein Anwender soll auf der Startseite die Spiele nach bestimmten Kriterien durchsuchen können (Titel, Entwickler) | mittel | Nutzer/Redakteur |
| C4 | Filter | Ein Anwender soll auf der Startseite die Spiele nach bestimmten Kriterien filtern können (Plattform, Genre) | mittel | Nutzer/Redakteur | 
| D1 | Detailseite | Zu jedem Spiel soll eine Detailseite existieren, die den Anwender eine Übersicht über ein bestimmtes Spiel geben soll. Zusätzlich enthält die Detailseite die Reviews von Nutzern zu dem Spiel. | hoch | Nutzer/Redakteur | 
| D2 | Spielinformationen | Anwender können auf der Detailseite alle eingepflegten Informationen zu einem Spiel einsehen können | hoch | Nutzer/Redakteur |
| D3 | Spiel zu Merkzettel hinzufügen | Nutzer sollen auf der Detailseite direkt ein Spiel zu ihrer Merkliste hinzufügen können, wenn dieses noch nicht hinzugefügt wurde. | hoch | Nutzer/Redakteur |
| D4 | Spiel von Merkzettel entfernen | Anwender sollen von der Detailseite aus ein Spiel von der Merkliste entfernen können, wenn sich dieses darauf befindet | mittel | Nutzer/Redakteur |
| E1 | Review hinterlassen | Nutzer sollen auf der Detailseite eine Rezension zu einem Spiel hinterlassen können. Diese Rezension enthält eine kurze Überschrift, einen Rezensionstext und eine Bewertung von 1-10. Redakteure können keine Rezension hinterlassen. | hoch | Nutzer | 
| E2 | Review bearbeiten | Wenn ein Nutzer eine Rezension zu einem Spiel hinterlassen hat, soll dieser diese bearbeiten können | mittel | Nutzer | 
| E3 | Review löschen | Ein Nutzer soll seine Rezension zu einem Spiel löschen können | mittel | Nutzer |
| F3 | Redakteurrechte zuweisen | Ein Admin soll über eine Schnittstelle den Redakteur-Status eines Accounts ändern können | hoch | Admin |

Es wird ersichtlich, dass im Rahmen dieses Projekts hauptsächlich zwei Rollen existieren, die des Nutzers und die des Redakteurs. Nutzer und Redakteure können viele gleiche Funktionen ausführen, die hauptsächlichen Unterschiede sind, dass Redakteure für die Pflege der Spiele verantwortlich sind und diese einpflegen, bearbeiten und löschen können. Nutzer können dies nicht, jedoch können sie Rezensionen zu Spielen hinterlassen, diese bearbeiten oder löschen. Eine Oberfläche für einen Admin existiert nicht direkt, jedoch existiert ein REST-und GraphQL-Endpunkt, mit dem ein Admin den Redakteur-Status eines Users setzen kann.

[Nach oben](#start)
***

## Fachmodell UML-Diagramm 
![Game-Tracker Fachmodell](https://github.com/user-attachments/assets/6d7c7e05-66d2-411f-8ff2-8284f2b7f496)

Die hauptsächlichen Entities der Anwendung sind **Account**, **Game** und **Review**. Ein **Account** kann mehrere **Games** abspeichern. Ein **Game** wiederum kann von mehreren **Accounts** abgespeichert werden. FÜr ein **Game** können mehrere **Reviews** geschrieben werden, die jeweils von einem **Account** erzeugt werden. **Account** und **Games** können unabhängig voneinander existieren, eine **Review** dagegen wird gelöscht, sobald der zugehörige **Account** oder das **Game** gelöscht wird. Die Beziehnungen sind unidirektional aufgebaut. So kennt ein **Game** seine **Reviews**, die **Reviews** deren **Account** und die **Accounts** ihre gespeicherten **Games**. Die Rolle eines **Accounts** als _Redakteur_ wird über ein boolean flag `publisher` gesetzt.

[Nach oben](#start)
***
## Oberflächenkonzept

![Gametracker-Views](https://github.com/user-attachments/assets/b003bee7-3f4c-46f2-86ca-f3b8ceac086e)

Die Funktionalitäten der Anwendung kann von eingeloggten Benutzern beansprucht werden. Nur die Seiten für Login und Registrierung sind ohne Login verfügbar. Ist ein Account ein Redakteur, ändert sich die Ansichten etwas: Neben einem "Neues Spiel anlegen" Button im Header erhält ein Redakteur einen "Bearbeiten" Button in der Detailseite für ein Spiel, die auf ein Formular zur Bearbeitung navigiert. Die Kommentar-Funktion ist für Redakteure deaktiviert. in der Profilübersicht existiert zudem ein Hinweis auf den Redakteur-Status eines Accounts.

[Nach oben](#start)