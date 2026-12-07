---
name: doxygen-comment-auditor
description: Audit, write, and repair Doxygen-compatible documentation comments for C, C++, Objective-C, CUDA, HIP, and header-style APIs. 用于检查、补全和修复 Doxygen 注释；当用户询问注释是否符合 Doxygen、需要补全 API 注释、审查注释质量、修复 Doxygen warnings，或在不改变运行时行为的前提下统一代码注释风格时使用。
---

# Doxygen 注释审查器

## 核心工作流

1. 编辑前先检查目标文件。识别语言、公开 API 范围、当前注释风格，以及是否存在 `Doxyfile` 或文档构建流程。
2. 保留项目现有约定，除非它们明显有问题。匹配附近已使用的 `/** ... */`、`/*! ... */`、`///`、`//!`、`@tag` 或 `\tag` 风格。
3. 优先处理 public 和 protected API 注释。不要强行给显而易见的 private helper 写冗长注释，除非项目本来就这样做。
4. 同时检查 Doxygen 兼容性和语义有效性。语法有效但内容空洞的注释不算合格。
5. 做最小且安全的修改。除非用户明确要求，否则不要改代码行为、函数签名、注释块外的格式或 API 名称。
6. 能验证时，使用 `doxygen`、已有文档脚本或静态检查进行验证。如果没有 Doxygen，则说明验证仅限源码检查。

## 审查内容

对每个 public 或导出的实体，检查注释是否：

- 使用 Doxygen 可识别的起始标记：`/**`、`/*!`、`///` 或 `//!`。
- 附着在正确声明上，中间没有无关代码或预处理分支隔开。
- 有简洁的首句或 `@brief`，说明实体做什么，而不是重复显而易见的语法。
- 使用与函数签名完全一致的参数名记录每个函数参数。
- 使用 `@tparam` 记录模板参数。
- 使用 `@return` 记录返回值，除非函数返回 `void`、返回 fluent `*this`，或含义确实非常明显且项目约定省略。
- 在相关时记录输出参数、所有权转移、生命周期、可空性、单位、有效范围、线程安全约束和错误行为。
- 当不同状态码或枚举返回值用 `@retval` 比普通 `@return` 更清楚时，使用 `@retval`。
- 仅在契约重要时使用 `@pre`、`@post`、`@invariant`、`@warning`、`@note`、`@throws` 或 `@exception`。
- 避免过期名称、复制来的描述、实现细节废话，以及只是重复声明的注释。

## 推荐注释模式

较大的 public API 使用块注释：

```cpp
/**
 * @brief Compute the scaled dot product of two vectors.
 *
 * @param lhs Pointer to the first input vector. Must not be null.
 * @param rhs Pointer to the second input vector. Must not be null.
 * @param count Number of elements to read from each vector.
 * @return The accumulated dot product.
 */
float dot_product(const float* lhs, const float* rhs, std::size_t count);
```

模板使用 `@tparam`：

```cpp
/**
 * @brief Clamp a value to an inclusive range.
 *
 * @tparam T Ordered value type.
 * @param value Value to clamp.
 * @param low Inclusive lower bound.
 * @param high Inclusive upper bound.
 * @return `value` limited to the range [`low`, `high`].
 */
template <typename T>
T clamp(T value, T low, T high);
```

仅对含义不明显的短成员使用行尾注释：

```cpp
std::uint32_t width;  ///< Image width in pixels.
std::uint32_t height; ///< Image height in pixels.
```

## 质量规则

- 优先描述契约和领域含义，而不是重复类型。
- 使用主动、具体的措辞，例如用 “Returns the number of active sessions”，不要写泛泛的 “Gets sessions”。
- 数值必须说明单位：bytes、samples、milliseconds、elements、pixels、lanes 等。
- 对指针、引用、span、view、buffer、handle 和返回对象，说明所有权和生命周期。
- 当调用者需要知道时，说明有效范围和哨兵值。
- 对共享状态、回调、handle、全局配置和缓存，说明线程安全和可重入性。
- 注释应尽量不随实现细节变化。除非算法行为本身属于 API 契约，否则不要描述循环、分支或具体算法步骤。
- 不要编造行为。如果代码无法揭示契约，把它标为待确认问题，而不是猜测。

## 常见 Doxygen 修复

- 如果 Doxygen 警告某个参数未文档化，添加 `@param exact_name ...`，或移除已经不存在的旧参数标签。
- 如果函数参数被重命名，更新所有对应的 `@param` 项。
- 如果多个重载共享文档，只有在项目已有这种风格，或该重载确实能从主重载自然理解时，才使用 `@overload`。
- 如果宏需要文档，只有对 public API 宏使用 `@def`、`@param` 和清晰的展开契约。
- 如果项目使用分组，保留 `@defgroup`、`@ingroup`、`@addtogroup` 以及 `@{` / `@}` 结构。不要随意重组分组。
- 如果注释包含 Markdown，在依赖 Markdown 格式前，确认项目的 `MARKDOWN_SUPPORT` 设置兼容。

## 审查输出

只审查不编辑时，按优先级报告问题：

- 缺失 public API 文档。
- 会导致 Doxygen 警告的语法问题或标签不匹配。
- 过期或误导性注释。
- 影响调用者理解的契约细节缺失。
- 风格一致性问题。

可用时包含文件和行号引用。建议要具体到可以直接应用。

## 编辑输出

编辑时，直接在原处添加或修复注释。编辑后总结：

- 修改了哪些文件。
- 为哪些类型的实体补充了文档。
- 运行了哪些验证，包括可用的 Doxygen 警告。
- 哪些契约需要用户确认。
