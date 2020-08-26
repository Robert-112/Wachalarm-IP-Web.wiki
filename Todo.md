# Fehler und geplante Neuerungen

## 1. Priorität (Fehler)

* JSON-Objekte bei API vermischt (Struktur verändert)
* Wachenauswahl "Träger" ist zeigt einige nicht an
* Twitter-Log verbessern/erweitern
* Login per IP UND mit User/Kennwort
* Hinweis bei abgelaufenen Dashboards auch nach Socket-Reconnect senden
* Rückmeldung korrekt aktualisieren, wenn zu einer bestehenden Rückmeldung die Funktion geändert wird
* bei mehreren Alarmmonitoren auf einem Rechner/Browser vermischen sich möglicherweise die Anzeigen und Rückmeldungen
  * mit Testeinsätzen prüfen
* eingehende JSON-Objekte auf Plausibilität prüfen
* Eingaben auf Validität prüfen
* Uhrzeit im Vollbild wird teilweise nicht richtig dargestellt

## 2. Priorität (Anpassungen)

* Umstellung auf PM2 als Service-Manager
* alle potenziellen Rückmeldungen in CSV mit aufnehmen
* Beschreibung der Rückmeldung anpassen (nur höhste Funktion auswählen)
* wenn nur eine Wache in der Rückmeldung, dann diese vorauswählen
* Login verbessern:
  * Login-Seite benötigt eine Fehlerrückmeldung (wie Nutzerverwaltung): falsches Kennwort, Nutzer nicht vorhanden etc.
  * Login/Logout protokollieren
  * fehlerhafte/doppelte Logins protokollieren 
  * prüfen ob es sinnvoll ist, bereits eingeloggte User nicht mehr zulassen (Session prüfen)
  * bei fehlendem Login zur Login-Seite weiterleiten und nach dem Login die zuvor besuchte Seite anzeigen
* Information in Wachalarm-Bild ob alle Rechte, oder ob reduzierte Version
* Seite mit aktiven Clients anpassen:
  * nicht zwingend als Tabelle, sondern eher als .col mit Buttons um Aktionen an Clients zu senden
  * einzelnen Client über Verwaltungsoberfläche neu laden lassen

## 3. Priorität (Neuerungen)

* Link zu DBRD-Uuid auf Twitter (Wachalarm IP-Server)
* Globale Einstellungen wie Standard-Anzeigezeit und Löschzeit auf der Startseite anzeigen

# Wishes & Dreams 

> Sammlung von Ideen und nützlichen Anpassungen

* Automatisches Routing und automatische Berechnung der Weg-Zeit bei der Rückmeldung
  * z.B. über GPS des Smartphones
* anpassen der Durchsage je Benutzer, durch eigene Ersetzung und Reihenfolge
* Ausnahmen festlegen können, wann keine Musik abgespielt wird

# Erledigt

* ~~Individuelle Texte für Web-Anwendung hinterlegen können:~~
  * ~~"© Leitstelle Lausitz"~~
  * ~~Impressum~~
  * ~~Datenschutzerklärung~~
  * ~~Titel der Anwendung~~
  * ~~Versionsnummer~~
* ~~Rückmeldefunktion für Einsatzkräfte~~
* ~~Schnittstelle zu weiterem Wachalarm-Web-Server um Einsätze und Rückmeldungen untereinander auszutauschen~~
* ~~Pakete aktualisieren~~
  * ~~textfit aktualisieren~~
* ~~besserer Log-Status: Browserversion ermitteln, User ermitteln~~
* ~~Uhrzeit am Anfang irgendwo platzieren (nicht immer oben links)~~
* ~~Maus auf Alarmmonitor nach Zeit x ausblenden~~
* ~~Datenbank nach bestimmter Zeit aufräumen~~
* ~~für jeden neuen Einsatz sollte eine UUID erstellt werden, die bei nachfolgen Alarmierungen verglichen wird (zur Vermeidung von doppelten Alarmierungen, falls über die Schnittstelle der Alarm nochmals gleichlautend übermittelt wird)~~
* ~~Wachalarm-Besonderheiten-Text bei senden an bestehende Verbindung fehlerhaft (KW)~~
* ~~Darstellung in Safari-Mobil fehlerhaft (generell Mobil, ggf. extra Darstellung)~~
* ~~Buttons für Sounds werden fehlerhaft dargestellt~~
* ~~Uhrzeit in der Datenbank (und im Log) ist auf UTC, sollte aber lokale Zeit sein~~
* ~~Absturz bei unbekannter/falscher Wachennummer in Alarmmonitor-URL~~
* ~~openstreetmap credit~~
* ~~name, leitstelle, version immer mitgeben~~
* ~~Mehr Informationen für angemeldete Benutzer ("Angemeldet als ...", Berechtigungen, etc.)~~
* ~~Benutzerrechte in Implizite (darf reduziert sehen) und Explizite (darf alles sehen) unterscheiden~~
* ~~/waip/0 umändern, so dass nur die Wachalarme angezeigt werden, für die man entsprechende rechte hat~~
* ~~/waip/einsatz-Id schaffen~~
* ~~Client-IP bei Reverse-Proxy richtig ermitteln~~