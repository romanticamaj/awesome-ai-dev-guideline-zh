<div align="center">

# Awesome AI Dev Guidelines (繁中) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Government and industry guidelines for AI-driven software development, with the original documents and Traditional Chinese (zh-TW) summaries.

各國政府與產業界的 AI 驅動軟體開發指南精選：收錄原文，並附繁體中文摘要。

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE) ![guidelines](https://img.shields.io/badge/guidelines-1-blue) ![summaries](https://img.shields.io/badge/summaries-zh--TW-orange) ![updated](https://img.shields.io/badge/updated-2026--12--23-green)

</div>

Coding agents such as Claude Code, Gemini CLI and Codex CLI now plan, write, test and review code on their own, and governments and industry bodies have started publishing rules for using them safely. This list collects those guidelines in one place, keeps the original document when its license allows, and adds a thorough Traditional Chinese summary for readers in Taiwan and the wider Chinese-speaking community.

AI 寫程式代理（coding agent）已經能自己規劃、寫程式、測試與審查，各國政府與產業組織也開始發布安全使用它們的規範。本清單把這些指南集中在一起：授權允許時保留原文，並附上完整的繁體中文摘要，方便台灣與華語圈的開發者、團隊與決策者快速掌握重點。

- 📄 **Originals kept**: originals are stored with attribution and license notes. 原文依授權收錄，並附出典與授權說明。
- 🇹🇼 **zh-TW summaries**: one thorough Traditional Chinese summary per guideline, with key original terms kept. 每份指南一篇完整繁中摘要，保留原文關鍵用語。
- 🧭 **Indexed two ways**: browse by region/issuer and by topic. 依地區／發布機關與主題索引。
- 🤖 **Machine-readable**: a JSON index for tools and agents at [data/guidelines.json](data/guidelines.json). 機器可讀索引。

## Contents

- [Guidelines](#guidelines)
- [By Region / Issuer](#by-region--issuer)
- [By Topic](#by-topic)
- [Data](#data)
- [Contributing](#contributing)
- [License](#license)

## Guidelines

Each entry gives the issuer, country/region, date and language, with links to the original, the local copy (if stored) and the zh-TW summary.

### Japan · 日本

| Guideline | Issuer | Date | Lang | Original | Local copy | 繁中摘要 |
| --- | --- | --- | --- | --- | --- | --- |
| [AI駆動開発実践ガイドブック ― AIを活用した政府情報システム開発の実践的な指針 ―](docs/jp-digital-agency/summary-zh.md) (DS-930, v1.0) | デジタル庁 戦略・組織グループ | 2026-12-17 | 日本語 | [PDF](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/e2a06143-ed29-4f1d-9c31-0f06fca67afc/d6556305/20261217_resources_standard_guidelines_guideline_01.pdf) · [Press release](https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79) | [PDF](docs/jp-digital-agency/ai-driven-development-guidebook-ds930-v1.0.pdf) | [summary-zh.md](docs/jp-digital-agency/summary-zh.md) |

- **AI 驅動開發實踐指南（AI駆動開発実践ガイドブック）**: Japan's Digital Agency guidebook for using AI, especially coding agents, to develop government information systems. AI does much of the work while humans keep judgment and responsibility. It covers four principles (safety first, human-centered, quality-oriented, continuous improvement), which tools may be used and what data may be entered, governance and outsourcing, AI usage logs, incident response, quality, security, copyright, AI-Ready deliverables, agent settings and checklists. 96 pages. License: PDL1.0 (see [license note](docs/jp-digital-agency/LICENSE-NOTE.md)).
  日本數位廳針對政府資訊系統開發使用 AI（特別是 AI 寫程式代理）的實踐指南：讓 AI 承擔大部分作業，判斷與責任由人承擔。涵蓋 4 個基本方針、可用工具與可輸入資訊、治理與外包、AI 使用 log、事件應變、品質、安全、著作權、AI-Ready 成果物、代理設定與檢查清單。共 96 頁。

## By Region / Issuer

| Region | Issuer type | Guideline |
| --- | --- | --- |
| 🇯🇵 Japan | Government (Digital Agency) | [AI駆動開発実践ガイドブック (DS-930)](docs/jp-digital-agency/summary-zh.md) |

More regions will be added as guidelines are collected, such as Taiwan, the United States, the European Union, the United Kingdom, Singapore, international standards bodies and industry. 之後會陸續加入台灣、美國、歐盟、英國、新加坡、國際標準組織與產業界的指南。

## By Topic

Topics follow the structure of the first entry; each topic links to the summaries that cover it.

| Topic | 主題 | Guidelines |
| --- | --- | --- |
| Principles and governance | 基本方針與治理 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#12-ai-驅動開發的定義與-4-個基本方針) |
| Allowed tools and data input | 可用工具與資料輸入 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#13-可使用的-ai-工具與可輸入的資訊) |
| Outsourcing and contracts | 外包與契約 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#14-責任體制與治理) |
| AI usage logs and incidents | AI 使用 log 與事件應變 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#ai-使用-log143) |
| Quality assurance and metrics | 品質保證與量化指標 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#品質162165) |
| Security, agents and MCP | 安全、代理權限與 MCP | [JP DS-930](docs/jp-digital-agency/summary-zh.md#23-安全與-cicd-設定) |
| Copyright and OSS licenses | 著作權與開源授權 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#著作權與授權168) |
| Development phases and AI-Ready docs | 開發工程與 AI-Ready 文件 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#17-開發工程與-ai-活用) |
| Prompts and agent config files | 提示詞與代理設定檔 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#22-各工程的-ai-活用與提示詞範例) |
| Checklists | 檢查清單 | [JP DS-930](docs/jp-digital-agency/summary-zh.md#24-檢查清單ae) |

## Data

[data/guidelines.json](data/guidelines.json) lists every entry with its issuer, region, date, language, links, license and topics, for tools and AI agents.

## Contributing

Contributions are welcome: suggest a guideline, fix a summary, or report a newer edition. See [CONTRIBUTING.md](CONTRIBUTING.md) for the scope, the entry template and the license check required before storing an original.

歡迎推薦新的指南、修正摘要或回報新版。收錄範圍、條目範本，以及收錄原檔前必須做的授權確認，請見 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

- **This repository's own content** (README, summaries, index and notes) is released under CC0-1.0 (see the LICENSE file), the license recommended for Awesome lists.
- **Third-party documents keep their own licenses.** Each stored original has a LICENSE-NOTE.md with its source citation and license, for example [docs/jp-digital-agency/LICENSE-NOTE.md](docs/jp-digital-agency/LICENSE-NOTE.md). Summaries are unofficial translations/edits by this repository's maintainers and are not endorsed by the issuing organizations.

本 repo 自行撰寫的內容採 CC0-1.0；第三方原文保留各自的授權，各資料夾的 LICENSE-NOTE.md 記載出典與授權。摘要為非官方翻譯與整理，不代表發布機關立場。

Maintained by [@romanticamaj](https://github.com/romanticamaj).
