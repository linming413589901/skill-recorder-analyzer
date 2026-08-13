# Skill Recorder Analyzer

**Skill Recorder 세션을 재사용 가능한 에이전트 Skill로 변환합니다.**

**언어:** [English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · 한국어 · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

Skill Recorder Analyzer는 로컬 파일과 이미지를 검사할 수 있는 에이전트를 위한 지침 전용 `SKILL.md`입니다. 기록된 작업 세션을 읽고 사용자의 의도와 순서가 있는 작업 흐름을 복원한 뒤, 관찰된 절차를 재사용 가능하고 일반화된 Skill로 변환합니다.

이 프로젝트는 기존 세션 데이터를 분석하며 **화면 녹화기나 작업 재생 엔진이 아닙니다**. Microsoft, GitHub 또는 Hermes Agent와 제휴하지 않습니다.

## 기능

- 세션 타임라인, 선택적 내레이션, 이벤트 스트림 및 필요한 화면 키프레임을 읽습니다.
- 앱, 창 제목, URL, 클립보드 변경 및 터미널 명령을 교차 검증합니다.
- 사용자의 실제 목표와 무관한 UI 활동 및 녹화 노이즈를 분리합니다.
- 의도, 신뢰도, 근거 및 순서가 있는 단계를 포함한 구조화된 분석을 출력합니다.
- 고정값을 토큰으로 바꾸고 네이티브 API, CLI 및 파일 도구를 우선하는 재사용 가능한 `SKILL.md`를 만듭니다.

## 작동 방식

1. `bundle.json`을 기본 타임라인으로 읽습니다.
2. `narration.json`이 있으면 사용자가 말한 목표를 분석의 기준으로 삼습니다.
3. `events.jsonl`에서 정확한 URL, 명령, 앱 전환 및 클립보드 세부 정보를 확인합니다.
4. 모호한 부분을 해결할 때만 필요한 키프레임을 확인합니다.
5. 근거를 서로 대조하고 무관한 활동을 제거한 뒤 실제 작업 흐름을 설명합니다.
6. 입력 처리, 예외 및 출력 규칙이 포함된 일반화된 `SKILL.md`를 제안합니다.

## 예상 세션 구조

| 경로 | 용도 |
| --- | --- |
| `session.json` | 플랫폼 및 기간 등의 메타데이터 |
| `bundle.json` | 순서가 있는 타임라인과 연결된 키프레임 |
| `events.jsonl` | 앱, 브라우저, 클립보드 및 터미널 이벤트 |
| `narration.json` | 선택적 음성 내레이션 전사 |
| `frames/` | 추출된 화면 키프레임 |
| `video.json` | 선택적 화면 동영상 메타데이터 |
| `analysis.json` | 기존 분석 결과(있는 경우) |

## 설치

에이전트가 사용하는 Skill 디렉터리에 `SKILL.md`를 배치합니다. Codex 예시:

```bash
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

## 사용 예시

```text
이 Skill Recorder 세션을 분석해 주세요: /path/to/session
```

```text
이 기록된 작업 흐름을 재사용 가능한 SKILL.md로 변환하고 항목별 세부 정보를 일반화해 주세요.
```

## 출력

짧은 제목, 한 문장 의도, 신뢰도와 근거, 앱·증거·신뢰도를 포함한 단계, 입력 처리 및 출력 요구 사항이 있는 Skill 절차를 출력합니다.

## 개인정보 및 안전

세션에는 창 제목, URL, 클립보드 미리보기, 스크린샷, 터미널 명령 및 음성 내레이션이 포함될 수 있습니다. 공유하거나 에이전트에게 처리를 요청하기 전에 내용을 검토하세요. 비밀번호, API 키, 액세스 토큰, 비공개 문서 또는 기타 기밀 정보를 기록하거나 공개하지 마세요.

이 저장소에는 지침 파일만 있으며 녹화 세션이나 사용자 데이터는 포함되어 있지 않습니다. Skill 자체는 데이터를 업로드하지 않지만, 분석에 사용되는 에이전트나 서비스가 자체 설정과 정책에 따라 파일을 처리할 수 있습니다.

## 제한 사항

- 세션은 예상되는 Skill Recorder 구조를 따라야 합니다.
- 불완전한 녹화나 내레이션 누락으로 의도와 숨은 업무 규칙이 모호해질 수 있습니다.
- 녹화는 무엇이 일어났는지는 보여 주지만 왜 올바른지는 보장하지 않습니다. 중요한 작업에 사용하기 전에 생성된 Skill을 검토하세요.

## 저작 및 출처

분석 방법은 Microsoft 오픈 소스 [Skill Recorder](https://github.com/microsoft/skill-recorder)에 기반하며 프롬프트는 Hermes Agent Skill을 참고했습니다. 이 저장소는 분석 Skill을 제공하며 Skill Recorder 애플리케이션 자체를 제공하지 않습니다.

## 라이선스

MIT. 라이선스 선언은 [`SKILL.md`](SKILL.md)를 참고하세요.
