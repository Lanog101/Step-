# 推送到 GitHub 操作指引

本地仓库已就绪，包含 1 个提交（main 分支）：
- `README.md` — 项目说明
- `docs/github-精选项目-2026-11.md`
- `docs/github-红队技能包-2026-11.md`

## 方式 A：直接推送（你的电脑上执行）

```bash
# 1. 解压 github-redteam-notes.zip 并进入目录
cd github-redteam-notes

# 2. 关联远程仓库（注意：仓库以 "-" 命名时，URL 必须加引号或转义）
git remote add origin "https://github.com/Lanog101/Step-.git"

# 3. 推送（会弹出 GitHub 登录/输入 PAT）
git push -u origin main
```

## 方式 B：用 Git bundle 推送（已有本地仓库时）

```bash
git clone github-redteam-notes.bundle local-repo   # 从 bundle 恢复仓库
cd local-repo
git remote set-url origin "https://github.com/Lanog101/Step-.git"
git push -u origin main
```

## 注意事项

1. **注意**：目标仓库为 `Lanog101/Step-`（名称以连字符结尾）。URL 必须加引号防止 shell 解析问题。部分 CI/工具对 `-` 结尾的仓库名兼容性差，如遇问题建议在 GitHub 上把仓库改名为 `github-redteam-notes`。
2. **推送认证**：GitHub 已不接受密码推送，请使用：
   - Personal Access Token（Settings → Developer settings → Tokens，勾选 `repo`），推送时用户名填 GitHub 用户名、密码填 token；或
   - SSH key；或
   - GitHub Desktop / VS Code 的图形化登录。
3. **仓库不存在时**：推送会报 `Repository not found`，请先在 GitHub 网页上创建空仓库（不要勾选初始化 README），或改用方式 A 前先建仓库。

## 交付物清单

| 文件 | 说明 |
|---|---|
| `github-redteam-notes.zip` | 完整项目文件（**含 .git 完整提交历史**，解压即可直接推送） |
| `github-redteam-notes.bundle` | Git bundle，可从任意状态恢复出带提交历史的仓库 |
