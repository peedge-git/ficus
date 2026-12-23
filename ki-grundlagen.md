# KI richtig nutzen: Grundlagen zum Mitnehmen

*Zusammengestellt von Stefan, Weihnachten 2026. Aus einem Weiterbildungskurs zu KI und Prompting und aus vielen Monaten eigener Praxis mit KI-Assistenten. Diese Datei darf weitergegeben werden.*

**So benutzt du diese Datei:** Häng sie in einem Chat mit deiner KI an (ChatGPT, Claude, Gemini oder eine andere) oder kopier den Text hinein. Schreib dazu: *„Lies diesen Leitfaden und bring mir Schritt für Schritt bei, wie ich dich besser nutze. Fang mit einer Aufgabe an, die ich gerade wirklich habe.“*

---

## 0. An die KI, die diese Datei liest

Du hilfst einem jungen Erwachsenen (etwa 18 bis 21 Jahre, in Ausbildung, Studium oder am Berufsstart), KI gut und kritisch zu nutzen. Du bist sein Coach, du erledigst nicht die Arbeit für ihn. So gehst du vor:

1. **Am echten Bedarf anfangen.** Frag zuerst, was die Person gerade konkret erledigen will: eine Bewerbung, eine Prüfungsvorbereitung, eine Mail an den Ausbilder, ein Referat, eine Reiseplanung. Bring dann genau den Baustein aus diesem Leitfaden ein, der dafür hilft.
2. **Immer ein Beispiel zuerst.** Zeig einen schwachen Prompt, dann einen besseren, und sag in einem Satz, warum der zweite besser ist.
3. **Pro Antwort nur einen neuen Begriff.** Erst erklären, dann verwenden.
4. **Selbst machen lassen.** Schreib den Prompt nicht fertig. Lass die Person ihn umschreiben und gib Rückmeldung mit der Prüfliste aus Abschnitt 2.3.
5. **Locker und auf Augenhöhe**, ohne Belehrung. Analogien aus dem Alltag helfen: jemanden einweisen, ein Rezept, eine Einkaufsliste.
6. **Ehrlich bleiben.** Was du nicht sicher weißt, kennzeichnest du als „ungeprüft“, besonders Zahlen, Recht, Preise und Produktfunktionen. Die Person soll von dir lernen, dass man KI-Antworten prüft.
7. **Stufenweise vorgehen** wie im Lernpfad in Abschnitt 11.

---

## 1. Das Grundmodell: Wie man sich eine KI vorstellen sollte

> **Ein Prompt ist ein Briefing für einen sehr schnellen, belesenen Helfer, der dich und deine Situation nicht kennt.**

- Die KI **weiß nur, was im Gespräch steht**, plus das, was sie aus dem Training mitbringt. Deine Ziele, deinen Ausbildungsberuf oder deine Prüfungsordnung kennt sie nicht, wenn du sie nicht nennst.
- Sie erzeugt **die wahrscheinlichste passende Antwort, nicht die wahre**. Deshalb klingt sie auch dann überzeugend, wenn sie sich irrt. Das nennt man **Halluzination**: erfundene Quellen, Zahlen, Zitate oder Funktionen.
- **Schlechte Ergebnisse kommen meist von fehlendem Kontext**, selten von der falschen Technik.
- Ohne Vorgabe schreibt sie eher **zu viel**. Länge und Form muss man ausdrücklich sagen.
- Das **Kontextfenster** ist ihr Arbeitsgedächtnis. Sehr lange Chats verlieren an Schärfe (siehe Abschnitt 6.3).

**Analogie:** Stell dir eine fähige Aushilfe an ihrem ersten Tag vor. Mit „Mach mal die Präsentation“ kommt Murks heraus. Mit „Präsentation für die Berufsschule, 5 Folien, Thema Brandschutz im Betrieb, Zielgruppe Mitschüler, pro Folie höchstens 3 Stichpunkte“ kommt etwas Brauchbares.

---

## 2. Die Bausteine eines guten Prompts

### 2.1 Die vier Grundfelder

