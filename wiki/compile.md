# z.compile

v4 schemas 的 AOT 编译器。

## Surface

两个有意不重叠的入口：

- `z.compile(schema)` 会返回一个克隆的 schema，其 `_zod.run` 运行经提前编译的快速路径。若遇到验证失败，第二个编译函数会收集问题，并将验证失败的子项交回原运行时。调用时立即编译，保留原 schema。克隆结果是普通的 `ZodType`，`.parse`、`.safeParse`、`.refine`、`.extend`、交集、管道等照常可用。注意，派生操作（`.refine`、`.extend`、`.optional`、`.meta` 等）会构造 *新* schema，不会继承快速路径。因此应编译最终的 schema。编译器拒绝某个 schema 时，原样返回并继续使用运行时解析器，符合全局模式的既有行为。使用 `z.compile(schema, { strict: true })` 时改为抛出拒绝原因，供基准矩阵和模糊测试识别 schema。
- `import "zod/compile"` — 安装一个全局后处理器，用一次性的延迟编译 shim 包装每个新构造的 schema。该功能由一个 subpath export 提供，其 backing module 在 `package.json` 中标记为 `sideEffects: true`。

不存在无参数形式的 `z.compile()`。不同形状对应不同任务：显式的逐 schema 编译，以及项目范围的选择性启用。

### Tree-shaking 说明

`z.compile` 从主 `zod` 命名空间导出。针对构建后的 dist 进行测量（esbuild 和 Rollup，已压缩）：当命名空间导入中未使用 `z.compile` 时，两个打包器都会完全移除 `core/compile.ts`（压缩后约 25–28 KB）——此前关于命名空间导入会保留编译器的担忧，经测量并未成立。只有当命名空间对象逃逸静态分析时，成本才会出现（重新导出整个命名空间、动态属性访问）。副作用模块 `zod/compile` 只有在被导入时才会保留，这是通过 `package.json` 中的 `sideEffects` allowlist 实现的。决定：`z.compile` 保留在主命名空间中。

## Failure model

编译的快速路径处理顺利通过验证的输入，返回解析或转换后的结果，或返回 `INVALID` 哨兵值表示失败。它不处理失败的细节。

收到 `INVALID` 时，包装器调用该 schema 的 **收集器**，首次失败时编译并留存：

- 它在编译代码中遍历每个数组上方的容器，将其他子项各作为一个 **单元**，沿用快速路径的代码生成方式进行检查。
- 检查失败的单元交给运行时（用本次解析的上下文调用 `child._zod.run`），每个容器通过运行时的处理函数（`handlePropertyResult`、`handleArrayResult`）合并结果。
- 如果单元提升了回调、正则表达式或校验器，就直接交给运行时，因为快速路径已经运行过一次。开销较小的单元会再检查一次。失败时会读取其输入属性三次，getter 或 Proxy 拦截器可以观察到这次额外的读取。
- 对象自身带检查、catchall 或严格键，或者下方没有数组时，按单元处理。元组、联合、交集和记录也按单元处理。
- 没有数组的 schema 不使用收集器，失败时仍在运行时执行整个解析。如果根节点的类型检查失败，或调用方传入 `abortEarly`，也一样。

`INVALID` 不总是最终拒绝，因此代码生成会跟踪 `definite` 标记。只有该标记保留时，`z.validate` 才跳过解释执行回退。共有两类情况会清除此标记。第一类是任何提升的 **用户回调**，包括自定义校验、转换、自定义谓词、捕获值或延迟 getter，通过 `addUserConstant` 清除标记。用户回调可以抛出异常，而生成的代码可能在执行回调前返回 `INVALID`，因此无法断定解释器是否会直接拒绝。仍会出现差异的是 **检查链**。`.min()` 之类的可继续问题不会终止解释器的遍历，因此 `z.string().min(5).refine(boom)` 会在 `"ab"` 上运行自定义校验并抛出异常，而生成的代码会在 `.min()` 失败时返回 `INVALID`。在 _子项_ 之间，两者行为已经一致，#6544 为解释器引入了首次失败即退出。另一类是 **运行时子树** 和 **自身编译结果未能判定的记录键**，针对这些结构直接清除标记。**交集** 也会因下文所述理由清除它。保留标记的情况均不含回调，包括类型、范围、格式检查、枚举、字面量、联合以及对象、数组、元组的成员，也是类型守卫通常要处理的内容。

