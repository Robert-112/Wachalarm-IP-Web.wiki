
# **Listenverwaltung Rückmeldesystem**

Diese Anleitung erklärt, wie Twitter-Benutzer zu einer Twitter-Liste hinzugefügt werden.

Das Rückmeldesystem des Wachalarm-IP liest im Einsatzfall die Mitglieder dieser Liste aus und sendet an jedem Twitter-Benutzer einen Link zur Einsatzrückmeldung.

Die Mitglieder der Wache müssen die Twitter-App auf Ihren Mobil-Telefonen installiert und Push-Mitteilungen aktiviert haben.

Die Zuweisung der Liste zur Wache und die Entgegennahme der Rückmeldungen erfolgt über den Wachalarm-IP-Web der Leitstelle Lausitz unter [https://wachalarm.leitstelle-lausitz.de/](https://wachalarm.leitstelle-lausitz.de/) .


## Anleitung zur Pflege von Twitter-Listen

### 1. Einloggen 
- auf [https://twitter.com/](https://twitter.com/) mit dem Account, der die Liste verwalten soll.

### 2. Entwickler-Zugang beantragen
- nur notwendig falls noch keine API-Zugangsdaten vorhanden sind 
- siehe Anleitung Twitter-Entwicklerzugang:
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

### 4.1 Variante A
- Benutzer hat sein Profil auf "öffentlich" eingestellt
  1. auf "Hinzufügen" klicken
  2. zum letzten Punkt dieser Anleitung springen.

### 4.2 Variante B
- Benutzer hat sein Profil auf "privat" eingestellt\
  (zu Erkennen am Schloss-Symbol beim Benutzername)

  1. Listen-Verwaltung verlassen und unter "Twitter durchsuchen" nach dem Benutzer suchen\
     ![image](https://user-images.githubusercontent.com/19272095/89305136-8f786480-d66e-11ea-8369-e86d56ea9a5e.png)
  2. Auf das Profil des Benutzers navigieren und "Folgen" klicken\
     ![image](https://user-images.githubusercontent.com/19272095/89305298-c51d4d80-d66e-11ea-80d9-5a2be58bf574.png)
  3. Twitter sendet jetzt eine Anfrage an den Nutzer, dass ein neuer Account Ihm folgen möchte. Diese Anfrage muss der Benutzer in der Twitter-App bestätigen.\
     ![image](https://user-images.githubusercontent.com/19272095/89305414-e54d0c80-d66e-11ea-9305-e0156011b153.png)
  4. Auf dem Handy erscheint folgende Nachricht:\
     ![image](https://user-images.githubusercontent.com/19272095/89305454-f269fb80-d66e-11ea-99b0-32d447e6a32a.png) ![image](https://user-images.githubusercontent.com/19272095/89305522-06adf880-d66f-11ea-8d28-f936228ec011.png)
  5. Ist die Bestätigung durch den Nutzer erfolgt, kann der Nutzer nun der Liste hinzugefügt werden.\
     (Siehe Punkt "[Mitglieder hinzufügen](wiki/R%C3%BCckmeldefunktion#4-mitglieder-hinzuf%C3%BCgen)")

### 5. Liste Verwalten
- Der Benutzer ist jetzt der Liste hinzugefügt.
- Er und seine Tweets werden jetzt in der Liste aufgeführt.
- kann der Nutzer auch wieder entfernt werden:\
  ![image](https://user-images.githubusercontent.com/19272095/89305799-61475480-d66f-11ea-8ab6-9c49b19ccd95.png)
