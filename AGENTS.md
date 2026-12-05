# 專案協作規則

## Branch 命名

- 格式為 `type/issue-N-簡述`, 無對應 issue 時使用 `type/簡述`.
- type 與 Conventional Commits 相同, 例如 feat, fix, docs, refactor, perf, test, build, ci 或 chore.
- 簡述使用英文小寫, 單字以 `-` 連接, 例如 `fix/issue-316-same-map-portal`.
- 多個 PR 一起整合測試時使用 `integration/簡述`, 測試結束後刪除.
- GitHub Revert 按鈕產生的 `revert-*` 分支可以直接使用.
- 不使用工具自動產生的名稱, 例如 `claude/<隨機名稱>`; 環境預設此類名稱時, 開始工作前先改名.

## 合併

- PR 一律以 merge commit 合併, 不使用 squash 或 rebase.
  - 保留分支上的 commit, submodule 指向的 commit 與疊加的 PR 在合併後仍然有效.

## AI 工作前

- 開始前先核對目前程式, 既有修改與相關協定版本.
- 本次工作範圍依聊天指示, Issue 保留長期需求與限制.

## AI 協作

- PR 審查分工: Codex 負責一般 bug, Claude 負責專案規則與跨 repo 一致性. 需要重新審查時, 在 PR 留言 `@claude review`.
- 回覆 GitHub 上的 review 前先詢問使用者. 使用者同意由 AI 直接回覆時, 回覆開頭標註 `(AI)`.