transform 情况正是该标志存在的原因，而不是在生成代码中抛出异常：当 transform 返回一个 thenable 时，必须继续返回 `INVALID`，因为解释器自身的 union 会在那里继续尝试下一个分支，而不是向上传播该 thenable。`compile-differential` 对此进行了固定测试。

交集的 `INVALID` 也可能对应解释器接受的输入。如果 `unrecognized_keys` 或记录的 `invalid_key` 问题只由一侧提出，解释器会丢弃该问题，并在结果无法合并时抛出异常。因而编译的交集可能拒绝在解释执行时会删除相应键后接受的输入。代码生成按子树用 `bails` 跟踪这种情况。下列结构遇到带该标记的子项返回 `INVALID` 时，会将这个 `INVALID` 传给回退解析：

- 联合中除最后一项外的各个选项
- 内部会为 `undefined` 填入值的可选项
- 将缺失输入的验证失败转成 `undefined` 或截断结果的对象键或元组位置
- 记录键的数字形式重试与宽松保留

捕获会清除标记，因为快速路径拒绝时会在解释器中重新运行内部 schema。回调和运行时子树不会设置该标记。越过它们只会影响出现抛错回调时会抛出异常还是解析成功，因此含自定义校验、转换和捕获选项的联合仍可使用快速路径。

后果：

- 此设计保证错误与未编译的 Zod 完全一致。编译后的代码不会构建问题。每条问题都来自失败子项的运行时解析，并由运行时的处理函数合并。这避免维护两套错误路径，是采用此设计、未沿用 arktype 的 `Allows` 和 `Apply` 双重代码生成的主要原因。
- 无效输入上的用户 `.refine`、`.transform` 或 `.superRefine` 回调 **最多运行两次**，在快速路径和运行时各运行一次。这与 Zod 现有的 Standard Schema 同步后异步行为一致。即使全局模式下各嵌套 schema 都有自己的编译包装器，该限制也会生效。将子项交回运行时之前标记解析上下文，下游的编译包装器会在当前解析剩余阶段跳过快速路径。仍有两种例外。`z.lazy()` 或运行时子树会使用新的上下文执行其子项，因此全局模式下，该处失败的子项仍可能运行三次回调。如果 `.catch()` 已在快速路径中恢复，它的内部 schema 已分别在编译和运行时各执行过一次，另一个子项失败时会第三次执行。
- 成功路径上的*值*一致性由编译器负责，并通过与 runtime 的差分测试进行验证（包括键顺序、值为 `undefined` 的键与缺失键、数组空洞、冻结状态，以及 NaN／-0——此外每个 fixture 还会断言快速路径确实生成了该值，而不是静默回退）。这并非免费；必须针对每种 schema 类型和每项检查逐一实现。
- 任何快速路径无法精确建模的内容，都会在 codegen 时抛出 `ZodCompileUnsupportedError`。如果未设置 `strict`，`compile()` 会吸收该错误并返回未编译的 schema——不存在静默失效、始终回退的快速路径，也不会有普通 `Error` 逃逸；`new Function` 失败（代码生成错误、CSP 拒绝）也会被转换成同一种类型。容器会将不支持的子项隔离；联合不会这样做（错误拒绝的分支会破坏匹配语义），并且 `z.xor` 出于相同原因始终回退。自定义 `when` 门控检查、NaN／Invalid-Date 比较边界，以及 `__proto__` 形状／record 键也会强制回退。
- 字符串格式通过一个**允许列表**进行分类，该列表包含其 `def.pattern` 即为完整检查的格式，而不是根据是否存在 pattern 来判断。有些格式只声明了形状模式，还会单独验证其余内容——`credit_card`（Luhn 校验）、`iban`（mod-97 校验和）、`base64`、`base64url`、`jwt`、`ipv6`、`cidrv6`、`url`——这些格式会改为提升 runtime validator。自定义格式会编译 `def.fn`，也就是 runtime 自身调用的 predicate，而不是信任其生成所依据的 pattern。既不在任何一个列表中的格式会失去快速路径，而不会被编译成一个可能比 runtime 接受更多内容的正则表达式。

## Scope cuts

