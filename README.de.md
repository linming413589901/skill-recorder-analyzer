# Skill Recorder Analyzer

**Wandle eine Skill-Recorder-Sitzung in einen wiederverwendbaren Agent-Skill um.**

**Sprachen:** [English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · Deutsch · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

Skill Recorder Analyzer ist ein ausschließlich aus Anweisungen bestehendes `SKILL.md` für Agents, die lokale Dateien und Bilder untersuchen können. Es liest eine aufgezeichnete Arbeitssitzung, rekonstruiert die Absicht des Benutzers und den Ablauf und macht den beobachteten Prozess als wiederverwendbaren, verallgemeinerten Skill nutzbar.

Dieses Projekt analysiert vorhandene Sitzungsdaten; **es ist weder ein Bildschirmrekorder noch eine Engine zur Wiedergabe von Aktionen**. Es ist nicht mit Microsoft, GitHub oder Hermes Agent verbunden.

## Funktionen

- Liest Zeitachse, optionale Sprachaufnahme, Ereignisstrom und erforderliche Bildschirm-Keyframes.
- Gleicht Apps, Fenstertitel, URLs, Zwischenablageänderungen und Terminalbefehle ab.
- Trennt das eigentliche Ziel des Benutzers von nebensächlichen UI-Aktivitäten und Aufzeichnungsrauschen.
- Erstellt eine strukturierte Analyse mit Absicht, Konfidenz, Belegen und geordneten Schritten.
- Verallgemeinert ein Beispiel zu einem wiederverwendbaren `SKILL.md`, ersetzt feste Werte durch Tokens und bevorzugt native APIs, CLIs und Dateitools.

## Ablauf

1. `bundle.json` als primäre Zeitachse lesen.
2. `narration.json` verwenden, um die Analyse an der geäußerten Absicht auszurichten.
3. `events.jsonl` für genaue URLs, Befehle, App-Wechsel und Zwischenablagedetails prüfen.
4. Nur die zur Klärung von Unklarheiten erforderlichen Keyframes ansehen.
5. Belege abgleichen, irrelevante Aktivitäten herausfiltern und den tatsächlichen Ablauf beschreiben.
6. Einen verallgemeinerten `SKILL.md` mit Eingabeverarbeitung, Sonderfällen und Ausgaberegeln anbieten.

## Erwartete Sitzungsstruktur

| Pfad | Zweck |
| --- | --- |
| `session.json` | Metadaten wie Plattform und Dauer |
| `bundle.json` | Geordnete Zeitachse und verknüpfte Keyframes |
| `events.jsonl` | App-, Browser-, Zwischenablage- und Terminalereignisse |
| `narration.json` | Optionale Transkription der Sprachaufnahme |
| `frames/` | Extrahierte Bildschirm-Keyframes |
| `video.json` | Optionale Metadaten des Bildschirmvideos |
| `analysis.json` | Vorhandene Analyse, falls vorhanden |

## Installation

Lege `SKILL.md` im vom Agent verwendeten Skill-Verzeichnis ab. Beispiel für Codex:

```bash
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

## Beispiele

```text
Analysiere diese Skill-Recorder-Sitzung: /path/to/session
```

```text
Wandle diesen aufgezeichneten Workflow in einen wiederverwendbaren SKILL.md um und verallgemeinere die konkreten Details.
```

## Ausgabe

Die Ausgabe enthält einen kurzen Titel, eine einzeilige Absicht, Konfidenz und evidenzbasierte Begründung, geordnete Schritte mit Apps und Belegen sowie einen wiederverwendbaren Skill-Ablauf.

## Datenschutz und Sicherheit

Sitzungen können Fenstertitel, URLs, Zwischenablagevorschauen, Screenshots, Terminalbefehle und Sprachaufnahmen enthalten. Prüfe eine Sitzung, bevor du sie teilst oder von einem Agent verarbeiten lässt. Zeichne niemals Passwörter, API-Schlüssel, Zugriffstoken, private Dokumente oder andere vertrauliche Informationen auf und veröffentliche sie nicht.

Dieses Repository enthält nur die Anweisungsdatei und keine aufgezeichneten Sitzungen oder Benutzerdaten. Der Skill lädt selbst keine Daten hoch; der für die Analyse verwendete Agent oder Dienst kann die Dateien jedoch gemäß seinen Einstellungen und Richtlinien verarbeiten.

## Einschränkungen

- Die Sitzung muss der erwarteten Skill-Recorder-Struktur entsprechen, andernfalls ist eine manuelle Zuordnung erforderlich.
- Unvollständige Aufzeichnungen oder fehlende Sprachaufnahmen können Absicht und implizite Geschäftsregeln unklar machen.
- Eine Aufzeichnung zeigt, was passiert ist, aber nicht unbedingt, warum es korrekt war. Prüfe generierte Skills vor wichtigen Aktionen.

## Namensnennung

Die Analysemethodik basiert auf Microsofts Open-Source-Projekt [Skill Recorder](https://github.com/microsoft/skill-recorder); die Prompts wurden aus dem Hermes-Agent-Skill adaptiert. Dieses Repository enthält den Analyse-Skill, nicht die Skill-Recorder-Anwendung.

## Lizenz

MIT. Siehe die Lizenzangabe in [`SKILL.md`](SKILL.md).
