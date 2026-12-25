# Deutsch lernen

网页版：https://yuquanzhao9.github.io/Deutsch-Lernen/ （打开就是词典，底部「每日学习」切到 Deutsch täglich；手机用 Safari 打开，点分享 → 添加到主屏幕）

- **Deutsch täglich**（`taeglich/`）：每天 30 个词（释义、用法、词根、词源）+ 一篇阅读和 5 道德语题，打卡日历，生词本。
- **Wortwurzel**（`woerterbuch/`）：德汉词典（27045 词），可输德语或中文，打开过一次后可离线使用。

## 网页版和 claude.ai 版的区别

每日学习页原本是 claude.ai 上的 Artifact（https://claude.ai/artifact/Q59g6KiDtPyirydA3PfDTo），那里的进度在手机和电脑间同步，简答题由 Claude 批改。网页版：

- 每天的题目从 `taeglich/content/<日期>.json` 读取，由每日任务出好后发布到这里。
- 进度、打卡记录和生词本保存在当前设备的浏览器里；在 `konto/` 注册登录后，会同步到账号里（手机和电脑通用），词典的生词本和查词历史也一起同步。
- 选择题自动判分；简答题显示参考答案供自查，不自动批改。

## 目录

- `index.html`、`manifest.webmanifest`、图标：网站首页
- `taeglich/`：每日学习页（由构建脚本生成）和每日内容
- `woerterbuch/`：词典页（由构建脚本生成）、词库（`wortwurzel.json` 是目录，词条分在 `wortwurzel-1..4.json`，每个文件都在 Cloudflare 单文件 25 MiB 上限以下；完整词库和离线版超过上限，只放在 claude-relay 备份里）
- `quelle/taeglich/artifact.html`：每日学习页的 claude.ai 原版源码；`Deutsch-taeglich.bat` 是打开 claude.ai 版的 Windows 启动器
- `quelle/woerterbuch/`：词典源文件（SCHEMA.md、页面模板、build.py、分批词条 parts/）
- `fonts/`：网页用的字体（本地副本，国内打不开 Google Fonts）；`tools/fonts.py` 重新下载它们
- `beishu/`：班级背书打卡台（三个班背书打卡、导出 Excel；登录同一账号后名单和打卡自动同步，云端文档路径 `beishu/...`）。镜像同样在 pages.dev 上。
- `hardware/`：硬件与德语练习（硬件题、词卡、拼句子、用德语讲；可离线，进度存本机，不联后端）。网址 https://yuquanzhao9.github.io/Deutsch-Lernen/hardware/ 。独立一页，不经过 `build_site.py`；由求职项目维护
- `konto/`：账号页（注册、登录、忘记密码、自己的句子翻译接口）和同步脚本 `sync.js`
- `functions/api/`：账号和同步的后端，运行在 Cloudflare Pages（https://deutsch-lernen-1ca.pages.dev），数据存在 Cloudflare D1；GitHub Pages 上的网页也调用这个后端
- `tools/build_site.py`：从 `quelle/` 生成网页；`tools/shim.js`：让原版页面脱离 claude.ai 运行的本地存储层

更新网页：改 `quelle/` 里的源文件后运行 `python3 tools/build_site.py`，提交推送即可。
