Der Wachalarm IP-Web verfügt über mehrere Schnittstellen und Möglichkeiten zum Austausch von Daten. Alle Schnittstellen lassen sich durch Weiterentwicklung noch um zusätzliche Funktionen erweitern.

### aktuelle Möglichkeiten der Schnittstellen
* neuen Einsatz speichern (JSON)
* neue oder geänderte Rückmeldung speichern (JSON)
* Verteilung von Rückmeldungen (Schnittstellen zu externem Diensten)

# Datenschnittstellen (APIs)

Grundsätzlich prüft der Server die übermittelten Daten und speichert diese im System. Fehlende Datensätze wie z.B. die "uuid" oder "wgs84_area" werden notfalls generiert und mit abgespeichert.

## UDP-Schnittstelle

Der Server verfügt über eine einfache UDP-Schnittstelle. An diese kann ein Einsatz im JSON-Format übermittelt werden. 

## Websocket-Schnittstelle

Der Server verfügt über eine Websocket-Schnittstelle die über https://url-der-anwendung/api per WSS angesprochen werden kann.

Über die Datei "[server/app_cfg.js](https://github.com/Robert-112/Wachalarm-IP-Web/blob/master/server/app_cfg.js)" wird die Funktion der Schnittstelle definiert.

...weitere Erläuterungen folgen...

# Schnittstellen zur Verteilung von Rückmeldungen

Der Wachalarm IP-Web selbst verwaltet keine Mitglieder- oder Alarmierungslisten. Hierzu werden Dienste anderer Anbieter genutzt. Auf diese Weise kann die Verwaltung von Feuerwehr-Mitgliedern eigenständig und individuell erfolgen, ohne das personenbezogene Daten durch den Wachalarm IP-Web gespeichert werden.

**Wie werden dann die Kameraden über einen Einsatz informiert und wie können Sie eine Rückmeldung geben?**

Der Wachalarm IP-Web führt Listen darüber, ob für eine Wache ein externer Dienst zum Verteilen von Rückmeldungen verfügbar ist. Im Einsatzfall wird für die jeweilige Wache eine Verbindung zum externen Dienst hergestellt und es werden aus einer dort geführten Liste/Gruppe die Mitglieder ausgelesen. Jedes Mitglied erhält dann vom Wachalarm IP-Web einen individuellen Link zur Einsatz-Rückmeldung. \
Aktuell werden Twitter-Listen unterstütz. 

Das Auslesen der Liste (oder auch Gruppe) erfolgt über die Datei "[server/brocker.js](https://github.com/Robert-112/Wachalarm-IP-Web/blob/master/server/broker.js)". Hier können weitere Dienste eingebunden werden wie z.B. Telegram, WhatsApp oder andere Chat-Systeme.

> die Anbindung weiterer Dienste zum Verteilen der Rückmeldungen ist technisch möglich, dazu muss dieser Dienst jedoch über eine freie API verfügen und bestenfalls muss auch eine fertige node.js-Bibliothek (npm) existieren

# Aufbau der Datentelegramme

## neuer Einsatz (JSON)

> Nachfolgendes Bespiel erläutert den Aufbau des Datentelegramms für einen neuen Einsatz mit zwei Einsatzmitteln.

```javascript
{
  "einsatzdaten": {
    "uuid": "bb7a4c31-bb95-442a-34f3-9edd344151c7",
    "nummer": "419123456",
    "alarmzeit": "19.02.16&17:16",
    "art": "Brandeinsatz",
    "stichwort": "B:Sonderobjekt",
    "sondersignal": 1,
    "besonderheiten": "Probeeinsatz für Wachalarm-IP-Web der Leitstelle Lausitz!",
    "patient": "Mustermann, Max"
  },
  "ortsdaten": {
    "ort": "Cottbus",
    "ortsteil": "Madlow",
    "strasse": "Dresdener-Straße 46",
    "objekt": "Regionalleitstelle Lausitz",
    "objektnr": "-1",
    "objektart": "",
    "wachfolge": "520201",
    "wgs84_x": "51.733266",
    "wgs84_y": "14.337831"
  },
  "alarmdaten": [
    {
      "typ": "ALARM",
      "netzadresse": "192.168.1.120",
      "wachenname": "CB FW Cottbus 1",
      "einsatzmittel": "FL CB 01/82-01",
      "zeit_a": "17:16",
      "zeit_b": "",
      "zeit_c": ""
    },
    {
      "typ": "ALARM",
      "netzadresse": "",
      "wachenname": "CB FW Cottbus 2",
      "einsatzmittel": "FL CB 02/46-01",
      "zeit_a": "17:16",
      "zeit_b": "",
      "zeit_c": ""
    }
  ]
}
```

## Aufbau neue Rückmeldung (JSON)

> Nachfolgendes Bespiel erläutert den Aufbau einer Rückmeldung einer Führungskraft mit AGT die in 5 Minuten zur Wache 197 kommt.

```javascript
{
  "waip_uuid":"3ce467f7-eb46-4d57-9c1b-ae8c15064601",
  "rmld_uuid":"be8331b4-5cd6-409b-abfd-67d7fbad9f1d",
  "radio_efunction":"fk",
  "cb_agt":"1",
  "eintreffzeit":"5",
  "wachenauswahl":"197"
}
```
