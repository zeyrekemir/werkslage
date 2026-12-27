# Werkslage

Webanwendung für Unternehmen mit mehreren Standorten: Nachweise und Fristen, Aufgaben je Abteilung, Personal und Rechnungen an einem Ort. Oberfläche auf Deutsch und Englisch.

Eigenes Projekt von Mehmet Emir Zeyrek, Stand Dezember 2026, in Entwicklung. Dieses Repository zeigt das Projekt; der Quellcode ist nicht öffentlich. Alle Bilder zeigen erfundene Demodaten.

![Übersicht mit dem Stand aller Nachweise je Standort](bilder/uebersicht.png)

## Was die Anwendung kann

- **Nachweise und Fristen:** Prüfungen, Zertifikate und Genehmigungen je Standort, mit Ablaufdatum, Zuständigkeit und Erinnerung
- **Dokumente:** Angaben aus hochgeladenen Dateien auslesen; gespeichert wird erst, wenn eine Person den Vorschlag bestätigt
- **E-Rechnung:** XRechnung und ZUGFeRD einlesen, XRechnung 3.0 ausstellen, geprüft mit dem Validator der KoSIT
- **Zahlungen:** Kontoauszüge (CAMT, MT940) einlesen und offenen Posten zuordnen, DATEV-Buchungsstapel exportieren
- **Selbst entwickelter KI-Assistent:** Ein eigenes, trainiertes Modell (Textklassifikation) erkennt das Thema einer Frage auf Deutsch oder Englisch. Die Antwort wird aus dem Datenbestand berechnet, ohne externen KI-Dienst, und zeigt nie mehr, als die fragende Person sehen darf
- **Sicherheit:** Rollen und Rechte, Anmeldung in zwei Schritten, Verschlüsselung von Dokumenten und Gehältern, Protokoll

| Auf dem Smartphone | Frage an den Assistenten | Ausgelesenes Dokument |
|---|---|---|
| <img src="bilder/handy.png" width="240" alt="Tagesansicht auf dem Smartphone"> | <img src="bilder/frage.png" width="300" alt="Antwort auf die Frage: Wer schuldet uns Geld?"> | <img src="bilder/dokument.png" width="300" alt="Erkannte Angaben aus einem Prüfbericht"> |

## Technik

| Bereich | Einsatz |
|---|---|
| Server | Node.js 24, ohne Framework |
| Datenbank | SQLite |
| KI-Assistent | Textklassifikation mit Softmax-Regression, in JavaScript selbst geschrieben, ohne Fremdpakete |
| Oberfläche | HTML, CSS und JavaScript ohne Build-Schritt |
| Betrieb | Docker, HTTPS, tägliche Sicherung mit Prüfung |
| Tests | automatisiert mit `node --test`: Abläufe, Rechte je Rolle, Angriffe auf jede Route, Oberfläche im Browser |

## Noch offen

SAP-Übergabe und Bankdateien sind nicht mit echten Kundensystemen getestet. Eine Prüfung durch unabhängige Sicherheitsfachleute steht aus.

## Entwicklung

Entwickelt mit Unterstützung von KI.
