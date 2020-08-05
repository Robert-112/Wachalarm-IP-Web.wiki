Wachalarm IP-Web ist ein Web-Dienst, welcher das Ziel hat Einsatzalarme auf möglichst allen Geräten anzuzeigen. Es wird nur ein moderner Webbrowser (z.B. Firefox oder Chrome) benötigt (kein extra Programm, keine App auf dem Smartphone). Die Anwendung ist zudem Open-Source und kann - unter Berücksichtigung der Lizenz - von jedem kostenfrei genutzt und weiterentwickelt werden. 

Bereits ohne Anmeldung steht der Wachalarm IP-Web jedem voll Funktionsfähig zur Verfügung, jedoch werden nur grundlegende Einsatzinformationen angezeigt, um den Anforderungen des Datenschutzes gerecht zu werden. Hierzu zählen:
* Einsatzart und Stichwort
* Sondersignal ja / nein
* Ort, Ortsteil
* grobe Region des Einsatzes auf der Karte
* beteiligte Einsatzmittel (eigene und fremde)

Mit einer Anmeldung können, entsprechend der vergebenen Berechtigungen, weitere Einsatzdaten für einzelne Wachen eingesehen werden.

# Funktionsumfang

Generell stehen folgende Funktionen zur Verfügung:
### _Alarmmonitor_

* auf dem Alarmmonitor werden eingehende Alarme in Abhängigkeit von der gewählten Wache im Vollbild angezeigt
* Folgende Einsatzinformationen werden dargestellt:
  * Einsatzart, Stichwort, Sondersignal
  * Ortsdaten (Objekt, Ort, Ortsteil, Straße, Hausnummer) inkl. Karte mit Markierung der Einsatzkoordinate
  * beteiligte eigene Einsatzmittel (abhängig vom aufgerufenen Alarmmonitor)
  * beteiligte fremde Einsatzmittel (alle weiteren alarmierten Einsatzmittel)
  * Beschreibung des Einsatzes
  * Zusatzinformationen wie Einsatznummer, Einsatzzeit, Wachenname, Ablaufzeit
* neue Einsätze werden über einen Gong und eine Sprachansage automatisch in deutscher Sprache angesagt (Text-To-Speech)
* es werden Rückmeldungen der eigenen Wache angezeigt\
  (abhängig vom aufgerufenen Monitor, sofern Rückmeldungen übermittelt wurden)
* wird kein Einsatz dargestellt, wird ein Bildschirmschoner angezeigt (aktuelles Datum und Uhrzeit)
* angemeldete Benutzer können die Anzeigezeit eines Alarms von 1 - 60 Minuten einstellen
  * für nicht angemeldete Benutzer gilt eine Standard-Anzeigezeit (z.B. 12 Minuten)
* es können für beliebig viele Wachen Alarmmonitore hinterlegt und angezeigt werden, dabei wird in 4 Arten unterschieden\
  (`n` steht für eine Zahl der Wachennummer)
  * mit `/waip/0` wird ein Alarmmonitor aufgerufen, der alle im System eingehenden Alarme anzeigt
  * mit `/waip/nn` wird ein Alarmmonitor des Landkreises aufgerufen, der die Alarme aller Wachen des Landkreises anzeigt
  * mit `/waip/nnnn` wird ein Alarmmonitor des Trägers (z.B. Gemeinde, Stadt oder Amt) aufgerufen, der die Alarme aller Wachen des Trägers anzeigt
  * mit `/waip/nnnnnn` wird ein Alarmmonitor einer Wache angezeigt 

### _Dashboard_
* Rückmeldefunktion
* Administration
  * Nutzerverwaltung


Datenschutzfunktion