# Skill Recorder Analyzer

**Convierte una sesión de Skill Recorder en una skill reutilizable para agentes.**

**Idiomas:** [English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · Español · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

Skill Recorder Analyzer es un `SKILL.md` compuesto únicamente por instrucciones para agentes capaces de inspeccionar archivos e imágenes locales. Lee una sesión de trabajo grabada, reconstruye la intención del usuario y el flujo ordenado de trabajo, y convierte el procedimiento observado en una skill reutilizable y generalizada.

Este proyecto analiza datos de sesión existentes; **no es un grabador de pantalla ni un motor de reproducción de acciones**. No está afiliado a Microsoft, GitHub ni Hermes Agent.

## Qué hace

- Lee la línea de tiempo, la narración opcional, el flujo de eventos y los fotogramas clave necesarios.
- Contrasta aplicaciones, títulos de ventanas, URL, cambios del portapapeles y comandos de terminal.
- Separa el objetivo real del usuario de la actividad incidental de la interfaz y del ruido de la grabación.
- Produce un análisis estructurado con intención, confianza, evidencias y pasos ordenados.
- Generaliza un ejemplo grabado en un `SKILL.md` reutilizable, reemplaza valores fijos por tokens y prioriza API nativas, CLI y herramientas de archivos.

## Cómo funciona

1. Lee `bundle.json` como línea de tiempo principal.
2. Usa `narration.json` para basar el análisis en la intención expresada por el usuario.
3. Consulta `events.jsonl` para confirmar URL, comandos, cambios de aplicación y detalles del portapapeles.
4. Revisa solo los fotogramas necesarios para resolver ambigüedades.
5. Correlaciona las evidencias, elimina la actividad ajena al objetivo y describe el flujo real.
6. Propone un `SKILL.md` generalizado con manejo de entradas, casos límite y reglas de salida.

## Estructura de sesión esperada

| Ruta | Uso |
| --- | --- |
| `session.json` | Metadatos como plataforma y duración |
| `bundle.json` | Línea de tiempo ordenada y fotogramas relacionados |
| `events.jsonl` | Eventos de aplicaciones, navegador, portapapeles y terminal |
| `narration.json` | Transcripción opcional de la narración |
| `frames/` | Fotogramas clave extraídos |
| `video.json` | Metadatos opcionales del vídeo de pantalla |
| `analysis.json` | Análisis existente, si lo hay |

## Instalación

Coloca `SKILL.md` en el directorio de skills de tu agente. Ejemplo para Codex:

```bash
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

## Ejemplos

```text
Analiza esta sesión de Skill Recorder: /path/to/session
```

```text
Convierte este flujo grabado en un SKILL.md reutilizable y generaliza los detalles específicos.
```

## Salida

Incluye un título breve, una intención de una frase, confianza y justificación basada en evidencias, pasos ordenados con aplicaciones y referencias, y un procedimiento de skill reutilizable.

## Privacidad y seguridad

Las sesiones pueden contener títulos de ventanas, URL, previsualizaciones del portapapeles, capturas de pantalla, comandos de terminal y narración. Revisa la sesión antes de compartirla o pedir a un agente que la procese. Nunca grabes ni publiques contraseñas, claves API, tokens de acceso, documentos privados u otra información confidencial.

Este repositorio solo contiene el archivo de instrucciones; no contiene sesiones grabadas ni datos de usuarios. La skill no sube datos por sí misma, pero el agente o servicio usado para analizar una sesión puede procesar los archivos según su configuración y políticas.

## Limitaciones

- La sesión debe seguir la estructura esperada de Skill Recorder o tendrás que mapear la entrada manualmente.
- Las grabaciones incompletas y la ausencia de narración pueden dejar ambiguos el objetivo o las reglas de negocio implícitas.
- Una grabación muestra qué ocurrió, pero no necesariamente por qué fue correcto; revisa las skills generadas antes de usarlas en acciones importantes.

## Atribución

La metodología se basa en el proyecto open source [Skill Recorder](https://github.com/microsoft/skill-recorder) de Microsoft, con prompts adaptados de Hermes Agent Skill. Este repositorio contiene la skill de análisis, no la aplicación Skill Recorder.

## Licencia

MIT. Consulta la declaración de licencia en [`SKILL.md`](SKILL.md).
