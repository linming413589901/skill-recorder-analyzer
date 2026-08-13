# Skill Recorder Analyzer

**Skill Recorder のセッションを再利用可能なエージェント Skill に変換します。**

**言語:** [English](README.md) · [简体中文](README.zh-CN.md) · 日本語 · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md)

Skill Recorder Analyzer は、ローカルファイルと画像を調査できるエージェント向けの、命令だけで構成された `SKILL.md` です。記録された作業セッションを読み取り、ユーザーの意図と手順を復元し、観察したワークフローを再利用可能な Skill として一般化します。

このプロジェクトは既存のセッションデータを分析するもので、**スクリーンレコーダーでも操作の再生エンジンでもありません**。Microsoft、GitHub、Hermes Agent とは提携していません。

## 機能

- セッションのタイムライン、任意のナレーション、イベントストリーム、必要な画面キーフレームを読み取ります。
- アプリ、ウィンドウタイトル、URL、クリップボードの変更、ターミナルコマンドを照合します。
- 本来の目的と、無関係な UI 操作や記録ノイズを分離します。
- 意図、確信度、根拠、手順を含む構造化分析を出力します。
- 固定値をトークンに置き換え、ネイティブ API、CLI、ファイルツールを優先する再利用可能な `SKILL.md` を生成します。

## 仕組み

1. `bundle.json` を主要なタイムラインとして読み取ります。
2. `narration.json` があれば、ユーザーが述べた目的を分析の基準にします。
3. `events.jsonl` から正確な URL、コマンド、アプリ切り替え、クリップボード情報を確認します。
4. 曖昧な点を解消する場合だけ、必要なキーフレームを確認します。
5. 根拠を相互参照し、無関係な活動を除外して実際のワークフローを記述します。
6. 入力処理、例外、出力規則を含む一般化された `SKILL.md` を提案します。

## 想定するセッション構成

| パス | 用途 |
| --- | --- |
| `session.json` | プラットフォームや時間などのメタデータ |
| `bundle.json` | 順序付きタイムラインと関連キーフレーム |
| `events.jsonl` | アプリ、ブラウザー、クリップボード、ターミナルのイベント |
| `narration.json` | 任意の音声ナレーションの文字起こし |
| `frames/` | 抽出された画面キーフレーム |
| `video.json` | 任意の画面動画メタデータ |
| `analysis.json` | 既存の分析結果（存在する場合） |

## インストール

エージェントが使用する Skill ディレクトリに `SKILL.md` を配置します。Codex の例:

```bash
mkdir -p ~/.codex/skills/skill-recorder-analyzer
curl -fsSL https://raw.githubusercontent.com/linming413589901/skill-recorder-analyzer/main/SKILL.md \
  -o ~/.codex/skills/skill-recorder-analyzer/SKILL.md
```

## 使用例

```text
この Skill Recorder セッションを分析してください: /path/to/session
```

```text
この記録済みワークフローを再利用可能な SKILL.md に変換し、固有の詳細を一般化してください。
```

## 出力

短いタイトル、目的、確信度、根拠、アプリと証拠を含む手順、入力処理と出力要件を備えた Skill 手順を出力します。

## プライバシーと安全性

セッションにはウィンドウタイトル、URL、クリップボードのプレビュー、スクリーンショット、ターミナルコマンド、音声ナレーションが含まれる場合があります。共有または分析する前に内容を確認してください。パスワード、API キー、アクセストークン、非公開文書などを記録・公開しないでください。

このリポジトリには命令ファイルだけが含まれ、録画セッションやユーザーデータは含まれません。Skill 自体はデータをアップロードしませんが、分析に使用するエージェントやサービスは独自の設定とポリシーに従ってファイルを処理する場合があります。

## 制限事項

- セッションは想定された Skill Recorder の構成に従う必要があります。
- 不完全な記録やナレーションの欠落により、目的や暗黙の業務ルールが曖昧になる場合があります。
- 記録は何が起きたかを示しますが、なぜ正しいかまでは保証しません。重要な操作には生成された Skill を確認してください。

## 帰属表示

分析方法は Microsoft のオープンソース [Skill Recorder](https://github.com/microsoft/skill-recorder) に基づき、プロンプトは Hermes Agent Skill を参考にしています。本リポジトリは分析 Skill を提供するもので、Skill Recorder アプリ本体ではありません。

## ライセンス

MIT。ライセンスの宣言は [`SKILL.md`](SKILL.md) を参照してください。
