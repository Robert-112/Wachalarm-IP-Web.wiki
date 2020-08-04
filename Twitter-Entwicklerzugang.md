Um die Rückmeldefunktion des Wachalarm IP-Web nutzen zu können wird ein Twitter-Account mit freigeschaltetem Entwicklerzugang (Developer Access) benötigt.

> **Hinweis**\
Ohne Entwickler-Zugang ist keine Verteilung der Rückmeldung über Twitter möglich!

# 1. Twitter-Account erstellen

...

# 2. Entwicklerzugang freischalten

Der Server des Wachalarm IP-Web ruft Twitter-Listen direkt über Twitter ab und liest die Mitglieder der einzelnen Listen aus. Damit er das kann wird pro genutztem Twitter-Account, welcher Listen verwaltet, die Berechtigung zum aufrufen der API von Twitter benötigt. Um diese Berechtigung zu erhalten muss eine "Anwendung" (App) in Twitter erstellt werden, welche die eindeutigen Zugangsschlüssel (API-Keys) generiert. 

## 2.1 "Developer Access" beantragen

Ein Entwicklerzugang muss bei Twitter beantragt werden. Er wird dann geprüft und ggf. freigeschaltet. Nach der Freischaltung können eigenen "Apps" erstellt werden. Diese "App" wird dann durch den Wachalarm IP-Web genutzt um mittels der entsprechenden Schlüssel und Token Zugriff auf den Account und somit die Listen zu erhalten.

> **Achtung**\
Die Freischaltung des Entwicklerzugangs durch Twitter kann 1-3 Tage dauern.

> **Hinweis**\
Der genaue Vorgang in Twitter zum Erstellen einer Anwendung und zum Abrufen der Schlüssel, Geheimnisse und des Tokens kann variieren. Wenn die nachfolgenden Anweisungen nicht der Twitter-Website entsprechen, lesen Sie die Twitter-Entwicklerdokumentation.

1. Navigieren Sie in einem Webbrowser zu [Twitter For Developers](https://developer.twitter.com/en/apps), erstellen Sie ein Entwicklerkonto, und wählen Sie "App erstellen" (Create an app) aus. Möglicherweise wird eine Meldung angezeigt, dass Sie ein Twitter-Entwicklerkonto beantragen müssen. Zögern Sie nicht, diese Anfrage zu übermitteln, und nachdem sie genehmigt wurde, sollten Sie eine Bestätigungs-E-Mail erhalten. Es kann mehrere Tage dauern, bis die Genehmigung für ein Entwicklerkonto erfolgt ist.


## 2.2 Twitter-"App" erstellen

Wenn Sie noch keine Twitter-Anwendung (App) besitzen, müssen Sie zunächst eine neue erstellen. Sie müssen dazu bereits über ein Twitter-Konto verfügen.

- siehe Anleitung [Twitter-Entwicklerzugang](Twitter-Entwicklerzugang):
  - [https://developer.twitter.com/en/apply-for-access](https://developer.twitter.com/en/apply-for-access)
  - 
  - 