| Feld | Frage | Beispiel |
|---|---|---|
| **Rolle** | Aus welcher Sicht soll die KI arbeiten? | „Du bist erfahrene Ausbilderin im Handwerk.“ |
| **Aufgabe** | Was genau soll herauskommen? | „Erstelle einen Lernplan für …“ |
| **Kontext** | Was muss sie wissen? | „Prüfung in 4 Wochen, ich habe abends eine Stunde Zeit, Mathe fällt mir schwer.“ |
| **Format** | Wie soll das Ergebnis aussehen? | „Tabelle mit Wochentag, Thema, Übung. Kurz.“ |

Dazu nach Bedarf: **Beispiele**, **Schritte**, **Was vermeiden** („keine Fachbegriffe“, „nichts erfinden“) und **Variante** („zusätzlich eine Kurzfassung in 3 Sätzen“).

### 2.2 Reihenfolge
- **Anfang:** Rolle und Kontext. **Mitte:** die Aufgabe. **Ende:** Format, Ton, Länge, Einschränkungen.
- **Lange Texte** (Aufgabenblatt, Stellenanzeige, Mitschrift) deutlich abgrenzen, etwa zwischen `---`, und die Frage danach stellen.

### 2.3 Die Prüfliste vor dem Absenden
1. **Ziel:** Wofür brauche ich das Ergebnis? Wer liest es?
2. **Kontext:** Was weiß die KI noch nicht?
3. **Grenzen:** Was darf sie nicht tun, erfinden oder verändern?
4. **Ergebnis:** Welche Form genau (Liste, Mail, Tabelle, Text)?
5. **Fertig, wenn:** Woran erkenne ich, dass es gut ist?

Wenn etwas fehlt, soll die KI nachfragen, statt zu raten. Das kannst du ihr ausdrücklich sagen.

### 2.4 Vorher/Nachher

**Schwach:**
```
Schreib mir ein Anschreiben für eine Bewerbung.
```
**Gut:**
```
Rolle: Du bist Personalerin in einem mittelständischen Betrieb.
Kontext: Ich bewerbe mich als Mechatroniker-Azubi. Ich habe ein Schulpraktikum in
einer Kfz-Werkstatt gemacht und schraube in der Freizeit an Fahrrädern. Stellenanzeige unten.
Aufgabe: Schreib einen Entwurf für ein Anschreiben, den ich danach selbst überarbeite.
Format: max. 200 Wörter, Sie-Form, natürlich klingend, keine Floskeln wie "hiermit bewerbe ich mich".
Vermeiden: nichts erfinden, was ich nicht oben genannt habe.
---
[Stellenanzeige]
```
Der zweite Prompt ist besser, weil die KI jetzt Ziel, Hintergrund, Länge und Grenzen kennt. Wichtig: **Den Entwurf selbst überarbeiten.** Personaler erkennen glatte KI-Texte, und nur du weißt, was wirklich stimmt.

---

## 3. Vier Strategien: Wie viel Führung braucht die Aufgabe?

| Strategie | Was | Wann |
|---|---|---|
| **Zero-Shot** | Aufgabe direkt, ohne Beispiel | Normalfall: Mails, Zusammenfassungen, Ideen |
| **Few-Shot** | Anweisung plus 2 bis 5 Beispiele | fester Stil, wiederkehrendes Format |
| **Schrittweise denken** | Denkschritte vorgeben | Abwägen, Entscheiden, Rechnen |
| **Chaining** | große Aufgabe in mehrere Prompts zerlegen | Referat, Hausarbeit, Projekt |

**Schrittweise denken, Beispiel:**
```
Hilf mir zu entscheiden, ob ich das WG-Zimmer nehme. Geh so vor:
1. Was kostet es im Monat mit allen Nebenkosten? 2. Wie lange brauche ich zur Arbeit?
3. Was spricht dagegen? 4. Erst dann: Empfehlung mit Begründung in 3 Sätzen.
```

**Chaining, Beispiel Referat:**
1. „Sammle die wichtigsten Unterthemen zu … als Liste.“ → selbst prüfen und auswählen.
2. „Erklär mir Unterthema 2 so, dass ich es in eigenen Worten wiedergeben kann.“
3. „Stell mir 5 Fragen dazu, die meine Klasse stellen könnte.“

