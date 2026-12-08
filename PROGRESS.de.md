# Arbeitsstand

[English](PROGRESS.md) · **Deutsch** · [Español](PROGRESS.es.md) · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Zurück zur README](README.de.md)

Diese Seite zeigt, woran gerade gearbeitet wird, auf welche Probleme die Entwicklung gestoßen ist und wie sie gelöst wurden. Einträge sind datiert und, wo möglich, mit Messwerten belegt. Status: *gelöst*, *in Arbeit*, *offen*.

Stand: 8. Dezember 2026

## Gerade in Arbeit

| Thema | Stand |
| --- | --- |
| Grafikkarten-Pausen von mehreren Sekunden im laufenden Gespräch | Ursache gefunden, Behebung im Bau (siehe unten) |
| Gesamttest der neuen Bausteine nach Gehirn-Vorbild (schneller Reflexweg, Rolle stabil halten, gemischte Gefühle, Charakterrichtung ohne Gefühlsanteile) | gebaut, Gesamttest läuft |
| Test des neuen Rechenprogramms im echten Gespräch | ausstehend |
| Messung der neuen Gefühlsrichtungen (Drang, Bindung an den Nutzer, Müdigkeit) | vorbereitet |
| Schlafmodus: Test im echten Gespräch (abends Einschlafen, Wecken aus dem Tiefschlaf) | gebaut, noch nicht getestet |
| Sprachnachrichten mit echtem Mikrofon | ausstehend |

## Probleme und Lösungen

