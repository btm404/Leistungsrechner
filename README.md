# Leistungsrechner

Rechner für den Basis-Fitness-Test, den Cooper-Test und das Deutsche
Sportabzeichen – als einzelnes HTML-Dokument, ohne Server, ohne Tracking,
ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Leistungsrechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Basis-Fitness-Test** | Pendellauf, Klimmhang, 1000-m-Lauf: Punkte je Disziplin mit Zuschlägen für Frauen und ab 36 Jahren, Stufe, Mindestleistung, Bestehen, Summe und Durchschnitt |
| **Cooper-Test** | Einstufung der 12-Minuten-Strecke nach Alter und Geschlecht, geschätzte VO₂max, Abstand zur nächsten Stufe |
| **Sportabzeichen** | Erwachsene 18–54 Jahre: je Gruppe eine Disziplin, Anforderungen für das eigene Alter, Bronze/Silber/Gold je Disziplin, Gesamtpunkte, Abzeichen, Schwimmnachweis |
| **Druckansicht** | Ergebnisbericht für A4 oder PDF: Eingaben als Werte, Ergebnisse und Rechenannahmen, mit Datum der Berechnung – immer in der hellen Darstellung |
| **Teilen** | Link mit allen Eingaben, dem gewählten Reiter und den gewählten Sportabzeichen-Disziplinen |
| **Darstellung** | Hell- und Dunkelmodus „Kartentisch bei Nacht“; folgt der Geräteeinstellung, im Zahnrad umschaltbar |

---

## Bedienung

Alter und Geschlecht einmal eintragen; sie gelten für alle drei Rechner. Über
die Reiter BFT, Cooper und Sportabzeichen wechseln. Alle Ergebnisse
aktualisieren sich bei jeder Eingabe. Zeiten über 60 Sekunden werden in
Minuten und Sekunden eingegeben, Dezimalzahlen mit Komma oder Punkt. Beim
Verlassen eines Feldes werden große Zahlen mit Tausenderpunkten dargestellt
(2400 → 2.400).

„Drucken / als PDF“ öffnet den Druckdialog des Browsers; gedruckt wird der
gewählte Reiter. „Teilen“ erzeugt einen Link mit den Eingaben hinter „#“ –
dieser Teil wird nicht an einen Server übertragen; wer den Link erhält, sieht
die Werte. Das Zahnrad oben rechts wechselt zwischen Auto, Tag und Nacht; die
Wahl wird nicht gespeichert.

Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder
gespeichert noch übertragen.

---

## Annahmen & Grenzen

Unverbindliche Modellrechnung, keine amtliche Auswertung. Ersetzt keine
ärztliche Beratung.

- **Basis-Fitness-Test:** Punkte linear zwischen den veröffentlichten
  Ankerwerten – Pendellauf `100 + (60 − s) × 50/3` (60 s = 100, 54 s = 200,
  48 s = 300, 42 s = 400), Klimmhang `75 + 5 × s` (5 s = 100, 45 s = 300,
  65 s = 400), 1000-m-Lauf `100 + (390 − s) / 0,55` (6:30 = 100, 5:35 = 200,
  4:40 = 300, 3:45 = 400). Zuschläge auf die Basispunkte: Frauen +15 %
  (Pendellauf, 1000-m-Lauf) bzw. +40 % (Klimmhang), ab 36 Jahren +0,5 % je
  Lebensjahr über 35. Die Mindestleistungen gelten unabhängig von Alter und
  Geschlecht. Eine amtliche Gesamtnote gibt es nicht; die offizielle
  Punktetabelle ist nicht frei veröffentlicht, Zwischenwerte können um einen
  Punkt abweichen. Das Karrierecenter Mainz nennt im Pendellauf 40 s als
  Note 1.
- **Cooper-Test:** Normtabelle nach Cooper (1968) für Erwachsene ab 20 Jahren,
  für 13 bis 19 Jahre die verbreitete Jugendtabelle. VO₂max-Schätzung
  `(Meter − 504,9) / 44,73`.
- **Sportabzeichen:** Leistungskatalog Erwachsene des DOSB, gültig ab 2024
  (Ausgabe 2026); Ausschnitt 18–54 Jahre, klassische Disziplinen ohne
  erweiterten Leistungskatalog und Gerätturnen. Bronze 1, Silber 2, Gold
  3 Punkte; Abzeichen Bronze 4–7, Silber 8–10, Gold 11–12 Punkte, jede Gruppe
  mindestens Bronze, dazu der Schwimmnachweis (für Erwachsene 5 Jahre gültig).

Stand: Dezember 2026. Quellen: bundeswehr.de (Basis-Fitness-Test, 23.03.2026;
Sporttest-Information), Karrierecenter der Bundeswehr Mainz (Stand
01.09.2025), Reservistenverband (Zuschläge), Cooper, K. H. (1968), JAMA 203,
S. 201–204, deutsches-sportabzeichen.de (Leistungskatalog Erwachsene 2026,
Einzelprüfkarte 2025).

Privates Angebot – kein offizielles Angebot der Bundeswehr oder des Deutschen
Olympischen Sportbundes.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Fortschrittsbalken als Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- Web-App-Manifest für die App-Ansicht nach „Zum Home-Bildschirm“.
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
