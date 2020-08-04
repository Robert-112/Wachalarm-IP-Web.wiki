Um die Rückmeldefunktion des Wachalarm IP-Web nutzen zu können wird ein Twitter-Account mit freigeschaltetem Entwicklerzugang (Developer Access) benötigt.

> **Hinweis**\
Ohne Entwickler-Zugang ist keine Verteilung der Rückmeldung über Twitter möglich!

# 1. Twitter-Account erstellen

...

# 2. Entwicklerzugang freischalten

Der Server des Wachalarm IP-Web ruft Twitter-Listen direkt über Twitter ab und liest die Mitglieder der einzelnen Listen aus. Damit er das kann wird pro genutztem Twitter-Account, welcher die Listen verwaltet, die Berechtigung zum aufrufen der API von Twitter benötigt. Um diese Berechtigung zu erhalten muss eine "Anwendung" (App) in Twitter erstellt werden, welche die eindeutigen Zugangsschlüssel (API-Keys) generiert. 

## 2.1 "Developer Access" beantragen

Zunächst muss ein Entwicklerzugang bei Twitter beantragt werden. Er wird dann durch Twitter geprüft und ggf. freigeschaltet. Nach der Freischaltung können eigenen "Apps" erstellt werden. Diese "App" wird dann durch den Wachalarm IP-Web genutzt um mittels der entsprechenden Schlüssel und Token einen Zugriff auf den Account und somit die Listen zu erhalten.

> **Achtung**\
Die Freischaltung des Entwicklerzugangs durch Twitter kann 1-3 Tage dauern.

> **Hinweis**\
Der genaue Vorgang in Twitter zum Erstellen einer Anwendung und zum Abrufen der Schlüssel, Geheimnisse und des Tokens kann variieren. Wenn die nachfolgenden Anweisungen nicht der Twitter-Website entsprechen, lesen Sie die Twitter-Entwicklerdokumentation.

1. Navigieren Sie in einem Webbrowser zu [https://developer.twitter.com/](https://developer.twitter.com/) und loggin Sie sich mit Ihrem Benutzernamen und Passwort ein.
2. Klicken Sie auf _"Apply for a developer account"_\
![image](https://user-images.githubusercontent.com/19272095/89311565-74115780-d676-11ea-8967-04ec6a12547b.png)
3. Wählen sie den Hauptgrund aus, warum sie die Twitter Entwickler-Werkzeuge (Developer Tools) nutzen wollen. Es bietet sich an hier z.B. "Making a bot" auszuwählen\
![image](https://user-images.githubusercontent.com/19272095/89311931-ec781880-d676-11ea-85c8-40b7afcba7f5.png)
4. Überprüfen Sie den Twitter-Benutzernamen und die Account-Details\
![image](https://user-images.githubusercontent.com/19272095/89312162-33fea480-d677-11ea-8f59-3ab9fbcea8ea.png)
5. Füllen Sie die notwendigen Daten über Ihre Organisation aus\
![image](https://user-images.githubusercontent.com/19272095/89312235-4ed11900-d677-11ea-81a0-044d9d23898f.png)
6. Beschreiben Sie in Ihren Worten die angedachte Nutzung (in englischer Sprache)\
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
7. Setzen Sie den Haken bei\
"Will your app use Tweet, Retweet, like, follow, or Direct Message functionality?"\
und Beschreiben Sie die geplanten Funktionen  (in englischer Sprache)\
![image](https://user-images.githubusercontent.com/19272095/89314782-6231b380-d67a-11ea-8674-10e45466c350.png)\
Hier ein möglicher Text:

```
We want to send direct messages to members of a list, which contains some information about the mission and a link to the webpage of the application "Wachalarm IP-Web". 
```
8. Überprüfen Sie Ihre Angaben\
![image](https://user-images.githubusercontent.com/19272095/89314339-d3249b80-d679-11ea-8a80-42f389865547.png)
9. Akzeptieren Sie das "Developer Agreement" und bestätigen Sie Ihre E-Mail-Adresse\
![image](https://user-images.githubusercontent.com/19272095/89314379-df105d80-d679-11ea-863f-682746b2a639.png)
10. Die Anfrage ist jetzt gestellt und wird durch Twitter geprüft. Sie erhalten die Freigabe per Mail durch Twitter.\
![image](https://user-images.githubusercontent.com/19272095/89314529-0ebf6580-d67a-11ea-86e4-4f156297d1af.png)


erstellen Sie ein Entwicklerkonto, und wählen Sie "App erstellen" (Create an app) aus. Möglicherweise wird eine Meldung angezeigt, dass Sie ein Twitter-Entwicklerkonto beantragen müssen. Zögern Sie nicht, diese Anfrage zu übermitteln, und nachdem sie genehmigt wurde, sollten Sie eine Bestätigungs-E-Mail erhalten. Es kann mehrere Tage dauern, bis die Genehmigung für ein Entwicklerkonto erfolgt ist.


## 2.2 Twitter-"App" erstellen

Wenn Sie noch keine Twitter-Anwendung (App) besitzen, müssen Sie zunächst eine neue erstellen. Sie müssen dazu bereits über ein Twitter-Konto verfügen.

- siehe Anleitung [Twitter-Entwicklerzugang](Twitter-Entwicklerzugang):
  - [https://developer.twitter.com/en/apply-for-access](https://developer.twitter.com/en/apply-for-access)
  - 
  - 
