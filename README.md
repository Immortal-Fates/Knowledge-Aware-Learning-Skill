# Knowledge-Aware Learning · 增量学习

对照已有知识阅读论文、视频和技术材料。熟悉的推导简写，新假设、关键机制、实验条件与失效边界保留。没有笔记或知识档案也能用。

例如：「用 knowledge-aware-learning 精读这篇 PDF，重点解释方法改变了哪些假设。本次只读，不更新档案。」

## Discussion & Consolidation · 讨论与沉淀

讨论时按需查阅笔记与原文。每篇论文默认使用 `NOTES.md` 和 `assets/NOTES.assets/`。

- “A 的加速能和 B 直接比吗？”对齐测试条件，解释可比性。
- “把这条限制记到 A。”只补 A 对应段落，保留手写批注和图文。
- “读完了。”在对话中梳理未决问题，按证据维护本地知识模型。
- “本次只读。”禁止所有学习产物写入。修改 Heptabase 必须明确指定。

## 安装

在主仓根目录执行（macOS / Linux）。下面分别对应 Pi、Codex、Gemini CLI，可删掉不用的目录。遇到已有入口会跳过，不覆盖文件或失效链接。

```sh
src="$PWD/skills/knowledge-aware-learning"
for dir in "$HOME/.pi/agent/skills" "$HOME/.codex/skills" "$HOME/.gemini/skills"; do
  dst="$dir/knowledge-aware-learning"
  if [ ! -e "$dst" ] && [ ! -L "$dst" ]; then
    mkdir -p "$dir" && ln -s "$src" "$dst"
  fi
done
```

重启客户端后点名使用。只链接技能目录，不要把整个仓库放进技能搜索路径。

## 可选依赖

优先复用本机安装。只在对应任务中读取依赖，不要求两者都安装。按需执行其中一行：

```sh
git submodule update --init -- deps/paper-summary
git submodule update --init -- deps/videobook
```

- 论文：paper-summary 提供排版和图表工具。两个入口共用一次增量分析；主章节用 Markdown 二级标题，方法论文保留独立 Pipeline 与 Experiment。固定子模块可能落后于本机，旧版只取兼容格式，章节与内容以 [论文规则](skills/knowledge-aware-learning/references/paper.md) 为准。缺失时按内置论文规则输出 Markdown。
- 视频：可指定本机 videobook 仓库，或将其放在本仓同级。初始化仅取得源码，运行环境另按依赖说明准备。缺失时仅分析提供的材料，不执行 Pages 发布。

## 隐私

学习后默认增量维护本机 `~/.local/share/knowledge-aware-learning/` 下的领域档案；可明确要求只读。Heptabase 可选，默认只读相关笔记。不要提交档案、笔记、视频输出、浏览器配置或凭据，也不要把私人画像发送给外部检索服务。

## 更新与恢复

先检查主仓和依赖工作区，备份本地修改并用 `git rev-parse HEAD` 记下旧提交。远端已有 main 后执行 `git pull --ff-only origin main`，再用 `git submodule update` 对齐已初始化依赖，不跟随依赖分支最新版本。

恢复旧版：工作区干净时运行 `git switch --detach <旧提交>` 后执行 `git submodule update`；返回时切回 main 再同步。卸载时用 `readlink` 确认目标，仅对本次创建的链接执行 `unlink`，如有原目录备份则移回。不要删除本机知识档案。

prepare、render 与 refresh-metadata 默认联网自动取证，无需人工提供录用信息；--offline 禁网，validate 只读离线。按完整题名和有序作者名单逐项核对，记录可回查的来源链接。会议官网正式入选、期刊正式刊载或 OpenReview 明确录用 > DBLP / OpenAlex 正式出版记录 > 作者明确声明（arXiv comments / journal-ref） > arXiv 回退。投稿、在审、论坛页面、预印本索引均不算录用。保留 workshop 名称，不得推为主会；将录用或刊载年份、arXiv v1 首发日期、实际阅读版本分列，不能用最新版代替本地阅读版；离线、查询失败或较弱证据不降级。保留自定义 H1、作者前的完整题名、论文与索引链接及引用数。[自动取证、排版与刷新示例](deps/paper-summary/README.md)。
