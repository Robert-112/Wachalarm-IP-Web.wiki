Die Rückmeldefunktion des Wachalarm IP-Web bietet eine einfache Möglichkeit für Einsatzkräfte, um vor eintreffen im Gerätehaus die Teilnahme am Einsatz anzukündigen.


# Listenverwaltung

Die Verwaltung der Listen erfolgt nicht im Wachalarm IP-Web sondern in Dritt-Systemen wie z.B. Twitter.
Das Rückmeldesystem des Wachalarm IP-Web liest im Einsatzfall die Mitglieder einer bestehenden externen Liste (oder auch Gruppe) aus und sendet an jedes Mitglied der Liste einen Link zur persönlichen Einsatzrückmeldung.

Die eigentliche Einsatzrückmeldung erfolgt dann wieder auf der Webseite des Wachalarm IP-Web.

**Aktuell wird nur Twitter zur Listenverwaltung unterstützt.**\
Die Mitglieder der Wache müssen die Twitter-App auf Ihrem Smartphone installiert und Push-Mitteilungen aktiviert haben.\
Die Zuweisung der entsprechenden Liste zu einer bestimmten Wache und die Entgegennahme der Rückmeldungen erfolgt über den Wachalarm IP-Web.

> Es könnten auch andere Dienste (wie z.B. Whats-App, Signal, Telegram etc. ) zur Listenverwaltung genutzt werden. Hierzu muss es jedoch eine funktionsfähige und kostenfreie Schnittstelle zum Dienst geben. Außerdem muss es eine node.js-Bibliothek für diese Schnittstelle geben.

# Funktionsprinzip

Die Funktionsweise des Rückmeldesystems wird hier Anhand der Feuerwehr "Schankenhain" erklärt:

## Vorbereitung

1. die FF Schankenhain hat einen Twitter-Account "@fire_schankenhain", bei dem der Entwicklerzugang freigeschaltet ist.
   * siehe [Twitter-Entwicklerzugang](Twitter-Entwicklerzugang) im Wiki
