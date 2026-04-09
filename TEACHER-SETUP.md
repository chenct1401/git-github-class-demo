# 老師課前快速設定

## 你要做的事

1. 到 GitHub 建立一個新 repo，建議名稱：`git-github-class-demo`
2. 把這個資料夾全部上傳到該 repo
3. 確認預設 branch 是 `main`
4. 把 repo 網址貼給學生

## 課堂最小操作流程

學生端：

```bash
git clone <repo-url>
cd <repo-folder>
git switch -c feat/add-profile
git status
git add profile.md
git commit -m "feat: add profile"
git push -u origin feat/add-profile
```

## 建議課堂分工

- 每位學生都改 `profile.md`
- 或每一組指派一位同學改 `src/app.js`
- 完成後每組互相 review 一個 PR

## 最後收尾要強調

- branch 是隔離工作，不是裝飾
- PR 是 review 的入口，不是 merge 按鈕
- AI 可以幫忙看，但不能代替最後的人類判斷
