# Roseggerstraße 9, Kirchheim unter Teck, Wohnung Nr. 4 (1. OG rechts)

Stand: 7. Fassung, 17.12.2026, angepasst für Florian Bader

Diese Fassung ist auf Florian Bader zugeschnitten (Rechner mit seinen
Konditionen, Übergang 01.03.2027). Die allgemeine Fassung für andere
Interessenten ist die 6. Fassung. Beide nicht im selben Repository
überschreiben.

## Was in diesem Ordner liegt

    index.html          das Exposé
    bilder/             18 Bilddateien, vom Exposé eingebunden
    unterlagen/         18 PDF, über die Downloadkarten verlinkt

Alle drei müssen beieinander bleiben. Fehlt "bilder", zeigt die Seite keine
Fotos. Fehlt "unterlagen", funktionieren die Downloads nicht.

## Änderungen in der 7. Fassung (für Florian Bader)

- Rechner startet mit Florians Konditionen: ohne Eigenkapital, 4,70 % Zins,
  1,00 % Tilgung. Infotext zum Zins entsprechend angepasst.
- Übergang zum 01.03.2027. Das Modell zählt ab März 2027, die Miete von
  579,60 € gilt ab dem ersten Monat (`stufeM:0`). Erhöhungen zu Beginn des
  4., 7. und 10. Jahres.
- Rücklage für das Sondereigentum 12.240 € statt 8.220 €: 160 € (März 2027
  bis Feb. 2030), 120 € (bis Feb. 2033), 60 € (bis Feb. 2036). Im Modell
  `sub:[0, 160, 120, 60, 0]`, Index 0 ungenutzt. Überall im Exposé
  angepasst (Kapitel 03, 06, 11, Faktenliste, Übersicht).
- Monatsrechnung zeigt den ersten Monat ab März 2027 mit 579,60 € Miete und
  160 € Entnahme. Funktionen `miete1()` und `sub1()` neu, damit
  Monatsrechnung und Steuersatz den ersten Monat nach dem Übergang verwenden.
