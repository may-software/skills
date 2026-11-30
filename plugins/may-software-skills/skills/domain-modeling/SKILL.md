---
name: domain-modeling
description: Baue und teile das Domänenmodell (domain model) eines Projektes. Verwende diesen Skill, wenn über Terminologie der Codebasis und Logistik diskutiert wird, schreibe oder ändere das Glosar (GLOSSARY.md), oder wenn Einträge im Architekturentscheidungsprotokol (Architecture Decision Record, kurz ADR) ergänzt oder verändert werden. 
---

# Domain Modeling

Entwickle und verfeinere das Domänenmodell des Projekts aktiv während der Entwurfsphase. Dies ist die *aktive* Disziplin: Begriffe hinterfragen, Szenarien für Grenzfälle erfinden und das Glossar sowie getroffene Entscheidungen sofort festhalten, sobald sie sich herauskristallisieren. (Das bloße *Lesen* von `GLOSSARY.md`, um sich mit der Terminologie vertraut zu machen, ist nicht dieser Skill: Das ist eine einzeilige Gewohnheit, die jeder Skill beherrscht. Dieser Skill kommt zum Tragen, wenn das Modell verändern wird, nicht nur, wenn es genutzt wird.)

## Ordner- und Dokumentenstruktur

```
/
├── docs/
│   ├── GLOSSARY.md
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```
Erstelle Dateien erst dann, wenn es tatsächlich nötig ist: Nur dann, wenn es etwas zu schreiben gibt. Falls keine Datei `GLOSSARY.md` vorhanden ist, erstelle eine, sobald der erste Begriff geklärt wird. Falls kein Verzeichnis `docs/adr/` vorhanden ist, erstelle es, sobald das erste ADR benötigt wird.

## Während der Session

### Hinterfrage das Glossar

Wenn der Benutzer einen Begriff verwendet, der im Widerspruch zur bestehenden Terminologie in `GLOSSARY.md` steht, weise ihn sofort darauf hin. „In Ihrem Glossar wird ‚Stornierung‘ als X definiert, aber der Benutzer scheint Y zu meinen. Was gilt nun?“

### Unklare Formulierungen präzisieren

Wenn der Benutzer vage oder mehrdeutige Begriffe verwendet, schlage einen präzisen Standardbegriff vor. Du sprichst von ‚Konto‘: Meinst Du damit den Kunden oder den Benutzer? Das sind zwei verschiedene Dinge.“

### Konkrete Szenarien erörtern

Wenn es um Domänenbeziehungen geht, sollten diese anhand konkreter Szenarien auf Herz und Nieren geprüft werden. Entwickel Szenarien, die Grenzfälle untersuchen und den Benutzer dazu zwingen, die Grenzen zwischen den Konzepten genau zu definieren.

### Verweis auf den Code

Wenn der Benutzer erklärt, wie etwas funktioniert, überprüfe, ob der Code damit übereinstimmt. Falls ein Widerspruch festgestellt wird, weise darauf hin: Dein Code storniert ganze Bestellungen, aber Du hast gerade gesagt, dass eine Teilstornierung möglich ist. Was stimmt nun?“

### Aktualisiere GLOSSARY.md umgehend

Sobald ein Begriff geklärt ist, aktualisiere `GLOSSARY.md` umgehend. Sammle diese Einträge nicht, sondern trage sie sofort ein, sobald sie auftauchen. Halte dich dabei an das Format in [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md).

Die Datei `GLOSSARY.md` sollte keinerlei Implementierungsdetails enthalten. Behandel `GLOSSARY.md` nicht als Spezifikation, Notizblock oder Sammelstelle für Implementierungsentscheidungen. Es handelt sich um ein Glossar und um nichts anderes.

### Gehe sparsam mit ADRs um

Bietedie Einrichtung eines ADR nur dann an, wenn alle drei Bedingungen erfüllt sind:

1. **Schwer rückgängig zu machen**: Die Kosten, die entstehen, wenn man später seine Meinung ändert, sind erheblich.
2. **Ohne Kontext verwirrend**: Ein zukünftiger Leser wird sich fragen: „Warum haben sie es so gemacht?“
3. **Das Ergebnis einer echten Abwägung**: Es gab echte Alternativen, und du hast dich aus bestimmten Gründen für eine davon entschieden.

Falls eine der drei Angaben fehlt, lasse den ADR-Eintrag weg. Verwende das Format aus [ADR-FORMAT.md](./ADR-FORMAT.md).