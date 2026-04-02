# Prompt Cache Editing（`cache_edits` / `cache_reference`）说明

> 独立说明文档：解释 Anthropic Messages API 中的 **Cache Editing** 能力、服务端行为、与「完整上下文」的关系，以及与其他模型/供应商的兼容性。  
> 与 Claude Code 中的实现细节见 [architecture.zh.md](./architecture.zh.md) 第 13 章。

---

## 1. 这不是「模型权重里自带」的能力

**Cache editing**（`cache_reference` + `cache_edits` 中的 `delete`）是 **推理栈 / API 协议层** 的能力，不是大语言模型在训练里学会的某种行为。

- **模型**仍然按 usual 方式消费「有效输入」：token 序列进入 Transformer。
- **服务端**在把请求交给模型之前，会先根据协议规则处理 system、tools、messages，其中就包括：
  - Prompt caching（KV 前缀复用）
  - 以及（若启用 beta）对带 `cache_reference` 的块做 **cache 层面的删除/编辑**，再形成 **实际参与推理与计费的上下文**。

因此更准确的说法是：**Anthropic 推理与计费基础设施支持** 这种编辑语义，而不是「Claude 模型天生会在脑子里忽略某段 tool result」。

---

## 2. 服务端为什么能支持 `cache_edits` 的 delete？

在开启 prompt caching 时，服务端会为请求维护（或复用）与 **前缀内容** 对应的 **KV cache** 等内部表示。`cache_reference` 的作用是在这份缓存里 **给某一块内容打可寻址的句柄**（通常与 `tool_use_id` 对齐）。

`cache_edits` 里的 `delete` 表示：

- **在缓存/KV 语义下**，移除（或标记为不再参与后续注意力/有效长度）这些句柄对应的内容；
- 这样 **下一轮** 即使客户端仍在 JSON 里带上「大块 tool_result 文本」，服务端也可以：
  - 先按协议合并「缓存命中 + 编辑指令」；
  - 再得到 **压缩后的有效上下文**，再送入模型。

所以「能删」的前提是：**协议 + 实现** 定义了引用与编辑语义，并在推理前应用它们——这与单纯「用户多传了字」不同。

---

## 3. 我每次仍传完整上下文，里面还有很大的 tool_result——会被自动过滤吗？

可以分两层理解：

1. **HTTP 请求体**  
   客户端仍然发送完整的 `messages` 数组（包含那些大段 `tool_result` 字符串），否则无法与上一轮的字节级前缀对齐、也无法做缓存命中与增量续写。Claude Code 在 cache editing 路径上 **故意不删本地消息正文**，正是为了避免改前缀导致 cache miss。

2. **服务端「有效上下文」**  
   在支持 cache editing 的实现中，服务端在 **应用** `cache_edits`（以及与之配套的 `cache_reference`）之后，用于 **实际推理** 的往往是一份 **编辑后的视图**：被 delete 的块在 **有效 token / KV 贡献** 上不再占满额，因此你会在 usage 里看到类似 `cache_deleted_input_tokens` 的反馈（具体字段名以官方 API 为准）。

所以：**不是**「模型自动无视你 JSON 里粘上去的大段字」这种模糊行为，而是 **API 契约保证：在支持该 beta 的前提下，编辑会作用在缓存/有效输入上**。若未启用、或供应商未实现该协议，则不会自动发生同样效果。

---

## 4. 服务端怎么「知道」要清理？

- 客户端在 **同一次请求** 的 message `content` 里显式带上 `cache_edits` 块，列出要删的 `cache_reference`。
- 客户端对 **仍保留在缓存前缀内的** `tool_result` 打上 `cache_reference`（Claude Code 里与 `tool_use_id` 一致），以便服务端在 KV 中定位。
- **没有**神秘的隐式清理：清理来自 **本次请求里携带的编辑指令**；历史轮次中已 pin 的 `cache_edits` 也要 **在后续请求中重复发送**（见 architecture.zh.md 中 pinned edits），否则前缀不一致可能导致缓存行为不符合预期。

