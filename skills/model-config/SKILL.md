---
name: model-config
description: 获取 OpenAI 兼容网关的模型列表，并查询模型规格（上下文窗口、最大输出 tokens、输入模态、推理档位）。适用于从网关同步模型、更新 provider 的模型列表、查询模型规格的场景。
---

# 模型列表与规格

## 获取模型列表

- 用网关的 API key 请求 `GET <baseUrl>/models`（`Authorization: Bearer <apiKey>`）。
- 把返回的 id 与当前模型列表做 diff：新增模型，删除网关已不再提供的模型。
- 为每个新模型按下文来源补全规格；如果渠道有上限，用渠道上限约束 `maxTokens`。

## 去哪里查规格

渠道限制优先。如果网关的 `/models` 响应里有 `max_output_tokens` 或 `max_completion_tokens`，或者上游报错说请求的 `max_completion_tokens` 必须 ≤ N，就用这个上限作为 `maxTokens`，即使 OpenRouter 或 models.dev 报的值更大。如果没有任何限制信息，就用一个很大的 `max_completion_tokens` 去试探，400 响应会给出确切上限。

其余规格按以下顺序查询。

1. models.dev：拉 `https://models.dev/api.json`。顶层是各家 provider（如 `fireworks-ai`、`deepseek`），`models` 的 key 就是各家自己的模型 id，可以直接用网关返回的 id 精确匹配，不用猜名称。条目里有 `canonical_model_id`、`limit.context` / `limit.output`、`modalities.input`、`reasoning_options`。网页版 `https://models.dev/models/<lab>/<model>/` 的路径就是 `canonical_model_id` 按 `/` 拆开（`deepseek/deepseek-v4.1-flash` → `/models/deepseek/deepseek-v4.1-flash/`）。网关是聚合/代理、id 不在任何 provider 下时，在全部 provider 的 models 里按 id 后缀或归一化名称找。
2. OpenRouter：`https://openrouter.ai/api/v1/models`。用上一步的 `canonical_model_id` 精确匹配 OpenRouter 的 `id`；也可以用 `hugging_face_id` 或 `canonical_slug` 匹配。仍未命中时做归一化比较：忽略大小写和分隔符，注意 fireworks 用 `p` 表示 `.`（`DeepSeek-V4.1-Flash` ↔ `deepseek-v4p1-flash`）。取 `architecture.input_modalities`、`context_length`、`top_provider.max_completion_tokens`、`reasoning.supported_efforts`。
3. 查不到，或匹配到多个候选（例如不同日期版本）：问用户。不要凭惯例猜。

## 写入配置

- 把模型或规格写入配置文件（JSON/YAML）前，先组装完整内容并校验通过，再整体覆盖写入，不要边改边写。
- 校验失败就修正后重新校验，确保最终文件是合法格式，不会留下解析不了的配置。

## 汇报

汇报新增和删除了哪些模型、规格来源，以及渠道的 `max_completion_tokens` 上限（如果适用）。