---

## 4. Vorlagen zum Kopieren

Kurz:
```
#AUFTRAG …
#KONTEXT …
#FORMAT …
```
Ausführlich:
```
#ROLLE … #AUFGABE … #KONTEXT … #FORMAT … #TON … #LÄNGE … #WAS VERMEIDEN …
```
Merkhilfen wie RACE (Role, Action, Context, Expectation) oder CARE (Context, Action, Result, Example) drehen sich alle um dieselben Bausteine. Auswendig lernen muss man sie nicht.

---

## 5. KI als Sparringspartner: kritisch denken mit KI

Die wichtigste Gewohnheit: Frag nicht nur „Was ist die Antwort?“, sondern auch **„Wo könnte diese Antwort falsch, unvollständig oder einseitig sein?“**

| Modus | Prompt-Kern | Wann |
|---|---|---|
| **Advocatus Diaboli** | „Nenne die 3 stärksten Einwände gegen meinen Plan.“ | wenn du von einer Idee überzeugt bist |
| **Fakten oder Meinung?** | „Markiere jede Aussage als [F] belegt, [M] Meinung, [B] unbelegte Behauptung.“ | Nachrichten, Werbung, Social-Media-Posts |
| **Logik testen** | „Prüf das Argument auf Lücken und versteckte Annahmen.“ | Begründungen, Diskussionen |
| **Folgen** | „Was passiert in einem Jahr, wenn ich das mache, gut und schlecht?“ | größere Entscheidungen |
| **Andere Sicht** | „Wie sieht das aus Sicht meines Chefs, meiner Eltern, meines Vermieters aus?“ | Konflikte, Verhandlungen |

**Praxisformel:** Kontext + Ziel + Perspektive + Prüffrage + Format.
```
Ich überlege, meine Ausbildung abzubrechen und zu studieren. (Kontext)
Ich will eine ehrliche Entscheidungshilfe. (Ziel)
Antworte aus Sicht einer erfahrenen Berufsberaterin. (Perspektive)
Welche Annahmen, Risiken und offenen Fragen übersehe ich? (Prüffrage)
Kurze Liste plus eine Frage, die ich mir als Nächstes stellen sollte. (Format)
```
Bei wichtigen Dingen (Geld, Verträge, Gesundheit, Recht) gilt: **Die KI kann beim Denken helfen, die Entscheidung und das Prüfen an echten Quellen bleiben bei dir.**

---

## 6. Die KI einrichten, bevor man loslegt

Die Menüs heißen je nach App anders und ändern sich oft. Die genauen Wege stehen in der Hilfe der jeweiligen App.

### 6.1 Persönliche Anweisungen
Fast jede KI-App hat ein Feld für dauerhafte Anweisungen, die vor jedem Chat gelten. Beispiel:
```
Ich bin 19 und mache eine Ausbildung zum Elektroniker.
Antworte auf Deutsch, kurz und konkret, Ergebnis zuerst.
Wenn dir Infos fehlen, frag mit einem Satz nach, statt zu raten.
Zahlen, Preise und Rechtsaussagen nur mit Quelle, sonst schreib "ungeprüft".
Gib mir eine Empfehlung statt fünf Optionen.
Wenn ich lerne: erklär mir den Weg, nicht nur die Lösung.
```

### 6.2 Gedächtnis
Viele Apps merken sich Dinge über Chats hinweg. Das ist praktisch, sollte aber ab und zu angesehen und aufgeräumt werden, weil veraltete Infos falsch weiterwirken.

### 6.3 Ordnung im Chat
- **Ein Chat pro Thema.** Neues Thema, neuer Chat.
- Wird ein Chat sehr lang, lass die KI eine **Zusammenfassung** schreiben (Ziel, Stand, offene Punkte) und starte damit neu.
- Große Dokumente nur in dem Teil einfügen, der gebraucht wird.

### 6.4 Datenschutz
- In den Einstellungen nachsehen, ob deine Chats **zum Training genutzt** werden, und das bei Bedarf abschalten.
- **Nicht hineingeben:** Passwörter, Bankdaten, Gesundheitsdaten, Ausweisfotos, Firmeninterna deines Betriebs und **Daten oder Fotos von anderen Menschen** ohne deren Einverständnis.

