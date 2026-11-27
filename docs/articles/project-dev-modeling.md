# Project Dev 业务建模原理，如何让 Agent 对项目的理解持续可信

用 Agent 开发一个已经迭代了很久的项目，经常会遇到这样的情况。它找到了订单页面，也找到了修改接口，当前需求看起来已经完成，但另一个入口的权限判断没有同步调整。或者上一次对话里已经解释过冻结订单的特殊处理，换一个会话以后，又需要重新说明一遍。

我们很自然会想到，把这些业务规则保存下来，后面的开发就能继续使用。Project Dev Agent 也在做这件事，把代码里的业务行为、需求里的条件、关联入口和修改依据整理成可以检索的业务模型。

这里的业务模型是插件保存的规则、对象和关系记录。Agent 通过工具读取这些记录，找到相关代码和历史依据，再继续处理当前需求。

但保存以后，还有几个问题需要解决。这条规则是从哪段代码得到的，代码修改以后它是否还成立，另一条分支里的规则能否直接使用，以及 Agent 说自己已经核对过，程序能够检查哪些东西。

最近在梳理 Project Dev 的建模机制时，我也参考了 AOCI-CODE 的设计。本文沿着一条订单规则，把模型怎样形成、怎样发现过期、怎样在验证后更新讲清楚。文中的订单场景是说明原理的示例，代码引用来自 Project Dev Agent 的实际实现。

## 🪄 从 AOCI-CODE 的分工说起 🪄

