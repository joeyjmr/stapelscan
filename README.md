<p align="center"><img src="bilder/icon.png" width="96" alt=""></p>
<h1 align="center">Stapelscan</h1>
<p align="center">Ein Stapel Papier rein, benannte PDFs raus. Kostenlos für den Mac.</p>
<p align="center"><a href="../../releases/latest"><b>Laden</b></a> · <a href="SCANNER.md">Welche Scanner gehen?</a> · <a href="../../issues/new/choose">Scanner wünschen oder Fehler melden</a></p>

![Das Fenster von Stapelscan mit drei erkannten Dokumenten: Stromrechnung, Versicherungsschein und Steuerbescheid](bilder/fenster.jpg)

*Die Briefe im Bild sind erfunden.*

## Warum es die App gibt
Die Scan-Software, die bei meinem Gerät dabei war, konnte nicht, was ich brauche. Sie war mir zu umständlich, und am Ende hat sie mich einfach nur noch genervt. Ich wollte einen Stapel Post einlegen, einmal klicken und fertige, benannte PDFs bekommen. Also ist Stapelscan entstanden.

## Was die App macht
- **Scannt den ganzen Stapel**, beidseitig, wenn dein Scanner das kann. Ohne Einzug geht es Seite für Seite vom Flachbett.
- **Teilt ihn in einzelne Dokumente auf** und sortiert leere Seiten aus. Ist sie sich nicht sicher, steht „Prüfen“ dabei.
- **Liest den Text** und schlägt Titel, Absender, Datum und Schlagworte vor. Im fertigen PDF kannst du suchen.
- **Gibt die PDFs weiter**: in einen Ordner, an eine Mail oder an dein [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx), samt Schlagworten.
- **Nimmt auch alte Scans**: PDFs und Bilder ins Fenster ziehen.
- **Faxt über deine FRITZ!Box**, wenn du willst: Dafür gibt es die kostenlose Zusatz-App [Stapelfax](https://github.com/joeyjmr/stapelfax).

## Das brauchst du
- einen Mac mit macOS 14 oder neuer, Apple-Chip oder Intel
- einen Scanner aus der [Scannerliste](SCANNER.md). Andere Scanner gehen über einen Eingangsordner.

Oberfläche und Hilfe sind auf Deutsch. Gelesen werden deutsche und englische Texte. Absender und Titel erkennt die App mit Apple Intelligence (ab macOS 26) deutlich besser, nötig ist es nicht.

## Installieren
1. [ZIP laden](../../releases/latest) und doppelklicken. Du brauchst die Datei `Stapelscan-….zip`. „Source code“ hängt GitHub automatisch an, darin ist nur diese Beschreibung.
2. Stapelscan in den Ordner „Programme“ ziehen und öffnen.
3. Fragt macOS nach dem lokalen Netzwerk, erlaube es. Sonst findet die App den Scanner nicht.

Die App ist mit einem Apple-Zertifikat signiert und von Apple auf Schadsoftware geprüft (notarisiert).

Stapelscan ist kostenlos. Wenn dir die App gefällt, freue ich mich über einen Stern ⭐ oben auf dieser Seite.

## Dein Scanner fehlt?
[Wünsch ihn dir](../../issues/new/choose). Neue Scanner baue ich ein, wenn es technisch geht und jemand am echten Gerät testet, denn ich habe die meisten Geräte nicht hier. Stapelscan ist ein Hobbyprojekt, feste Termine gibt es nicht.

## Was mit deinen Daten passiert
Texterkennung und Aufteilen laufen auf deinem Mac. Es gibt kein Konto, keine Werbung und keine Auswertung. Die App spricht nur mit
- deinem Scanner,
- deinem Paperless-ngx, wenn du eins einträgst,
- rasbach-design.com, um einmal am Tag nach einer neuen Version zu sehen. Das lässt sich abschalten.

Mails gehen über dein eigenes Mailprogramm.

## Ist das Open Source?
Nein. Stapelscan ist kostenlos, der Quelltext ist aber nicht öffentlich. Hier findest du die App, die Scannerliste und den Platz für Fragen. Was du mit der App darfst, steht in der [Lizenz](LICENSE.md). Die Scanner-Anbindung baut zum Teil auf freien Projekten auf, sie stehen unter [Fremder Code](FREMDER-CODE.md).

## In English
Stapelscan is a free macOS app that scans a stack of paper, splits it into separate documents, names them and saves searchable PDFs to a folder, an email or Paperless-ngx. Everything is processed on your Mac. The interface is German only, and the source code is not public. Scanner requests in English are welcome.

---
[Website](https://rasbach-design.com/stapelscan/) · [Impressum](https://rasbach-design.com/impressum.html) · [Datenschutz](https://rasbach-design.com/datenschutz.html) · apps@rasbach-design.com

Stapelscan ist ein unabhängiges Programm. Canon und MAXIFY sind Marken von Canon, Mac, macOS, AirScan und Apple Intelligence sind Marken von Apple, ScanSnap ist eine Marke von PFU, Brother eine Marke von Brother, Dell eine Marke von Dell, FRITZ!Box eine Marke von FRITZ!. Paperless-ngx ist ein eigenständiges Open-Source-Projekt. Die Namen stehen hier nur, um zu sagen, womit Stapelscan zusammenarbeitet.
