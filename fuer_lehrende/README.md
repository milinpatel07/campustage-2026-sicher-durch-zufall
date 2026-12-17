# Hinweise für Lehrende

Notebooks *Objekterkennung: Konfidenzwert und Schwellenwert* und *Sicher durch Zufall? Wie viel Testen reicht?*

---

## Lernziele

Nach der Arbeit mit den Notebooks können die Teilnehmenden

1. erklären, was ein Konfidenzwert aussagt und warum der Schwellenwert eine menschliche Entscheidung ist,
2. Fehlverhalten der Objekterkennung nach seiner Ursache unterscheiden, zum Beispiel funktionale Unzulänglichkeit oder Angriff,
3. diese Ursachen den einschlägigen Normen zuordnen,
4. begründen, warum fehlerfreie Tests allein keinen Sicherheitsnachweis darstellen (Vertiefung).

## Aufbau des Notebooks Objekterkennung

Jeder Schritt hat eine Aufgabe. Die Zellen lassen sich einzeln von oben nach unten ausführen, etwa beim Vorführen,
oder alle zusammen über *Laufzeit → Alle ausführen*. Spätere Schritte aktualisieren sich, wenn Foto, Zählung oder
Schwellenwert geändert werden.

| Schritt | Aufgabe der Teilnehmenden |
|---|---|
| 0 · KI-Modell laden | Die Zelle ausführen, warten, bis „Bereit“ erscheint |
| 1 · Foto | Foto wählen, Personen zählen. Die eigene Zählung ist die Referenz. |
| 2 · Erkennung | Erkennungen und Konfidenzwerte ablesen; verworfene Kandidaten knapp unter dem Schwellenwert sind grau gestrichelt |
| 3 · Schwellenwert | Mit dem Regler übersehene Personen und Fehlalarme im Bild suchen, einen Wert festlegen und in einem Satz begründen |
| 4 · Schlechte Sicht | Bedingung und Stärke wählen; das Bild wird sofort neu berechnet |
| 5 · Muster | Person und Mustergröße wählen, zufälliges und berechnetes Muster vergleichen |
| Abschluss | Eigene Ergebnisse anzeigen, Fachbegriffe |

Für den Konfidenzwert gibt es keine lesbare Formel; er ergibt sich aus Millionen gelernter Parameter.
Lesbar ist nur die Regel, die Menschen festlegen: Eine Erkennung zählt, wenn Konfidenzwert ≥ Schwellenwert.

## Was mit dem Beispielbild zu erwarten ist

- Auf dem Bild sind vier Personen, zwei davon nur teilweise sichtbar am Bildrand. Die Zählungen weichen deshalb oft voneinander ab.
  Das ist ein guter Einstieg in die Frage, was als Referenz gilt.
- Mit der Voreinstellung des Schwellenwerts wird die Person am linken Bildrand nicht erkannt.
  Unter den verworfenen Kandidaten erscheint sie knapp unter dem Schwellenwert. Ob sie zählt, hängt allein vom Schwellenwert ab.
- Mit einem niedrigeren Schwellenwert werden alle Personen erkannt, mit einem sehr niedrigen entstehen Fehlalarme.
- Welche Sichtbedingung am stärksten wirkt, hängt von Bild und Schwellenwert ab. Die Texte im Notebook passen sich dem Ergebnis an.
- Das zufällige Muster senkt den Konfidenzwert nur wenig. Das gezielt berechnete Muster gleicher Größe senkt ihn meist unter den Schwellenwert.
  Bei kleinen Mustern gelingt das nicht in jedem Lauf; die Voreinstellung ist deshalb etwas größer gewählt.
- Das berechnete Muster entsteht schrittweise aus einem zufälligen Anfangsmuster. Die Werte unterscheiden sich deshalb von Lauf zu Lauf,
  ebenso zwischen Paketversionen und Laufzeitumgebungen. Für Folien oder Unterlagen die Werte aus einem eigenen Lauf verwenden
  und als Beispiel kennzeichnen.

## Einsatzmöglichkeiten

