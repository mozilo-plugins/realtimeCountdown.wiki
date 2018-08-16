# realtimeCountdown
Das Echtzeit-Countdown Plugin für moziloCMS

## Funktionalität
Das realtimeCountdown Plugin generiert einen Countdown, der in Echtzeit zählt.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das realtimeCountdown Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser

## Download
[realtimeCountdown-master.zip](https://github.com/devmount-mozilo/realtimeCountdown/archive/master.zip) [~31 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte realtimeCountdown Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner realtimeCountdown in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte realtimeCountdown Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {realtimeCountdown|<date>|<wrap>|<after>}

Gibt den Countdown zurück.

1. Parameter `<date>`:
Das Datum, bis zu dem gezählt werden soll, in der Form `YYYY M D h m s` ohne führende Nullen notieren (z.B. `2099 12 31 12 0 0`)
2. Parameter `<wrap>`:
Den Text notieren, der vor und nach dem Countdown-String stehen soll. --- ist dabei der Platzhalter für den Countdown (z.B. noch ---, dann gehts los!).
3. Parameter `<after>`:
Den Text notieren, der angezeigt wird, sobald der Countdown beendet ist (z.B. Es kann jetzt bestellt werden!). Nach Beendigung wird nur noch dieser Text angezeigt.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Elemente ausblenden
- _Element ausblenden_: Einzelelemente können per Checkbox ausgeblendet werden.
- _Führende Null-Elemente ausblenden_: Zeigt nur noch Elemente an, die noch einen Wert ungleich Null anzeigen können (sobald z.B. Jahre auf 0 zählt, wird es ausgeblendet).

## Beispiel

    {realtimeCountdown|2099 12 24 00 00 00|Noch --- bis Weihnachten!|Frohe Weihnachten!}

Ausgabe:

![realtimecountdown1](https://cloud.githubusercontent.com/assets/5441654/24477702/56f5b262-14d8-11e7-81e4-b550c9493960.gif)

Ausgabe, wenn der Countdown abläuft:

![realtimecountdown2](https://cloud.githubusercontent.com/assets/5441654/24477703/570ccae2-14d8-11e7-8a99-af9696f1eaa8.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
Der Kern des Plugins ist das Date Countdown Javascript von Albert Kluge.  
www.jjam.de/JavaScript/Datum_Uhrzeit/Countdown.html

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>