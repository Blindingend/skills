# yx-workflow

`yx-workflow` 是个人 Codex workflow 仓库的总入口。这个仓库用于沉淀可复用的 agent 工作流，例如工作记录、Obsidian 周报素材整理、实现与命名规范，以及后续可能加入的个人自动化流程。

## 目录结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── skills/
│   ├── agent-work-tracker/
│   │   ├── SKILL.md
│   │   ├── agents/
│   │   │   └── openai.yaml
│   │   ├── config.example.toml
│   │   └── scripts/
│   │       └── record_work.py
│   ├── conventional-commit-zh/
│   │   ├── SKILL.md
│   │   └── agents/
│   │       └── openai.yaml
│   ├── dev-machine-bootstrap/
│   │   ├── SKILL.md
│   │   ├── agents/
│   │   │   └── openai.yaml
│   │   ├── assets/
│   │   ├── references/
│   │   └── scripts/
│   ├── development-guidelines/
│   │   ├── SKILL.md
│   │   ├── agents/
│   │   │   └── openai.yaml
│   │   └── references/
│   │       ├── boolean-naming.md
│   │       └── design-review-workflow.md
│   ├── efficient-semantic-implementation/
│   │   └── SKILL.md
│   ├── orchestrated-worktree-implementation/
│   │   ├── SKILL.md
│   │   └── agents/
│   │       └── openai.yaml
│   ├── write-chinese/
│   │   ├── SKILL.md
│   │   └── agents/
│   │       └── openai.yaml
│   └── write-like-xin/
│       ├── SKILL.md
│       └── agents/
│           └── openai.yaml
└── tests/
    ├── test_record_work.py
    └── test_skill_layout.py
