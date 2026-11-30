# ADR Format

ADRs liegen unter `docs/adr/` und verwenden eine fortlaufende Nummerierung: `0001-slug.md`, `0002-slug.md`, etc.

Erzeuge das `docs/adr/` Verzeichnis erst sobald das erste ADR benötigt wird.

## Template

```md
# {Kurztitel der Entscheidung}

{1–3 Sätze: Was ist der Hintergrund, was haben wir beschlossen und warum.}
```

Ein ADR kann aus einem einzigen Absatz bestehen. Der Sinn liegt darin, festzuhalten, *welche* Entscheidung getroffen wurde und *warum*, nicht darin, Abschnitte auszufüllen.

## Optionale Abschnitte

Fügen Sie diese nur hinzu, wenn sie einen echten Mehrwert bieten. Bei den meisten ADRs sind sie nicht erforderlich.

- **In Betracht gezogene Optionen**: nur, wenn die verworfenen Alternativen erwähnenswert sind
- **Konsequenzen**: nur, wenn nicht offensichtliche Folgewirkungen hervorgehoben werden müssen

## Wenn sich eine Entscheidung ändert

Der Code beschreibt, _was_ die App tut, und bleibt die maßgebliche Quelle dafür. Ein ADR ergänzt das _Warum_. Wenn der Code von einem ADR abweicht, verfasse ein neues ADR für die neue Entscheidung, führe den alten Ansatz unter „In Betracht gezogene Optionen“ auf („Wir haben dies versucht und es verworfen, weil…“) und lösche das alte ADR. Git bewahrt es auf. Lösche außerdem alle ADRs, die die unten aufgeführten Kriterien nicht erfüllen.

## Nummerierung

Durchsuche den Ordner `docs/adr/` nach der höchsten vorhandenen Nummer und erhöhe diese um eins.

## Wann sollte ein ADR angeboten werden?

Alle drei Bedingungen müssen erfüllt sein:

1. **Schwer rückgängig zu machen**: Die Kosten, die entstehen, wenn man später seine Meinung ändert, sind erheblich.
2. **Ohne Kontext verwirrend**: Ein zukünftiger Leser wird sich fragen: „Warum haben sie es so gemacht?“
3. **Das Ergebnis einer echten Abwägung**: Es gab echte Alternativen, und du hast dich aus bestimmten Gründen für eine davon entschieden.

Wenn eine Entscheidung leicht rückgängig zu machen ist, lass sie einfach weg: Du wirst sie ohnehin rückgängig machen. Wenn sie nicht überraschend ist, wird sich niemand fragen, warum. Wenn es keine echte Alternative gab, gibt es nichts weiter zu vermerken als: „Wir haben das Naheliegende getan.“

### Was qualifiziert sich für ein ADR

- **Architektonischer Aufbau.** „Wir nutzen ein Monorepo.“ „Das Schreibmodell basiert auf Ereignissen, das Lesemodell wird in Postgres projiziert.“
- **Integrationsmuster zwischen Kontexten.** „Bestellung und Abrechnung kommunizieren über Domänenereignisse, nicht über synchrones HTTP.“
- **Technologieentscheidungen, die eine Bindung mit sich bringen.** Datenbank, Message-Bus, Authentifizierungsanbieter, Bereitstellungsziel. Nicht jede Bibliothek: nur diejenigen, deren Austausch ein Quartal dauern würde.
- **Entscheidungen zu Grenzen und Geltungsbereich.** „Kundendaten gehören zum Kontext ‚Kunde‘; andere Kontexte greifen nur über die ID darauf zu.“ Die expliziten „Neins“ sind genauso wertvoll wie die „Ja“-Entscheidungen.
- **Bewusste Abweichungen vom naheliegenden Weg.** „Wir verwenden manuelles SQL anstelle eines ORM, weil X.“ Alles, wo ein vernünftiger Leser das Gegenteil annehmen würde. Diese verhindern, dass der nächste Entwickler etwas „korrigiert“, das bewusst so gewählt wurde.
- **Einschränkungen, die im Code nicht sichtbar sind.** „Wir können AWS aufgrund von Compliance-Anforderungen nicht verwenden.“ „Die Antwortzeiten müssen aufgrund des Partner-API-Vertrags unter 200 ms liegen.“
- **Abgelehnte Alternativen, wenn die Ablehnung nicht offensichtlich ist.** Wenn ihr GraphQL in Betracht gezogen und euch aus subtilen Gründen für REST entschieden habt, haltet dies fest; andernfalls wird jemand in sechs Monaten erneut GraphQL vorschlagen.