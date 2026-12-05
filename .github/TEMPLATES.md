# 協作範本

- Issue 表單: 在 GitHub 開新 Issue 時選用, 會自動加上對應 label. 已關閉空白 Issue.
  - [Bug 回報](ISSUE_TEMPLATE/bug.yml): `bug`.
  - [功能改進](ISSUE_TEMPLATE/feature.yml): `enhancement`.
  - [討論](ISSUE_TEMPLATE/discussion.yml): `discussion`.
- [PR 範本](pull_request_template.md): 在 GitHub 開新 PR 時自動帶入.

## 撰寫格式

- Issue, PR 與需要分析的討論回覆, 各段內容請以條列式撰寫, 每點說明一件事.
- 補充原因, 結果或限制時使用子條列, 不必每點都加子條列.
- 重現與操作步驟使用編號清單, Issue 完成條件使用 Checkbox.
- 避免大段文字與沒有內容的空項目. 簡短確認仍可直接回答.

## 標題

- Issue 標題直接寫摘要, 類型由表單的 label 標示, 不再加 [Bug], [功能] 或 [討論] 前綴.

## Label

- 每張 Issue 選一個主要類型, 優先度最多一個, 兩者分開管理. 各 repo 使用相同的 label 名稱與顏色, 新建或重建時依下表設定.
- Issue 表單只會套用已存在的 label. 優先度下拉選單不會轉成 label, 需要時開單後手動補上.

| 類型 | 顏色 | 用途 | 常見 Commit type |
| --- | --- | --- | --- |
| `bug` | `#d73a4a` | 已確認的程式錯誤, 或不符合已採用規格的行為 | `fix` |
| `enhancement` | `#a2eeef` | 新增功能, 原版對齊, 或擴充, 改善既有功能 | `feat` |
| `refactor` | `#7057ff` | 重構或架構整理, 保留既有對外行為 | `refactor` |
| `documentation` | `#0075ca` | 文件新增, 修正或整理 | `docs` |
| `maintenance` | `#6a737d` | CI, 建置, 依賴, 測試與其他維護 | `ci`, `build`, `test`, `chore` |
| `discussion` | `#d876e3` | 規格或方案待確認, 需留下採用, 延期或不採用的決定 | 依實際修改 |

- 不使用 `feature`. 新功能與改善一律使用 `enhancement`.
- `discussion` 有結論後, 可改為實際交付的類型.

| 優先度 | 顏色 | 說明 |
| --- | --- | --- |
| `P0` | `#b60205` | 緊急: 嚴重漏洞, 資料損失或服務無法運作 |
| `P1` | `#d93f0b` | 高: 影響核心功能, 或有明確的優先需求 |
| `P2` | `#fbca04` | 一般: 納入正常排程 |
| `P3` | `#cfd3d7` | 低: 未來改善或暫緩 |

- 尚未評估時可不設定優先度. 沒有優先度不代表 `P2` 或 `P3`.
- 優先度表示處理順序, 不表示確認程度, 進度或驗收結果.
- 待確認的規格或風險也可能需要優先調查, 因此 `discussion` 可以搭配 `P1`.
- Issue 表單的優先度選項可依 repo 寫得更具體, 等級意義與上表相同.
- 不建立進度 label. 進度透過 Issue/PR 開關, 完成條件與關聯連結追蹤.

## Commit 與 PR 標題

- Commit 訊息與 PR 標題須遵循 Conventional Commits.
- 格式為 `type(scope): 中文摘要`, scope 可省略, 例如 `docs: 更新建置說明`.
- type 使用英文, 例如 feat, fix, docs, refactor, perf, test, build, ci 或 chore. scope 用來標示相關模組.
- 摘要與需要的內文使用中文及半形標點, 程式識別字與專有名詞可保留原文.
- 例如 `fix(pet): 修正寵物拾取設定` 或 `chore(github): 補齊協作範本`.
- 規範參考: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

## 使用原則

- 範本是撰寫提示. 既有 Issue 已清楚交代問題, 依據與完成條件時, 不必重排.
- Bug 保留確認程度與尚未驗證的情境. 討論可以採用, 不採用或延期作為結論.
- PR 背景可連到 Issue. 只交代本次修改, 重要限制與相關驗證, 不必重貼整份調查.
- 如實區分原始碼判斷, 編譯成功, 隔離測試與實機驗證, PR 的驗證段落只勾實際做過的項目. 編譯成功不代表功能已完成.
- PR 不適用的段落整段刪除, 不保留空標題. UI 變更須附截圖.
- PR 只完成部分工作時, 在範圍外說明剩餘範圍, 並使用 Refs 連結 Issue. 確實完成整張 Issue 時才使用 Closes 或 Fixes.
- 跨 repo 配套只有影響採用或驗證時才補充 PR 連結, 協定版本或合併順序. 同一完成結果可用一張主 Issue 追蹤.
- 討論回覆範本用於方案與取捨. 簡短確認直接回答, 尚未採用的方案仍稱為建議.
