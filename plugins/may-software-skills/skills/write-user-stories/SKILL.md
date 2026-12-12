---
name: write-user-stories
description: Schneide die Spezifikation, den Plan oder die aktuelle Konversation in eine Reihe Tracer-Bullet-User-Stories (vertikaler Schnitt). Jede User Story gibt an, von welchen anderen User Stories diese blockiert wird. Veröffentliche die User Stories auf dem konfigurierten Projektmanagement-Tool.
disable-model-invocation: true
---

Schneide die Spezifikation, den Plan oder die aktuelle Konversation in eine Reihe Tracer-Bullet-User-Stories (vertikaler Schnitt). Jede User Story gibt an, von welchen anderen User Stories diese blockiert wird. 

Veröffentliche die User Stories auf dem konfigurierten Projektmanagement-Tool. Falls kein Projektmanagement-Tool konfiguriert ist, weise den Nutzer darauf hin, dass dieser erst eins konfigurieren muss. Mache nur weiter, wenn ein Projektmanagement-Tool konfiguriert ist.

## Prozess

### 1. Aufgabe erfassen
Beachte alles, was sich bereits in dem Kontext befindet. Wenn der Nutzer noch keine Referenz auf eine Spezifikation oder einen Plan gegeben hat, frage ihn gezielt danach. Mache erst weiter, wenn eine Referenz vom Nutzer geliefert wurde oder dieser explizit angegeben hat, dass es dies nicht gibt. Lies den gesamten Inhalt des Dokuments.

### 2. Erkunde die Codebasis (optional)
Falls die Codebasis noch nicht erkundet wurde, erkunde diese. Tue dies, um den aktuellen Stand zu verstehen.
Verwende die Fachbegriffe aus dem Glossar und beachte die ADRs, welche in Verbindung zu dieser Aufgabe stehen.
Evaluiere die Option, den bestehenden Code anzupassen, um die Implementierung möglichst simpel zu gestalten.

### 3. Entwerfe den vertikalen Schnitt
Die User Stories sollen in Tracer-Bullet-User-Stories nach "The Pragmatic Programmer" geschnitten werden. 

<vertical-slice-rules>
- Jeder Abschnitt durchläuft einen schmalen, aber VOLLSTÄNDIGEN Pfad durch alle Schichten (Schema, API, UI, Tests): vertikal, NICHT ein horizontaler Ausschnitt einer einzelnen Schicht.
- Ein abgeschlossener Abschnitt ist für sich allein vorführbar oder überprüfbar.
- Jeder Abschnitt ist so dimensioniert, dass er in ein einzelnes neues Kontextfenster passt.
- Jegliche Vorbereitung sollte zuerst erfolgen.

Weise jeder User Story ihre blockierenden User Stories zu: Die anderen User Stories, die abgeschlossen sein müssen, bevor mit dieser begonnen werden kann. Eine User Story ohne Blocker kann sofort begonnen werden.

</vertical-slice-rules>

### 4. Verifiziere den Schnitt mit dem Nutzer
Stelle die vorgeschlagene Aufschlüsselung als nummerierte Liste dar. Zeige für jede User Story Folgendes an:

- **Titel**: kurzer, beschreibender Name
- **Blockiert durch**: welche anderen User Stories (falls vorhanden) müssen zuerst abgeschlossen werden
- **Was es leistet**: das End-to-End-Verhalten, das diese User Story ermöglicht

Frage den Benutzer:

- Ist die Granularität angemessen? (zu grob / zu fein)
- Sind die Blockierungsbeziehungen korrekt: Hängt jede User Story nur von User Stories ab, die sie tatsächlich blockieren?
- Sollten User Stories zusammengeführt oder weiter aufgeteilt werden?

Wiederhole diesen Vorgang, bis der Nutzer die Aufschlüsselung genehmigt.

### 5. Veröffentliche die User Stories
Veröffentliche die genehmigten User Stories auf dem Projektmanagement-Tool.

- Veröffentliche ein Issue pro User Story in der Reihenfolge der Abhängigkeiten (Blockierer zuerst), damit die Blockierbeziehungen jeder User Story auf echte Identifikatoren verweisen können. Verwende die plattforminterne Blockierbeziehung, sofern vorhanden; andernfalls setze das Feld „Blockiert durch“ jeder User Story auf die blockierenden Issues. Wenn die Quelle ein bestehendes Issue war, mache jedes Ticket zu dessen Unter-Issue (gemäß der Funktionsweise des Projektmanagement-Tools). Vergib das Label `ready`, sofern nicht anders angegeben wurde.

Schließe oder ändere KEIN übergeordnetes Element.

Verfasse die User Stories anhand der unten stehenden Vorlage und veröffentliche sie anschließend auf dem konfigurierten Projektmanagement-Tool.

<user-story-template>

## Epic (optional)
Falls ein Epic oder Parent zu dieser User Story existiert, führe diesen hier auf. Titel des Epics oder Parent gefolgt von einer Referenz zu diesem.

## Beschreibung
Eine Beschreibung des Verhaltens, welches in dieser User Story umgesetzt wird, aus der Perspektive des Nutzers. Die Beschreibung folgt dem vertikalen Schnitt des Tickets über alle Schichten, die Schichten werden nicht einzeln beschrieben.

## Akzeptanzkriterien
- [ ] Kriterium 1
- [ ] Kriterium 2

## Blockiert durch
Eine Liste aller User Stories, welche die Bearbeitung dieser User Story blockieren. Titel der blockierenden User Story gefolgt von einer Referenz zu dieser. Wenn diese User Story durch keine andere blockiert wird, vermerke das mit `none`.

</user-story-template>

Vermeide Dateipfade oder Codeausschnitte!