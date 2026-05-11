# Claude Code 三件套：Karpathy Skills + claude-mem + Best-Practice

完整的「行为约束 + 持久记忆 + 最佳实践」AI 编程效率配置套装，安装于 2026-05-11。

## 目录结构

```
three-tool-setup/
├── claude-config/                    # 用户级 Claude Code 配置
│   ├── settings.json                 # 全局设置（DeepSeek API + 插件开关）
│   └── plugins/
│       ├── known_marketplaces.json   # 已注册的插件市场
│       └── installed_plugins.json    # 已安装的插件清单
├── claude-mem/                       # 记忆系统配置
│   └── settings.json                 # claude-mem 参数（80 条记忆上限）
├── project-claude/                   # 项目级 .claude/ 配置模板
│   ├── agents/                       # Subagent 定义
│   │   ├── weather-agent.md          # 天气数据代理（调用 skill）
│   │   └── time-agent.md             # 时间查询代理
│   ├── commands/                     # Slash 命令
│   │   ├── weather-orchestrator.md   # 天气编排命令（Command→Agent→Skill）
│   │   └── time-command.md           # 时间命令
│   ├── skills/                       # 技能定义
│   │   ├── weather-fetcher/          # 天气数据获取（北京 Open-Meteo）
│   │   ├── weather-svg-creator/      # SVG 天气卡片生成
│   │   ├── time-skill/               # PKT 时间技能
│   │   └── agent-browser/            # 浏览器自动化技能
│   ├── hooks/                        # 钩子系统
│   │   ├── HOOKS-README.md           # 27 种 Hook 事件参考
│   │   └── scripts/hooks.py          # 音效钩子脚本
│   ├── rules/                        # 行为规则
│   │   └── markdown-docs.md          # Markdown 文档规范
│   └── settings.local.json           # 项目级权限配置
└── memory/                           # 持久记忆记录
    ├── MEMORY.md                     # 记忆索引
    ├── three-tool-setup.md           # 三件套安装记录
    ├── nonstandard-api-backend.md    # DeepSeek API 后端特征
    └── manual-plugin-workaround.md   # GitHub 不稳定时的策略
```

## 三个组件

### 1. Karpathy Skills — 行为锚点
- 插件：`andrej-karpathy-skills@karpathy-skills` v1.0.0
- 市场：`forrestchang/andrej-karpathy-skills`
- 4 条准则：Think Before Coding / Simplicity First / Surgical Changes / Goal-Driven Execution

### 2. claude-mem — 记忆中枢
- 插件：`claude-mem@claude-mem` v13.1.0
- 市场：`thedotmack/claude-mem`
- 6 个生命周期 Hook：Setup → SessionStart → UserPromptSubmit → PreToolUse(Read) → PostToolUse → Stop
- Worker 端口：`37700 + UID%100`
- Web 界面：`http://localhost:<port>`
- 数据库：`~/.claude-mem/claude-mem.db` (SQLite3)
- 配置：`maxMemoriesPerSession=80, maxInjectedMemories=50`

### 3. claude-code-best-practice — 配置蓝图
- 仓库：`shanraisshan/claude-code-best-practice`
- 参考目录：`~/claude-code-best-practice/`
- 示范编排：`/weather-orchestrator` → weather-agent → weather-fetcher → weather-svg-creator

## 在新环境部署

### 前提条件
- Claude Code v2.1.138+
- Node.js v22+
- Python 3（hooks 脚本需要）

### 部署步骤

```bash
# 1. 克隆本仓库
git clone https://github.com/18518883632/claude-code-three-tool-setup.git
cd three-tool-setup

# 2. 复制项目 .claude/ 模板到目标项目
cp -r project-claude/* /path/to/your-project/.claude/

# 3. 复制记忆记录
cp -r memory/* ~/.claude/projects/<your-project-path>/memory/

# 4. 复制 claude-mem 配置
mkdir -p ~/.claude-mem
cp claude-mem/settings.json ~/.claude-mem/

# 5. 合并全局配置
# 将 claude-config/settings.json 中的 known_marketplaces、enabledPlugins 合并到 ~/.claude/settings.json

# 6. 注册插件市场（在 Claude Code 会话中执行）
# /plugin marketplace add forrestchang/andrej-karpathy-skills
# /plugin marketplace add thedotmack/claude-mem

# 7. 安装插件
# /plugin install andrej-karpathy-skills@karpathy-skills
# /plugin install claude-mem

# 8. 重新加载
# /reload-plugins

# 9. 重启 Claude Code 会话，claude-mem Worker 自动启动
```

### 验证
运行 `/weather-orchestrator`，应能成功获取北京实时温度并生成 SVG 天气卡片。

## 完整文件清单

### 用户级配置 (~/.claude/)
| 文件 | 说明 |
|------|------|
| `~/.claude/settings.json` | 全局配置（DeepSeek API、插件开关、主题） |
| `~/.claude/plugins/known_marketplaces.json` | 已注册插件市场 |
| `~/.claude/plugins/installed_plugins.json` | 已安装插件清单 |

### 记忆系统 (~/.claude-mem/)
| 文件 | 说明 |
|------|------|
| `~/.claude-mem/settings.json` | 记忆注入参数 |

### 持久记忆 (~/.claude/projects/-home-hw-Documents-Projects/memory/)
| 文件 | 类型 | 说明 |
|------|------|------|
| `MEMORY.md` | 索引 | 记忆条目索引 |
| `three-tool-setup.md` | project | 三件套安装配置记录 |
| `nonstandard-api-backend.md` | user | DeepSeek API 后端配置特征 |
| `manual-plugin-workaround.md` | feedback | GitHub 不稳定时的插件安装策略 |

### 项目 .claude/ (/home/hw/Documents/Projects/.claude/)
| 文件 | 说明 |
|------|------|
| `agents/weather-agent.md` | 北京天气 Agent（weather-fetcher skill） |
| `agents/time-agent.md` | PKT 时间 Agent |
| `commands/weather-orchestrator.md` | 天气编排命令（Command→Agent→Skill） |
| `commands/time-command.md` | 时间命令 |
| `skills/weather-fetcher/SKILL.md` | 天气数据获取技能（北京 Open-Meteo + wttr.in） |
| `skills/weather-svg-creator/SKILL.md` | SVG 天气卡片生成技能 |
| `skills/weather-svg-creator/reference.md` | SVG 模板与输出参考 |
| `skills/weather-svg-creator/examples.md` | 输入输出示例 |
| `skills/time-skill/SKILL.md` | PKT 时间技能 |
| `skills/agent-browser/SKILL.md` | 浏览器自动化技能 |
| `hooks/scripts/hooks.py` | 钩子音效脚本 |
| `hooks/HOOKS-README.md` | 27 种 Hook 事件参考 |
| `rules/markdown-docs.md` | Markdown 文档规范 |
| `settings.local.json` | 项目级权限配置 |

### 参考仓库
| 路径 | 说明 |
|------|------|
| `~/claude-code-best-practice/` | shanraisshan/claude-code-best-practice 完整克隆 |