---

## 5. 其他模型也能有同样效果吗？

### 5.1 同一能力、不同名字

- **OpenAI、Google、开源权重模型** 等，各自有 **自己的** 上下文管理、缓存、工具协议。
- **是否存在**「在不大改 JSON 正文的前提下，用引用 + 编辑指令删 KV 里某块」——取决于 **该厂商是否提供等价 API**，而不是换个大模型名字就自动支持。

### 5.2 与 Claude Code 仓库的关系

在本项目中，**Cache Editing（cached microcompact）** 明确绑定了：

- Anthropic **第一方 API**（代码中有 `getAPIProvider() === 'firstParty'` 等门控）；
- 特定 **beta header** 与 **模型白名单**（动态 import 的 `cachedMicrocompact` 模块内配置）；
- 外部构建可能通过 `feature('CACHED_MICROCOMPACT')` **剔除** 相关代码路径。

因此：**不能**假定 Bedrock / Vertex / 其他代理在未声明支持相同 beta 的情况下行为一致；需查阅对应渠道文档。

### 5.3 通用替代思路（无 cache_edits 时）

- **改消息正文**：替换占位符（如 `[Old tool result content cleared]`）——简单，但通常 **破坏 prompt cache 前缀**，成本与实现见 architecture.zh.md。
- **服务端 context management**：部分栈提供「按策略清 tool」等（Claude Code 里另有 `context_management` / `apiMicrocompact` 等与 env 相关的路径），语义与 cache editing **不等价**，需单独评估。

---

## 6. 小结

| 问题                             | 简要结论                                                                            |
| -------------------------------- | ----------------------------------------------------------------------------------- |
| 为什么服务端能 delete？          | 协议层对 KV / 缓存块寻址 + `cache_edits` 指令，在推理前应用。                       |
| 完整上下文里还有大 tool_result？ | 请求体仍可包含；有效推理上下文由服务端按协议应用编辑后形成。                        |
| 是模型天生支持吗？               | **否**；是 **API + 推理基础设施** 的能力。                                          |
| 其他模型也行吗？                 | **视供应商 API**；非 Claude/非同一 beta 则无保证；本项目实现主要面向 Anthropic 1P。 |

---

## 7. 参考

- Claude Code 架构与实现：[architecture.zh.md](./architecture.zh.md) §13（Prompt Cache 与 Cache Editing）。
- 权威协议与字段定义请以 **Anthropic Messages API 官方文档** 及当前 **beta 说明** 为准（版本迭代可能更新字段名与约束）。

---

