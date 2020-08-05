Um die Rückmeldefunktion des Wachalarm IP-Web nutzen zu können wird ein Twitter-Account mit freigeschaltetem Entwicklerzugang (Developer Access) benötigt.

> **Hinweis**\
Ohne Entwickler-Zugang ist keine Verteilung der Rückmeldung über Twitter möglich!

# 1. Twitter-Account erstellen

...

# 2. Entwicklerzugang freischalten

Der Server des Wachalarm IP-Web ruft Twitter-Listen direkt über Twitter ab und liest die Mitglieder der einzelnen Listen aus. Damit er das kann wird pro genutztem Twitter-Account, welcher die Listen verwaltet, die Berechtigung zum aufrufen der API von Twitter benötigt. Um diese Berechtigung zu erhalten muss eine "Anwendung" (App) in Twitter erstellt werden, welche die eindeutigen Zugangsschlüssel (API-Keys) generiert.
 
> **Hinweis**\
Der genaue Vorgang in Twitter zum beantragen eines Entwickler-Zugangs und zum Erstellen einer Anwendung (inkl. Abrufen der Schlüssel, Geheimnisse und der Tokens) kann variieren. Wenn die nachfolgenden Anweisungen nicht der Twitter-Website entsprechen, lesen Sie die Twitter-Entwicklerdokumentation.

## 2.1 "Developer Access" beantragen

Zunächst muss ein Entwicklerzugang bei Twitter beantragt werden. Er wird dann durch Twitter geprüft und ggf. freigeschaltet. Nach der Freischaltung können eigenen "Apps" erstellt werden. Diese "App" wird dann durch den Wachalarm IP-Web genutzt um mittels der entsprechenden Schlüssel und Token einen Zugriff auf den Account und somit die Listen zu erhalten.

> **Achtung**\
Die Freischaltung des Entwicklerzugangs durch Twitter kann 1-3 Tage dauern.