- **仅支持正向方向。** Codec encode／`ctx.direction === "backward"` 路径会跳过快速路径，直接进入 runtime。包装器会检查 `ctx.direction`，并在 backward 时退出。之后如果 bench 结果有需要，再添加 backward codegen。
- **不支持 async。** 如果在 codegen 遍历期间遇到 async refinement、transform 或 check，编译器会立即抛出异常。生成代码中完全没有处理 promise 的机制。`safeParseAsync` 会跳过快速路径。
- **jitless。** 全局模式遵守 `config().jitless`：shim 会恢复 runtime parser，而不是进行编译，因此在 CSP／no-eval 环境中，`import "zod/compile"` 不会产生作用。显式调用 `z.compile(schema)` 仍然表示显式选择使用 `new Function`；在 CSP 下，原始的 `EvalError` 会被转换为 `ZodCompileUnsupportedError`，默认入口会像处理其他拒绝一样吸收它。
- **不支持递归 schema。** 子树包含循环的 schema 会在 codegen 时被拒绝，并通过 runtime 进行解析。由于 memoizer 会在子节点运行前注册每个进行中的输出，并以本次调用中所有 schema 共享的 parse context 为键，因此包含引用循环的输入仍然会终止；而生成的快速路径接收输入并返回值，没有可用于建立键的 context，因此会沿着循环继续执行直到栈耗尽。当编译节点接收到的值是 memoizer back edge 时，它也会交回 runtime，因此位于循环上的 transform 仍会从其自身的 parse 中抛出 `$ZodCyclicError`。正确支持这一点意味着要将 parse context 和 `memo.alloc` 传入生成的容器。

## Output construction

生成的代码始终构建新的对象和数组；从不修改输入或 `payload.value`。这一点由 `packages/bench/compile-passthrough.ts` 和 `packages/bench/compile-output.ts` 证明：在所有测试过的形状中，构建新对象的方式都胜过或持平于原地修改，并且能产生可预测的语义（调用方可以自由修改返回值）。

包装器只会在快速路径返回非 INVALID 结果后写入 `payload.value`。不存在部分修改导致数据损坏的窗口。

## Global mode mechanics

`import "zod/compile"` 会将 `globalConfig.postProcessor` 设置为 compile function。`core.ts` 中的 schema 构造器（`_` 函数）会在 `init()` 遍历继承链且 `_zod.deferred` 完成刷新后，对每次构造调用一次后处理器。

后处理器**不会**立即编译。它会安装一个一次性的 `_zod.run` shim，在首次解析时编译并覆盖自身。这避免了为任意 builder 链中 N–1 个被丢弃的中间 schema 支付编译成本（`z.string().min(3).max(10).regex(...)` 会调用四次构造器；实际只会使用最后一个）。这与现有的对象 JIT（`generateFastpass`）模式一致。

可重入性：当模块局部的 `compiling` 标志被设置时，后处理器会直接返回，因此编译过程中进行的内部 schema 构造（例如通过 `util.clone`）不会递归。

## Code sharing with the runtime

当编译器生成的 check 逻辑也存在于 `util.*` 或 runtime parser 中时，应通过 `addConstant(ctx, fn)` 提升 runtime 函数，并生成调用。这样只有一个事实来源；未来的修复会自动传播；同时消除 fix(v4) 提交不断产生的静默偏移类 bug。

已实现的项目包括：用于 `multipleOf` 的 `util.floatSafeRemainder`、读取默认值的定义自身的 `defaultValue` getter（与运行时一致，只读取一次，并内联原始类型常量默认值）、`parseValidURL`、`isValidBase64`、`isValidBase64URL`、`isValidJWT`、提升后的字符串格式正则，以及提升后的用户 `.refine`、`.transform` 和 `.overwrite` 函数。

只有当操作是 1–3 个字节码的语言原生操作时才内联（`typeof`、`===`、`Array.isArray`、`instanceof`、基本比较、属性访问）。将 `typeof x === "string"` 包装在 util 调用中只会更差。

对于 Apply-mode 工作（如果最终会发生），每个 issue 发出位置都应调用 runtime 中提升的 issue-builder — `util.finalizeIssue`、`util.prefixIssues`、`invalid_type`／`too_small`／`too_big` 等的规范 payload 形状。Issue 构造位于冷分支中；调用开销并不重要，一致性才非常重要。

## Composability

`z.compile(schema)` 返回的克隆对象是普通的 Zod schema。它可以嵌入任何位置 — `z.object({ field: compiled })`、进行交集、管道等。在未编译的父级中，快速路径仍会被调用，但会损失大部分收益：父级会再次支付每字段 payload 分配、路径跟踪和 `_zod.run` dispatch 的开销。要获得整个图的性能，应编译最外层 schema，或启用全局模式。

