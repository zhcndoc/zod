# Security Policy

## 哪些问题属于安全漏洞

Zod 将 schema 视为受信任的代码，将输入视为不受信任的数据。若仅通过不受信任的输入即可导致以下情况，属于漏洞报告范围：

- 通过按文档规则本应拒绝该输入的 schema
- 执行任意代码、污染 `Object.prototype` 或替换输出对象的原型
- 导致格式正则等内置检查处理字符串的耗时达到二次复杂度或更高

下列情况不在安全报告范围内。请通过公开 issue 报告这些问题：

- **未限制输入大小。** 工作量、堆栈深度和错误数量随输入大小和嵌套深度而增长。请在解析前限制载荷，并将 `.max()` 放在数组、Set 和 Map 的其他检查之前。
- **非 JSON 对象图。** 循环引用、共享引用、getter、代理对象和自定义原型来自应用代码或非 JSON 反序列化器。
- **来自不受信任来源的 schema 和代码。** Zod 会将传给 `z.fromJSONSchema()` 的 JSON Schema、`.regex()` 的模式和所有回调视为受信任的代码。
- **访问进程。** Zod 不防御已可执行任意代码的场景，也不能保护已被修改的全局对象，例如 `Object.prototype`。

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately through GitHub Security Advisories:

https://github.com/colinhacks/zod/security/advisories/new

如无法使用 GitHub，请发邮件至 security@zod.dev。

Do not open a public issue for a suspected vulnerability. Include enough detail to reproduce the issue, the affected version or commit, and any known mitigations.

Security fixes are published in the latest release line. Older major versions may receive fixes at maintainer discretion.