### 2.1.1 Entwicklerseite aufrufen
Navigieren Sie in einem Webbrowser zu [https://developer.twitter.com/](https://developer.twitter.com/) und loggin Sie sich mit Ihrem Benutzernamen und Passwort ein.

### 2.1.2 Zugang beantragen
Klicken Sie auf _"Apply for a developer account"_\
![image](https://user-images.githubusercontent.com/19272095/89311565-74115780-d676-11ea-8967-04ec6a12547b.png)

### 2.1.3 Grund benennen
Wählen Sie den Hauptgrund aus, warum sie die Twitter Entwickler-Werkzeuge (Developer Tools) nutzen wollen. Es bietet sich an hier z.B. "Making a bot" auszuwählen\
![image](https://user-images.githubusercontent.com/19272095/89311931-ec781880-d676-11ea-85c8-40b7afcba7f5.png)

### 2.1.4 Daten prüfen
Überprüfen Sie den Twitter-Benutzernamen und die Account-Details\
![image](https://user-images.githubusercontent.com/19272095/89312162-33fea480-d677-11ea-8f59-3ab9fbcea8ea.png)

### 2.1.5 Organisationsdaten
Füllen Sie die notwendigen Daten über Ihre Organisation aus\
![image](https://user-images.githubusercontent.com/19272095/89312235-4ed11900-d677-11ea-81a0-044d9d23898f.png)

### 2.1.6 Nutzung erläutern
Beschreiben Sie in Ihren Worten die angedachte Nutzung (in englischer Sprache)\
![image](https://user-images.githubusercontent.com/19272095/89312376-7c1dc700-d677-11ea-87ed-dc20d697fcab.png)\
Hier ein möglicher Text für die Nutzung der Rückmeldefunktion:

```
Hallo, 
we already using a service for our customers, which send automatic tweets, each time a fire brigade was alerted to a new mission. It´s called “Twitter EVI” and is provided by our partner “Leitstelle xxxx”. 
With this service we also inform the people who living in the area of “Amt/Stadt/Gemeinde xxx” about the work of our firefighters. 
Now we want to add a new feature with a new Application, which allow us to manage and control the members of our fire brigade, by adding them to different lists and sending direct messages over the Twitter-API to them. 
The direct messages contains some information about the mission and a link to the webpage of the application "Wachalarm IP-Web". 
With best regards 
xxxxx
```

### 2.1.7 Optionen setzten
Setzen Sie den Haken bei\
_"Will your app use Tweet, Retweet, like, follow, or Direct Message functionality?"_\
und Beschreiben Sie die geplanten Funktionen  (in englischer Sprache)\
![image](https://user-images.githubusercontent.com/19272095/89314782-6231b380-d67a-11ea-8674-10e45466c350.png)\
Hier ein möglicher Text:

```
We want to send direct messages to members of a list, which contains some information about the mission and a link to the webpage of the application "Wachalarm IP-Web". 
```

### 2.1.8 Prüfen
Überprüfen Sie Ihre Angaben\
![image](https://user-images.githubusercontent.com/19272095/89314339-d3249b80-d679-11ea-8a80-42f389865547.png)

### 2.1.9 Akzeptieren und senden
Akzeptieren Sie das "Developer Agreement" und bestätigen Sie Ihre E-Mail-Adresse\
![image](https://user-images.githubusercontent.com/19272095/89314379-df105d80-d679-11ea-863f-682746b2a639.png)

### 2.1.10 Warten
Die Anfrage ist jetzt gestellt und wird durch Twitter geprüft. Sie erhalten die Freigabe per Mail durch Twitter.\
![image](https://user-images.githubusercontent.com/19272095/89314529-0ebf6580-d67a-11ea-86e4-4f156297d1af.png)

## 2.2 Twitter-"App" erstellen

Wenn Sie noch keine Twitter-Anwendung (App) besitzen, müssen Sie zunächst eine neue erstellen. Sie müssen dazu bereits über ein Twitter-Konto mit Entwickler-Zugang verfügen.

### 2.2.1 Login
Navigieren Sie in einem Webbrowser zu [Twitter For Developers](https://developer.twitter.com/en/apps), loggen Sie sich ein und wählen Sie "App erstellen" (Create an app) aus.
![image](https://user-images.githubusercontent.com/19272095/89316284-2f88ba80-d67c-11ea-9e3c-1bbce5bac2ae.png)

### 2.2.2 App erstellen
Geben Sie auf der Seite "Create an application" (Anwendung erstellen) die Details für die neue App an, und klicken Sie anschließend auf "Create your Twitter application" (Twitter-Anwendung erstellen).
![image](https://user-images.githubusercontent.com/19272095/89316839-de2cfb00-d67c-11ea-9e3c-996982677e73.png)

### 2.2.3 Schlüssel und Token ermitteln
Klicken Sie auf der Anwendungsseite zunächst auf **"Permissions"** und ändern Sie diese über "Edit" wie folgt:
![image](https://user-images.githubusercontent.com/19272095/89420726-6a99f500-d733-11ea-8983-9dee97717d87.png)

Damit stellen Sie sicher, dass über den Entwickler-Zugang Direkt-Nachrichten an andere Nutzer gesendet werden können.

Klicken Sie nun auf der Anwendungsseite auf die Registerkarte "Keys and Tokens" (Schlüssel und Token), und kopieren Sie die Werte für **"Consumer API Key"** (Consumer-API-Schlüssel) und **"Consumer API Secret"** (Consumer-API-Geheimnis). 

Wählen Sie außerdem **"Erstellen"** unter **"Access Token"** und **"Access Token Secret"** (Zugriffstoken und Zugriffstokengeheimnis) aus, um die Zugriffstoken zu generieren (sollten Sie schon Access-Token erstellt haben, müssen Sie diese jetzt neu generieren).\
Im Bereich "Access level" muss "Read, write, and Direct Messages" stehen.

![image](https://user-images.githubusercontent.com/19272095/89421051-d7ad8a80-d733-11ea-8c07-a07ab3eb2032.png)

Kopieren Sie die Werte für **"Access Token"** (Zugriffstoken) und **"Access Token Secret"** (Zugriffstokengeheimnis).
Speichern Sie alle vier Werte, die Sie für die Twitter-Anwendung abgerufen haben und übermitteln Sie diese an den Betreiber des Wachalarm IP-Web in folgender Reihenfolge:
* Accountname (@xyz)
* API-Key
* API-Secret-Key
* Access-Token
* Access-Token-Secret
