---
name: python-docstring-auditor
description: Audit, write, and repair Python docstrings for Sphinx, autodoc, autosummary, napoleon, Google style, NumPy style, pdoc, pydoctor, and MkDocs mkdocstrings. 用于检查、补全和修复 Python docstring；当用户询问 Python 文档注释是否规范、需要生成 API 文档、补全函数/类/模块 docstring、统一 Google 或 NumPy 风格、修复 Sphinx/pdoc/mkdocstrings 文档问题时使用。
---

# Python Docstring 审查器

## 核心工作流

1. 编辑前先检查目标文件、`pyproject.toml`、`setup.cfg`、`conf.py`、`mkdocs.yml` 或现有文档目录，判断项目使用 Sphinx、pdoc、pydoctor、MkDocs/mkdocstrings，还是仅使用源码 docstring。
2. 优先遵循项目现有 docstring 风格。识别 Google 风格、NumPy 风格、reStructuredText/Sphinx 风格或简短一行 docstring。
3. 如果项目没有明显约定，默认使用 Google 风格；如果项目偏科学计算、数据分析、NumPy/SciPy 生态，默认使用 NumPy 风格。
4. 优先处理 public API：模块、类、公开函数、公开方法、重要属性、异常类和用户会直接调用的入口。
5. 不要为显而易见的 private helper 强行写冗长 docstring，除非项目已有这种约定。
6. 做最小且安全的修改。不要改变代码行为、函数签名、类型标注、导入顺序或格式化范围，除非用户明确要求。
7. 能验证时，运行项目已有文档命令、`sphinx-build`、`pdoc`、`mkdocs build`、`pytest --doctest*` 或 lint 工具。无法验证时，说明只做了源码检查。

## 审查内容

对每个 public 或导出的 Python 实体，检查 docstring 是否：

- 使用合法的 Python docstring：模块、类、函数或方法体内的第一条字符串字面量。
- 第一行是简洁摘要，使用祈使句或描述性短句，能独立说明对象用途。
- 摘要后按 PEP 257 风格留空行，再写详细说明。
- 与项目风格一致：Google、NumPy、Sphinx/reST 或 pdoc/MkDocs 兼容 Markdown。
- 覆盖所有参数，并且参数名与函数签名完全一致。
- 覆盖返回值，除非返回 `None` 或项目约定省略明显返回。
- 覆盖生成器的 `Yields`，异步生成器也要说明 yield 的值。
- 覆盖可能抛出的公开异常，尤其是调用者需要处理的 `Raises`。
- 覆盖类型变量、泛型、回调、上下文管理器、装饰器、副作用、I/O、网络请求和状态修改。
- 不重复类型标注中已经清楚表达的信息，而是补充语义、单位、范围、约束和行为。
- 不包含过期参数名、复制粘贴错误、实现细节废话或与代码矛盾的说明。

## Google 风格模板

默认推荐给普通 Python 项目使用：

```python
def fetch_user(user_id: str, include_disabled: bool = False) -> User:
    """Fetch a user by identifier.

    Args:
        user_id: Stable user identifier.
        include_disabled: Whether disabled users may be returned.

    Returns:
        Matching user record.

    Raises:
        UserNotFoundError: If no user exists for ``user_id``.
    """
```

异步函数同样使用普通 docstring，但说明 await 后的行为：

```python
async def refresh_token(client: AuthClient) -> str:
    """Refresh the access token for a client.

    Args:
        client: Auth client used to request the new token.

    Returns:
        Newly issued access token.
    """
```

生成器使用 `Yields`：

```python
def iter_rows(path: Path) -> Iterator[Row]:
    """Yield parsed rows from a CSV file.

    Args:
        path: CSV file to read.

    Yields:
        Parsed rows in file order.
    """
```

## NumPy 风格模板

科学计算、数据分析、数组 API 或 NumPy/SciPy 风格项目优先使用：

```python
def normalize(values: np.ndarray, axis: int = -1) -> np.ndarray:
    """Normalize values along an axis.

    Parameters
    ----------
    values : numpy.ndarray
        Input array.
    axis : int, default=-1
        Axis along which to normalize.

    Returns
    -------
    numpy.ndarray
        Normalized array with the same shape as ``values``.

    Raises
    ------
    ValueError
        If the norm is zero along ``axis``.
    """
```

## Sphinx/reST 风格模板

当项目已有 reStructuredText 风格或直接使用 Sphinx field lists 时，保持这种格式：

```python
def open_session(url: str, timeout: float) -> Session:
    """Open a remote session.

    :param url: Endpoint URL.
    :param timeout: Connection timeout in seconds.
    :returns: Open session handle.
    :raises TimeoutError: If the server does not respond before ``timeout``.
    """
```

## 质量规则

- 优先说明调用者需要知道的契约，而不是复述函数名和类型。
- 对数值说明单位：seconds、milliseconds、bytes、rows、tokens、samples、pixels 等。
- 对路径、文件对象、socket、数据库连接、锁、线程、进程、GPU 资源和外部服务说明生命周期和副作用。
- 对可选参数说明 `None` 的含义。
- 对布尔参数说明 `True` 和 `False` 的行为差异。
- 对 mutable 参数或返回值说明是否会被修改、共享或复制。
- 对缓存、随机性、时区、排序、分页、重试和幂等性说明调用者可依赖的行为。
- 对类型标注已经表达的内容保持简洁，不要写 “x is an int” 这类低价值说明。
- 不要编造异常、边界条件或副作用。如果代码无法揭示契约，把它标为待确认问题。

## 常见修复

- 参数重命名后，同步更新 `Args`、`Parameters`、`:param` 中的名称。
- 删除已经不存在的参数文档。
- 为新增参数补充语义、默认值含义和边界条件。
- 将注释中的类型与函数签名类型标注统一；如果二者冲突，优先保留代码并把冲突列为问题。
- 将过长的一行 docstring 拆成摘要和详细段落。
- 将实现细节改为稳定 API 契约。
- 如果项目使用 Sphinx Napoleon，Google 和 NumPy 风格都可以，但同一文件内应尽量保持一致。
- 如果项目使用 doctest，确保示例可执行、导入完整，并且输出稳定。

## 审查输出

只审查不编辑时，按优先级报告：

- public API 缺失 docstring。
- 参数、返回值、异常或生成器输出文档不完整。
- docstring 与签名或实现矛盾。
- 风格混用导致 Sphinx/pdoc/mkdocstrings 输出不稳定。
- 缺少单位、生命周期、副作用或边界条件等调用者关键信息。

可用时包含文件和行号引用。建议要具体到可以直接应用。

## 编辑输出

编辑时，直接在原处添加或修复 docstring。编辑后总结：

- 修改了哪些文件。
- 使用了哪种 docstring 风格。
- 为哪些模块、类、函数或方法补充了文档。
- 运行了哪些验证命令及结果。
- 哪些行为或契约需要用户确认。