| Datum | Problem | Lösung | Ergebnis | Status |
| --- | --- | --- | --- | --- |
| 08.12.2026 | Schreibtempo durch das Rechenprogramm begrenzt | Wechsel von llama.cpp zum Rechenprogramm [Strata](https://github.com/Niko1221/Strata), selbst für diese Grafikkarte (AMD RX 6700 XT) gebaut und so erweitert, dass die Gefühlssteuerung je Anfrage gesetzt werden kann; Vorausraten mehrerer Wortteile eingeschaltet | 69 bis 70 Wortteile/s statt 38,1 (1,8-mal so schnell), gleiches Modell, gleiche Fragen; erstes Wort im echten Chatweg 0,2 bis 0,9 s | gelöst |
| 08.12.2026 | Pausen von 6 bis über 60 s vor einer Antwort. Gemessen mit dem Zähler des Treibers: Der Grafiktreiber hält die Karte an, während Linux Speicher verdichtet oder auslagert, den die Karte mitbenutzt | Geplant in Anima: weniger und feste Ablageplätze für zurückgestellte Gespräche, beim Wechsel vorhandene Speicherblöcke wiederverwenden statt neuen Speicher anzufordern, Ablegen überspringen, wenn wenig Speicher frei ist. Ein größerer Puffer im Grafikspeicher wurde gemessen und hilft nicht | vorher: 32 bis 64 s Haltezeit je Testlauf; nachher: ausstehend | in Arbeit |
| 08.12.2026 | Die Charakterrichtung enthielt auch Gefühlsanteile und zog die Stimmung in eine Richtung | Gefühlsanteile aus der Charakterrichtung herausgerechnet | 78 % des Stilanteils bleiben; Gefühle wirken nur noch über ihre eigenen Richtungen | gelöst |
| 08.12.2026 | Neue Datendatei fürs Vorausraten (veröffentlicht am 07.12.) geprüft | Mit dem verwendeten Modell gemessen; die bisherige Datei bleibt | Trefferquote 56 % mit der neuen gegen 65 bis 69 % mit der bisherigen | gelöst |
| 08.12.2026 | Wartezeit vor der Nebenarbeit: Nach einer Pause antwortete Anima langsamer als während der Arbeit | Keine Wartezeit mehr nach einer Antwort; die Nebenarbeit beginnt sofort und wird durch eine neue Nachricht unterbrochen. Die Nachricht wird schon beim Tippen eingelesen | Einlesen beim Absenden 0,1 s | gelöst |
| 08.12.2026 | Absturz der Hilfeausgabe des Rechenprogramms (leerer Wert im Hilfetext) | Tritt nur bei der Hilfeausgabe auf, nicht im Betrieb; dokumentiert | | offen, ohne Einfluss auf den Betrieb |
| 08.12.2026 | Absturz des Hauptprogramms beim Herunterfahren: Ein Arbeitsfaden rechnete noch, nachdem das Modell freigegeben war | Ursache gefunden | | offen |
| 07.12.2026 | Ein Update des Grafiktreibers (Mesa) legte den Vulkan-Weg lahm: Die Grafikkarte wurde nicht mehr gefunden, weil zuerst eine ältere Systembibliothek geladen wurde | Das Programm lädt die richtige Bibliothek jetzt vor allen anderen Teilen | Grafikkarte wird wieder gefunden, keine weiteren Ausfälle | gelöst |
| 07.12.2026 | Kein echter Schlaf: Das Ruhebedürfnis war eine Formel, keine Folge dessen, was am Tag passiert ist | Schlafmodus in drei Stufen gebaut: eine Warteschlange unverarbeiteter Erlebnisse, die am Tag wächst und im Schlaf wirklich abgearbeitet wird (einordnen, verdichten, abgleichen, starke Gefühle entschärfen, verblassen); Schlafzyklen mit Phasen; Träume werden mit Herkunft gespeichert, nie als Tatsache | an echten Daten geeicht: 21 Uhr 74 %, 23 Uhr 91 %, Mitternacht 100 % | gelöst; Test im echten Gespräch ausstehend |
| 07.12.2026 | Beim Bau des Schlafmodus zwei alte Fehler gefunden: Das Ruhebedürfnis zählte im Schnellweg seit 02.12. nicht mehr mit, die Tageslast hing seit 01.12. auf "schläft" | Beide behoben | Werte bewegen sich wieder | gelöst |
| 06.12.2026 | Das Gedächtnis kam beim Antworten nicht an: Gedächtniswerkzeug in 4 von 51 Antworten genutzt, Tätigkeiten aus der freien Zeit im Gespräch unbekannt, Datumsangaben gingen verloren ("gestern") | Tatenbuch, das das Programm selbst schreibt, Behauptungs-Prüfer, Uhrzeit an jeder Nachricht, Abruf nach Sinn, dauerhaftes Regelbuch, Zusammenfassung beim Ausschalten | 29 von 29 automatischen Tests | gelöst; Test im echten Gespräch ausstehend |
| 06.12.2026 | Erster Test der Selbstverbesserung: Anima antwortete sich selbst, drei Nachreichungen zu einer Antwort, interne Feldnamen sichtbar | Höchstens eine Nachreichung je Antwort; keine Nachreichung, wenn die Sache im Gespräch schon geklärt ist; Felder sauber abgeschnitten | keine Wiederholung in Folgetests | gelöst |
| 04.12.2026 | Erstes Wort im Gespräch nach 41 bis 45 s, Ausreißer bis 51 s. Antworten mit Gefühl wurden ohne Gefühl nachgelesen, der Erinnerungsabruf blockierte die Antwort | Gefühlszustand beim Nachlesen behalten, Abruf erst nach einer Ruhezeit, Gespräch beim Mitlesen an seinem Platz behalten | Median 1,1 s (06.12., 34 Antworten) | gelöst |
| 04.12.2026 | Starthänger: Ausschalten kurz vor einem Start ließ das Programm endlos warten | Start wartet, bis das Ausschalten fertig ist, und zeigt den aktuellen Schritt und den Grund eines Abbruchs | | gelöst |
| 04.12.2026 | Bei starkem Gefühl stand eine interne Denk-Markierung wörtlich in der Antwort | Markierung in der Ausgabe gesperrt | | gelöst |
| 04.12.2026 | Rückkehr aus der freien Zeit ins Gespräch dauerte 21 s | Getrennte Arbeitsbereiche für Gespräch und Nebenarbeit | 1,8 s | gelöst |
| 03.12.2026 | llama.cpp ignorierte Steuervektoren beim Aufbau von Qwen 4 | Unterstützung in llama.cpp ergänzt | am 05.12. als [Pull Request 33786](https://github.com/ggml-org/llama.cpp/pull/33786) übernommen | gelöst |
| 03.12.2026 | Im Arbeitsspeicher festgehaltene Modellteile wurden durch Testläufe in den komprimierten Auslagerungsspeicher geschoben; das System hing | Festhalten nur noch in einem Speicherbereich, der vom Auslagern ausgenommen ist | keine weiteren Hänger dieser Art | gelöst |
| 02. bis 03.12.2026 | Das Modell passt nicht in den Grafikspeicher; Modellteile mussten von der SSD gelesen werden (6,5 bis 8,2 Wortteile/s) | Die meistgenutzten Modellteile bleiben im Arbeitsspeicher und werden schon beim Tippen vorgeladen | erstes Wort 0,6 s; 8,6 Wortteile/s; diese Teile decken 98 % der Experteneinsätze | gelöst, später durch Qwen 4 abgelöst |

## Bekannte Grenzen des aktuellen Aufbaus

- Mit dem neuen Rechenprogramm sind Bildeingabe und kleine Zusatzgewichte noch nicht verfügbar; dafür bleibt das bisherige Rechenprogramm per Umschalter erhalten.
- Die Fehlererkennung im Chat, die die Selbstverbesserung auslöst, ist noch nicht an echten Gesprächen geeicht.