- Mieterhöhung: Stand offen benannt ("Verlangen gestellt, Zustimmung des
  Mieters steht noch aus"). Was bei einer Ablehnung passiert, steht bewusst
  noch nicht im Exposé.
- Neuer Absatz zum Vorkaufsrecht des Mieters (§ 577 BGB) in Kapitel 02.
- Kapitel 11 (Ablauf): fester Übergang 01.03.2027 statt "acht Wochen ab
  heute", Voraussetzung ist der schriftliche Verzicht des Mieters auf sein
  Vorkaufsrecht. Das Datumsskript am Ende ist noch vorhanden, greift aber
  nicht mehr.
- Lohnsteuer-Tipp korrigiert: Freibetrag erst ab dem Kalenderjahr nach der
  Anschaffung (§ 39a Abs. 1 Nr. 5 mit § 37 Abs. 3 EStG), hier ab 2028,
  Vorteil 2027 über die Steuererklärung.
- Neues Kapitel 07 "Übersicht" mit acht Vorteilen wie bei der Nr. 5,
  Homeday Ø 4.150 €/m² (Abruf Oktober 2026), Provisionsersparnis 6.854 €.
  Folgende Kapitel umnummeriert: 08 Modernisierung, 09 Unterlagen,
  10 Finanzierung, 11 Ablauf, 12 Kontakt.
- Trust-Leiste: 107 Bewertungen statt 101.
- Kontakt: Hintergrund wie bei der Nr. 5 ("über 100 Wohnungen", seit 2024
  hauptberuflich) statt "79 Einheiten".

## Nachtrag zur 6. Fassung

- unterlagen/04_Modernisierungsuebersicht.pdf durch die korrigierte Fassung
  "1. Obergeschoss rechts" ersetzt, Dateigröße in der Liste `DOKS`
  angepasst (s:146778).

## Änderungen in der 6. Fassung (Gesamtdurchsicht)

- Tipp Lohnsteuer-Ermäßigung: Antrag direkt nach dem Kauf möglich, ab wann
  der Freibetrag gilt, legt das Finanzamt fest (§ 37 Abs. 3 EStG sieht
  Vermietungsverluste erst ab dem Folgejahr vor), Pflicht zur
  Steuererklärung.
- Einleitung: "Steuervorteile durch eine erhöhte Abschreibung" statt
  "spürbarer Steuerersparnis".
- Einheitlich "Erhaltungsrücklage" für die WEG-Rücklage, damit sie nicht mit
  der Rücklage für das Sondereigentum verwechselt wird.
- Rechner und Cashflow-Tabelle: Obergrenze heißt "angesetzte Miete von
  935 €", Tabellenspalte "Entnahme".
- Kapitel 07: "zur dann zulässigen Miete" statt "aktuellen Marktmiete".
- Finanzierung: doppelten Satz zum Bankkontakt entfernt.

## Änderungen in der 5. Fassung

- Erhaltungsrücklage WEG: 7.000 €, ca. 1.000 € je Einheit. Rücklage für
  das Sondereigentum davon klar abgegrenzt.
- "Balkon und Stellplatz" entfernt, Mieter "sehr zuverlässig und sauber".
- Mietpreisbremse auf einen Satz gekürzt.
- Kapitel 07: Hinweis auf 15-Prozent-Grenze und Standardhebung, Renovierung
  auch ohne Standardhebung möglich.
- Steuerformulierungen vorsichtiger ("laut Gutachten", "rechnerisch",
  "mehr als zehn Jahre", Rücklage als Annahme der Beispielrechnung).
- Tipp Lohnsteuer-Ermäßigungsantrag in Kapitel 06.
- Rechner: Zins 4,40 bis 5,50 %, Zins, Tilgung und Steuersatz auf zwei
  Nachkommastellen, Zins, Tilgung, Steuersatz und Einkommen auch per
  Eingabefeld.
- Finanzierung ohne Mail-Button, "besprechen wir persönlich".
- WhatsApp- und Mailtexte im Kontakt per Du ("Hallo liebe Doro").

## Änderungen in der 4. Fassung (rechtliche Durchsicht)

- Trust-Leiste: "persönliche Begleitung beim Kauf" statt "Immobilienberatung",
  "40+ Kapitalanleger haben bei uns Immobilien gekauft".
- Miete: "ab 01.03.2027 kann die Kaltmiete um 15 % auf 579,60 € steigen,
  das Mieterhöhungsverlangen führt der Verkäufer durch".
- Kapitel 03 und 07: Hinweis auf die Mietpreisbremse in Kirchheim, 935 € als
  Annahme nach Modernisierung, Überschrift ohne Betrag.
- Bilder: jedes Innenbild mit "KI-Visualisierung" gekennzeichnet, Hinweis
  neu formuliert.
- Energieausweis mit Pflichtangaben nach § 87 GEG in der Faktenliste.
- Erhaltungsrücklage: 7.000 € auf dem WEG-Konto.
- Finanzierung ohne Namen: lokale Banken, Kontakt über uns, Mail an
  d.hahn@. Kein Platzhalter für die Exposé-Adresse mehr nötig.
- Tippfehler "Schlüsselübergabe".

## Änderungen in der 3. Fassung

- Rücklage passend zur Kaufvertragsklausel beschrieben: mitverkauft, nur für
  das Sondereigentum (Reparaturen, Zahlungsverpflichtungen), keine
  Erhaltungsrücklage der WEG. Kein Bezug mehr zur Miete.
- Abschreibungsbasis vorsichtig gekürzt: 192.000 € minus Rücklage 8.220 € =
  183.780 €, plus 7 % Nebenkosten = 196.645 €, minus Boden 40.278 € =
  156.367 € (76,11 % der Gesamtinvestition), AfA 8.230 € im Jahr.
- Monatsrechnung: Entnahme aus der Rücklage steht nach den Kosten.
- 15-Prozent-Grenze in Kapitel 07 angepasst (rund 23.500 €).

## Änderungen in der 2. Fassung

- Einleitung oben gekürzt, "40+ Kapitalanleger".
- Kapitel 02: Text über die ganze Breite, Fakten darunter in drei Spalten,
  ohne Flächen je Raum, ohne Kaution, Hausgeld gesamt und Miete ab März.
  Baujahr: 1906, Umbau und Aufstockung 1970.
- Bildhinweis: Innenbilder mit KI erstellt, Mieter wünscht keine Fotos.
- Grundriss ohne Bildunterschrift, Text mit Nutzen für den Käufer.
- Kapitel 03: neuer Mietspiegel ab Dezember 2026. "Mietsubvention" heißt
  jetzt überall "Rücklage für Ihr Sondereigentum".
- Kapitel 04: Sondereigentumsverwaltung pauschal 40 € brutto, Empfehlung,
  die ersten Wohnungen selbst zu verwalten.
- Rechner: Sollzins startet bei 4,4 %, Wertsteigerung bis 4 %. Ergebnisse
  erscheinen erst nach Klick auf "Ergebnis anzeigen", danach live. Der
  Tilgungsanteil nach zehn Jahren im Infofeld rechnet jetzt mit.
- Kapitel 06: ohne Gutachtendatum und ohne Abschreibungsbetrag im Text.
- Kapitel 07: kürzer, Kostenrahmen netto/brutto nach abgerechneten Kosten
  der Nr. 1, Kontakte zu Generalunternehmern nach dem Kauf.
- Kapitel 09: Volksbank Mittlerer Neckar, Stefan Schleich, Rücksprache
  mit oder ohne Eigenkapital, Bank-Exposé. Möglichmacher entfernt.
- Kapitel 10: Übergang acht Wochen ab heute, auf den nächsten
  Monatsersten gerundet, rechnet sich bei jedem Aufruf neu.
- Rechtliche Hinweise gekürzt.

## Vor der Veröffentlichung prüfen

1. **Abschreibungsbasis.** Die 3. Fassung hat die Rücklage von der
   Abschreibungsbasis abgezogen (156.367 €, 76,11 %). Die index.html rechnet
   aber ohne Abzug mit 165.162 € (80,39 %, `geb:0.803943`), AfA 8.693 € im
   Jahr. Die Nr. 5 rechnet ebenfalls ohne Abzug. Mit Abzug der neuen
   Rücklage von 12.240 € wären es 152.065 € (74,02 %) und 8.003 € AfA im
   Jahr. Entscheiden und mit dem Steuerberater abstimmen.

2. **Mieterhöhung.** Zustimmung des Mieters zu 579,60 € ab 01.03.2027 steht
   aus. Sobald sie vorliegt, den Satz in Kapitel 02 auf "Der Mieter hat
   zugestimmt" ändern. Bei Ablehnung: Ausgleich im Kaufvertrag regeln.

3. **Vorkaufsrecht.** Mieter hat signalisiert, nicht zu kaufen. Schriftlichen
   Verzicht direkt nach der Beurkundung einholen.

4. **Böden.** "Die Böden hat der Mieter 2014 erneuert": klären, wem sie
   gehören. Gehören sie dem Mieter, Boden (ca. 70 € netto je m²) in den
   Kostenrahmen Kapitel 08 aufnehmen.

5. **Mietspiegel.** Kapitel 03 sagt, dass die Werte des Kirchheimer
   Mietspiegels gestiegen sind. Mit Zahl belegen. Außerdem prüfen, ob
   9,26 €/m² zum neuen Mietspiegel vom Dezember 2026 passen.

6. **Aussage zum Mieter.** "Sehr zuverlässig und hält die Wohnung sauber"
   sollte belegbar sein (Zahlungseingänge).

7. **Excel "1. OG rechts.xlsx".** Rücklage auf 12.240 € und die neue
   Staffel ab März 2027 übertragen. Abschreibungsbasis nach Punkt 1.

8. **Banken.** Die Aussage, dass lokale Banken das Objekt geprüft,
   eingewertet und Finanzierungsbereitschaft signalisiert haben, muss
   belegbar sein.

Erledigt aus der 6. Fassung: Homeday-Wert (Kapitel 07), Zahl im
Kontaktbereich, Bildhinweis, Modernisierungsübersicht, Kostenrahmen
unverändert.

## Zahlengrundlage

    Kaufpreis                    192.000 €     3.069 €/m²
    Erwerbsnebenkosten 7 %        13.440 €
    Grund und Boden               40.278 €     56,7294 m² × 710 €
    Abschreibungsbasis           165.162 €     80,39 %, ohne Abzug der Rücklage
    Restnutzungsdauer            19 Jahre      BeMa, 09.08.2026, AZ-R-2026-1154
    Nettokaltmiete                   504 €     ab 01.03.2027 579,60 € (Zustimmung offen)
    Hausgeld nicht umlegbar           60 €     kalkuliert
    Instandhaltungsrücklage        56,29 €     im Modell 57 €
    Sondereigentumsverwaltung         40 €     brutto, pauschal
    Miete nach Modernisierung        935 €     Annahme, Mietpreisbremse beachten

Rücklage für das Sondereigentum 12.240 €: 160 € (März 2027 bis Feb. 2030),
120 € (bis Feb. 2033), 60 € (bis Feb. 2036). Im Modell
`sub:[0, 160, 120, 60, 0]`, `stufeM:0`. Die Cashflow-Tabelle beginnt im
März 2027 und zeigt die vollen 12.240 €.

Standardwerte: ohne Eigenkapital (Darlehen 205.440 €), 4,7 % Zins, 1,0 %
Tilgung, 42 % Steuersatz, 2 % Wertsteigerung. Ergebnis: 70,72 € im ersten
Monat, 18 € bis 69 € je Monat in Jahr 1 bis 10, Cashflow zehn Jahre
5.374 €, Ergebnis nach zehn Jahren 60.143 €. Eigenkapitalrendite ohne
Eigenkapital nicht ausgewiesen. Zum Vergleich Nr. 5 mit denselben
Konditionen und Übergang 01.03.2027: 53 € je Monat im ersten Jahr,
5.892 € Cashflow, 60.143 € gegen 59.805 € Ergebnis.

## Bilder und Unterlagen

Innenbilder und markierte Hausansicht aus `04_Fotos/Besichtigung/1. OG
rechts`. Titelbild, Garten, Logos, Porträt und die Bilder der Nr. 1 aus dem
Paket der Nr. 5. Das Möglichmacher-Logo ist entfernt. Grundriss als
Ausschnitt aus dem Aufteilungsplan, Blatt 1. OG.

Unterlagen unverändert gegenüber der 1. Fassung. Nicht enthalten:
Grundbuchauszug, Mietvertrag, Mieterhöhung, Restnutzungsdauergutachten,
Herleitung der Kaufpreisaufteilung.

## Hochladen

Eigenes Repository anlegen, index.html, bilder und unterlagen zusammen
hochladen, die index.html ganz oben. Settings, Pages: "Deploy from a
branch", Branch `main`, Ordner `/ (root)`.
