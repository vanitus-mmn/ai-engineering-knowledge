# AI Engineering Knowledge

AIエージェント、LLM、クラウド技術を中心に、技術知識・設計・実装・検証結果を蓄積する個人学習用リポジトリ。

単なる技術情報の収集にとどまらず、技術の仕組みを理解し、自ら実装・検証し、設計やアーキテクチャの判断に活用できる状態を目指す。

## Overview

本リポジトリでは、以下の領域を中心に技術ナレッジを蓄積する。

- **LLM**：基本構造、API、Structured Output、モデル活用
- **AI Agent**：Tool Calling、Agent Runtime、Memory、State管理
- **MCP**：アーキテクチャ、Server実装、外部連携
- **Multi-Agent**：Agent間連携、Orchestration、責任境界
- **Cloud / AWS**：Amazon Bedrockを中心としたクラウド活用
- **Security / Evaluation**：Agent Security、品質評価、Observability
- **Architecture**：システム設計、技術選定、ADR

上記は初期の重点領域であり、学習・調査の進展に応じて量子コンピューティング、ロボティクス、セキュリティなどの領域にも拡張する。

## Repository Structure

```text
ai-engineering-knowledge/
├── README.md
├── .gitignore
├── docs/
│   ├── llm/
│   ├── agent/
│   ├── mcp/
│   ├── aws/
│   ├── multi-agent/
│   ├── security/
│   └── architecture/
├── poc/
├── experiments/
└── adr/
```

※ ディレクトリ構成は初期構想。実際の学習・実装内容に応じて段階的に追加する。

## Knowledge Management

技術ナレッジは、以下の観点を意識して整理する。

- **Concept**：技術・概念の概要と基本的な仕組み
- **Architecture**：構成要素、データフロー、責任境界
- **Implementation**：実装方法、コード、設定
- **Verification**：検証条件、結果、制約、考察
- **Decision**：技術選定の理由、比較、設計判断

情報の収集だけで終わらせず、実装・検証を通じて理解を深めることを重視する。

## Learning Roadmap

AI Agent / LLMを中心に、6か月・24週間の学習計画を進行する。

| Period | Focus |
|---|---|
| Month 1 | LLM Fundamentals |
| Month 2 | Tool Calling & MCP |
| Month 3 | Agent Internals |
| Month 4 | Multi-Agent Architecture |
| Month 5 | Security & Evaluation |
| Month 6 | Architecture Design |

各週の学習内容、実施状況、理解度はNotionで管理する。

## Related Resources

- [Notion - AI Engineering Knowledge Hub](https://berry-woodwind-fc9.notion.site/AI-Engineering-Knowledge-Hub-4250946fdd5080519d40f2bbf2786d71)
- [note - 技術学習・ナレッジ基盤の構築記録](https://note.com/vanitus/n/n7da2d4df8e6c)

## Operating Principles

1. 技術情報は可能な限り一次情報・公式ドキュメントを確認する。
2. 調査内容と実際に検証した内容を区別する。
3. 実装結果だけでなく、検証条件・制約・課題も記録する。
4. 技術選定や設計判断は、理由と比較対象を残す。
5. 学習の進展に合わせてナレッジを継続的に更新する。

## Goal

技術を知っている状態から、仕組みを説明できる状態へ。

さらに、自ら設計・実装・検証し、技術的な判断を行える状態を目指す。
