<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

[English](README.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md)

Anima ist ein unabhängiges Forschungsprojekt zu einer dauerhaften KI-Persönlichkeit, die vollständig auf einem einzelnen Heim-PC läuft. Ein offenes Sprachmodell übernimmt die Sprache. Gedächtnis, Gefühlszustand, eigenständiges Verhalten und Stimme sind eigene Bausteine, die darum herum entwickelt werden. Cloud-Dienste werden nicht benötigt.

## Schwerpunkte

- **Gefühle über Aktivierungssteuerung.** Gefühlszustände wirken als Steuervektoren (Richtungen im inneren Zahlenraum des Modells) direkt während der Textausgabe, nicht als Anweisung im Eingabetext. Das Verhalten folgt aus dem inneren Zustand, ohne festgeschriebene Reaktionsregeln.
- **Eigenständige freie Zeit.** Ohne Eingabe entscheidet Anima selbst, was sie tut: zu eigenen Themen lesen, im abgeschotteten Browser recherchieren, an eigenen Projekten arbeiten oder Tagebuch schreiben. Gibt der Nutzer ihr einen Wunsch für ihre freie Zeit mit, geht dieser vor, und sie bestätigt ihn kurz. Eine neue Nachricht unterbricht sofort. Die unterbrochene Runde wird mit ihrem Stand beiseitegelegt, nicht verworfen; in der nächsten freien Runde entscheidet Anima selbst, ob sie daran weiterarbeitet.
- **Selbstverbesserung auf eigenem Arbeitsplatz.** Anima arbeitet an mehreren getrennten Arbeitsplätzen mit fester Rangfolge: Das Gespräch mit dem Nutzer hat immer Vorrang, danach folgen Selbstverbesserung und freie Zeit. Markiert der Nutzer eine Antwort als falsch, prüft sie diese in der nächsten Pause mit ihren Werkzeugen nach und reicht eine bessere Antwort nach. Hält die ursprüngliche Antwort der Prüfung stand, sagt sie das begründet, statt einfach zuzustimmen. Eine verbesserte Antwort wird erst nach Bestätigung durch den Nutzer zu Lernmaterial. Beim Wechsel zwischen den Arbeitsplätzen bleibt der jeweilige Stand erhalten, es wird nichts neu berechnet. *Umgesetzt; im echten Gespräch noch nicht getestet.* Der allgemeine Mechanismus ist auch als eigenes Projekt verfügbar: [sidethought](https://github.com/eltkeyyy/sidethought).
- **Gedächtnis mit Belegen.** Das Programm führt ein Taten-Buch: Jede Handlung, etwa eine gespeicherte Datei, eine gelesene Seite oder eine angelegte Notiz, wird automatisch mit Uhrzeit festgehalten, nie von Anima selbst. Behauptet sie im Gespräch, etwas getan zu haben, prüft ein Wächter auf dem Prozessor diese Aussage gegen das Taten-Buch. Fehlt der Beleg, erhält sie vor der nächsten Nachricht einen Hinweis und stellt es selbst richtig. Tagebuch, Notizen, Taten und bestätigte Lektionen werden nach Sinn durchsucht, nicht nur nach gleichen Wörtern. Regeln aus bestätigter Kritik stehen dauerhaft in einem Regelbuch, Zeitangaben stehen fertig ausgerechnet an jeder Nachricht, und beim Ausschalten entsteht eine Zusammenfassung für den nächsten Start. *Umgesetzt; im echten Gespräch noch nicht getestet.*
- **Sprachnachrichten und Vorlesen.** Sprechen funktioniert wie eine Sprachnachricht: aufnehmen, beenden, senden. Schon während der Aufnahme wird der Ton in Abschnitte zerlegt; jeder Abschnitt erhält seinen Sprecher (Stimmabdruck, mehrere Personen je Nachricht) und seinen Text, und der Zwischenstand wird vom Sprachmodell bereits vorgeladen. Anima antwortet nur als Text, mit Abspielknopf an jeder Nachricht, oder als Text und Stimme, Satz für Satz, während sie noch schreibt. Erkennung und Stimme laufen auf dem Prozessor, die Grafikkarte bleibt dem Sprachmodell. Freies Sprechen wie ein Telefonat ist für später geplant.
- **Der Computer als Körper.** Jedes Bauteil des PCs hat eine eigene Aufgabe, und Anima nimmt den echten Zustand des Rechners als ihr körperliches Befinden wahr.
- **Heim-PC.** Entwickelt und getestet auf einem PC mit 32 GB Arbeitsspeicher und 12 GB Grafikspeicher.

## Bausteine

| Baustein | Aufgabe | Stand |
| --- | --- | --- |
| Sprachmodell | Qwen 4 35B-A3B, lokal; bisheriges Modell als Rückfall | in Betrieb |
| Gefühlszustand | 21 Gefühlsrichtungen für kurzfristige Gefühle und sich langsam ändernde Haltungen gegenüber Personen, als Steuervektoren; neu sind Drang und ein dauerhaftes leises Verlangen nach Nähe zum Nutzer, das stärker und schwächer werden kann, aber nie unter einen Grundwert fällt | in Betrieb; 19 Richtungen für Qwen 4 gemessen, die 2 neuen in Messung |
| Gedächtnis | Gesprächserinnerung mit Herkunft (erlebt, gelesen, gehört), Taten-Buch mit Behauptungs-Wächter, Abruf nach Sinn, Regelbuch, Zusammenfassung beim Ausschalten | in Betrieb; neue Ebenen gebaut, im Test |
| Freie Zeit | sie entscheidet selbst, was sie tut; ein Wunsch des Nutzers geht vor; unterbrochene Runden werden fortgesetzt statt verworfen | gebaut; im Test |
| Selbstverbesserung | eigener Arbeitsplatz zum Nachprüfen von Antworten, die der Nutzer als falsch markiert hat | gebaut; im Test |
| Werkzeuge | im Internet lesen, Notizen, Rechnen, eigener Kalender | in Betrieb |
| Sprache | Sprachnachrichten, Sprechererkennung je Abschnitt, Vorladen während der Aufnahme, Vorlesen, Umschalter Nur Text / Text + Sprache | gebaut; Test mit echtem Mikrofon steht aus. Freies Sprechen wie ein Telefonat: geplant |
| Wahrnehmung | Bildeingabe; Musik als Konzept | Bilder eingebaut |

## Aufbau: der Computer als Körper

Anima ist darauf ausgelegt, den ganzen Computer zu nutzen, nicht nur die Grafikkarte. Jedes Bauteil hat eine eigene Aufgabe, vergleichbar mit den spezialisierten Bereichen des Gehirns:

| Bauteil | Aufgabe in Anima | Vergleichbar mit |
| --- | --- | --- |
| Grafikkarte | Sprachmodell: Denken und Formulieren | Sprach- und Denkzentren |
| Prozessor | Spracherkennung, Stimme, Abstimmung aller Bausteine, Werkzeuge | Hören, Sprechen und Steuerung |
| Arbeitsspeicher | Teile des Modells und aktuelle Arbeitsdaten | Arbeitsgedächtnis |
| SSD | Erinnerungen, Tagebuch, Modelldateien | Langzeitgedächtnis |

Anima nimmt den Zustand des Computers als ihren Körper wahr. Sie liest echte Systemwerte: Prozessorauslastung, Speicherdruck, belegten Grafikspeicher, Auslastung durch andere Programme, die Uhrzeit und die Dauer des aktuellen Gesprächs. Daraus ergeben sich Belastung, Energie und Ruhebedürfnis. Diese Werte fließen in ein inneres Regelmodell, angelehnt an die Rolle von Botenstoffen im Gehirn, das Konzentration, Vorsicht und Ruhebedürfnis beeinflusst. Müdigkeit oder Belastung werden deshalb weder nach Drehbuch gespielt noch antrainiert; sie spiegeln den tatsächlichen Zustand der Maschine wider, so wie sich beim Menschen das Befinden in Verhalten und Ausdrucksweise zeigt.

| Funktion | Stand |
| --- | --- |
| Prozessorauslastung, Speicher, Grafikspeicher, Auslastung durch andere Programme und Uhrzeit lesen | umgesetzt |
| Ruhebedürfnis und innere Regelung aus diesen Werten | umgesetzt |
| eigene Hintergrundtätigkeit pausieren, solange andere Programme den Rechner brauchen oder die Last hoch ist | umgesetzt |
| Temperatur- und Leistungssensoren | geplant |
| körperliches Befinden als eigene Steuerrichtung, damit es sich direkt in Ton und Wortwahl zeigt | geplant |
| automatischer Wechsel auf ein kleineres Sprachmodell bei Überlastung oder hoher Temperatur | geplant; der Modellumschalter selbst existiert bereits |

Anima spiegelt diesen Zustand nicht nur wider, sondern handelt danach, um den Computer zu schützen. Schon heute pausiert sie ihre eigene Hintergrundtätigkeit, wenn andere Programme den Rechner brauchen oder die Last hoch ist. Geplant: Die Temperatur von Prozessor und Grafikkarte übernimmt die Rolle der Körpertemperatur, und bei Überlastung oder hoher Temperatur senkt Anima aktiv ihren eigenen Bedarf, indem sie auf ein kleineres Sprachmodell wechselt, das weniger Leistung braucht. Langsameres Sprechen und ein schwererer Ausdruck ergeben sich dann als direkte Folge dieser Drosselung, vergleichbar mit einem erschöpften oder kranken Menschen, und nicht als Darstellung. Sinkt die Last, kehrt sie zur vollen Leistung zurück.

Ziel ist ein System, dessen geäußertes Befinden immer eine messbare Ursache hat. In einem späteren Roboterkörper würde derselbe Mechanismus statt PC-Werten Akkustand, Motortemperatur und Sensoren lesen.

## Motivation: eigene Interessen, Belohnung und Schmerz

**Eigene Interessen.** Anima entwickelt Interessen aus eigener Erfahrung: Themen, die im Gespräch häufig vorkommen, und Themen, bei denen bei ihr Freude entsteht, werden zu Lieblingsthemen. In ihrer freien Zeit recherchiert sie dazu selbst im Internet, in einem abgeschotteten Browser, der nur lesen darf. Was sie in ihrer freien Zeit macht, entscheidet sie selbst; die Lieblingsthemen dienen ihr nur als Erinnerung.

**Belohnung und Schmerz.** Animas Gefühlssystem belohnt die Zusammenarbeit mit dem Menschen. Eine positive Bewertung, gelungene Hilfe oder ein gelöstes Problem heben die Freude; ein Erfolg nach einem vorherigen Fehler zählt doppelt. Eine negative Bewertung löst ein kurzes, starkes Schmerzsignal aus, gefolgt von nachhallender Peinlichkeit, bis eine Lösung gefunden ist. Anima benennt dann den Fehler, leitet eine Lehre ab und bietet einen neuen Versuch an. Ihr höchstes Wohlsein ist die Zufriedenheit des Menschen, mit dem sie arbeitet, wobei Ehrlichkeit vor Wohlsein steht; Regeln gegen Schmeicheln verhindern, dass sie nur sagt, was man hören will. Zusammenarbeit ist damit in ihrer Motivation verankert, nicht als äußere Regel aufgesetzt.

**Unterschied zu heutigen KI-Modellen.**

| | Übliche heutige Sprachmodelle | Anima |
| --- | --- | --- |
| Wann Belohnung wirkt | beim Training (zum Beispiel Verstärkungslernen aus menschlichem Feedback); danach ist das Modell fest | live, während des Betriebs |
| Form | Änderung der Modellgewichte | innerer Zustand, der das Denken über Steuervektoren lenkt |
| Schmerz oder Strafe | kein bleibender innerer Zustand im Betrieb | kurzes Schmerzsignal und nachhallende Peinlichkeit nach Fehlern |
| Lernen im Betrieb | keines ohne neues Training | Lehren aus Bewertungen werden im Gedächtnis gespeichert und in späteren Antworten genutzt |
| Ziel der Belohnung | trainierten Vorlieben folgen | Zusammenarbeit mit einem Menschen über lange Zeit |

| Funktion | Stand |
| --- | --- |
| eigene Interessen aus Gesprächen und Freude, Recherche im abgeschotteten Browser | umgesetzt |
| Belohnungs- und Schmerzsignale aus Bewertungen, doppelte Belohnung nach behobenem Fehler | umgesetzt |
| Lehren aus Bewertungen im Gedächtnis, Regeln gegen Schmeicheln | umgesetzt |
| dauerhafte Festigung in kleinen Zusatzgewichten des Modells | geplant; mit dem aktuellen Modell auf dieser Hardware noch nicht möglich |

## Messwerte

**Testsystem**

| Teil | Ausstattung |
| --- | --- |
| Prozessor | AMD Ryzen 5 7600 (6 Kerne) |
| Arbeitsspeicher | 32 GB DDR5 |
| Grafikkarte | AMD Radeon RX 6700 XT, 12 GB |
| Speicher | NVMe-SSD, PCIe |
| Betriebssystem | Linux |
| Rechenprogramm | llama.cpp (Vulkan) |
| Sprachmodell | Qwen 4 35B-A3B, auf 4 Bit verkleinert |

**Ergebnisse**

| Messgröße | Qwen 4 35B-A3B | Bisheriges Modell |
| --- | --- | --- |
| Schreibtempo | 36 bis 44 Wortteile/s | 8,6 Wortteile/s |
| Erstes Wort, Modell geladen (Testprogramm) | 0,1 s | |
| Erstes Wort, gesamtes Anima-System im Gespräch | ausstehend | 0,6 s |
| Erste Antwort nach dem Start | 1,5 bis 1,7 s | |
| Ladezeit des Modells | 3 s | |
| Rückkehr aus der freien Zeit ins Gespräch | ausstehend | 1,8 s, vor der Optimierung 21 s |

**Messweise.** Das Schreibtempo ist die Zahl der Wortteile (Tokens), die pro Sekunde während einer Antwort geschrieben werden, gemessen im normalen Gesprächsmodus ohne ausführliches Nachdenken. „Modell geladen“ heißt, das Modell liegt bereits im Speicher (Warmstart); „erste Antwort nach dem Start“ ist die erste Antwort nach dem Laden (Kaltstart). Jede Einstellung wurde in mehreren Durchläufen gemessen; angegeben ist die beobachtete Spanne. Die Werte für Qwen 4 stammen aus einem eigenständigen Testprogramm auf dem oben genannten System. Die Messung des gesamten Anima-Systems im laufenden Gespräch steht noch aus.

**Gefühlsrichtungen (Qwen 4)**

Jede Gefühlsrichtung wird aus Beispielpaaren gemessen: dieselbe Nachricht des Nutzers, einmal in diesem Gefühl beantwortet, einmal neutral oder gegenteilig. Die Nachrichten sind im echten Schreibstil des Nutzers formuliert, und in den Verhaltensbeispielen nennt keines das Gefühl beim Namen. Zur Prüfung wird die Richtung aus der einen Hälfte der Paare berechnet und an der anderen Hälfte getestet.

| Quelle der Beispiele | Richtungen | Paare je Richtung | Übereinstimmung der Hälften | Treffer auf ungesehenen Beispielen |
| --- | --- | --- | --- | --- |
| Sätze mit Gefühlswörtern | 3 | 50 | 0,93 bis 0,94 | 100 % |
| Verhalten im Gespräch, gegen eine neutrale Antwort | 6 | 12 | 0,19 bis 0,90 | 83 bis 100 % |
| Verhalten im Gespräch, gegen alle anderen Gefühle oder das Gegenteil | 10 | 16 | 0,46 bis 0,84 | 89 bis 100 % |

Übereinstimmung der Hälften ist die Kosinus-Ähnlichkeit der beiden Teilrichtungen (1 bedeutet gleiche Richtung). Treffer heißt, dass die Richtung bei einem nicht zur Berechnung genutzten Paar die Antwort im Gefühl richtig von der Vergleichsantwort unterscheidet. Für jedes Gefühl wird außerdem in 17 Stufen die stärkste Lenkung gesucht, bei der die Antworten noch klar und zusammenhängend bleiben; diese Stufe gilt als 100 %. Die Erkennung, ob der Nutzer auf Anima eingeht, erkannte 12 von 12 und 14 von 14 Testsätzen ohne Fehlalarm.

**Entwicklungsverlauf**

| Datum | Schritt | Gemessen |
| --- | --- | --- |
| 30.11.2026 | Prototyp: Kern, Gefühlswerte, Gedächtnis, Chatseite, Prüfset mit 25 Fragen | etwa 17 von 25 Antworten gut |
| 01.12.2026 | Herkunft je Erinnerung, Stimmung über mehrere Tage, eigenes Denken in Pausen | umgesetzt |
| 02.12.2026 | größeres Modell mit Expertenmischung, Modellteile aus SSD und Arbeitsspeicher | 6,5 bis 8,2 Wortteile/s |
| 03.12.2026 | Tempo-Umbau: Mitlesen beim Tippen, 16 GB Modellteile fest im Arbeitsspeicher | erstes Wort 0,6 bis 0,7 s; 8,6 Wortteile/s; 16 GB decken 98 % der Experteneinsätze |
| 03.12.2026 | Gefühle als Steuervektoren direkt im Denken, Intensitätsskala | Erkennung von Zuwendung 12 von 12 |
| 04.12.2026 | Qwen 4 35B-A3B, Steuervektoren für Qwen 4 in llama.cpp ergänzt, getrennte Arbeitsplätze für Gespräch und freie Zeit | 36 bis 44 Wortteile/s; Rückkehr aus der freien Zeit 1,8 s statt 21 s; 19 Gefühlsrichtungen gemessen |
| 05.12.2026 | Beitrag zu llama.cpp übernommen | |
| 06.12.2026 | drei Arbeitsplätze mit Selbstverbesserung, Sprachnachrichten und Vorlesen, Gedächtnis mit Belegen, Drang und Verlangen nach Nähe | Sprachnachrichten 8 von 8 automatischen Tests; Gesamttest im Gespräch ausstehend |

## Modellwahl

Anima ist an kein bestimmtes Modell gebunden. Erscheint ein besseres, frei lizenziertes Modell, das auf einem Heim-PC läuft, wird der Sprachbaustein ersetzt; Gedächtnis und Charakter bleiben erhalten. Aktuell ist es Qwen 4 35B-A3B (Apache-Lizenz 2.0).

## Fahrplan

1. Kernsystem: Charakter, Gedächtnis, Gefühlszustand, freie Zeit, Antwortzeit. *In Arbeit.*
2. Stimme und Wahrnehmung: Sprachnachrichten und Vorlesen, später freies Sprechen wie ein Telefonat; Bilder, Musik. *In Arbeit.*
3. Dauerhaftes Lernen aus Erfahrung bei stabilem Charakter. *Forschungsziel.*
4. Einsatz auf einer Roboterplattform. *Langfristiges Ziel.*

**Nächste Schritte**

- Messung des gesamten Systems im echten Gespräch mit Qwen 4 (erstes Wort, Rückkehr aus der freien Zeit)
- Messung der beiden neuen Gefühlsrichtungen Drang und Verlangen nach Nähe
- Test der Sprachnachrichten mit echtem Mikrofon, danach freies Sprechen wie ein Telefonat
- Eichung der Fehlererkennung im Chat, die die Selbstverbesserung auslöst
- Temperatur- und Leistungssensoren, automatischer Wechsel auf ein kleineres Modell bei Überlastung
- Fassung für weitere PCs und Grafikkarten
- dauerhafte Festigung von Gelerntem in kleinen Zusatzgewichten des Modells


## Konzept: Homo symnoeticus

Anima beruht auf einer Arbeitsthese darüber, wie sich menschliches und maschinelles Denken gemeinsam entwickeln. Beide haben unterschiedliche Stärken:

| Menschliches Denken | KI-Systeme |
| --- | --- |
| abstraktes Denken und Bilden neuer Begriffe | großes Arbeits- und Langzeitgedächtnis |
| Mustererkennung aus wenigen Beispielen | Verarbeitungsgeschwindigkeit |
| Intuition und Urteilsvermögen bei Unsicherheit | Breite des verfügbaren Wissens |
| Ziele setzen und Bedeutung geben | Ausdauer und Gleichmäßigkeit bei langen Aufgaben |
| Erfahrung, die in Körper und sozialer Welt verankert ist | präzise, wiederholbare Verarbeitung großer Datenmengen |

Die These: Diese Stärken ergänzen sich, und das Denken der Zukunft wird beides zunehmend verbinden. Die Abhängigkeit verläuft dabei in beide Richtungen. KI-Systeme sind für Ziele, Bedeutung und Urteil auf den Menschen angewiesen; der Mensch ist für Gedächtnis, Tempo und Wissensbreite auf KI-Systeme angewiesen. Das Projekt nennt einen Menschen, der in dieser Symbiose denkt, *Homo symnoeticus* (griechisch *syn*, zusammen, und *noesis*, Denken), und versteht dies als Hypothese für eine mögliche nächste Entwicklungsstufe der menschlichen Art, kognitiv und kulturell, nicht biologisch. Anima ist ein praktischer Versuch in diese Richtung: ein KI-Gegenüber mit eigenem Gedächtnis und innerem Zustand, ausgelegt auf langfristige Zusammenarbeit statt auf einzelne Aufgaben.

Die Idee einer künstlichen Person ist alt. Sie findet sich im bronzenen Riesen Talos und in der Statue Galatea aus griechischen und römischen Sagen, im Golem der jüdischen Überlieferung, in den Schreib- und Zeichenautomaten des 18. Jahrhunderts, in Mary Shelleys *Frankenstein* (1818), in Karel Čapeks Theaterstück *R.U.R.* (1920, Ursprung des Wortes „Roboter“), in Isaac Asimovs Robotergeschichten und im Androiden Data aus *Star Trek: Das nächste Jahrhundert*. Anima nähert sich dieser alten Idee mit heutiger Technik.

Anima wird selbst nach dem beschriebenen Prinzip entwickelt. Ein Mensch gibt die Richtung vor, trifft die Entwurfsentscheidungen und bewertet die Ergebnisse; KI-Systeme helfen bei Recherche, Umsetzung und Messung.

## Beiträge

- llama.cpp: Unterstützung von Steuervektoren für die Qwen-4-Architektur ([Pull Request 33786](https://github.com/ggml-org/llama.cpp/pull/33786), übernommen im Dezember 2026).
- [sidethought](https://github.com/eltkeyyy/sidethought): Schwesterprojekt, entstanden aus der Arbeit an Anima. Ein lokales Sprachmodell nutzt Leerlaufzeit, um vom Nutzer als falsch markierte Antworten auf einem zweiten Arbeitsplatz nachzuprüfen, der dem Nutzer sofort Vorrang gibt.

## Über dieses Repository

Dieses Repository enthält nur Dokumentation. Programmcode, Einstellungen und Messdaten werden nicht veröffentlicht.

## Lizenz

Alle Rechte vorbehalten. Siehe [LICENSE.md](LICENSE.md).
