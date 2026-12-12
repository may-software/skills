# May Software Skills

Dieses Repo ist ein Claude-Code-Marketplace namens `may-software-marketplace`. Es enthält das Plugin `may-software-skills`, das die gesammelten Skills von May Software bündelt (aktuell: `maieutic`, `domain-modeling`, `write-spec` und `write-user-stories`). Wer das Plugin einmal installiert, hat die Skills in allen Projekten.

## Skills

| Skill | Zweck |
| --- | --- |
| `maieutic` | Befragt den Nutzer unerbittlich zu einem Plan, einer Entscheidung oder einer Idee, um die Überlegungen auf Herz und Nieren zu prüfen. |
| `domain-modeling` | Baut und verfeinert das Domänenmodell eines Projekts: hinterfragt Begriffe, prüft sie an Grenzfall-Szenarien und hält das Glossar (`docs/GLOSSARY.md`) sowie Architekturentscheidungen (`docs/adr/`) fest. |
| `write-spec` | Fasst die aktuelle Konversation ohne weitere Rückfragen zu einer Spezifikation zusammen (Begriffe aus dem Glossar, ADRs beachtet, Test-Schnittstellen skizziert) und legt sie unter `docs/` ab. |
| `write-user-stories` | Schneidet eine Spezifikation, einen Plan oder die aktuelle Konversation in Tracer-Bullet-User-Stories (vertikale Schnitte) mit Abhängigkeiten und veröffentlicht sie im konfigurierten Projektmanagement-Tool. |

`write-spec` und `write-user-stories` setzen `disable-model-invocation: true`: Claude startet sie nicht von selbst, sie laufen nur per Slash-Befehl, z. B. `/may-software-skills:write-spec`.

## Installation

Die Befehle laufen in einem normalen Terminal (PowerShell, cmd, bash). Voraussetzung ist eine installierte Claude-Code-CLI (`claude --version`).

1. Marketplace hinzufügen:

   ```powershell
   claude plugin marketplace add may-software/skills
   ```

2. Plugin installieren:

   ```powershell
   claude plugin install may-software-skills@may-software-marketplace
   ```

3. Prüfen, ob das Plugin aktiv ist:

   ```powershell
   claude plugin list
   ```

4. Eine neue Claude-Code-Session starten. Die Skills erscheinen dann als `may-software-skills:<skill>`, z. B. `/may-software-skills:maieutic`.

In der Claude-Code-CLI selbst gehen auch die Slash-Befehle `/plugin marketplace add …` und `/plugin install …`. Jeder Befehl wird einzeln abgeschickt. In der Desktop-App öffnet `/plugin` nur den Einstellungsdialog, dort also die Terminal-Befehle oben nutzen.

## Automatisch fürs Team

Soll jedes Teammitglied das Plugin in einem bestimmten Projekt bekommen, kommt dieser Block in die `.claude/settings.json` des Projekts. Beim Öffnen des Projekts bietet Claude Code Marketplace und Plugin dann zur Installation an.

```json
{
  "extraKnownMarketplaces": {
    "may-software-marketplace": {
      "source": { "source": "github", "repo": "may-software/skills" }
    }
  },
  "enabledPlugins": {
    "may-software-skills@may-software-marketplace": true
  }
}
```

## Neue Skills und Updates

Eine neue Skill ist ein Ordner mit einer `SKILL.md` unter `plugins/may-software-skills/skills/`. Der Ordner `plugins/` liegt im Repo-Root, nicht in `.claude-plugin/`.

```
skills/                              ← Repo-Root
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── may-software-skills/
│       ├── .claude-plugin/plugin.json
│       └── skills/
│           ├── domain-modeling/SKILL.md
│           ├── maieutic/SKILL.md
│           ├── write-spec/SKILL.md
│           └── write-user-stories/SKILL.md
└── README.md
```

Jede `SKILL.md` beginnt mit `name` und `description` im Frontmatter. Die `description` sagt, was die Skill tut und wann Claude sie verwenden soll.

1. Skill anlegen oder ändern.
2. `version` in `plugin.json` und `marketplace.json` erhöhen.
3. Lokal prüfen mit `claude plugin validate .`, dann committen und pushen.
4. Auf jedem Rechner das Update ausführen (siehe unten).

## Plugin aktualisieren

Sobald eine neue Version gepusht ist, wird sie auf jedem Rechner so übernommen:

1. Marketplace neu einlesen, damit Claude Code die neue Version vom Repo holt:

   ```powershell
   claude plugin marketplace update may-software-marketplace
   ```

2. Falls das Plugin danach noch die alte Version zeigt, es direkt aktualisieren:

   ```powershell
   claude plugin update may-software-skills@may-software-marketplace
   ```

3. Prüfen, ob die neue Version aktiv ist:

   ```powershell
   claude plugin list
   ```

4. Eine neue Claude-Code-Session starten. `/reload-plugins` reicht nicht: Es lädt nur die bereits installierte Version neu und holt keine neue vom Repo.

## Fehlerbehebung

| Meldung / Verhalten | Ursache | Lösung |
| --- | --- | --- |
| `/plugin …` öffnet nur die Einstellungen | Die Desktop-App nimmt bei `/plugin` keine Argumente an | Die `claude plugin …`-Befehle im Terminal ausführen |
| `Source path does not exist: …\plugins\may-software-skills` | `plugins/` liegt im Repo nicht im Root (z. B. in `.claude-plugin/`) | `plugins/` in den Repo-Root verschieben, pushen, `claude plugin marketplace update may-software-marketplace` |
| `No marketplace description provided` | `marketplace.json` hat keine Beschreibung | `"metadata": { "description": "…" }` ergänzen |
| Skill erscheint nicht | Die laufende Session hat das Plugin noch nicht geladen | Neue Session starten, `claude plugin list` prüfen |
| Nach dem Update ist noch die alte Version aktiv | `version` wurde nicht erhöht oder der Marketplace nicht neu eingelesen | `version` erhöhen und pushen, dann die Schritte unter „Plugin aktualisieren“ ausführen |
