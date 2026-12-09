# Leistungsrechner

Rechner für den Basis-Fitness-Test, den Cooper-Test und das Deutsche
Sportabzeichen – als einzelnes HTML-Dokument, ohne Server, ohne Tracking,
ohne externe Abhängigkeiten.

**Live:** https://btm404.github.io/Leistungsrechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Basis-Fitness-Test** | Pendellauf, Klimmhang, 1000-m-Lauf: Punkte je Disziplin mit Zuschlägen für Frauen und ab 36 Jahren, Stufe, Mindestleistung, Bestehen, Summe und Durchschnitt |
| **Cooper-Test** | Einstufung der 12-Minuten-Strecke nach Alter und Geschlecht, geschätzte VO₂max, Abstand zur nächsten Stufe |
| **Sportabzeichen** | Erwachsene 18–54 Jahre: je Gruppe eine Disziplin, Anforderungen für das eigene Alter, Bronze/Silber/Gold je Disziplin, Gesamtpunkte, Abzeichen, Schwimmnachweis |

---

## Bedienung

Alter und Geschlecht einmal eintragen; sie gelten für alle drei Rechner. Über
die Reiter BFT, Cooper und Sportabzeichen wechseln. Alle Ergebnisse
aktualisieren sich bei jeder Eingabe. Zeiten über 60 Sekunden werden in
Minuten und Sekunden eingegeben, Dezimalzahlen mit Komma oder Punkt.

Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder
gespeichert noch übertragen.

---

## Annahmen & Grenzen

Unverbindliche Modellrechnung, keine amtliche Auswertung. Ersetzt keine
ärztliche Beratung.

- **Basis-Fitness-Test:** Punkte linear zwischen den veröffentlichten
  Ankerwerten – Pendellauf `1000 − 15 × s` (60 s = 100, 40 s = 400),
  Klimmhang `75 + 5 × s` (5 s = 100, 45 s = 300, 65 s = 400), 1000-m-Lauf
  `100 + (390 − s) / 0,55` (6:30 = 100, 3:45 = 400). Zuschläge auf die Punkte:
  Frauen +15 % (Läufe) bzw. +40 % (Klimmhang), ab 36 Jahren +0,5 % je Jahr
  über 35. Die Mindestleistungen gelten unabhängig von Alter und Geschlecht.
  Eine amtliche Gesamtnote gibt es nicht; die offizielle Punktetabelle ist
  nicht veröffentlicht, einzelne Angaben weichen ab.
- **Cooper-Test:** Normtabelle auf Grundlage von Cooper (1968); veröffentlichte
  Tabellen unterscheiden sich teils. VO₂max-Schätzung
  `22,351 × km − 11,288`.
- **Sportabzeichen:** Leistungskatalog Erwachsene des DOSB, gültig ab 2024,
  unverändert bis einschließlich 2027; Ausschnitt 18–54 Jahre, klassische
  Disziplinen ohne erweiterten Leistungskatalog und Gerätturnen. Bronze 1,
  Silber 2, Gold 3 Punkte; Abzeichen Bronze 4–7, Silber 8–10, Gold 11–12
  Punkte, jede Gruppe mindestens Bronze, dazu der Schwimmnachweis.

Stand: Dezember 2026. Quellen: bundeswehr.de (Basis-Fitness-Test,
Karrierecenter Mainz, Stand 01.09.2025), deutsches-sportabzeichen.de
(Leistungskatalog Erwachsene, Prüfungswegweiser 2026).

Privates Angebot – kein offizielles Angebot der Bundeswehr oder des Deutschen
Olympischen Sportbundes.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Fortschrittsbalken als Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten. Siehe [LICENSE](LICENSE).
[Übersicht & Datenschutz](https://btm404.github.io/)