```

根目录的 `SKILL.md` 是总入口，名称为 `yx-workflow`。具体能力放在 `skills/` 下，由总入口根据任务类型路由到对应子 skill。

## 当前子 Skill

### agent-work-tracker

路径：`skills/agent-work-tracker/`

用途：

- 在较大任务、项目 milestone、实现、排障、部署、CI 修复、调研或计划完成后，记录 agent 工作总结。
- 将原始记录写入 Obsidian：
  `Note/Work/TianYan/AgentTracking/`
- 如果能明确匹配已有项目文档，则追加项目进展：
  `Note/Work/TianYan/项目文档/`
- 在需要生成周报时，作为周报素材来源。

记录脚本：

```bash
python3 /mnt/c/Users/xin.yan/.codex/skills/yx-workflow/skills/agent-work-tracker/scripts/record_work.py
```

默认配置路径：

```text
~/.config/yx-workflow/config.toml
```

可以从模板复制：

```bash
mkdir -p ~/.config/yx-workflow
cp /mnt/c/Users/xin.yan/.codex/skills/yx-workflow/skills/agent-work-tracker/config.example.toml ~/.config/yx-workflow/config.toml
```

配置优先级：

```text
CLI 参数 > 环境变量 > ~/.config/yx-workflow/config.toml > 内置默认值
```

启用 `git.sync` 时，脚本执行 Obsidian 仓库同步流程：

1. `git pull --rebase --autostash`
2. 检查 AgentTracking 和匹配到的项目文档状态
3. 写入 AgentTracking，并在项目文档未 dirty 时写入项目文档
4. `git add` 仅添加本次触碰的文件
5. `git commit -m "docs: 记录 agent 工作进展"`
6. `git pull --rebase --autostash`
7. `git push`

默认 `git.dirty_target_policy = "append_tracking_skip_project"`：本周 AgentTracking 文件已有本地修改时仍继续追加；匹配项目文档已有本地修改时跳过项目文档但不阻塞主记录。需要旧的保守行为时可设为 `"strict"`。

### conventional-commit-zh

路径：`skills/conventional-commit-zh/`

用途：

- 基于 staged diff 或工作区 diff 草拟 Conventional Commits 消息。
- 保持 `type` 和可选 `scope` 为英文，标题和正文使用中文。
- 根据仓库最近提交历史对齐 scope、标题详略和是否保留正文。
- 在改动意图混杂时，提示拆分 commit。

### dev-machine-bootstrap

路径：`skills/dev-machine-bootstrap/`

用途：

- 检查本机或 SSH 目标机器的 Linux developer terminal 环境。
- 规划或执行 zsh、tmux、git、pixi、alias 等基础开发环境 bootstrap。
- 分类可复用 dotfiles，避免迁移 token、proxy、绝对路径和机器相关配置。
- 生成安全的 zshrc baseline，并把机器特定内容放入本地 `.local` 配置。

常用脚本：

```bash
skills/dev-machine-bootstrap/scripts/inspect_host.sh localhost
skills/dev-machine-bootstrap/scripts/plan_bootstrap.sh localhost
skills/dev-machine-bootstrap/scripts/apply_bootstrap.sh --mode user --dry-run localhost
```

### development-guidelines

路径：`skills/development-guidelines/`

用途：

- 作为可持续扩展的通用开发规范 skill set。
- 主 `SKILL.md` 负责规范选择和应用流程，具体主题拆到 `references/`，避免每条规则各建一个 skill。
- 复杂设计与跨仓变更遵循 `references/design-review-workflow.md`：区分已确认设计、拟议变更与实际实现，优先 HTML Review，先接通最小完整链路，分别检查设计符合性、代码正确性和性能。简单修复保持简洁，已有授权不重复询问。
- 当前包含布尔变量命名规范：按状态、包含关系、能力和意图区分 `is`、`has`、`can`、`should`，并避免模糊命名和双重否定。
- 后续新增规范时，增加对应的 reference 并更新目录，不复制已有规则。

### orchestrated-worktree-implementation

路径：`skills/orchestrated-worktree-implementation/`

用途：

- 执行已经设计好的多步骤编码任务或实现计划。
- 主 agent 负责规划、subagent 调度、全局 review、合并验收和清理。
- subagent 在独立 worktree/branch 中实现、commit、push，避免污染当前 worktree。
- review 通过后才合并；不通过则给出明确标准继续迭代。

### write-chinese

路径：`skills/write-chinese/`

用途：

- 生成、润色、改写或审校中文文本。
- 写中文 UI 文案、提示、错误信息、空状态和设置项名称。
- 用删除测试检查空修饰、假对立、夸大、黑话、花哨比喻和少见词。
- 保持表达清楚、具体、克制，避免用语气替代事实或逻辑。

### write-like-xin

路径：`skills/write-like-xin/`

用途：

- 按 Xin 已确认的个人风格起草和修改中文内容。
- 覆盖聊天回复、技术解释、比较、计划、正式邮件和公开文章。
- 保留事实、约束、不确定性和文体边界，不为补全表达而虚构依据或承诺。

## 安装方式

推荐把整个仓库作为总入口 skill 软链到 Codex skills 目录：

```bash
ln -s /home/yx/Personal/skill /mnt/c/Users/xin.yan/.codex/skills/yx-workflow
```

当前预期软链状态：

```text
/mnt/c/Users/xin.yan/.codex/skills/yx-workflow -> /home/yx/Personal/skill
```

如果已有同名路径，先确认它指向正确目录，不要覆盖其他已有 skill 软链。

```bash
readlink -f /mnt/c/Users/xin.yan/.codex/skills/yx-workflow
```

新增或调整 skill 后，通常需要重启 Codex 才能让新的 skill 元数据在后续会话中加载。

## 跨项目应用

通用规范在此仓库维护；已安装的 skill 链接指向同一份源文件。`assets/global-workflow-AGENTS.md` 是 Codex 全局 AGENTS 的简短入口片段，包含稳定标记，更新时只合并该区块并保留用户其他偏好。详细规则继续由共享 skill 维护，不复制到每个项目。

在实际 `CODEX_HOME` 下更新 `AGENTS.md`（缺省为 `~/.codex/AGENTS.md`），让该 profile 下的各项目继承入口。检查 `AGENTS.override.md`，避免全局入口被临时覆盖；已有会话若未加载更新，重新启动会话。个人 skill 使用当前 Codex 可发现的安装目录；官方文档说明 `~/.agents/skills` 支持用户级技能及软链接，已有可用安装保留，避免再新增同名副本。

更新后应从不属于原项目的目录核实全局指导和 skill 可发现性，再用真实场景检查复杂设计、设计差异、简单修复与中文表达。结构验证只证明文件格式/布局，不等于行为已经验证。其他机器或不同 profile 需要分别部署，不因为本机更新就声称已经同步。

## 开发约定

- 新增个人 workflow 时，在 `skills/<skill-name>/` 下创建子 skill。
- 根目录 `SKILL.md` 只做路由，不复制子 skill 的详细流程。
- 子 skill 内保持精简，只放必要的 `SKILL.md`、脚本、引用资料和元数据。
- 不要在单个 skill 目录内添加额外 README；仓库级说明统一维护在根目录 `README.md`。
- 如果子 skill 有脚本，优先为稳定行为补测试。

## 验证

运行单元测试：

```bash
python3 -m unittest discover -s tests -v
```

检查记录脚本语法：

```bash
python3 -m py_compile skills/agent-work-tracker/scripts/record_work.py
```

校验根入口和子 skill：

```bash
python3 /mnt/c/Users/xin.yan/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yx/Personal/skill
python3 /mnt/c/Users/xin.yan/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yx/Personal/skill/skills/agent-work-tracker
python3 /mnt/c/Users/xin.yan/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yx/Personal/skill/skills/conventional-commit-zh
python3 /mnt/c/Users/xin.yan/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yx/Personal/skill/skills/dev-machine-bootstrap
python3 /mnt/c/Users/xin.yan/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yx/Personal/skill/skills/development-guidelines
python3 /mnt/c/Users/xin.yan/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yx/Personal/skill/skills/orchestrated-worktree-implementation
python3 /mnt/c/Users/xin.yan/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yx/Personal/skill/skills/write-chinese
python3 /mnt/c/Users/xin.yan/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/yx/Personal/skill/skills/write-like-xin
```