克隆 schema 的子项与原始 schema 按引用共享。`z.compile(schema)` 是一个 snapshot 操作。修改原始对象（`s.refine(...)` 会返回一个新 schema，等等）不会影响克隆对象，反之亦然。

## Non-goals

- **每个节点生成两种编译代码（arktype 的 `Allows` 和 `Apply` 模式）。** 未采用，参见[失败路径](#the-failure-path)。回退到运行时仍可保证错误一致，也免去了维护另一套错误路径代码生成的成本。
- **返回函数而不是 schema。** 曾考虑过。返回 schema 可以保留链式调用和组合能力，通过现有的 `safeParse → _zod.run` 路径与 Standard Schema 集成，并且能够透明地暴露快速路径，而无需并行的 API surface。
- **原地修改输入 schema。** 曾考虑过。克隆可以避免库代码接收用户 schema 作为输入时产生令人意外的修改风险。
- **公开 `globalConfig.postProcessor`。** 这是内部实现细节。不将其作为公共 config surface 的一部分进行记录。如果将来有多个消费者需要注册钩子，这里应变成 registry，而不是单个 slot。

<a id="the-failure-path"></a>

## 失败路径

过去，编译后解析失败要用运行时重新遍历整个输入。对于集合较多的输入，遍历是主要开销，例如占 ArkType 的 `items` 输入上失败的 `safeParse` 调用耗时约 65%。收集器在有收益的位置替换这一步。

对 ArkType 的无效输入，以 `main` 分支的 e328b699 提交为基准测量（Node 24，至少 8 个交错运行的进程）：

| 输入 | `safeParse().error.issues` | `safeParse().issues` |
| --- | --- | --- |
| items：100 个对象，1 个无效 | 4,753 → 2,373 ns | 3,685 → 1,341 ns |
| product：16 个问题 | 12.6 → 12.3 µs | 11.0 → 10.8 µs |
| moltar：没有数组，也没有收集器 | 1,426 → 1,432 ns | 502 → 499 ns |
| patterns：在 1 万字符的字符串上运行正则 | 61.1 → 61.1 µs | 59.5 → 59.8 µs |

快速路径生成的代码逐字节一致，有效输入的解析耗时无变化。Schema 首次失败时会编译一次收集器：`items` 用时 31 µs，`product` 用时 363 µs。

设计依据如下：

- **独立的收集函数。** 将失败分支放入快速路径会让 `moltar` 的解析器超过 V8 的 460 字节内联上限，有效输入的解析从 12 ns 增至 25 ns。某一进程运行过这些分支后，V8 会保留它们，使有效的 `items` 输入从 563 ns 增至 702 ns。拆成独立函数可以避免两种开销。ArkType 的 `Allows` 和 `Apply` 也分开遍历。
- **需要调用外部逻辑的单元直接交给运行时。** 编译代码不会生成问题，因此失败的单元总会在运行时再次执行。如果收集器再执行回调、正则或校验器，就会出现第三次调用。所以 `patterns` 用例的耗时不变，失败的正则仍只运行两次。
- **仅遍历数组上方的容器。** 通过运行时处理函数合并一个键，比运行时遍历小对象的开销更大，失败叶子节点的运行时开销也相同。`product` 的时间花在 16 个失败叶子和 6 次 URL 检查上。有 100 个对象且只有 1 个失败的数组则可以跳过其余 99 个元素的运行时遍历。
- **问题仍由运行时生成。** 若在编译代码中构建问题，每种检查都会多一条错误路径，预计为使用编译器的项目增加 2.5–4.5 KB gzip 体积。失败的解析在遍历后还要汇总问题并构建错误，代码生成省不掉这些工作。

## Runtime islands

Object、tuple、array、record（value side）、intersection 和 catch codegen 会通过 `compileChild` 路由子项。抛出 `ZodCompileUnsupportedError` 的子项会被回滚，并替换为提升的 runtime 调用（`runtimeRun(schema, value)`），因此单个不支持的叶节点不会中止周围结构的编译。Union 和 discriminated union 则有意**不进行隔离**：first-match／exactly-one 语义要求每个分支的失败都表示“runtime 会拒绝”，而不是“无法编译”。
