# Skill Recorder Analyzer

**Trasforma una sessione di Skill Recorder in una skill riutilizzabile per agenti.**

**Lingue:** [English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · Italiano

Skill Recorder Analyzer è un `SKILL.md` composto solo da istruzioni, pensato per agenti in grado di esaminare file e immagini locali. Legge una sessione di lavoro registrata, ricostruisce l’intento dell’utente e il flusso ordinato delle attività, quindi trasforma la procedura osservata in una skill riutilizzabile e generalizzata.

Questo progetto analizza dati di sessione esistenti; **non è un registratore dello schermo né un motore per riprodurre azioni**. Non è affiliato a Microsoft, GitHub o Hermes Agent.

## Cosa fa

- Legge la sequenza temporale, la narrazione opzionale, il flusso di eventi e i fotogrammi chiave necessari.
- Incrocia applicazioni, titoli delle finestre, URL, modifiche agli appunti e comandi del terminale.
- Separa l’obiettivo reale dell’utente dalle attività incidentali dell’interfaccia e dal rumore della registrazione.
- Produce un’analisi strutturata con intento, livello di confidenza, prove e passaggi ordinati.
- Generalizza un esempio registrato in un `SKILL.md` riutilizzabile, sostituisce i valori fissi con token e privilegia API native, CLI e strumenti per i file.

## Come funziona

1. Legge `bundle.json` come sequenza temporale principale.
2. Usa `narration.json` per ancorare l’analisi all’obiettivo dichiarato dall’utente.
3. Controlla `events.jsonl` per URL, comandi, cambi di applicazione e dettagli degli appunti.
4. Esamina solo i fotogrammi necessari per chiarire le ambiguità.
5. Correla le prove, elimina le attività fuori contesto e descrive il flusso effettivo.
6. Propone un `SKILL.md` generalizzato con gestione degli input, casi limite e regole di output.

## Struttura prevista della sessione

| Percorso | Scopo |
| --- | --- |
| `session.json` | Metadati come piattaforma e durata |
| `bundle.json` | Sequenza ordinata e fotogrammi associati |
| `events.jsonl` | Eventi di applicazioni, browser, appunti e terminale |
| `narration.json` | Trascrizione opzionale della narrazione |
| `frames/` | Fotogrammi chiave estratti |
| `video.json` | Metadati opzionali del video dello schermo |
| `analysis.json` | Analisi esistente, se disponibile |

## Installazione

Inserisci `SKILL.md` nella directory delle skill usata dal tuo agente. Esempio per Codex:

```bash
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

## Esempi

```text
Analizza questa sessione di Skill Recorder: /path/to/session
```

```text
Trasforma questo flusso registrato in uno SKILL.md riutilizzabile e generalizza i dettagli specifici.
```

## Output

L’output include un titolo breve, un intento in una frase, livello di confidenza e motivazione basata sulle prove, passaggi ordinati con applicazioni e riferimenti, e una procedura Skill riutilizzabile.

## Privacy e sicurezza

Le sessioni possono contenere titoli delle finestre, URL, anteprime degli appunti, schermate, comandi del terminale e narrazione vocale. Controlla una sessione prima di condividerla o di chiedere a un agente di elaborarla. Non registrare né pubblicare mai password, chiavi API, token di accesso, documenti privati o altre informazioni riservate.

Questo repository contiene solo il file di istruzioni; non contiene sessioni registrate né dati degli utenti. La skill non carica dati autonomamente, ma l’agente o il servizio usato per l’analisi può elaborare i file secondo le proprie impostazioni e policy.

## Limiti

- La sessione deve rispettare la struttura prevista da Skill Recorder, altrimenti sarà necessario mappare manualmente l’input.
- Registrazioni incomplete o prive di narrazione possono rendere ambiguo l’intento o le regole aziendali implicite.
- Una registrazione mostra cosa è successo, ma non necessariamente perché fosse corretto; verifica le skill generate prima di usarle per azioni importanti.

## Attribuzione

La metodologia si basa sul progetto open source Microsoft [Skill Recorder](https://github.com/microsoft/skill-recorder), con prompt adattati da Hermes Agent Skill. Questo repository contiene la skill di analisi, non l’applicazione Skill Recorder.

## Licenza

MIT. Consulta la dichiarazione di licenza in [`SKILL.md`](SKILL.md).
