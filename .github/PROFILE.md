# 这张主页怎么维护

主页的入口是 [README.md](../README.md)。开头介绍我在做什么，接着展示置顶项目和开源贡献，最后记录正在关注和学习的 Agent 技术。

## 从本地发布

在仓库根目录检查改动，按需选取要提交的文件。最后一条命令会公开更新主页。

```powershell
git status --short --branch
git add README.md assets/intro.svg assets/openfilm.svg assets/tools.svg assets/snake.svg .github/PROFILE.md .github/workflows/snake.yml
git diff --cached --check
git diff --cached --stat
git commit -m "Refresh Louis's profile with OpenFilm work and animated SVGs"
git push origin master
```

## 三种动画，只有一种需要定时更新

| 想改什么 | 打开哪里 | 什么时候生效 |
| --- | --- | --- |
| 署名、打字和剪辑时间线 | [intro.svg](../assets/intro.svg) | 浏览器打开图就会播放，无需定时任务 |
| 滚动工具栏 | [tools.svg](../assets/tools.svg) | SVG 让两份相同的图标依次滚过，改完文件即可 |
| 贡献蛇的颜色和刷新时间 | [snake.yml](workflows/snake.yml) | Actions 读取公开贡献，重新生成 [snake.svg](../assets/snake.svg) |

片头和工具栏都是仓库里的 SVG，动画写在图内。无需搭服务器。三张图都支持系统的「减少动态效果」。

## 从第一次运行开始

1. 确认 `README.md`、`assets/`、`.github/workflows/snake.yml` 在仓库默认分支 `master` 上。保留目录层级。仅上传 README 会缺图。
2. 打开 [仓库的 Actions](https://github.com/GZUCMHjy/gzucmHjy/actions)，选 **Refresh contribution snake**。第一次把工作流加入 `master` 就会触发。也可以选 **Run workflow → master → Run workflow**。
3. 点进本次运行，展开 `snake` 任务。先看绘图步骤是否写出了 SVG，再看保存步骤有没有提交。贡献没变时，绿色通过且没有新提交是正常的。
4. 回到 [个人主页](https://github.com/GZUCMHjy) 查看。图片可能有缓存，先打开仓库里的 SVG 确认文件内容。

### 读懂这一个工作流

- `workflow_dispatch` 提供手动运行按钮，适合改颜色后立即验证。
- `push` 只监听 `master` 上的工作流文件。改个人介绍不必重画贡献蛇，机器人提交图片也不会命中这个条件。
- `schedule` 中的 `17 0 * * *` 表示每天 UTC 00:17，即北京时间 08:17。GitHub 有时会延迟。
- `github.repository_owner` 自动取仓库所有者。工作流使用 GitHub 自带的临时令牌，`contents: write` 允许把图片写回仓库。无需在仓库里放个人令牌。
- `actions/checkout` 取出当前分支，`Platane/snk/svg-only` 负责生成图片。两个 Action 都固定到完整提交哈希，行尾注明对应版本。
- 最后一步为 SVG 加上减少动态效果的支持，只暂存这一张图。没有差异就退出，有差异才提交。失败时，仓库仍保留上一张图。

### 用一次小改动练手

把工作流里 `color_snake=#ff693d` 改成 `color_snake=#ba64f2`，保留后面的 `&color_dots=...`。提交后观察 Actions 日志，再看机器人提交中有哪些文件变化。想恢复原色，改回这个参数即可。直接改生成图，下次运行会覆盖它。

若没有运行按钮，先确认文件已经进入默认分支，且仓库允许使用 Actions。若写回报 403，检查工作流权限、分支保护和仓库规则。若公开仓库连续 60 天没有活动，GitHub 可能停用定时工作流，可在 Actions 中重新启用。

## 修改片头和项目介绍

1. 想改打字内容，搜索 `Building agents.` 和 `Editing with AI.`。两句都是 16 个等宽字符。换成同长度英文最省事，长度变化时同步调整 `steps(16)`、`textLength`、裁切宽度和光标终点。
2. 项目介绍可以沿用「遇到什么问题、怎么解决、去哪看结果」的写法。优先链接合并的 PR 或有使用说明的仓库。新的实验做完了，再把它从计划移到作品区。

## 对照学习

- [Bonnie 的图标工作流](https://github.com/DingBangBang/DingBangBang/blob/main/.github/workflows/icon-marquee.yml) 在生成脚本变化时重画图标。这里的工具只有八项，直接维护 SVG 即可。
- [Bonnie 的贡献蛇工作流](https://github.com/DingBangBang/DingBangBang/blob/main/.github/workflows/snake.yml) 把图片放到独立的 `output` 分支。这里随 `master` 保存一张图，本地预览和第一次上线都能显示。代价是有变化时会在 `master` 多一条机器人提交。
- [GitHub 官方手动运行指南](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow) · [定时规则](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [工作流令牌与权限](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token) · [贡献蛇参数](https://github.com/Platane/snk#usage)
- 片头署名使用 [Yellowtail](https://fonts.google.com/specimen/Yellowtail) 字形，工具栏部分图标来自 [Simple Icons](https://github.com/simple-icons/simple-icons)。
- [OpenFilm 图标原件](../assets/openfilm.svg) 下载自 [OpenFilm 官网](https://openfilm.dev/logo.svg?v=2)。图形内嵌在工具栏中，换图时要同步更新两处。
