# Contributing · 參與貢獻

Thanks for helping grow this list. 感謝你幫忙擴充這份清單。

## Scope · 收錄範圍

Include a document when it:

- Is a **guideline, guidebook, standard or official playbook** about using AI (especially coding agents / AI-driven development) to build or maintain software.
- Is issued by a **government, public body, standards body or industry organization**, or is a widely used industry guideline.
- Has an official, stable URL.

Prefer a curated list over a collection: add documents that practitioners would actually use. News articles, vendor marketing and individual blog posts are out of scope, but can be cited as references inside a summary.

收錄條件：關於用 AI（特別是 coding agent／AI 驅動開發）開發或維護軟體的指南、標準或官方手冊；由**政府、公共機構、標準組織或產業組織**發布，或是業界廣泛使用的指南；有官方且穩定的網址。以「精選」為原則，新聞報導、廠商行銷與個人部落格不收錄，但可在摘要中作為參考資料引用。

## Before storing an original · 收錄原檔前先確認授權

1. Find the issuer's terms of use / copyright policy for the document.
2. Store the original file only if the terms **clearly allow redistribution with attribution**. Record the terms URL and the required attribution format.
3. If redistribution is not clearly allowed, **do not commit the file**. Link to the official URL instead and note why in the folder's LICENSE-NOTE.md.
4. Check for third-party content (logos, photos, figures owned by others) that may carry different terms.

收錄原檔前，先找到發布機關的利用條款；只有在條款**明確允許附出處轉載**時才提交原檔，並記錄條款網址與要求的出典格式。若不確定，就只放官方連結並在 LICENSE-NOTE.md 說明原因。也要確認是否含有第三方權利的內容（標誌、照片、圖表）。

## How to add a guideline · 新增步驟

1. Create a folder docs/<region>-<issuer-slug>/ (for example docs/jp-digital-agency/).
2. Add the original file if allowed, named with document ID and version.
3. Add LICENSE-NOTE.md with the source URL, retrieval date, license, attribution line and a note that the summary is unofficial.
4. Add summary-zh.md: a thorough Traditional Chinese (Taiwan, zh-TW) summary that follows the document's own structure, covers every chapter, keeps key original terms in parentheses, quotes concrete numbers and example values exactly, and does not add content that is not in the source. Put any commentary in a section clearly labeled as editorial.
5. Add the entry to README.md in Guidelines, By Region / Issuer and By Topic.
6. Add the entry to data/guidelines.json and update the counts and updated badge in README.md.

## Entry template · 條目範本

README row:

~~~md
| [Original title](docs/<folder>/summary-zh.md) (ID, version) | Issuer | YYYY-MM-DD | Language | [PDF](official-url) | [PDF](docs/<folder>/file.pdf) | [summary-zh.md](docs/<folder>/summary-zh.md) |
~~~

README note under the table:

~~~md
- **中文名稱（Original title）**: One or two English sentences on what it covers and why it matters. Pages. License: [license](docs/<folder>/LICENSE-NOTE.md).
  一到兩句繁中說明。
~~~

JSON entry:

~~~json
{
  "id": "<region>-<issuer-slug>-<doc-slug>",
  "title": "Original title",
  "title_zh": "繁中名稱",
  "issuer": "Issuer",
  "issuer_type": "government | standards-body | industry",
  "region": "JP",
  "published": "YYYY-MM-DD",
  "version": "1.0",
  "language": "ja",
  "pages": 0,
  "source_url": "https://...",
  "landing_url": "https://...",
  "local_copy": "docs/<folder>/file.pdf",
  "summary_zh": "docs/<folder>/summary-zh.md",
  "license": { "name": "...", "url": "https://...", "redistribution": "allowed-with-attribution" },
  "topics": ["governance", "security"]
}
~~~

## Summary quality · 摘要品質

- Faithful: nothing that is not in the source; mark uncertainty.
- Complete: every chapter in the table of contents is covered.
- zh-TW wording (Taiwan usage), with original key terms in parentheses on first use.
- Exact numbers and example values ("設定例" etc.).

## Pull requests

Open an issue or pull request. One guideline per pull request is easiest to review. 建議一個 PR 只新增一份指南。
