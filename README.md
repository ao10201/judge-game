# 今日你当法官

中文法官判决小游戏，纯 HTML/CSS/JavaScript 单页实现，无需安装依赖。

## 运行游戏

- 本地：下载或克隆仓库，直接用浏览器打开 `index.html`。
- 在线：推送到 `main` 后由 GitHub Actions 自动发布，访问 `https://ao10201.github.io/judge-game/`。

## 游戏规则

每轮案件都会随机排序，每案只出现一次。每案先读被告陈述，然后选择无罪释放、每次点击累加 5 年，或无期徒刑。确认后观众席会根据判决与建议刑期的差异逐条评论；评论播放期间不能修改判决。完成全部案件后会显示判决风格总结，可重新开始。

## 编辑内容

- 案件位于 `index.html` 中的 `cases` 数组。每项包含 `id`、第一人称 `crime` 和建议刑期 `severity`（`0`、`5`、`10` 或 `"无期"`）。
- 评论文案位于 `commentPools`，按 `veryLenient`、`lenient`、`fair`、`harsh`、`veryHarsh` 分类。
- `getJudgmentCategory()` 中的 `-10` 和 `10` 是“明显偏轻/明显偏重”的年数阈值；无期在对比时按 30 年计算，可在 `getSeverityYears()` 与 `getVerdictYears()` 调整。

## 发布到 GitHub Pages

仓库中的 `.github/workflows/deploy-pages.yml` 会在推送到 `main` 后自动部署静态页面。首次部署若未自动启用 Pages，请在仓库 **Settings → Pages → Build and deployment** 将 **Source** 设为 **GitHub Actions**。部署完成后即可通过上方在线地址访问。
