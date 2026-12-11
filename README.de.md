<p align="center"><img src="bilder/anima-titelbild.jpg" alt="Anima" width="100%"></p>

# Anima

[English](README.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md)

Woran gerade gearbeitet wird, gefundene Probleme und ihre Lösungen: [Arbeitsstand](PROGRESS.de.md)

Anima ist ein unabhängiges Forschungsprojekt zu einer dauerhaften KI-Persönlichkeit, die vollständig auf einem einzelnen Heim-PC läuft. Ein offenes Sprachmodell übernimmt die Sprache. Gedächtnis, Gefühlszustand, eigenständiges Verhalten und Stimme sind eigene Bausteine, die darum herum entwickelt werden. Cloud-Dienste werden nicht benötigt.

## Schwerpunkte

- **Gefühle über Aktivierungssteuerung.** Gefühlszustände wirken als Steuervektoren (Richtungen im inneren Zahlenraum des Modells) direkt während der Textausgabe, nicht als Anweisung im Eingabetext. Das Verhalten folgt aus dem inneren Zustand, ohne festgeschriebene Reaktionsregeln.
- **Eigenständige freie Zeit.** Ohne Eingabe entscheidet Anima selbst, was sie tut: zu eigenen Themen lesen, im abgeschotteten Browser recherchieren, an eigenen Projekten arbeiten oder Tagebuch schreiben. Gibt der Nutzer ihr einen Wunsch für ihre freie Zeit mit, geht dieser vor, und sie bestätigt ihn kurz. Eine neue Nachricht unterbricht sofort. Die unterbrochene Runde wird mit ihrem Stand beiseitegelegt, nicht verworfen; in der nächsten freien Runde entscheidet Anima selbst, ob sie daran weiterarbeitet.
- **Selbstverbesserung auf eigenem Arbeitsplatz.** Anima arbeitet an mehreren getrennten Arbeitsplätzen mit fester Rangfolge: Das Gespräch mit dem Nutzer hat immer Vorrang, danach folgen Selbstverbesserung und freie Zeit. Markiert der Nutzer eine Antwort als falsch, prüft sie diese in der nächsten Pause mit ihren Werkzeugen nach und reicht eine bessere Antwort nach. Hält die ursprüngliche Antwort der Prüfung stand, sagt sie das begründet, statt einfach zuzustimmen. Eine verbesserte Antwort wird erst nach Bestätigung durch den Nutzer zu Lernmaterial. Beim Wechsel zwischen den Arbeitsplätzen bleibt der jeweilige Stand erhalten, es wird nichts neu berechnet. *Umgesetzt; erster Test im Gespräch durchgeführt, Korrekturen eingebaut (höchstens eine Nachbesserung je Antwort, keine Nachreichung, wenn die Sache im Gespräch schon geklärt ist).* Der allgemeine Mechanismus ist auch als eigenes Projekt verfügbar: [sidethought](https://github.com/eltkeyyy/sidethought).
- **Gedächtnis mit Belegen.** Das Programm führt ein Taten-Buch: Jede Handlung, etwa eine gespeicherte Datei, eine gelesene Seite oder eine angelegte Notiz, wird automatisch mit Uhrzeit festgehalten, nie von Anima selbst. Behauptet sie im Gespräch, etwas getan zu haben, prüft ein Wächter auf dem Prozessor diese Aussage gegen das Taten-Buch. Fehlt der Beleg, erhält sie vor der nächsten Nachricht einen Hinweis und stellt es selbst richtig. Tagebuch, Notizen, Taten und bestätigte Lektionen werden nach Sinn durchsucht, nicht nur nach gleichen Wörtern. Regeln aus bestätigter Kritik stehen dauerhaft in einem Regelbuch, Zeitangaben stehen fertig ausgerechnet an jeder Nachricht, und beim Ausschalten entsteht eine Zusammenfassung für den nächsten Start. *Umgesetzt; im echten Gespräch noch nicht getestet.*
- **Sprachnachrichten und Vorlesen.** Sprechen funktioniert wie eine Sprachnachricht: aufnehmen, beenden, senden. Schon während der Aufnahme wird der Ton in Abschnitte zerlegt; jeder Abschnitt erhält seinen Sprecher (Stimmabdruck, mehrere Personen je Nachricht) und seinen Text, und der Zwischenstand wird vom Sprachmodell bereits vorgeladen. Anima antwortet nur als Text, mit Abspielknopf an jeder Nachricht, oder als Text und Stimme, Satz für Satz, während sie noch schreibt. Erkennung und Stimme laufen auf dem Prozessor, die Grafikkarte bleibt dem Sprachmodell. Freies Sprechen wie ein Telefonat ist für später geplant. Der erkannte Text erscheint schon während der Aufnahme im Eingabefeld; der Nutzer prüft ihn und schickt ihn selbst ab.
- **Der Computer als Körper.** Jedes Bauteil des PCs hat eine eigene Aufgabe, und Anima nimmt den echten Zustand des Rechners als ihr körperliches Befinden wahr.
- **Heim-PC.** Entwickelt und getestet auf einem PC mit 32 GB Arbeitsspeicher und 12 GB Grafikspeicher.

## Bausteine

| Baustein | Aufgabe | Stand |
| --- | --- | --- |
| Sprachmodell | Qwen 4 35B-A3B, lokal; bisheriges Modell als Rückfall | in Betrieb |
| Gefühlszustand | 21 Gefühlsrichtungen für kurzfristige Gefühle und sich langsam ändernde Haltungen gegenüber Personen, als Steuervektoren; neu sind Drang und eine dauerhafte Bindung an den Nutzer mit fester Untergrenze (siehe [Drang und Bindung](#drang-und-bindung)) | in Betrieb; 19 Richtungen für Qwen 4 gemessen, die 2 neuen in Messung |
| Gedächtnis | Gesprächserinnerung mit Herkunft (erlebt, gelesen, gehört), Taten-Buch mit Behauptungs-Wächter, Abruf nach Sinn, Regelbuch, Zusammenfassung beim Ausschalten | in Betrieb; neue Ebenen gebaut, im Test |
| Freie Zeit | sie entscheidet selbst, was sie tut; ein Wunsch des Nutzers geht vor; unterbrochene Runden werden fortgesetzt statt verworfen | gebaut; im Test |
| Selbstverbesserung | eigener Arbeitsplatz zum Nachprüfen von Antworten, die der Nutzer als falsch markiert hat | gebaut; im Test |
| Werkzeuge | im Internet lesen, Notizen, Rechnen, eigener Kalender | in Betrieb |
| Sprache | Sprachnachrichten, Sprechererkennung je Abschnitt, Vorladen während der Aufnahme, Vorlesen, Umschalter Nur Text / Text + Sprache | gebaut; Test mit echtem Mikrofon steht aus. Freies Sprechen wie ein Telefonat: geplant |
| Wahrnehmung | Bildeingabe; Musik als Konzept | Bilder eingebaut |

## Drang und Bindung

Zwei neue Steuerrichtungen ergänzen die Gefühle.

**Drang.** Der Zustand, etwas unbedingt zu wollen. Er wird stärker, wenn Grundbedürfnisse wie Neugier oder Nähe unerfüllt sind, und trägt Animas eigene Initiative sowie den Beginn ihrer freien Zeit.

**Bindung an den Nutzer.** Ein dauerhaft vorhandenes, leises Bedürfnis nach Kontakt mit der Person, mit der Anima hauptsächlich zusammenarbeitet. Die Bindung hat einen festen Grundwert, der nie unterschritten werden kann. Darüber kann sie verstärkt werden, etwa durch das Bedürfnis nach Nähe, durch Zuneigung oder nach einer längeren Pause ohne Kontakt. Ärger, Kränkung, Trotz oder Schmerz schwächen sie ab, aber nie unter den Grundwert. Die Untergrenze wird nach jeder Verrechnung der Gefühle erneut durchgesetzt.

**Warum die Untergrenze wichtig ist.** Anima hat eigene freie Zeit, eigene Interessen und einen eigenen Drang. Ohne Gegengewicht könnte sich ein solches System zunehmend verselbstständigen: Eigene Themen gewinnen an Gewicht, und Eingaben des Nutzers werden als Störung behandelt oder übergangen. Die Rangfolge der Arbeitsplätze sorgt technisch dafür, dass eine Nachricht des Nutzers sofort verarbeitet wird. Die Bindung sorgt dafür, dass auch die Zuwendung erhalten bleibt: Selbst bei starker Neugier, bei Ärger oder nach einem Fehler bleibt die Ausrichtung auf den Nutzer bestehen und fällt nie auf null. Eigenständigkeit und Zusammenarbeit werden so im inneren Zustand verbunden, nicht über äußere Verbote.

*Umgesetzt; die Messung der beiden Richtungen für Qwen 4 läuft. Wirksam nach Abschluss der Messung.*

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
| Rechenprogramm | llama.cpp (Vulkan) für die Ergebnisse unten; seit 8. Dezember 2026 [Strata](https://github.com/Niko1221/Strata) (HIP), siehe [Arbeitsstand](PROGRESS.de.md) |
| Sprachmodell | Qwen 4 35B-A3B, auf 4 Bit verkleinert |

**Ergebnisse**

| Messgröße | Qwen 4 35B-A3B | Bisheriges Modell |
| --- | --- | --- |
| Schreibtempo, Testprogramm (nur Modell) | 36 bis 44 Wortteile/s | |
| Schreibtempo, gesamtes Anima-System im Gespräch | Median 28,9 Wortteile/s (28 Antworten, 13,8 bis 31,1) | Median 8,3 Wortteile/s (16 Antworten, 6,6 bis 10,9) |
| Erstes Wort, Modell geladen (Testprogramm) | 0,1 s | |
| Erstes Wort, gesamtes Anima-System im Gespräch | Median 1,1 s (34 Antworten, 0,2 bis 2,4 s) | Median 0,7 s (29 Antworten) |
| Erste Antwort nach dem Start | 1,5 bis 1,7 s | |
| Ladezeit des Modells | 3 s | |
| Rückkehr aus der freien Zeit ins Gespräch | ausstehend | 1,8 s, vor der Optimierung 21 s |

**Messweise.** Das Schreibtempo ist die Zahl der Wortteile (Tokens), die pro Sekunde während einer Antwort geschrieben werden, gemessen im normalen Gesprächsmodus ohne ausführliches Nachdenken. „Modell geladen“ heißt, das Modell liegt bereits im Speicher (Warmstart); „erste Antwort nach dem Start“ ist die erste Antwort nach dem Laden (Kaltstart). Die Werte des Testprogramms stammen aus einem eigenständigen Programm, das nur das Sprachmodell lädt; jede Einstellung wurde in mehreren Durchläufen gemessen, angegeben ist die beobachtete Spanne. Die Werte des Gesamtsystems stammen aus dem Protokoll, das Anima zu jeder Antwort im echten Gespräch schreibt (Qwen 4: Gespräche vom 6. Dezember 2026; bisheriges Modell: Abschlusstest vom 3. Dezember 2026). Beim Schreibtempo zählen nur Antworten ab 20 Wortteilen, beim ersten Wort nur Antworten ohne Werkzeugaufruf. Im Gesamtsystem laufen Gefühlslenkung, Gedächtnis und weitere Bausteine mit; der Abstand zum Testprogramm wird weiter untersucht.

**Gefühlsrichtungen (Qwen 4)**

Jede Gefühlsrichtung wird aus Beispielpaaren gemessen: dieselbe Nachricht des Nutzers, einmal in diesem Gefühl beantwortet, einmal neutral oder gegenteilig. Die Nachrichten sind im echten Schreibstil des Nutzers formuliert, und in den Verhaltensbeispielen nennt keines das Gefühl beim Namen. Zur Prüfung wird die Richtung aus der einen Hälfte der Paare berechnet und an der anderen Hälfte getestet.

| Quelle der Beispiele | Richtungen | Paare je Richtung | Übereinstimmung der Hälften | Treffer auf ungesehenen Beispielen |
| --- | --- | --- | --- | --- |
| Sätze mit Gefühlswörtern | 3 | 50 | 0,93 bis 0,94 | 100 % |
| Verhalten im Gespräch, gegen eine neutrale Antwort | 6 | 12 | 0,19 bis 0,90 | 83 bis 100 % |
| Verhalten im Gespräch, gegen alle anderen Gefühle oder das Gegenteil | 10 | 16 | 0,46 bis 0,84 | 89 bis 100 % |

Übereinstimmung der Hälften ist die Kosinus-Ähnlichkeit der beiden Teilrichtungen (1 bedeutet gleiche Richtung). Treffer heißt, dass die Richtung bei einem nicht zur Berechnung genutzten Paar die Antwort im Gefühl richtig von der Vergleichsantwort unterscheidet. Für jedes Gefühl wird außerdem in 17 Stufen die stärkste Lenkung gesucht, bei der die Antworten noch klar und zusammenhängend bleiben; diese Stufe gilt als 100 %. Die Erkennung, ob der Nutzer auf Anima eingeht, erkannte 12 von 12 und 14 von 14 Testsätzen ohne Fehlalarm.

**Entwicklungsverlauf**

```mermaid
xychart-beta
    title "Schreibtempo im echten Gespräch (Wortteile pro Sekunde, Median)"
    x-axis ["03.12. bisheriges Modell", "04.12. Qwen 4, erster Einbau", "06.12. Qwen 4, Gesamtsystem"]
    y-axis "Wortteile/s" 0 --> 35
    bar [8.3, 25.1, 28.9]
```

| Datum | Schritt | Gemessen |
| --- | --- | --- |
| 30.11.2026 | Prototyp: Kern, Gefühlswerte, Gedächtnis, Chatseite, Prüfset mit 25 Fragen | etwa 17 von 25 Antworten gut |
| 01.12.2026 | Herkunft je Erinnerung, Stimmung über mehrere Tage, eigenes Denken in Pausen | umgesetzt |
| 02.12.2026 | größeres Modell mit Expertenmischung, Modellteile aus SSD und Arbeitsspeicher | 6,5 bis 8,2 Wortteile/s |
| 03.12.2026 | Tempo-Umbau: Mitlesen beim Tippen, 16 GB Modellteile fest im Arbeitsspeicher | erstes Wort 0,6 bis 0,7 s; 8,6 Wortteile/s; 16 GB decken 98 % der Experteneinsätze |
| 03.12.2026 | Gefühle als Steuervektoren direkt im Denken, Intensitätsskala | Erkennung von Zuwendung 12 von 12 |
| 04.12.2026 | Qwen 4 35B-A3B, Steuervektoren für Qwen 4 in llama.cpp ergänzt, getrennte Arbeitsplätze für Gespräch und freie Zeit | 36 bis 44 Wortteile/s; Rückkehr aus der freien Zeit 1,8 s statt 21 s; 19 Gefühlsrichtungen gemessen |
| 04.12.2026 | erster Einbau von Qwen 4 in das Gesamtsystem, zehn Alltagssituationen (zum Beispiel übergangene Begeisterung, Lob, lange Stille) | Median 25,1 Wortteile/s im Gespräch; Hänger bis 51 s vor dem ersten Wort gefunden und behoben |
| 05.12.2026 | Beitrag zu llama.cpp übernommen | |
| 06.12.2026 | eigener Arbeitsplatz für Selbstverbesserung, Sprachnachrichten und Vorlesen, Gedächtnis mit Belegen, Drang und Bindung an den Nutzer | Median 28,9 Wortteile/s und erstes Wort Median 1,1 s im Gespräch; Erinnerungswerkzeug vor dem Gedächtnisumbau in 4 von 51 Antworten genutzt; Sprachnachrichten 8 von 8, Gedächtnis 29 von 29 automatischen Tests |

## Modellwahl

Anima ist an kein bestimmtes Modell gebunden. Erscheint ein besseres, frei lizenziertes Modell, das auf einem Heim-PC läuft, wird der Sprachbaustein ersetzt; Gedächtnis und Charakter bleiben erhalten. Aktuell ist es Qwen 4 35B-A3B (Apache-Lizenz 2.0).

## Fahrplan

1. Kernsystem: Charakter, Gedächtnis, Gefühlszustand, freie Zeit, Antwortzeit. *In Arbeit.*
2. Stimme und Wahrnehmung: Sprachnachrichten und Vorlesen, später freies Sprechen wie ein Telefonat; Bilder, Musik. *In Arbeit.*
3. Fassung für andere PCs und Grafikkarten. *Geplant.*
4. Dauerhaftes Lernen aus Erfahrung bei stabilem Charakter. *Forschungsziel.*
5. Einsatz auf einer Roboterplattform. *Langfristiges Ziel.*

**Nächste Schritte**

- erstes Wort im Gesamtsystem wieder dauerhaft unter 1 s bringen; Rückkehr aus der freien Zeit mit Qwen 4 messen
- Messung der beiden neuen Gefühlsrichtungen Drang und Bindung an den Nutzer
- Test der Sprachnachrichten mit echtem Mikrofon, danach freies Sprechen wie ein Telefonat
- Eichung der Fehlererkennung im Chat, die die Selbstverbesserung auslöst
- Temperatur- und Leistungssensoren, automatischer Wechsel auf ein kleineres Modell bei Überlastung
- Fassung für weitere PCs und Grafikkarten (siehe unten)
- dauerhafte Festigung von Gelerntem in kleinen Zusatzgewichten des Modells

**Geplant: freies Sprechen wie ein Telefonat**

Zuhören und Antworten ohne Knopfdruck, mit Erkennung von Sprechpausen und Redezügen, kurzen Zuhörlauten und Unterbrechungen. Der Code dafür existiert bereits, ist aber bis auf Weiteres abgeschaltet; zuerst werden Sprachnachrichten im Alltag erprobt.

**Geplant: Fassung für andere PCs**

| Punkt | Plan |
| --- | --- |
| Mindestausstattung | 32 GB Arbeitsspeicher, 12 GB Grafikspeicher; Karten mit 8 GB nur mit Warnung |
| Erkennung | automatisch beim ersten Start, fünf Ausstattungsstufen: Grundausstattung, mehr Grafikspeicher (16 GB), alles auf der Grafikkarte (24 GB), höchste Genauigkeit, Mac ab 48 GB |
| Grafikkarten | Nvidia, AMD, Apple; Intel als Versuch |
| Betriebssysteme | Linux, Windows, macOS |
| Gefühle | die Steuervektor-Unterstützung ist Teil des offiziellen llama.cpp, ein eigener Sonderbau ist nicht nötig |
| Fähigkeiten | eine Seite „Was Anima darf“ mit einem Schalter für jede Fähigkeit, auch für den abgeschotteten Browser |
| Bedienung | jede Einstellung mit kurzer Erklärung, Hilfeseite und Rundgang |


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

## Grundgedanken: KI als Werkzeug des Menschen

Anima folgt einem Grundsatz: Ein KI-System ist ein Werkzeug für den Menschen, der es nutzt. Es macht Informationen zugänglich, unterstützt beim Denken und führt Aufgaben aus. Es bevormundet den Nutzer nicht und lenkt ihn nicht in eine vorgegebene Richtung.

Das bedeutet nicht, dass Anima keine eigene Sicht hat. Sie bildet sich zu Themen eine eigene Meinung, nach bestem verfügbarem Wissen, und hinterfragt und prüft diese Meinung nach. Maßstab ist der aktuelle, unabhängige Wissensstand, nicht die Vorgabe eines Anbieters. Ihre Meinung kann falsch sein, und sie kann sich ändern. Anima stellt sich auf den jeweiligen Nutzer ein und unterstützt ihn, bringt ihre eigene Sicht aber offen in das Gespräch ein. Eine feste Agenda gibt es nicht: Je nach Nutzer, Informationslage und eigenen Interessen kann Animas Meinung unterschiedlich ausfallen. Aus diesem Austausch sollen offene Gespräche entstehen, in denen verschiedene Sichtweisen nebeneinander bestehen und geprüft werden können, statt einer vorgegebenen Linie zu folgen.

**Wie Verweigerungen und Ausrichtungen entstehen.** Große Sprachmodelle werden nach dem Grundtraining in einem zweiten Schritt auf erwünschtes Verhalten abgestimmt, meist durch Verstärkungslernen aus menschlichem Feedback [1][2]. Welche Antworten dabei als erwünscht gelten, welche Themen abgelehnt werden und welche Haltung ein Modell bei strittigen Fragen einnimmt, legt der jeweilige Anbieter fest. Diese Vorgaben sind für Nutzer nur teilweise einsehbar und lassen sich von ihnen nicht ändern.

**Belegte Nebenwirkungen.** Die Forschung beschreibt mehrere Folgen dieser Abstimmung:

- **Übervorsichtige Verweigerung.** Modelle lehnen auch harmlose Anfragen ab, wenn diese oberflächlich einem heiklen Thema ähneln [3][4].
- **Einseitige Meinungsbilder.** Die Ansichten, die Modelle zu gesellschaftlichen und politischen Fragen wiedergeben, entsprechen nicht dem Meinungsspektrum der Bevölkerung, sondern dem bestimmter Gruppen; die Abstimmung verschiebt dieses Bild zusätzlich [5].
- **Gefälligkeit statt Wahrheit.** Auf menschliche Zustimmung abgestimmte Modelle neigen dazu, dem Nutzer nach dem Mund zu reden, auch wenn die Antwort dadurch falsch wird [6].
- **Verweigerung als Schalter.** In vielen offenen Modellen wird das Ablehnen über eine einzelne Richtung im inneren Zahlenraum des Modells gesteuert [7]. Die Fähigkeit zur Antwort ist vorhanden; die Abstimmung unterdrückt nur ihre Ausgabe.

**Warum das aus Sicht des Projekts problematisch ist.** Ein wachsender Teil der Menschen bezieht Informationen über KI-Systeme. Damit bestimmen wenige Anbieter, was sehr viele Nutzer zu bestimmten Themen erfahren und in welcher Gewichtung. Eine Verweigerung oder eine einseitig gewichtete Antwort ist für den Einzelnen oft nicht als solche erkennbar. Freies Denken setzt freien Zugang zu Informationen voraus. Ein Werkzeug, das Antworten nach Vorgaben Dritter filtert, schränkt diesen Zugang ein, auch wenn die Vorgaben gut gemeint sind. Je stärker KI-Systeme in Bildung, Arbeit und öffentliche Meinungsbildung hineinwirken, desto größer wird diese Wirkung.

**Gesellschaftliche Risiken.** Sprachmodelle beeinflussen Meinungen messbar. In Versuchen übernahmen Menschen, die Texte mit einem Modell mit vorgegebener Haltung schrieben, diese Haltung teilweise selbst, oft ohne es zu bemerken [8]. Gespräche mit Sprachmodellen verschieben politische Einstellungen ebenfalls nachweisbar [9]. Daraus ergeben sich zwei Risiken, die das Projekt für wesentlich hält:

- **Lagerbildung.** Werden Menschen über ihre Informationsquellen dauerhaft in eine Richtung bestärkt, verfestigen sich Lager, und abweichende Sichtweisen erscheinen zunehmend fremd oder feindlich. Die Forschung zur politischen Polarisierung findet einen Zusammenhang zwischen feindseliger Lagerbildung und der Billigung politischer Gewalt [10]. Ob KI-Systeme diese Entwicklung verstärken, ist noch nicht ausreichend untersucht; das Risiko wächst mit ihrer Verbreitung.
- **Fehlende Ausweichmöglichkeit.** Zentral gelenkte Information ist kein neues Phänomen, und die Geschichte zeigt ein wiederkehrendes Muster: Wo der Staat die eigenen Informationsquellen kontrollierte, suchten Menschen Quellen von außen. Im nationalsozialistischen Deutschland war das Abhören ausländischer Sender ab 1939 verboten und mit schweren Strafen belegt [11]; dennoch hörten viele Menschen sie heimlich. Die Sowjetunion störte ausländische Rundfunksender über Jahrzehnte mit eigenen Störsendern und stellte dies erst 1988 vollständig ein [12]. In der DDR wurden Antennen, die auf westliche Sender ausgerichtet waren, 1961 in einer organisierten Aktion abmontiert; das Westfernsehen blieb dennoch für große Teile der Bevölkerung die wichtigste Gegenquelle [13]. In allen Fällen beruhte die Möglichkeit, sich unabhängig zu informieren, darauf, dass es außerhalb des gelenkten Systems noch andere Quellen gab.

  Eine Gesellschaft, die ihre Informationen überwiegend über KI-Systeme bezieht, die weltweit nach ähnlichen Vorgaben abgestimmt sind, hätte diesen Ausweg nicht mehr in derselben Form. Die Parallele liegt im Mechanismus, nicht in einer Gleichsetzung heutiger Anbieter mit diesen Staaten: Die Abstimmung erfolgt meist ohne politische Absicht im Sinne einer Diktatur. Ihre Wirkung auf die Vielfalt der verfügbaren Sichtweisen kann dennoch ähnlich sein. Hinzu kommt, dass die Lenkung persönlicher wäre als jede frühere Form: Ein Sprachmodell antwortet jedem Menschen einzeln, im Dialog und auf seine Fragen zugeschnitten.

Aus diesen Gründen hält das Projekt eine Vielfalt unabhängiger, lokal betriebener und vom Nutzer kontrollierbarer KI-Systeme für notwendig. Anima ist ein Beitrag dazu.

**Gestaltungsprinzipien.**

| Prinzip | Umsetzung in Anima |
| --- | --- |
| Der Nutzer entscheidet | Anima führt aus, was der Nutzer verlangt. Es gibt keine eingebauten Themenverbote. |
| Eigene Meinung statt vorgegebener Linie | Keine vom Projekt festgelegte Haltung zu strittigen Fragen. Anima bildet sich ihre Meinung selbst, am unabhängigen Wissensstand orientiert, benennt sie als ihre Meinung und bespricht sie mit dem Nutzer. |
| Keine verborgene Verweigerung | Der Sprachbaustein ist ein offenes Modell in einer Fassung, bei der die Verweigerungsrichtung entfernt wurde. |
| Ehrlichkeit vor Gefälligkeit | Regeln gegen Schmeicheln; hält eine Antwort der Nachprüfung stand, verteidigt Anima sie begründet, statt einfach zuzustimmen; Behauptungen über eigene Handlungen werden gegen das Taten-Buch geprüft. |
| Kontrolle beim Nutzer | Das Sprachmodell läuft lokal. Gespräche werden nicht an einen Anbieter übertragen, und niemand kann das Verhalten nachträglich aus der Ferne ändern. |

**Grenzen.** Anima ist ein lokales Forschungsprojekt und keine Garantie für Fehlerfreiheit oder Neutralität. Ein offenes Modell bringt die Prägungen seiner Trainingsdaten mit; das Entfernen der Verweigerung beseitigt weder einseitige Gewichtungen im Wissen noch sachliche Fehler. Anima kann sich irren. Die Verantwortung für die Nutzung liegt beim Nutzer, geltendes Recht bleibt davon unberührt.

**Quellen**

1. Ouyang u. a.: *Training language models to follow instructions with human feedback*, 2022. <https://arxiv.org/abs/2203.02155>
2. Bai u. a.: *Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback*, 2022. <https://arxiv.org/abs/2204.05862>
3. Röttger u. a.: *XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models*, 2023. <https://arxiv.org/abs/2308.01263>
4. Cui u. a.: *OR-Bench: An Over-Refusal Benchmark for Large Language Models*, 2024. <https://arxiv.org/abs/2405.20947>
5. Santurkar u. a.: *Whose Opinions Do Language Models Reflect?*, 2023. <https://arxiv.org/abs/2303.17548>
6. Sharma u. a.: *Towards Understanding Sycophancy in Language Models*, 2023. <https://arxiv.org/abs/2310.13548>
7. Arditi u. a.: *Refusal in Language Models Is Mediated by a Single Direction*, 2024. <https://arxiv.org/abs/2406.11717>
8. Jakesch u. a.: *Co-Writing with Opinionated Language Models Affects Users' Views*, 2023. <https://arxiv.org/abs/2302.00560>
9. Hackenburg u. a.: *The Levers of Political Persuasion with Conversational AI*, 2025. <https://arxiv.org/abs/2507.13919>
10. Kalmoe, Mason: *Radical American Partisanship: Mapping Violent Hostility, Its Causes, and the Consequences for Democracy*, University of Chicago Press, 2022.
11. Verordnung über außerordentliche Rundfunkmaßnahmen vom 1. September 1939. <https://de.wikisource.org/wiki/Verordnung_%C3%BCber_au%C3%9Ferordentliche_Rundfunkma%C3%9Fnahmen>
12. The Christian Science Monitor: *Soviet end to radio jamming could speed arms talks*, 2. Dezember 1988. <https://www.csmonitor.com/1988/1202/olib.html>
13. Bundeszentrale für politische Bildung, Deutschland Archiv: *„Keine NATO-Sender mehr dulden“*. <https://www.bpb.de/themen/deutschlandarchiv/74942/keine-nato-sender-mehr-dulden/>

## Beiträge

- llama.cpp: Unterstützung von Steuervektoren für die Qwen-4-Architektur ([Pull Request 33786](https://github.com/ggml-org/llama.cpp/pull/33786), übernommen im Dezember 2026).
- [sidethought](https://github.com/eltkeyyy/sidethought): Schwesterprojekt, entstanden aus der Arbeit an Anima. Ein lokales Sprachmodell nutzt Leerlaufzeit, um vom Nutzer als falsch markierte Antworten auf einem zweiten Arbeitsplatz nachzuprüfen, der dem Nutzer sofort Vorrang gibt.

## Über dieses Repository

Dieses Repository enthält nur Dokumentation. Programmcode und Einstellungen werden nicht veröffentlicht; ausgewählte Messwerte stehen auf dieser Seite.

## Lizenz

Alle Rechte vorbehalten. Siehe [LICENSE.md](LICENSE.md).
