# zjk888888-05：OpenAI 官方 Muse Skills，能用的 15 个完整原文

来源：X @zaihexx 2026-12-13 帖子（20 个 OpenAI 官方 Muse Skills），挑出我们能用的 15 个，完整原文收在这里。对应主仓库 zjk888888-03 README 第 43 节。

## 内容

15 个技能的完整目录原文（含 SKILL.md、配套脚本 scripts/、参考文档 references/、素材 assets/，原样未改）：

- 短视频线（后面重点）：sora、transcribe、speech
- 文档：pdf、doc、spreadsheet
- 部署与建站：cloudflare-deploy、vercel-deploy、netlify-deploy、render-deploy、build-web-apps
- GitHub 与设计：gh-fix-ci、gh-address-comments、figma-implement-design、figma

build-web-apps 一个插件里含 6 个子技能（frontend-app-builder、frontend-testing-debugging、react-best-practices、shadcn-best-practices、stripe-best-practices、supabase-best-practices），都在 build-web-apps/skills/ 下。

## 来源说明（2026-12-14 实查）

- 11 个来自 OpenAI 官方仓库 openai/skills（skills/.curated/）：cloudflare-deploy、pdf、figma-implement-design、transcribe、gh-fix-ci、speech、vercel-deploy、figma、gh-address-comments、render-deploy、netlify-deploy。
- build-web-apps 来自 OpenAI 官方仓库 openai/plugins（plugins/build-web-apps/）。
- sora、spreadsheet、doc 三个：帖子给的官方链接当时打不开（openai/skills 当前 main 分支的 .curated/ 里没有这三个，返回 404），用的是 JetBrains/skills 镜像里的同名文件（该镜像注明来源为 openai/skills），SKILL.md 与配套脚本、参考文档齐全。以后官方恢复了以官方为准。
- 各目录自带的 LICENSE.txt 一并保留。sora、spreadsheet、doc 实际使用需要 OPENAI_API_KEY（sora 还需要 Sora API 权限与组织验证账号），按各 SKILL.md 里的要求来。
