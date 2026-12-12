---
name: write-spec
description: Nimm die aktuelle Konversation und schreibe eine Spezifikation dazu. Lege diese Spezifikation im Projektordner unter `/docs` ab. Stelle keine weiteren Fragen, fasse lediglich das zusammen, was bereits diskutiert wurde.
disable-model-invocation: true
---

Dieser Skill verwendet die aktuelle Konversation und Verständnis über die Codebasis und schreibt daraus eine Spezifikation. Stelle keine weiteren Fragen, fasse lediglich das zusammen, was bereits diskutiert wurde.

## Prozess
Durchsuche das Repo, um einen Überblick über den aktuellen Stand der Codebasis zu erlangen, falls dies noch nicht getan wurde. Verwende in der gesamten Spezifikation die Begriffe aus dem Glossar und beachte alle ADRs aus dem Bereich mit dem sich diese Spezifikation befasst.

Skizziere die Schnittstellen, an denen die Funktionen getestet werden. Bestehende Schnittstellen sollten gegenüber neuen bevorzugt werden. Wähle die höchstmögliche Schnittstelle. Falls neue Schnittstellen erforderlich sind, schlage diese an der höchstmöglichen Stelle vor. Je weniger Schnittstellen in der Codebasis vorhanden sind, desto besser – idealerweise sollte es nur eine geben.

Kläre mit dem Nutzer ab, ob diese Schnittstellen seinen Erwartungen entsprechen.

Verfasse die Spezifikation anhand der unten stehenden Vorlage und veröffentliche sie anschließend im Projektordner unter `/docs`.

<specification-template>

## Problemstellung
Das Problem, vor dem der Nutzer steht, aus dessen Perspektive.

## Lösungsansatz
Die Lösung des Problems, aus der Perspektive des Nutzers.

## User Stories
Eine LANGE, nummerierte Liste von User Stories. Jede User Story sollte folgendes Format haben:
- Als `Nutzergruppe` möchte ich `Anforderung/Feature`, sodass `Hintergrund/Vorteil`.

## Implementierungsentscheidungen
Eine Liste der getroffenen Implementierungsentscheidungen. Diese kann Folgendes umfassen:
- Die Bereiche, die erstellt bzw. geändert werden sollen
- Die Schnittstellen der Bereiche, die geändert werden sollen
- Technische Erläuterungen des Entwicklers
- Architekturentscheidungen
- Änderungen am Schema
- Schnittstellenbeschreibung / Contract
- Spezifische Interaktionen

Fügen Sie KEINE konkreten Dateipfade oder Codeausschnitte ein. Diese könnten sehr schnell veraltet sein.

## Tests
Eine Liste der Entscheidungen zum Thema Tests, inklusive:
- Eine Beschreibung was einen guten Test ausmacht (keine Details zur Implementierung)
- Welche Bereiche abgedeckt werden
- Stand der Technik für die Tests

## Out of Scope
Eine kurze Abgrenzung gegenüber den Inhalten, die nicht Teil dieser Spezifikation sind.

## Anmerkungen
Jede weitere notwendige Anmerkung bezüglich dieses Features.

<specification-template>