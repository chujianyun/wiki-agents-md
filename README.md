# wiki-agents-md

一个帮你创建和维护 `AGENTS.md` 的 Agent Skill。它让编码助手从项目配置、源码和已有约定中，整理出启动命令、测试方法、修改代码时要遵守的规则，以及开发时需要查阅的资源。

**已有 `AGENTS.md` 时，先看合并方案，确认后再写入。** 原来的规则会按主题归入对应章节。放不进标准章节的内容会保留在独立的二级标题下。

## 安装

在能访问本仓库的环境中，将技能克隆到编码助手的技能目录。以使用 `~/.agents/skills` 的环境为例，首次安装执行以下命令。

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/chujianyun/wiki-agents-md.git "$HOME/.agents/skills/wiki-agents-md"
```

如果已经装过同名技能，先检查来源和本地改动。通过上面的命令安装后，可用 `git -C "$HOME/.agents/skills/wiki-agents-md" pull --ff-only` 更新。

## 怎么用

在目标项目中打开编码助手，按需要选一句发送。

**新项目**

> 使用 $wiki-agents-md，只为仓库根目录生成 AGENTS.md。请从项目配置里核对启动、构建和测试命令。

**已有项目**

> 使用 $wiki-agents-md，整理现有的 AGENTS.md。保留团队约定和例外情况，先给我看合并前后的差异，等我确认再写入。

**多模块仓库**

> 使用 $wiki-agents-md，检查根目录、apps/web 和 services/api。通用规则放在根目录，子目录只记录各自的命令和特殊约定。按文件列出改动。

## 已有内容怎么合并

假设一个订单服务的旧文件里有四条写在一起的备注。整理后，它们会分别放到这些位置。

| 原有备注 | 合并后的位置 |
| --- | --- |
| 只测退款逻辑时，运行 `pytest tests/test_refund.py -q` | `## Testing` |
| 生产环境退款必须经财务复核，沙箱环境除外 | `## Boundaries`，保留沙箱例外 |
| 联调需要同级目录的 `../payment-sdk`，原文还附有 Git 仓库链接 | `## Related Resources`，路径和链接放在一起 |
| “退款中”表示渠道已受理，款项可能尚未到账 | 单独保留在 `## 订单状态说明` 下 |

编码助手会按文件展示差异或变更摘要，标出准备移除的内容和需要你判断的冲突。你可以只批准其中几个文件。**未确认的已有文件保持原样**。如果确认期间原文发生变化，助手会基于最新内容重新合并，再请你确认。

缺少 `AGENTS.md` 的目录可以在校验后直接创建。新建或合并成功后，如果同目录缺少 `CLAUDE.md`，助手还会创建一个指向 `AGENTS.md` 的简短说明文件。已有的 `CLAUDE.md` 保持不变。

## 生成的文件包含什么

| 章节 | 记录内容 |
| --- | --- |
| Build & Run | 安装依赖、启动、构建和检查代码的命令 |
| Testing | 如何运行全部测试、单个文件或单个用例 |
| Project Structure | 关键目录、入口文件、新功能放在哪里 |
| Code Style | 项目实际使用的命名、导入方式和代码示例 |
| Git Workflow | 分支、提交和代码评审约定 |
| Boundaries | 哪些事必须做、哪些要先确认、哪些禁止做 |
| Related Resources | 依赖项目的源码路径和 Git 仓库地址、文档链接、相关技能及用途 |

前六项按项目实际情况取舍。`Related Resources` 固定放在文件末尾，即使暂时没有条目，也会保留一段英文填写提示。编辑 Markdown 源文件时可以看到这段注释，预览时它会隐藏。

```markdown
## Related Resources
<!--
Please add any missing resources needed for development.
- List each project dependency by name, with its local source path and Git repository URL.
- Link to the required documentation, such as API references or setup guides.
- Name or link to the relevant skills and briefly explain when to use each one.
-->
```

把实际资源写在 `-->` 下方，团队成员就能在预览中看到。源码路径尽量用相对路径，链接中不要包含访问令牌。

## 来源与许可

本项目基于微软 [microsoft/skills 中的 wiki-agents-md](https://github.com/microsoft/skills/tree/97ff865966d669c47be27703977f30df64d3533b/.github/plugins/deep-wiki/skills/wiki-agents-md) 修改，增加了已有文件的确认合并流程和相关资源填写提示。完整规则见 [SKILL.md](SKILL.md)，许可见 [MIT License](LICENSE)。