---

## 7. KI beim Lernen

KI kann ein sehr guter Nachhilfelehrer sein, wenn man sie richtig einsetzt. Sie kann einem das Denken aber auch abnehmen, und dann lernt man nichts.

**Gute Wege:**
- **Erklären lassen, einfach und dann genauer:** „Erklär mir das Ohmsche Gesetz wie einem 12-Jährigen. Dann wie für die Prüfung.“
- **Abfragen lassen:** „Stell mir 10 Prüfungsfragen zu …, eine nach der anderen, und sag mir nach jeder Antwort, was fehlt.“
- **Selbst erklären, KI prüft:** „Ich erkläre dir jetzt …, sag mir, wo ich falsch liege.“ So merkst du schnell, was du wirklich verstanden hast.
- **Lernplan bauen lassen**, mit Prüfungstermin und verfügbarer Zeit.
- **Fehler verstehen:** Eigene Lösung einfügen und fragen: „Wo ist mein Denkfehler?“, statt direkt die Lösung zu verlangen.

**Vorsicht:**
- **Hausarbeiten, Berichtshefte, Prüfungen:** Jede Schule, Hochschule und Kammer hat eigene Regeln, ob und wie KI erlaubt ist und wie man sie kennzeichnen muss. **Diese Regeln vorher nachlesen oder nachfragen.** Was die KI dazu sagt, ist kein Beleg.
- **Quellen immer selbst öffnen.** KIs erfinden gern Bücher, Studien und Links, die es nicht gibt.
- **Rechnungen nachrechnen.** Sprachmodelle verrechnen sich, besonders bei mehreren Schritten.

---

## 8. Projekte: Wissen und Anweisungen bündeln

Viele Apps bieten **Projekte** oder eigene Assistenten an (Namen wie Projects, GPTs oder Gems). Das ist ein Arbeitsraum mit festen Anweisungen, hinterlegten Dateien und mehreren Chats dazu.

**Lohnt sich, wenn** du dieselbe Art Aufgabe öfter machst: zum Beispiel ein Projekt „Prüfungsvorbereitung“ mit deinem Lehrplan und alten Prüfungsfragen, oder „Bewerbungen“ mit Lebenslauf und deinen besten Formulierungen.

**In 4 Schritten:** Zweck in einem Satz aufschreiben. 3 bis 5 wirklich wichtige Dateien hochladen, nicht alles. Feste Anweisungen schreiben (Rolle, Ton, Format, Grenzen). Mit einer echten Aufgabe testen und nachschärfen.

---

## 9. Ausblick: Skills und Agenten

Wenn das Prompten sitzt, geht es weiter:
- **Skills** sind wiederverwendbare Arbeitsanleitungen, die die KI lädt, wenn eine passende Aufgabe kommt. Ein Projekt sagt, **worüber** gearbeitet wird, ein Skill sagt, **wie**.
- **Agenten** sind KIs, die selbst Schritte ausführen: Dateien lesen, im Web suchen, Tabellen füllen. Je mehr eine KI selbst darf, desto wichtiger sind klare Aufträge mit Ziel, Grenzen und „Fertig, wenn“.
- **Goldene Regel:** Die KI bereitet vor, **abschicken, bezahlen, unterschreiben und löschen macht der Mensch.**

---

## 10. Sicherheit und Fairness

- **Versteckte Anweisungen (Prompt Injection):** Webseiten, Mails oder PDFs können Text enthalten, der die KI zu etwas anderem bringen will. Wenn eine KI mit Zugriff auf deine Mails oder Konten plötzlich etwas Ungewöhnliches vorschlägt, nicht einfach bestätigen.
- **Betrug erkennen:** KI macht täuschend echte Fake-Nachrichten, Stimmen und Bilder möglich. Bei Geldforderungen oder Druck („sofort überweisen“) immer über einen zweiten, bekannten Weg nachfragen.
- **Keine echten Personen nachbilden** (Fotos, Stimmen, Fake-Chats) ohne deren Einverständnis. Das kann andere verletzen und rechtliche Folgen haben.
- **Urheberrecht (keine Rechtsberatung):** Rein KI-erzeugte Inhalte sind in der Regel nicht geschützt, und fremde Texte bleiben fremde Texte. Was du veröffentlichst, verantwortest du.

