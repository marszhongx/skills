# skills

我维护的 agent skills，目录结构符合 skills.sh 的约定，可以直接用 `npx skills` 安装。

## 安装

```bash
npx skills add marszhongx/skills --list                  # 查看仓库里有哪些 skill
npx skills add marszhongx/skills --skill model-config -g  # 安装单个 skill，全局可用
npx skills add marszhongx/skills --all                   # 全部安装到当前项目
```

加 `-a <agent>` 可指定目标 agent，例如 `-a claude-code`。不加的话 CLI 会询问，或自动安装到检测到的 agent。`npx skills update` 拉取新版本，`npx skills remove` 卸载。

## Skills

| Skill | 作用 |
| --- | --- |
| `model-config` | 获取 OpenAI 兼容网关的模型列表，与当前列表做 diff，并从渠道限制、OpenRouter、models.dev 查询模型规格（上下文窗口、输出上限、输入模态、推理档位） |

## 开发 skill

```bash
npx skills add ./ --list                          # 检查 CLI 能发现哪些 skill
npx skills add ./ --skill model-config -y --copy  # 本地测试安装
```