关键要理解的是：这不是在"模型层"工作，而是在"缓存基础设施层"工作
┌──────────────────────────────────────────────────────────────────────────────┐
│ 一次 API 请求在 Anthropic 服务端的处理路径 │
│ │
│ 客户端请求 │
│ ┌─────────────────────────────────────────────┐ │
│ │ system: [...] │ │
│ │ tools: [...] │ │
│ │ messages: [ │ │
│ │ { role: "user", content: [ │ │
│ │ { type: "tool_result", │ │
│ │ tool_use_id: "toolu_01ABC", │ │
│ │ cache_reference: "toolu_01ABC", │ ← 标签 │
│ │ content: "...5000 tokens of text..." },│ ← 完整内容仍然在！ │
│ │ { type: "cache_edits", │ │
│ │ edits: [{ type: "delete", │ │
│ │ cache_reference: "toolu_01ABC" }] } │ ← 删除指令 │
│ │ ]}, │ │
│ │ ...后续消息... │ │
│ │ ] │ │
│ └──────────────────┬──────────────────────────┘ │
│ │ │
│ ▼ │
│ ┌──────────────────────────────────────────────────────────────────┐ │
│ │ Anthropic API Gateway │ │
│ │ │ │
│ │ Step 1: 前缀匹配 │ │
│ │ ┌────────────────────────────────────────────────────────────┐ │ │
│ │ │ 计算请求内容的 hash → 与 KV Cache 中已存储的前缀比较 │ │ │
│ │ │ 消息内容没变 → hash 匹配 → Cache HIT ✅ │ │ │
│ │ │ → 复用已缓存的 KV 页（跳过对历史内容的 tokenize + forward）│ │ │
│ │ └────────────────────────────────────────────────────────────┘ │ │
│ │ │ │
│ │ Step 2: 处理 cache_edits │ │
│ │ ┌────────────────────────────────────────────────────────────┐ │ │
│ │ │ 找到 cache_reference="toolu_01ABC" 对应的 KV 页 │ │ │
│ │ │ 从 KV Cache 中删除这些页 │ │ │
│ │ │ │ │ │
│ │ │ ⚡ 注意：这里删除的是 KV Cache 中的"计算结果" │ │ │
│ │ │ 不是删除请求中的文本本身 │ │ │
│ │ │ 文本仍然在请求中，但服务端选择不将其 KV 喂给模型 │ │ │
│ │ └────────────────────────────────────────────────────────────┘ │ │
│ │ │ │
│ │ Step 3: 模型推理 │ │
│ │ ┌────────────────────────────────────────────────────────────┐ │ │
│ │ │ Transformer 只看到： │ │ │
│ │ │ 缓存的 KV（来自之前的前缀） │ │ │
│ │ │ 减去 被 cache_edits 删除的 KV 页 │ │ │
│ │ │ 加上 新增消息的 KV（本轮新增部分，需要 forward） │ │ │
│ │ │ │ │ │
│ │ │ 被删除的 tool_result 的文本虽然在请求中， │ │ │
│ │ │ 但其 KV 被删了 → 模型在 attention 计算时"看不到"它 │ │ │
│ │ └────────────────────────────────────────────────────────────┘ │ │
│ └──────────────────────────────────────────────────────────────────┘ │
│ │
│ 返回 usage: │
│ { │
│ cache_read_input_tokens: 75000, // 命中缓存的部分 │
│ cache_creation_input_tokens: 3000, // 新增消息创建的缓存 │
│ cache_deleted_input_tokens: 5200 // 被删除的 KV tokens │
│ } │
└──────────────────────────────────────────────────────────────────────────────┘
简单类比：

想象 KV Cache 像一本索引完整的书：

cache_reference = 给某一页贴上一个便利贴标签
cache_edits delete = 告诉阅读者"跳过贴了这个标签的页"
那一页纸还在书里（请求体里），但阅读者（模型的 attention）不会翻到它
为什么还要发送完整内容？
因为 缓存是基于前缀 hash 匹配 的。如果客户端不发那段内容，整个 hash 就变了，缓存就不命中了。发了完整内容保证了 hash 一致 → 缓存命中 → 然后再通过 cache_edits 在 KV 层面"逻辑删除"。

这就是为什么代码中叫它 "cache editing" 而不是 "message editing"——它编辑的是服务端的 KV cache，不是客户端的消息。

问题二：其他模型能支持这个效果吗？
简短回答：不能。这是 Anthropic 服务端独有的基础设施能力。

源码中有明确的门控：

    const useCachedMC =
      cachedMCEnabled &&
      getAPIProvider() === 'firstParty' &&
      options.querySource === 'repl_main_thread'