- **Eigenständig**, etwa in einer Übung oder zum Selbststudium.
- **Als Station in einem Workshop**, zum Beispiel neben einer praktischen Station mit einem Fahrzeug, das nach einer festen Regel bremst.
  Der Vergleich zeigt den Unterschied zwischen einer festen Regel, die sich lesen und prüfen lässt, und einem KI-Modell,
  dessen Verhalten sich aus Trainingsdaten ergibt. Ein Foto aus der Fahrzeugkamera kann in Schritt 1 hochgeladen werden.
- **Zur Vertiefung oder Nachbereitung:** das Notebook *Wie viel Testen reicht?*

Ein Google-Konto pro Zweiergruppe genügt.

## Fragen für die Nachbesprechung

- Was sagt ein Konfidenzwert aus, und wann darf man ihn als Wahrscheinlichkeit lesen?
- Wer legt den Schwellenwert fest, und wie wird er begründet?
- Warum gibt es keinen Schwellenwert, der weder Personen übersieht noch Fehlalarme erzeugt?
- Bei Nebel werden Personen schlechter erkannt. Welche Möglichkeiten gibt es außer einem anderen Schwellenwert?
- Ein Fahrzeug bremst nicht vor einer Person. Lässt sich allein an diesem Verhalten erkennen, ob ein Sensor ausgefallen ist oder ein Angriff vorliegt?
- Ein gezielt berechnetes Muster führt dazu, dass eine Person nicht erkannt wird. Betrifft das Safety, Cybersecurity oder beides?
- Ein System hat viele Tests ohne Fehler bestanden. Ist es damit sicher? Welcher Nachweis fehlt für eine Freigabe?

## Bewusste Vereinfachungen

- Schritt 3 vergleicht nur die **Anzahl** gemeldeter Personen mit der eigenen Zählung und fordert dazu auf, im Bild nachzusehen. Welcher Kasten ein Fehlalarm ist, entscheiden die Teilnehmenden selbst.
- Nebel, Regen und Dunkelheit sind **vereinfacht simuliert**. Echte Bedingungen, etwa Blendung durch Scheinwerfer, sind anspruchsvoller.
- Der **Konfidenzwert** ist ohne Kalibrierung keine Wahrscheinlichkeit. Vertiefung: `06_AI_Safety/notebooks/04_calibration_reliability.ipynb`.
- Der **gezielte Angriff** ist digital und setzt die genaue Kenntnis des inneren Aufbaus des KI-Modells voraus.
  Physische Angriffe sind in der Forschung gezeigt worden (Eykholt et al., 2018; Thys et al., 2019), aber deutlich schwerer umzusetzen.
- Die **Zuordnung der Ursachen zu Normen** ist vereinfacht. Ein Fehler des KI-Modells kann auch nach ISO 21448 behandelt werden.
- Ein Fahrzeug entscheidet nicht anhand eines einzelnen Bildes. Reale Systeme kombinieren mehrere Sensoren und werten mehrere aufeinanderfolgende Bilder aus.

## Probleme und Lösungen

| Problem | Lösung |
|---|---|
| Notebook lädt nicht | Prüfen, ob das Gerät mit einem Netz mit Internetzugang verbunden ist, nicht etwa mit dem WLAN eines Fahrzeugs |
| Schaltflächen reagieren nicht | Prüfen, ob unter *Vorbereitung* „Bereit“ steht; sonst *Laufzeit → Alle ausführen* |
| Meldung „Es ist ein Fehler aufgetreten“ | Die betreffende Zelle mit ▶ erneut ausführen |
| Eigenes Foto lässt sich nicht hochladen | Mit dem Beispielbild weiterarbeiten |
| Schritt 5 zeigt keine Person | Auf dem Foto wird keine Person erkannt; in Schritt 1 ein anderes Foto wählen |
| Kein Google-Konto vorhanden | Zu zweit an einem Gerät arbeiten |

---

*English summary: The object detection notebook (German, no coding) lets participants set and justify the detection threshold
of a trained object detector, test it under simulated poor visibility and compare a random pattern with a computed adversarial
pattern of the same size. The same failure, a missed person, can have different causes (component failure, functional
insufficiency, attack), which fall under different standards. The follow-up notebook covers random testing, the rule of three
and systematic edge-case search.*