AOCI-CODE 把项目认知保存为版本化索引，用 FRAS 表达对象的职责、强关系、公开契约，以及修改时需要保留的特殊约束。语义内容由宿主模型阅读证据后创作，程序负责来源绑定、范围检查和更新治理。这种职责划分给 Project Dev 提供了一个参考，业务判断可以交给模型，而引用是否存在、版本是否变化、写入是否冲突，需要由代码核对。[AOCI-CODE 的语义与治理分工](https://github.com/aoci-spec/aoci-code/blob/8e63b143f84923b39e56f14d6489a434b972f127/README.zh-CN.md#-模型与-aoci-code-如何分工)

沿着这个思路看 Project Dev，一份业务模型要能够回答两组问题。一组是业务本身，什么条件下允许操作，有什么例外，哪些入口共同实现这条规则。另一组是证据状态，依据来自哪里，对应哪个源码版本，最近一次核验发生在哪个任务里。

这两组信息需要一起保存。只有业务描述，后续很难判断它何时失效。只有文件列表和哈希，又无法说明这些文件共同实现了什么业务行为。

## 🪄 一条业务规则应该保存什么 🪄

先假设项目里有一条规则，拥有编辑权限的用户，可以编辑未冻结的订单。冻结以后，所有用户都不能编辑。对应实现可能分布在页面按钮、请求入口和服务端校验里。

如果只保存“冻结订单禁止编辑”这一句话，下次开发时仍然会缺少很多信息。这个结论是页面上的表现，还是服务端也做了校验，规则适用于谁，用户没有权限时怎样处理，都需要继续调查。

Project Dev 的规则结构保存了稳定 ID、职责、依据类型、条件、例外和来源引用。下面用一个规则对象说明，`edit-guard-code` 是示例中的证据 ID，保存完整模型时还需要提供对应的真实源码来源。

```json
{
  "id": "order-editable",
  "description": "拥有编辑权限且订单未冻结时允许编辑",
  "responsibility": "backend",
  "basis": "observed",
  "conditions": ["用户拥有订单编辑权限", "订单状态不是 frozen"],
  "exceptions": [],
  "source_ids": ["edit-guard-code"]
}
```

这里的`responsibility` 很重要。只有读到后端实现，才能把它记为后端规则。页面把按钮禁用了，只能支持前端行为的结论。文件引用和业务规则都需要有明确的证明范围。[业务模型契约](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-contracts.ts#L8)

另一个重要字段是`basis`。源码里把它定义为三个值。

```ts
export const Basis = z.enum(["observed", "intended", "inferred"]);
```

`observed` 表示从当前实现中观察到的行为，`intended` 表示需求希望达到的行为，`inferred` 用于保留还需要核实的推断。比如新需求要求管理员可以编辑冻结订单，这时旧代码和新要求同时存在，模型需要把差异保存下来，后续代码和验收都围绕这个差异展开。

这种区别进入了保存逻辑。`observed` 至少需要代码依据，`intended` 需要文档或本项目任务要求等依据。格式和来源检查通过以后，Agent 仍要判断引用能否支持规则的完整含义。[规则依据校验](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-update.ts#L67)

## 🪄 程序怎样检查 Agent 给出的证据 🪄

Agent 提交一条规则时，可能同时给出文件路径、SHA-256、行号和引用原文。接下来，服务端会重新读取文件，把这几项对在一起。

文件必须被当前索引覆盖，实际内容的哈希必须与索引一致，提交的证据哈希也必须一致。然后，再检查引用是否出现在声明的行号位置。`ModelEvidence.validate` 中的两个关键判断如下，节选省略了来源类型检查，并调整了排版。

```ts
const hash = await this.currentPath(source.path);
const text = await this.file(source.path);
if (hash !== source.sha256) {
  throw new AppError("PROJECT_SOURCE_CHANGED", "证据必须与当前索引中的文件哈希一致");
}

// 中间省略来源类型检查

const snippet = text
  .split("\n")
  .slice(source.line - 1, source.line - 1 + source.quote.split("\n").length)
  .join("\n");
if (!snippet.includes(source.quote)) {
  throw new AppError("PROJECT_MODEL_EVIDENCE_INVALID", "引用原文必须出现在所提供的源码行号处");
}
```

这样可以拦住几种具体错误，包括引用已经修改的旧文件、行号指向错误位置，以及提交文件里根本不存在的原文。任务需求和用户纠正也有类似检查，服务端从本项目已经保存的任务记录里取原文，再核对引用和内容哈希。[源码与任务证据核验](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-evidence.ts#L118)

但文件和原文对上以后，仍然可能出现理解错误。比如引用的是`disabled={isFrozen}`，它可以说明按钮的禁用条件，却无法证明调用接口一定会被拒绝。所以这层检查能够证明证据存在且版本对应，业务结论还需要结合调用方、后端实现和测试断言来判断。

Project Dev 还支持把规则绑定到具体符号。例如把订单编辑规则绑定到服务端的`updateOrder`，保存实际解析出的符号位置和内容指纹。保存时会进一步检查，代码引用是否位于被绑定的声明范围内。后续查询会重新解析绑定，返回已变化、缺失、歧义或需要重新绑定等状态。[符号绑定解析](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/code-bindings.ts#L26) ·[声明范围内的证据检查](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-record.ts#L17)

## 🪄 条件和场景为什么也要结构化 🪄

一条业务规则通常会涉及多个条件。如果只保存自然语言，容易漏掉条件不成立、异常或已有行为需要保留的情况。Project Dev 的 v3 模型增加了`semantics`，用`when` 描述条件，用`cases` 保存具体场景，用`preserves` 记录本次变化需要保留的行为。

我们先看一个更小的例子，只判断订单是否冻结。下面调用的是项目里的`evaluateRule`，事实字段使用点分名称作为键。

```ts
const editableWhen = {
  field: "order.status",
  op: "neq",
  value: "frozen"
} as const;

evaluateRule(editableWhen, { "order.status": "active" });
// allowed

evaluateRule(editableWhen, { "order.status": "frozen" });
// denied

evaluateRule(editableWhen, {});
// unknown
```

这里保留了`unknown`。缺少订单状态，或者值类型与条件不匹配时，求值器会保留未知结果。组合条件也会传播这个结果，这样缺失事实能够在场景里显现出来。[条件求值器](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/rule-predicates.ts#L5)

模型保存前，程序会检查每个场景的事实经过条件求值以后，是否与场景声明的结果一致。如果条件写的是“未冻结时允许”，场景却把冻结状态标为允许，就会报`PROJECT_MODEL_CASE_CONTRADICTION`。这可以发现模型内部的矛盾，实际代码是否满足场景，还需要执行对应测试。[结构化条件与场景契约](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/semantic-contracts.ts#L40) ·[场景一致性校验](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-update.ts#L71)

这也影响后面的模型更新。修改规则时，旧场景如果消失，需要明确记录退役原因、来源，改名时还要指出替代场景。假设增加了管理员例外，原来“普通用户不能编辑冻结订单”的场景就应该继续保留，不能在重写模型时顺手丢掉。[场景退役检查](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/scenario-retirement.ts#L14)

## 🪄 代码变化以后，模型怎样发现自己过期了 🪄

保存模型时有证据，只解决了当时的对应关系。后续开发会继续修改代码，模型还需要能够发现自己依赖的事实已经变化。

Project Dev 在这里区分了来源指纹、规则指纹和依赖指纹。来源指纹包含引用的文件或任务、原文、位置和哈希。规则指纹包含规则描述、职责、依据类型、条件、异常和结构化语义。依赖指纹进一步绑定规则核对过的证据版本和代码位置。[三类指纹的计算](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-evidence.ts#L17)

比如把“所有用户都受冻结限制”改成“管理员有例外”，会改变规则指纹。编辑接口的代码变了，会改变来源状态。另一个模型依赖这条编辑规则时，还需要检查它依赖的规则与证据版本是否一起变化。

可以把它理解为沿着依赖链检查变化。订单编辑规则的代码依据变了，规则需要复核。如果另一个业务模型显式依赖这条规则，相关关系也需要检查。精确关系可以引用`target_rule_ids`，把依赖缩小到具体规则，减少无关摘要修改带来的复核。[规则和关系的证据版本保存](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-record.ts#L69)

这里有一个很容易写错的地方。假设一个模型里有十条规则，本次只检查了订单编辑这一条，不能因为模型整体保存了一次，就把另外九条的证据也更新成当前版本。

所以已有新版模型使用局部 patch，`upsert_rules` 表示这次实际复核和更新的规则。没有进入本次集合的规则，会直接保留原对象和原证据版本。下面是对应代码的节选，仅展开了排版。

```ts
for (const rule of content.rules) {
  if (!reviewedRules.has(rule.id)) {
    rules.push(priorRule(old, rule.id)!);
    continue;
  }

  const evidence_versions = await versions(rule.source_ids);
  const bindings = rule.bindings
    ? await Promise.all(rule.bindings.map(item => resolver.resolve(item)))
    : undefined;

  for (const binding of bindings ?? []) {
    await verifyBindingSource(resolver, binding, sources);
  }
  rules.push({ ...rule, evidence_versions, ...(bindings ? { bindings } : {}) });
}
```

这意味着，单独更新来源说明或模型摘要，不能让没有重新核对的规则获得一份新证据。旧证据仍然可以被后续查询识别出来，需要复核的规则继续保留提醒。[局部更新和证据版本保留](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-record.ts#L73)

读到`needs_rescan` 时，需要刷新结构索引。读到`needs_review` 时，需要检查具体规则、关系和源码。这两个动作解决的问题不同，重新扫描能提供新的结构事实，语义复核仍然需要 Agent 阅读变化并作出判断。[建模与复核工作流](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/skills/project-dev/references/understanding-inputs.md#先查相关内容)

## 🪄 多分支开发时，应该读哪一份模型 🪄

多人使用 Agent，或者同时开几个 Git worktree 开发时，这个问题会更明显。假设一个工作树已经实现了管理员编辑冻结订单，另一个工作树还保留旧行为。两个工作树可以共享模型历史，但它们当前适用的规则会有区别。

假设模型库里保存了这两个版本的订单规则。查询时，程序会拿当前工作树的源码、依赖文件和配置指纹去匹配。只有一份对应得上，并且来源覆盖完整时，才返回`matched`。

如果两份模型都匹配，还要看它们是否记录了明确的修订关系。新快照可以通过父快照 ID 表明自己承接了哪份旧记录。如果多个候选之间仍然无法裁决，返回`ambiguous`。来源已经变化时保留复核提示，读取覆盖不完整时保留`partial`。这就是`resolveKnowledgeView` 选择当前模型的主要逻辑。[当前工作树的模型选择](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/project-knowledge/view-resolver.ts#L69)

因此，分支名、写入时间和最新修订号都不能单独决定模型是否适用。同一个提交也可能存在不同的未提交修改。这里需要比较当前工作树实际内容，包括会影响解析和构建的依赖声明、锁文件及 TypeScript 配置。

采集当前源码状态时还有一次一致性检查。程序连续采集两次依赖范围内的内容，比较两次签名和条目。如果中途文件发生变化，返回`VIEW_CHANGED`，要求重新读取。局部模型核验只读取相关路径，同时纳入必要配置候选，以控制检查成本。这种双次采集能够发现采集期间的变化，采集完成后的修改仍依赖后续发布与验证阶段继续核对。[源码状态采集](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/project-knowledge/source-stamp.ts#L154)

## 🪄 两个 Agent 同时更新模型，会不会互相覆盖 🪄

模型内容准确以后，还要保证它能够稳定保存。如果两个会话都读到修订 12，再分别提交各自的修改，后提交的一次可能覆盖先前结果。

Project Dev 在单个模型写入时检查`expected_revision`，不匹配就返回修订冲突。已有新版模型还会要求使用 patch，避免整份覆盖时遗漏没有提交的规则。[模型修订检查](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-record.ts#L33) ·[局部 patch 合并](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-update.ts#L7)

共享知识库还多了一层事务控制。发布过程在写锁内执行，检查`expected_transaction_id` 是否与当前事务一致，再写入不可变对象、事务记录和操作记录，最后推进`CURRENT.json` 指针。更新指针时携带读到的旧内容，用于发现并发变化。这个模式相当于先准备新快照，再切换当前入口。[共享知识库发布实现](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/project-knowledge/repository.ts#L35)

`operation_id` 用来识别一次发布操作。比如 Agent A 写完对象和操作记录以后中断，Agent B 随后完成了另一次发布。A 重试时，当前指针已经前进，程序就基于当前指针创建恢复事务，把 A 遗漏的操作接到链尾，保留 B 已经发生的提交。

如果重试发现 A 的操作已经进入当前事务链，就直接返回已有结果。如果指针仍停在 A 原来的父节点，则可以补写原指针。恢复前先判断操作处于哪种状态，才能避免重复发布或回退其他会话的结果。[操作幂等与中断恢复](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/project-knowledge/repository.ts#L46)

这套并发保护依赖插件进程共同遵循写锁。底层替换会先比较旧内容，再通过临时文件和`rename` 完成写入，外部程序直接修改文件时，比较与替换之间仍有竞争窗口。因此这里的保证范围是受控发布流程中的进程协作。[文件替换与写锁实现](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/project-knowledge/repository-files.ts#L136)

这里恢复的是知识对象的发布过程。业务规则之间如果存在冲突，仍需要重新阅读来源和当前代码，明确要保留的内容。Project Dev 对重叠范围内的结构化断言和明确重复文本提供审查线索，但这些线索不能覆盖全部自然语言矛盾，也不会自动选择正确规则。[模型冲突与重复审查](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/understanding/model-audit.ts#L17)

## 🪄 测试通过以后，怎样把预期写回当前行为 🪄

回到管理员编辑冻结订单的需求。分析阶段可以先保存`intended` 规则，把旧规则指纹、需求来源和验收项一起记录为业务变更草案。代码完成以后，再提交当前代码支持的`observed_rule`。

`project_model_apply` 对应的服务逻辑会先检查任务修订、工作区基线、审查快照、真实验证记录和业务计划，然后才进入业务规则发布。发布时要求实际规则与草案预期的语义一致，提供本次核对的代码来源，并解析真实代码绑定。方案改变时，需要先修订草案和验收，再提交新的实现依据。[业务发布入口](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/task-service.ts#L953) ·[预期与实际规则核对](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/quality/business-deltas.ts#L731)

测试记录也需要和代码版本对应。否则会出现一个常见问题，测试通过以后又修改了代码，收尾时继续使用先前的成功结果。

Project Dev 的验证执行器记录实际命令、参数、工作目录、计划版本和运行前后的代码快照。复核阶段要求运行前快照、运行后快照与当前快照一致，同时核对任务、仓库、工作树和检查计划。只要其中一项变化，旧结果就需要重新判断。尚未结束的验证进程也会被保留为`unfinished`。[验证结果的新鲜度检查](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/quality/validation-review.ts#L16)

```text
保存需求、旧规则和 intended 草案
              ↓
修改实际入口，运行相关场景测试
              ↓
检查测试前后与当前代码快照
              ↓
逐项核验业务场景和关联入口
              ↓
提交有当前代码来源的 observed_rule
              ↓
发布模型，保存回执，再检查任务关闭条件
```

人工审查同样绑定`review_snapshot`。代码变化以后，已经完成的记录会出现过期证据。重新提交完整列表时，只有明确列入本次`reviewed_ids` 的项目能够刷新核验指纹，避免检查了一项以后把其他项目一起刷新。[审查证据的逐项更新](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/task-service.ts#L78)

## 🪄 已经保存的模型，什么时候可以称为可信 🪄

Project Dev 会单独记录模型的可信度。一份待复核模型可以作为`candidate` 提供阅读线索。标记为`verified` 时，必须携带源码状态标识、审查快照、核验时间和核验者。缺少核验记录的旧快照，也先按候选处理。[模型可信度契约](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/project-knowledge/model-trust.ts#L8)

这里把“曾经核验过”和“当前源码匹配”放在一起判断。源码中的条件只有一行。

```ts
export function isVerifiedTrust(trust: ModelTrust, viewState: string | undefined): boolean {
  return trust.state === "verified" && viewState === "matched";
}
```

因此，一份模型即使保留了先前的核验记录，当前工作树无法匹配时，也需要重新检查。任务关闭以后，系统只尝试提升本任务业务计划或业务验收实际涉及的模型。当前没有唯一匹配快照，或者提升时遇到并发更新，会保留诊断和待处理状态。[任务关闭后的模型核验发布](https://github.com/Clearlovesixteen/project-dev-agent/blob/8c223f0f73adf86e90d59988c48139f1f7327ebd/src/project-knowledge/model-verification.ts#L5)

再把订单例子走一遍。增加管理员例外时，先把新要求保存为预期，原来普通用户的限制继续进入场景。修改后核对页面入口、接口和后端规则，运行对应测试，再用当前代码来源发布实际行为。下一次开发时，如果实现或依赖发生变化，模型需要重新复核。如果另一个工作树还保留旧实现，查询会根据它自己的源码内容寻找适用快照。

这样，稳定性和准确度就有了可以检查的落点。稳定性对应的是修订、锁、不可变快照、幂等发布和恢复。准确度对应的是来源、条件、场景、当前源码匹配，以及真实执行的验收证据。代码可以检查这些约束是否成立，规则抽取是否完整、测试是否覆盖真实业务，仍然需要研发结合需求和实现判断。

我个人更关注的是，一条规则在几次迭代以后，团队还能沿着记录找到它的来源，发现哪里发生了变化，并知道需要重新验证什么。Project Dev 持续保存这些信息，后续会话才有条件接着开发，也方便团队审查 Agent 的判断。