┌──────────────────────────────────────────────────────────────────────────┐
│ 各家模型/平台的 Prompt Cache 能力对比 │
│ │
│ ┌─────────────┬──────────────┬──────────────┬──────────────────────┐ │
│ │ │ 前缀缓存 │ Cache Editing│ 服务端 Context Mgmt │ │
│ │ │ (KV 复用) │ (KV 删除) │ (自动清理策略) │ │
│ ├─────────────┼──────────────┼──────────────┼──────────────────────┤ │
│ │ Anthropic │ ✅ ephemeral │ ✅ beta │ ✅ context_management│ │
│ │ (1P API) │ 5min/1h TTL │ cache_edits │ clear_tool_uses etc. │ │
│ │ │ global/org │ │ │ │
│ ├─────────────┼──────────────┼──────────────┼──────────────────────┤ │
│ │ AWS Bedrock │ ✅ (受限) │ ❌ │ ❌ │ │
│ │ (Anthropic) │ │ │ │ │
│ ├─────────────┼──────────────┼──────────────┼──────────────────────┤ │
│ │ GCP Vertex │ ✅ (受限) │ ❌ │ ❌ │ │
│ │ (Anthropic) │ │ │ │ │
│ ├─────────────┼──────────────┼──────────────┼──────────────────────┤ │
│ │ OpenAI │ ✅ 自动 │ ❌ │ ❌ │ │
│ │ │ (无显式控制) │ │ │ │
│ ├─────────────┼──────────────┼──────────────┼──────────────────────┤ │
│ │ Google │ ✅ Context │ ❌ │ ❌ │ │
│ │ Gemini │ Caching API │ │ │ │
│ ├─────────────┼──────────────┼──────────────┼──────────────────────┤ │
│ │ 开源模型 │ ❌/框架依赖 │ ❌ │ ❌ │ │
│ │ (vLLM等) │ (prefix 可选)│ │ │ │
│ └─────────────┴──────────────┴──────────────┴──────────────────────┘ │
│ │
│ 为什么只有 Anthropic 1P 能做？ │
│ │
│ 1. 需要自研的 KV Cache 引擎（代码中称为 "Mycro"） │
│ → 支持细粒度的 block 级索引和删除 │
│ → 普通推理框架的 KV cache 是连续内存，不支持中间删除 │
│ │
│ 2. 需要修改 API 协议 │
│ → cache_reference / cache_edits 是 Anthropic 自定义的字段 │
│ → 需要 beta header 才能启用 │
│ → 其他提供商的 API 不识别这些字段（会报错或忽略） │
│ │
│ 3. 需要模型推理层的配合 │
│ → 不是模型参数/架构层面的能力 │
│ → 是 serving infrastructure 层面的能力 │
│ → Transformer 本身不知道 KV 被"编辑"了——它只看到 attention 矩阵 │
│ 少了几行，就像那些 token 从未存在过一样 │
│ │
│ 4. 甚至同为 Anthropic 的 Bedrock/Vertex 也不支持 │
│ → 因为 KV cache 引擎跑在 Anthropic 自己的基础设施上 │
│ → Bedrock/Vertex 用的是 AWS/GCP 的推理基础设施 │
└──────────────────────────────────────────────────────────────────────────┘
那其他平台怎么办？
Claude Code 对非 1P 平台有降级路径：

Bedrock/Vertex：只有基础的前缀缓存（cache_control: {type: 'ephemeral'}），没有 cache editing。上下文膨胀时只能依赖 autoCompact（用 LLM 生成摘要替换历史）
服务端 Context Management（apiMicrocompact.ts）：这是一个更通用的方案，通过 context_management.edits 配置告诉服务端"input token 超过 X 时自动清理旧工具结果"。这不需要客户端跟踪 cache_reference，但也不保证缓存命中
总结一句话
Cache Editing 不是模型天生支持的，而是 Anthropic 自研的 KV Cache 服务端基础设施（Mycro）提供的能力。它工作在 tokenize 和 attention 之间的 KV 管理层——客户端发完整文本保证 hash 匹配（缓存命中），服务端在 KV 层逻辑删除指定块（减少 attention 输入）。这是一个非常精巧的"两全其美"设计，目前只有 Anthropic 1P API 独家支持。

_文档为概念说明，不替代官方 API 文档；实现细节以源码与 Anthropic 文档为准。_