2. der Verwalter des Twitter-Accounts hat eine private Liste "RMLD - FF Schankenhain" angelegt und dieser Liste alle Mitglieder der FF zugeordnet\
   (eine Liste bei Twitter besteht aus verschiedenen Nutzern ("Follower"). Die Liste kann "privat" sein, so dass von außen keiner einsehen kann wer der Liste zugeordnet ist.)
   * siehe [Anleitung zur Pflege von Twitter-Listen](Rückmeldefunktion#anleitung-zur-pflege-von-twitter-listen)
 
## Beispieleinsatz

1. die FF Schankenhain wird zu einem Verkehrsunfall alarmiert 
2. Wachalarm IP-Web erhält parallel die Einsatzinformationen vom Einsatzleitsystem der Leitstelle
3. der Wachalarm IP-Web prüft ob für die FF Schankenhain ein Dritt-System (hier Twitter) und eine Liste (hier "RMLD - FF Schankenhain") hinterlegt sind.
4. der Wachalarm IP-Web nutzt den Entwicklerzugang des Twitter-Accounts "@fire_schankenhain" und liest die Mitglieder aus der Twitter-Liste aus
5. alle Mitglieder der FF Schankenhain erhalten über Twitter eine persönliche Direkt-Mitteilung mit einem Link zur Einsatzrückmeldung\
   (die Mitteilung wird bei installierter Twitter-App direkt auf dem Smarthpone des Kameraden angezeigt)
6. Die Mitteilung enthält in etwa folgendes:\
   `📟 🚨Einsatz für FF Schankenhain ➡ Hilfeleistungseinsatz, H:VU-mit-P jetzt Rückmeldung senden: https://xxx/xxx/xxx`
7. Der Kamerad öffent die Twitter-App, klickt auf den Link und gibt seine Einsatzrückmeldung
8. Die Rückmeldung wird auf allen zugehörigen Alarmmonitoren und Dashboards im Wachalarm IP-Web angezeigt, gleichzeitig rückt der Kamerad zum Einsatz aus

# Anleitung zur Pflege von Twitter-Listen

Diese Anleitung erklärt, wie eigenständig Twitter-Benutzer zu einer Twitter-Liste hinzugefügt und verwaltet werden.

### 1. Einloggen 
- auf [https://twitter.com/](https://twitter.com/) mit dem Account, der die Liste verwalten soll.

### 2. Entwickler-Zugang beantragen (optional)
- nur notwendig falls noch keine API-Zugangsdaten vorhanden sind 
- siehe Anleitung [Twitter-Entwicklerzugang](Twitter-Entwicklerzugang):
  - [https://developer.twitter.com/en/apply-for-access](https://developer.twitter.com/en/apply-for-access)
  - Achtung: die Freischaltung durch Twitter kann 1-3 Tage dauern
  - Ohne Entwickler-Zugang ist keine Verteilung der Rückmeldung an die Twitter-Liste möglich

### 3. Liste anlegen
- Unter "Listen" eine Neue Liste anlegen:\
(falls noch nicht vorhanden, sonst die bestehende Liste auswählen)

- Name der Liste: 

  > "RMLD – `‹KFZ-Kennzeichen›` `‹Wachen-Typ›` `‹kurzer Wachenname›`"
  
  Beispiele:
  - RMLD – CB FW GW Süd
  - RMLD – SPN HF Test

- Beschreibungstext der Liste: 

  > "Rückmeldesystem – `‹voller Wachenname›`"
  
  Beispiele:
  - Rückmeldesystem – CB FW Gerätehaus Süd
  - Rückmeldesystem – SPN HF Testwache

- **ACHTUNG**: unbedingt den Haken bei „Auf privat ändern" aktivieren, sonst kann die Liste und deren Mitglieder von jedem öffentlich eingesehen werden.
  ![image](https://user-images.githubusercontent.com/19272095/89303368-66ef6b00-d66c-11ea-9cc1-b7dbe40e8512.png)

### 4. Mitglieder hinzufügen
  - Auf "Liste bearbeiten" klicken\
    ![image](https://user-images.githubusercontent.com/19272095/89303636-bdf54000-d66c-11ea-9893-84b4a53ec1f2.png)
  - Auf "Mitglieder verwalten" klicken\
    ![image](https://user-images.githubusercontent.com/19272095/89303789-ef6e0b80-d66c-11ea-9bcd-54b6939903fc.png)
  - Unter "Vorgeschlagen" nach dem Twitter-Benutzernamen oder dem Anzeige-Namen suchen\
    ![image](https://user-images.githubusercontent.com/19272095/89303878-0f9dca80-d66d-11ea-8c76-62327d87d998.png)

### 4.1 Variante A - öffentliches Profil
- Benutzer hat sein Profil auf "öffentlich" eingestellt
  1. auf "Hinzufügen" klicken
  2. zum letzten Punkt dieser Anleitung springen.

### 4.2 Variante B - privates Profil
- Benutzer hat sein Profil auf "privat" eingestellt\
  (zu Erkennen am Schloss-Symbol beim Benutzername)

  1. Listen-Verwaltung verlassen und unter "Twitter durchsuchen" nach dem Benutzer suchen\
     ![image](https://user-images.githubusercontent.com/19272095/89305136-8f786480-d66e-11ea-8369-e86d56ea9a5e.png)
  2. Auf das Profil des Benutzers navigieren und "Folgen" klicken\
     ![image](https://user-images.githubusercontent.com/19272095/89305298-c51d4d80-d66e-11ea-80d9-5a2be58bf574.png)
  3. Twitter sendet jetzt eine Anfrage an den Nutzer, dass ein neuer Account Ihm folgen möchte. Diese Anfrage muss der Benutzer in der Twitter-App bestätigen.\
     ![image](https://user-images.githubusercontent.com/19272095/89306183-ce5aea00-d66f-11ea-99f9-0798e2313e64.png)
  4. Auf dem Smarthpone erscheint folgende Nachricht (Twitter-App muss installiert sein):\
     ![image](https://user-images.githubusercontent.com/19272095/89305454-f269fb80-d66e-11ea-99b0-32d447e6a32a.png) ![image](https://user-images.githubusercontent.com/19272095/89305522-06adf880-d66f-11ea-8d28-f936228ec011.png)
  5. Ist die Bestätigung durch den Nutzer erfolgt, kann dieser nun der Liste hinzugefügt werden.\
     (siehe Punkt "[Mitglieder hinzufügen](R%C3%BCckmeldefunktion#4-mitglieder-hinzuf%C3%BCgen)")

### 5. Liste Verwalten
- Der Benutzer ist jetzt der Liste hinzugefügt.
- Er und seine Tweets werden jetzt in der Liste aufgeführt.
- kann der Nutzer auch wieder entfernt werden:\
  ![image](https://user-images.githubusercontent.com/19272095/89306375-11b55880-d670-11ea-8b7e-255f9152d7ff.png)

# Screenshots

## Rückmeldung senden

![image](https://user-images.githubusercontent.com/19272095/89553052-50cce080-d80d-11ea-8922-38948ea2a989.png)
![image](https://user-images.githubusercontent.com/19272095/89553092-5e826600-d80d-11ea-9aa6-2b354b9049bd.png)

## Push-Mittelung per Twitter

![image](https://user-images.githubusercontent.com/19272095/89552132-0b5be380-d80c-11ea-9bbf-4e10f6dd3188.png)

