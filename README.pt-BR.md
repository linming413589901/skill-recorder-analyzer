# Skill Recorder Analyzer

**Transforme uma sessão do Skill Recorder em uma skill reutilizável para agentes.**

**Idiomas:** [English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · Português (Brasil) · [Русский](README.ru.md) · [Italiano](README.it.md)

O Skill Recorder Analyzer é um `SKILL.md` composto apenas por instruções para agentes capazes de inspecionar arquivos e imagens locais. Ele lê uma sessão de trabalho gravada, reconstrói a intenção do usuário e o fluxo ordenado de trabalho, e transforma o procedimento observado em uma skill reutilizável e generalizada.

Este projeto analisa dados de sessão existentes; **não é um gravador de tela nem um mecanismo de reprodução de ações**. Não é afiliado à Microsoft, ao GitHub ou ao Hermes Agent.

## O que ele faz

- Lê a linha do tempo da sessão, a narração opcional, o fluxo de eventos e os quadros-chave necessários.
- Cruza aplicativos, títulos de janelas, URLs, alterações da área de transferência e comandos do terminal.
- Separa o objetivo real do usuário das atividades incidentais da interface e do ruído da gravação.
- Produz uma análise estruturada com intenção, confiança, evidências e etapas ordenadas.
- Generaliza um exemplo gravado em um `SKILL.md` reutilizável, substitui valores fixos por tokens e prioriza APIs nativas, CLIs e ferramentas de arquivos.

## Como funciona

1. Leia `bundle.json` como a linha do tempo principal.
2. Use `narration.json` para ancorar a análise na intenção declarada pelo usuário.
3. Consulte `events.jsonl` para confirmar URLs, comandos, trocas de aplicativos e detalhes da área de transferência.
4. Veja apenas os quadros necessários para resolver ambiguidades.
5. Correlacione as evidências, filtre atividades fora do objetivo e descreva o fluxo real.
6. Ofereça um `SKILL.md` generalizado com tratamento de entradas, casos extremos e regras de saída.

## Estrutura esperada da sessão

| Caminho | Finalidade |
| --- | --- |
| `session.json` | Metadados como plataforma e duração |
| `bundle.json` | Linha do tempo ordenada e quadros relacionados |
| `events.jsonl` | Eventos de aplicativos, navegador, área de transferência e terminal |
| `narration.json` | Transcrição opcional da narração |
| `frames/` | Quadros-chave de tela extraídos |
| `video.json` | Metadados opcionais do vídeo de tela |
| `analysis.json` | Análise existente, quando houver |

## Instalação

Coloque `SKILL.md` no diretório de skills usado pelo seu agente. Exemplo para o Codex:

```bash
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

## Exemplos

```text
Analise esta sessão do Skill Recorder: /path/to/session
```

```text
Transforme este fluxo gravado em um SKILL.md reutilizável e generalize os detalhes específicos.
```

## Saída

A saída inclui um título curto, uma intenção em uma frase, confiança e justificativa baseada em evidências, etapas ordenadas com aplicativos e referências, e um procedimento de skill reutilizável.

## Privacidade e segurança

As sessões podem conter títulos de janelas, URLs, prévias da área de transferência, capturas de tela, comandos de terminal e narração. Revise uma sessão antes de compartilhá-la ou pedir que um agente a processe. Nunca grave nem publique senhas, chaves de API, tokens de acesso, documentos privados ou outras informações confidenciais.

Este repositório contém apenas o arquivo de instruções; não contém sessões gravadas nem dados de usuários. A skill não envia dados por conta própria, mas o agente ou serviço usado para analisar uma sessão pode processar os arquivos conforme suas próprias configurações e políticas.

## Limitações

- A sessão deve seguir a estrutura esperada do Skill Recorder; caso contrário, será necessário mapear a entrada manualmente.
- Gravações incompletas ou sem narração podem deixar ambíguos o objetivo e as regras de negócio implícitas.
- Uma gravação mostra o que aconteceu, mas não necessariamente por que estava correto; revise as skills geradas antes de usá-las em ações importantes.

## Atribuição

A metodologia de análise baseia-se no projeto open source [Skill Recorder](https://github.com/microsoft/skill-recorder) da Microsoft, com prompts adaptados do Hermes Agent Skill. Este repositório contém a skill de análise, não o aplicativo Skill Recorder.

## Licença

MIT. Consulte a declaração de licença em [`SKILL.md`](SKILL.md).
