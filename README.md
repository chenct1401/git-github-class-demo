# Git / GitHub 課堂示範專案

這是一個給 Git / GitHub 基礎課使用的示範 repository。

## 課堂目標

讓學生實際走過一次最基本的團隊協作流程：

1. clone 專案
2. 建立自己的 branch
3. 修改檔案
4. commit
5. push 到 GitHub
6. 開 Pull Request
7. review 後 merge

## 本課建議操作檔案

- `profile.md`：學生要修改的主要檔案
- `src/app.js`：老師可用來示範程式碼 review
- `notes/team-rules.md`：團隊規範

## 建議授課流程

### 1. 先建立 branch

```bash
git switch -c feat/add-profile
```

### 2. 修改 `profile.md`

把自我介紹補上。

### 3. 查看狀態

```bash
git status
```

### 4. 加入 staged

```bash
git add profile.md
```

### 5. commit

```bash
git commit -m "feat: add profile"
```

### 6. push

```bash
git push -u origin feat/add-profile
```

### 7. 到 GitHub 開 Pull Request

建議 PR 標題：

```text
feat: add profile introduction
```

## 對學生的規範

- 不可直接修改 `main`
- 每個任務都要在自己的 branch 上完成
- commit message 要清楚
- 開 PR 後先 review，再 merge
- AI 可以協助，但最後要由人確認
