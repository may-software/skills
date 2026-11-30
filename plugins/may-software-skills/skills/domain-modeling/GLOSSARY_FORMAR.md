# GLOSSARY.md Format

## Struktur

```md
# {Kontext Name}

{Eine ein- bis zweizeilige Beschreibung, worum es bei diesem Kontext geht und warum er existiert.}

## Terminologie

**Auftrag**:
Codereferenz: `Order`
{Eine ein- bis zweizeilige Beschreibung des Begriffs}
_Vermeide_: Kauf, Transaktion
_Synonyme_: Bestellung

**Rechnung**:
Codereferenz: `Invoice`
{Eine ein- bis zweizeilige Beschreibung des Begriffs}
_Vermeide_: Berechnung, Zahlungsaufforderung

**Kunde**:
Codereferenz: `Customer`
{Eine ein- bis zweizeilige Beschreibung des Begriffs}
_Vermeide_: Käufer, Abnehmer, Verbraucher
```

## Regeln

- **Sei entschlossen.** Wenn es mehrere Begriffe für denselben Begriff gibt, wähle den besten aus und führe die anderen unter `_Vermeide_` auf.
- **Explizite Angabe von Synonymen** Synonyme werden nur hinzugefügt wenn diese explizit vom Nuter definiert werden, füge diese unter `_Synonyme_` auf. Füge den Abschnitt `_Synonyme_` für einen Begriff erst hinzu, sobald das erste Synonym definiert wurde.
- **Codereferenz angeben** Füge under `Codereferenz:` den Name so wie dieser in der Codebasis verwendet wird hinzu. Ist dieser unklar frage beim Nutzer nach.
- **Halte Definitionen prägnant.** Maximal ein bis zwei Sätze. Definiere, was es IST, nicht was es tut.
- **Andere Begriffe aus dem Glossar innerhalb einer Definition fett markieren.** Wenn in einer Definition ein anderer Begriff erwähnt wird, schreibe ihn als `**<Begriff>**` und erkläre im Abschnitt, in welcher Beziehung die beiden Begriffe zueinander stehen.
- **Füge nur Begriffe hinzu, die spezifisch für den Kontext des Projekts sind.** Allgemeine Programmierkonzepte (timeouts, error types, utility patterns) gehören nicht hierher, auch wenn sie im Projekt ausgiebig verwendet werden. Bevor ein Begriff hinzugefügt wird, frage Dich: Handelt es sich um ein Konzept, das nur in diesem Kontext vorkommt, oder um ein allgemeines Programmierkonzept? Nur Ersteres gehört hierher.
- **Gruppiere Begriffe unter Unterüberschriften**, wenn sich natürliche Cluster bilden. Wenn alle Begriffe zu einem einzigen zusammenhängenden Bereich gehören, reicht eine einfache Liste aus.