# 调研与选型

[项目入口](../README.md) · [需求](requirements.md) · [验收矩阵](acceptance.md)

## 结论

先做一个 Codex Skill，配一小段按需合并的全局指令。总控调度原生执行者，Markdown 记录任务事实。独立侧边栏会话依赖宿主工具及用户允许的操作。首版无需引入外部调度框架。

## 官方能力与设计约束

| 一手资料 | 可核对的机制 | 对本项目的影响 |
|---|---|---|
| [AGENTS.md 加载规则](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | 同一层优先读取覆盖文件。项目规则沿项目根目录到当前目录加载，存在合并大小上限 | 接入时确认实际生效的指令来源。在新会话核验，不默认追加到普通文件就一定生效 |
| [Skill 加载与调用](https://learn.chatgpt.com/docs/build-skills) | Skill 支持显式和隐式调用。CLI 从 0.176.0 起默认初始列表省略描述，详细指令选中后读取 | 全局片段明确写出 `codex-master` 和触发条件。保留显式入口。仓库源目录与用户安装目录分开 |
| [子智能体](https://learn.chatgpt.com/docs/agent-configuration/subagents) | 用户或适用规则可以明确要求委派。并行读任务通常易拆分，并行写入存在协调成本 | 指令明确委派和回收方式。并发额度、独立会话权限、执行结果逐项核实 |

官方说明只能支持能力判断。当前宿主里可用的工具及其授权条件仍须现场核对。项目不会用 Skill 扩大平台权限。

## 开源实现对照

以下均为按提交固定的源码或说明。只读核对了相关文件及仓库许可元数据，没有安装或运行这些项目，未复制第三方模板。仓库热度与演示结果不作为本项目的验证证据。

| 项目与查阅位置 | 值得采用的做法 | 在本项目的取舍 |
|---|---|---|
| Codex Conductor · [调度职责](https://github.com/catoncat/codex-conductor/blob/707765b6def368f2a8aaec5f9a42fb9cc32fa108/SKILL.md) · [审查模板](https://github.com/catoncat/codex-conductor/blob/707765b6def368f2a8aaec5f9a42fb9cc32fa108/templates/review-fix-wave.md) | 可替换总控，分离发现、修复和验证，记录可接手的证据 | 保留最少交接字段。无需每个任务开独立会话，不要求长驻目标。仓库元数据未识别出许可证，仅参考思路 |
| Multi-Agent Protocol · [协作设计](https://github.com/gao-xh/multi-agent-protocol/blob/61d2938ad4244a4a5147d84ba93728f053c93385/README.md) · [负责人职责](https://github.com/gao-xh/multi-agent-protocol/blob/61d2938ad4244a4a5147d84ba93728f053c93385/codex/skills/map-lead/SKILL.md) · [脚本测试](https://github.com/gao-xh/multi-agent-protocol/blob/61d2938ad4244a4a5147d84ba93728f053c93385/tests/test-scripts.sh) | 记录任务归属、交接和版本。使用独立环境验证异常路径 | 本地记录优先，无需远程协调分支。不把文件声明当作并发锁。许可元数据为 MIT |
| Superpowers · [子智能体开发流程](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/subagent-driven-development/SKILL.md) | 精简执行上下文，逐项检查符合性和质量，最终检查集成结果 | 加入独立反证和版本核对。保留用户对提交及重大变更的决定权。许可元数据为 MIT |
| Oh My Codex · [Team 模式](https://github.com/Yeachan-Heo/oh-my-codex/blob/8e59a2ce5b4253879ba577ffe73baa3ea2f18380/skills/team/SKILL.md) | 给任务请求配接单回执，区分任务状态、消息和进程 | 借鉴状态语义，暂不引入 tmux 或后台队列。文件协议不承诺自动唤醒。许可元数据为 MIT |

## 验证重点

1. 用 A01、A02、A18 区分规则加载、成功选中 Skill、实际发起委派这三件事。
2. 用 A05、A08、A12 检查人读的 Markdown 记录能否支持有限的单写入者协作。若有无法防止的竞争，先缩小并发写入范围，再讨论运行程序。
3. 用 A14、A15 检查验收能否识别旧证据与同源错误。后续若要复用外部文件，先按具体版本核对许可证及保留声明要求。