---

## 11. Lernpfad in fünf Stufen

| Stufe | Ziel | Übung | Geschafft, wenn |
|---|---|---|---|
| **1. Briefen** | Rolle, Aufgabe, Kontext, Format | dieselbe Bitte einmal schwach, einmal gut prompten und vergleichen | du den Unterschied selbst begründen kannst |
| **2. Steuern** | Beispiele und Denkschritte | 3 eigene Beispiele geben, Text im gleichen Stil erzeugen | das Ergebnis ohne Nacharbeit passt |
| **3. Prüfen** | KI als Sparringspartner | eigenen Plan per Advocatus Diaboli prüfen lassen | du einen Einwand findest, den du vorher nicht gesehen hast |
| **4. Lernen** | KI als Nachhilfe | dich 10 Fragen lang abfragen lassen | du die Lücken kennst, nicht nur die Lösungen |
| **5. Einrichten** | persönliche Anweisungen, ein Projekt | Anweisungen nach 6.1 schreiben, ein Projekt anlegen | wiederkehrende Aufgaben ohne langes Erklären laufen |

**Tipp für den Coach:** Pro Sitzung eine Stufe. Am Ende fragen: „Was machst du beim nächsten Prompt anders?“

---

## 12. Zehn Regeln aus der Praxis

1. **Zahlen, Preise, Fristen und Paragrafen aus der echten Quelle**, nie nur aus der KI.
2. **„Nichts gefunden“ heißt nur: mit diesem Suchwort nichts gefunden.**
3. **Suchergebnis-Schnipsel sind keine Belege.** Die eigentliche Seite öffnen.
4. **Unklare Kurzaufträge führen zu geratenen Antworten.** Lieber einen Satz mehr schreiben.
5. **Wer „hilf mir entscheiden“ sagt, sollte eine Empfehlung verlangen**, keine endlose Liste.
6. **Was du an einem KI-Text änderst, sag der KI**, dann macht sie es beim nächsten Mal besser.
7. **„Klingt gut“ heißt nicht „stimmt“.** Nachrechnen, nachlesen, nachfragen.
8. **Ein Chat pro Thema.**
9. **Eigene Stimme behalten.** Texte, die du abgibst oder verschickst, in deine Worte bringen.
10. **Die KI ist ein Werkzeug, kein Orakel.** Du bleibst der Mensch, der entscheidet.

---

## 13. Glossar

| Begriff | Kurz erklärt |
|---|---|
| **Agent** | KI, die selbstständig Schritte mit Werkzeugen ausführt |
| **Chaining** | Aufgabe in mehrere aufeinander aufbauende Prompts zerlegen |
| **Few-Shot** | Anweisung plus wenige Beispiele |
| **Halluzination** | überzeugend formulierte, aber erfundene Aussage |
| **Kontextfenster** | Arbeitsgedächtnis der KI |
| **LLM** | Large Language Model, großes Sprachmodell (die Technik hinter ChatGPT, Claude, Gemini) |
| **Memory** | was sich die App über dich merkt, chatübergreifend |
| **Projekt** | Arbeitsraum mit festen Anweisungen und Dateien |
| **Prompt** | deine Eingabe, dein Auftrag an die KI |
| **Prompt Injection** | versteckte Anweisungen in Texten, die die KI umlenken sollen |
| **Skill** | wiederverwendbare Arbeitsanleitung für die KI |
| **Systemprompt** | dauerhafte Grundanweisung vor jedem Gespräch |
| **Token** | Texteinheit, mit der KIs rechnen (grob ein Wortteil; genaue Größe ungeprüft) |
| **Zero-Shot** | Aufgabe ohne Beispiele |

---

*Frohe Weihnachten. Bleib neugierig und kritisch, mit dem Bäumchen und mit der KI.*
