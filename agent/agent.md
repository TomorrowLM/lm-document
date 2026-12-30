前端转 Agent 开发学习计划（综合版）

> 适用人群：有 1 年以上前端开发经验，希望转型 AI Agent 开发工程师的同学。
> 核心差异化：**从第一天就用可视化 UI 承载 Agent 完整链路**，让 Agent 行为透明、可调试、可演示。

# 目标

| 周次      | 目标                             | 核心内容                                                                       | 推荐资源                                                        |
| :------ | :----------------------------- | :------------------------------------------------------------------------- | :---------------------------------------------------------- |
| 第 1 周   | 建立正确认知                         | Agent 三要素（思考 + 工具 + 记忆）；CoT/ReAct 基础推理范式；Token、流式输出、结构化 Prompt 规范          | Andrew Ng《AI Agent》公开课 / 李宏毅《Agent 发展脉络》                    |
| 第 2 周   | 跑通带可视化 UI 的最简 Agent（前端特色 Demo） | LangChain JS / Vercel AI SDK Hello World；Next.js 流式对话；前端渲染 Agent 思考、工具调用状态 | Vercel AI SDK 官方文档、LangChain JS 中文教程 + B 站 "肖立新"AI Agent 系列 |
| 第 3-4 周 | 掌握双栈主流 Agent 框架（Python+JS）     | Python：LangGraph、CrewAI；JS：LangChain JS、Vercel AI SDK；记忆、工具、基础 RAG 集成      | LangGraph 官方文档、CrewAI 中文文档                                  |
| 第 5-6 周 | 做出能用的 Agent                    | 自动周报/竞品搜集/简历助手                                                             | 选 1-2 个真实需求改造                                               |
| 第 7 周+  | 进阶自由探索：复杂推理 + 多智能体 + 工程部署      | Plan-and-Execute 任务规划、多智能体协作；AutoGen、MetaGPT；Docker 打包、云端部署、密钥安全、日志监控      | AutoGen、MetaGPT 等                                           |





# python

本节 Python 示例以 CPython 3.11 为基准；涉及 API 的版本限制或行为差异时会单独说明。

## 内置函数与常用 API

### print

`flush=True` 用于**立即刷新标准输出缓冲区**，让 `print(text)` 的内容及时显示到终端。

在异步流式输出中，如果不设置 `flush=True`，多个分片可能会先积存在缓冲区，直到缓冲区满或程序结束才显示；设置后每次收到模型输出就立即打印。

## 编码与文本处理

### 一、常见字符编码标准

#### 1.1 ASCII

- 全称：美国信息交换标准代码，最早的字符编码标准
- **只包含 128 个字符（0-127）**——英文字母、数字、标点符号和控制字符
- **不支持中文**，也不支持任何非英语文字；这就是 Python 2 隐式按 ASCII 转换时一碰中文就崩的原因
- 每个字符占 1 个字节，UTF-8 完全兼容 ASCII

#### 1.2 Unicode

- **全球所有字符的"统一编号系统"**，给每个字符一个唯一编号（称为**码点**，如 `U+4E2D` = 中）
- 只管"谁是谁"，不管"怎么存"——它只规定每个字符对应哪个编号，不规定编号在硬盘上如何打包成字节
- 磁盘上永远只有字节，Unicode 编号是抽象概念，不是物理存在——你摸到的永远是信纸（字节）

> 类比一：Unicode 就像给全世界每个人一个唯一的身份证号，UTF-8 是把这些号码塞进信封、打包寄出的物流方案。
>
> 类比二：就像国际机场的货币兑换台——无论从哪个国家来，先进来换成同一种内部货币，走时再换成目的地需要的货币。

#### 1.3 UTF-8

- 把 Unicode 编号"打包"成字节的**编码方案**，也是目前互联网的事实标准
- 变长编码：英文 1 字节、中文 3 字节、emoji 4 字节
- 完全兼容 ASCII——纯英文文本在 UTF-8 和 ASCII 下字节完全一样
- 无字节序问题

#### 1.4 其他常见编码速查

| 编码         | 字节数   | 说明                                                       |
| ------------ | -------- | ---------------------------------------------------------- |
| UTF-8        | 1~4 字节 | 变长，兼容 ASCII，推荐首选                                 |
| UTF-16       | 2/4 字节 | Windows 内核 / JVM 内部使用，有 LE/BE 字节序               |
| GBK / GB2312 | 1~2 字节 | 中文编码，Windows 中文版默认代码页 936                     |
| Latin-1      | 1 字节   | 仅西欧字符；解码不抛异常（0x00-0xFF 全覆盖），常用于吞乱码 |

### 二、文本与编码基础

#### 2.1 文本、字节与字节串（bytes）

用“你好”理解三者的关系：若文件以 UTF-8 保存，它对应 6 个字节；按 UTF-8 解码后得到 2 个 Unicode 码点。

| 概念 | 含义 | 示例 |
| --- | --- | --- |
| 文本 | Unicode 字符序列，表示文字内容 | `U+4F60`、`U+597D` |
| 字节（byte） | 取值为 0–255 的二进制单位 | `0xe4` |
| 字节串 | 多个字节组成的序列 | UTF-8 下的“你”：`b'\xe4\xbd\xa0'` |

#### 2.2 编码与解码

编码规定文本与字节之间如何转换。同一字符使用不同编码，会得到不同的字节：

| 文本 | 编码 | 得到的字节 |
| --- | --- | --- |
| `"中"` | UTF-8 | `b'\xe4\xb8\xad'`（3 字节） |
| `"中"` | GBK | `b'\xd6\xd0'`（2 字节） |
| `"A"` | ASCII | `b'A'`（1 字节） |

- `encode`：文本 → 字节，写入文件或发送网络前使用。
- `decode`：字节 → 文本，读取文件或接收网络数据后使用。

```python
text = "中"
data = text.encode("utf-8")
decoded = data.decode("utf-8")
```

**记住：** 解码时要使用字节实际采用的编码；编码或解码规则不匹配可能导致乱码或异常。

### 三、Python 2 与 Python 3 的文本特性总览

#### 源码默认编码

- Python 2.5 及之后版本默认按 ASCII 读取源码；文件含中文等非 ASCII 字符时，应在前两行之一声明编码，例如 `# -*- coding: utf-8 -*-`。
- Python 3 默认按 UTF-8 读取源码。
- 编码声明告诉解释器如何读取当前 `.py` 源码，不会设置程序读写文件、终端或网络数据时使用的编码。

#### 源码编码声明：`coding: utf-8` 的作用

最实际的作用是：让包含中文的 Python 2 源文件能够运行。否则程序在解析源码时就报错，后面的 decode() 根本没有机会执行。

例如，将下面的代码保存为 UTF-8、无 BOM 的文件，在 Python 2.7 中运行：

print len("你好".decode("utf-8"))

没有编码声明时，解释器按 ASCII 读取源码，遇到中文会报 SyntaxError。(docs.python.org)

加上声明后才能运行：
```python
# -*- coding: utf-8 -*-
print len("你好".decode("utf-8"))  # 2
print len(u"你好")    
```

**所以：**编码声明负责让源码能被正确解析；.decode() 负责转换已有的字节串。如果源码全部是 ASCII，通常就不需要这行声明。

#### 内存类型和转换

**磁盘读取到内存（文本模式）：**

- Python 2 内置 `open()`：读到字节串 `str`，不会自动解码；需要时按文件编码手动 `decode()` 为 `unicode`。
- Python 3 `open()`：按指定或默认编码自动解码，读到 Unicode 文本 `str`。

`rb` 是二进制模式，读取字节时不自动解码。

| 特性 | Python 2 | Python 3 |
| --- | --- | --- |
工具是应用提供给模型使用的能力，例如查询天气、搜索信息或计算数据。一个工具通常包含名称、用途说明、参数结构和执行逻辑。
| 文本类型 | `unicode` | `str`（Unicode 文本） |
工具调用中，模型负责判断是否需要工具，并生成结构化的调用请求；应用程序负责校验请求、执行函数或访问外部服务，再把结果交回模型。模型本身不会直接运行 Python 函数。
| 转换结果 | `str.decode(encoding)` → `unicode`；`unicode.encode(encoding)` → `str` | `bytes.decode(encoding)` → `str`；`str.encode(encoding)` → `bytes` |

Python 2 和 Python 3 的内存中都可以同时存在字节串和 Unicode 文本。下面以 UTF-8 编码的“你好”为例，用 `len()` 比较两者：
    A[用户问题] --> B[模型读取工具定义]
    B --> C{模型是否请求工具?}
    C -- 否 --> D[返回模型回答]
    C -- 是 --> E[生成 tool_calls 请求]
    E --> F[应用校验并执行工具]
    F --> G[ToolMessage 携带工具结果]
    G --> B
print len(text)   # 2：本例中的 Unicode 码点数
```
### 定义自定义工具
```python
value = "你好"  # Python 3：普通 str 是 Unicode 文本
data = value.encode("utf-8")  # 显式编码为 bytes

print(len(value))  # 2：Unicode 码点数
- 参数类型注解用于生成参数结构；函数返回值作为工具执行结果。
```

#### 文件、键盘与终端 I/O

@tool
| --- | --- | --- |
| 读文本文件 | `open("f.txt", "rb").read().decode("utf-8")` | `open("f.txt", encoding="utf-8").read()` |
| 写文本文件 | `open("f.txt", "wb").write(u"你好".encode("utf-8"))` | `open("f.txt", "w", encoding="utf-8").write("你好")` |
| 键盘输入 | `raw_input()` 返回字节串，按输入编码解码后再处理 | `input()` 返回 `str`；输入流负责将输入转换为文本 |
| 输出文本 | `print str` 输出字节；`print unicode` 需要转换为输出流可表示的编码 | `print()` 将文本写入输出流，由输出流处理编码 |
这个函数返回固定的示例数据；实际工具可以在函数中调用天气服务。应用也可以通过 `get_weather.invoke({"city": "北京"})` 直接执行工具。
Python 3 源码默认 UTF-8，不代表文件、终端和网络的所有数据都自动使用 UTF-8。Python 3.15 起 UTF-8 mode 默认启用；为兼容不同版本和环境，读写文本文件仍建议显式设置 `encoding="utf-8"`。
### 将工具提供给模型
**速记：** Python 2 的主要风险是把字节串当文本操作，以及混用时发生 ASCII 隐式转换；Python 3 分开了文本和字节类型，但 I/O 边界仍要使用正确编码。
`model.bind_tools([...])` 将工具的名称、说明和参数结构提供给聊天模型，返回可调用的模型对象。模型服务还必须支持工具调用。
参考：[Python 2.7 Unicode 指南](https://docs.python.org/zh-cn/2.7/howto/unicode.html)、[Python 2.7 `io` 模块](https://docs.python.org/2.7/library/io.html)、[PEP 263：源码编码声明](https://peps.python.org/pep-0263/)、[PEP 3120：Python 3 源码默认 UTF-8](https://peps.python.org/pep-3120/)、[Python `open()` 文档](https://docs.python.org/3/library/functions.html#open)、[PEP 686：默认 UTF-8 mode](https://peps.python.org/pep-0686/)、[PowerShell 字符编码说明](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_character_encoding)、[Microsoft `chcp` 命令说明](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chcp)。

from langchain_core.messages import HumanMessage

#### 3. 数据流转：磁盘 → 内存 → 终端
model_with_tools = model.bind_tools([get_weather])  # 只提供工具定义，不执行工具。
文本在机器与人之间流动，可以拆成**两条单向链路**。Python 2/3 在各个边界如何处理数据，见前面的特性总览。

print(response.tool_calls)
```
**链路一：显示（读文件 → 给人看）**
`response.tool_calls` 是模型提出的调用请求，包含工具名、参数和调用 ID；它不是工具执行结果。应用需要根据请求选择并执行对应工具。

### 执行工具并回传结果

应用执行工具后，用 `ToolMessage` 将结果与原调用 ID 对应起来，再交回模型生成面向用户的回答：

```python
from langchain_core.messages import ToolMessage


```mermaid
flowchart LR
        result = get_weather.invoke(call["args"])
    M["内存<br/>程序 decode / encode"]
    S["屏幕<br/>（人看到的字符）"]

    F -->|"① 读取字节并按文件编码解码"| M
```

1. 读取文本时，程序或文本 I/O 接口按文件编码把字节转换为文本。
2. 输出时，输出流按其编码规则转换数据；屏幕显示还受终端或宿主环境影响。

**链路二：录入（人输入 → 存文件）**
- `tool_call_id` 用于将工具结果对应到模型提出的那次调用。
- 上例演示一轮手动调用；Agent 可以负责调度多轮模型与工具调用，参见后文 `create_agent`。
- 不同模型和服务商对工具调用的支持可能不同；使用 OpenAI 兼容接口时，也要确认其工具调用格式与 LangChain 集成兼容。
    M2["内存<br/>程序 decode / encode"]
### 第三方工具

第三方工具集成会将外部服务封装成 LangChain 工具，应用仍需配置服务凭据，并由 Agent 或应用代码调度执行。
    M2 -->|"② 按目标编码转换为字节并写入"| F2
#### 搜索工具：Tavily

Tavily 搜索工具接收查询词并返回网页搜索结果，可供 Agent 补充外部信息。新项目可使用 `langchain-tavily` 提供的 `TavilySearch`：

1. 输入经终端或标准输入流进入程序；需要文本时，按输入流实际使用的编码解码。
from langchain.agents import create_agent
from langchain_tavily import TavilySearch

search_tool = TavilySearch(max_results=1)

- **磁盘**：只存字节，不记录编码（除非 BOM），读之前必须知道编码。
- **程序**：在内存中负责编解码；Python 2/3 的文本与字节类型和转换行为不同，见前面的特性总览。
- **终端**：接收输出字节并显示；显示行为取决于输出流、控制台或宿主环境的编码设置。

> 终端负责显示，不会把屏幕上的结果自动交还给程序；程序若要按字符处理输入，应先确保数据已解码为文本。

#### 4. 乱码的本质与解决

##### 4.1 什么是乱码

> **乱码 = 链路上"写入时用的编码"和"读取时用的编码"不一致。**

- 字节本身不带编码信息：同一串字节，用什么编码去读，就得到什么字符。
- 读时编码与写时编码对不上，就会解出错误字符（乱码），或直接报错。

```mermaid
flowchart LR
    A["写入端：文本 --UTF-8 encode--> 字节"] --> B["读取端：字节 --GBK decode--> ?"]
    B --> C["得到错误字符：乱码"]
```

两种常见的不一致，对比如下：

| 对比项 | ① 解码层乱码 | ② 显示层乱码 |
| --- | --- | --- |
| **成因** | 文件保存编码 ≠ 读取时声明/使用的编码 | 程序输出编码 ≠ 终端代码页 |
| **出错环节** | 字节 → 文本（decode） | 文本 → 字节 → 屏幕（encode + 终端解码） |
| **出错位置** | 数据进入内存时 | 数据输出到终端时 |
| **文本本身** | ❌ 已经是错的 | ✅ 本身正确 |
| **表现** | 报错（`UnicodeDecodeError`）或**静默解出错误字符** | 屏幕显示乱码，但程序内部数据正确 |
| **严重程度** | 高：后续处理全错 | 低：仅显示问题 |
| **解决办法** | 保证"保存编码 = 读取声明编码"，换终端没用 | 保证"输出编码 = 终端代码页"，如 `chcp 65001` 切换终端编码 |
| **记法** | **读错了**，数据从源头就错 | **显示错了**，数据对但没翻译对 |

##### 4.2 Python 2 为什么容易乱码

Python 2 并非不支持中文。结合前面的特性总览，常见问题主要是把字节串当文本操作，以及混用 `str` 和 `unicode` 时触发隐式 ASCII 解码。

**问题一：把 `str` 当文本处理。** `len()`、索引和切片针对的是字节，不一定是字符：

```python
# -*- coding: utf-8 -*-
s = "中学"                    # Python 2 的 str：UTF-8 字节
text = s.decode("utf-8")     # unicode 文本
literal = u"中学"             # unicode 字面量
print len(s)                  # 6：按字节计数
print len(text)               # 2：按 Unicode 码点计数
print len(literal)            # 2
```

**问题二：混用 `str` 和 `unicode`。** 拼接时，Python 2 会尝试用默认 ASCII 解码 `str`；如果其中有中文的 UTF-8 字节，就会触发 `UnicodeDecodeError`。

```python
# -*- coding: utf-8 -*-
"你好" + u"世界"  # 默认 ASCII 无法解码中文字节，会触发 UnicodeDecodeError
```

**正确做法：先按字节的实际编码解码，再拼接 Unicode 文本。**

```python
# -*- coding: utf-8 -*-
byte_text = "你好"  # Python 2 的 str，内容是 UTF-8 字节
text = byte_text.decode("utf-8")  # Python 2 中将 str 字节串解码为 unicode
result = text + u"世界"

print type(result)  # <type 'unicode'>
print len(result)   # 4
```

`decode()` 中的编码必须与字节的实际编码一致；若 `byte_text` 是 GBK 字节，应改用 `decode("gbk")`。

##### 4.3 排查与解决

**1）排查口诀：逐段核对编码**

顺着本节的两条链路，在每一次"字节 ↔ 文本"转换处只问一个问题——写和读用的编码一致吗？

- 磁盘 → 内存（链路一 ①）：文件保存编码 = 读取声明的编码？不等 → 读出来就是乱码。
- 内存 → 终端（链路一 ②）：程序输出编码 = 终端代码页？不等 → 文本没错，显示乱码。

**2）预防原则：边界处编解码，内存里用 Unicode 文本处理**

> **读取字节后按来源编码解码；文本处理使用 `unicode`；写出前按目标编码编码。**

**3）解决 cmd 乱码的三种办法**

核心是让程序输出与终端能够正确解读这些字节：

1. **特定场景下使用 GBK 源文件**：源码文件需实际保存为 GBK，并声明 `# -*- coding: gbk -*-`；仅适用于终端按 GBK 解读输出的场景。
2. **切换 cmd 到 UTF-8**：执行 `chcp 65001`，临时把当前终端会话切到 UTF-8。
3. **输出 Unicode 文本**：`print u"中文"` 会尝试按输出流编码转换；仍需确认终端能表示该编码。

注意：

- cmd 不是只支持 GBK，`chcp 65001` 可临时切到 UTF-8。
- `print unicode` 正常显示的前提：终端编码能表示目标字符；否则报 `UnicodeEncodeError`。

#### 5. 二进制旁路：不经过"内存文本"

`rb` / `wb` 只搬运字节，不做编解码，用于图片、音频等；对二进制数据做 decode 会报错或损坏数据。

---

### 五、Agent 场景下的字符编码

#### 5.1 Agent 链路中的编码陷阱

```
用户输入 → 前端 → API → LLM → 工具调用（Shell/Python/文件读写）→ 返回 → 前端渲染
```

每个环节都可能发生编码丢失或转换错误。

| 环节                 | 典型问题                                  | 根因                                              |
| -------------------- | ----------------------------------------- | ------------------------------------------------- |
| Windows Shell 工具调用 | 中文输出显示异常或解码失败 | Shell/控制台输出字节与 Agent 假定的编码不一致；版本、代码页和重定向方式都会影响结果 |
| Linux/macOS Shell    | `LANG=C` 时中文变 `???`                   | locale 未设为 UTF-8                               |
| LLM 输出             | BPE tokenizer 边界切分导致 emoji/CJK 截断 | BPE 按字节切分，多字节字符可能被拆散              |
| 工具链传递           | 文件名含中文，传给 Shell 时被转义         | 参数未做 encoding 保护                            |
| 上下文污染           | 一次乱码进入 session 记忆，后续持续出错   | 乱码字节被当作合法文本存储                        |

#### 5.2 Windows Agent 乱码修复

Windows 下的 Shell 工具输出没有一个适用于所有版本和调用方式的固定编码：PowerShell 版本、活动控制台代码页以及输出是否被重定向，都可能影响数据表示。

如果 Agent 按 UTF-8 解码，而工具实际输出的字节采用其他编码，就可能出现乱码或解码错误。

| 修复方法        | 命令                                                         | 作用范围     |
| --------------- | ------------------------------------------------------------ | ------------ |
| 切换代码页      | `chcp 65001`                                                 | 当前终端会话 |
| 永久修改        | 注册表 `HKCU\Console\CodePage` = 65001                       | 新打开的终端 |
| Python 环境变量 | `PYTHONIOENCODING=utf-8` + `PYTHONUTF8=1`                    | Python 进程  |
| PowerShell 配置 | `$OutputEncoding = [Console]::OutputEncoding = [Text.Encoding]::UTF8` | 当前 PS 会话 |

#### 5.3 Agent System Prompt 语言锁定

| 层级          | 方法                   | 效果                          |
| ------------- | ---------------------- | ----------------------------- |
| System Prompt | 声明语言偏好           | 最高优先级                    |
| 工具返回      | 指定英文结果翻译成中文 | 防止工具输出带偏 LLM          |
| 文件编码      | 所有读写默认 UTF-8     | 避免 Agent 读写文件时编码错误 |

### 六、总结（新手速记清单）

1. Unicode 表示字符；UTF-8、GBK 等编码把文本转换为字节。
2. 文本 = 意义，bytes = 载体，编码 = 翻译规则。
3. 磁盘保存字节；程序在 I/O 边界负责编解码；终端显示受输出流和宿主环境影响。
4. encode：文本 → bytes；decode：bytes → 文本；用什么编码 encode，就用什么编码 decode。
5. 乱码 = 某一环"写编码" ≠ "读编码"，顺着"磁盘 → 内存 → 终端"逐段核对。
6. 文本处理使用 Unicode 文本；二进制数据（图片等）按 `bytes` 处理，不做文本编解码。
7. Python 2/3 的类型、源码编码和 I/O 差异，见“Python 2 与 Python 3 的文本特性总览”。

## 数据类型

### 字符串

#### 一、Python 字符串的六种类型

Python 通过不同前缀和引号区分六种字符串字面量。

##### 1. 普通字符串

使用单引号或双引号括起，最基础的类型。

```python
print("Hello")
print('World')
```

- 单引号和双引号完全等价，可互相嵌套避免转义：`"It's ok"` 或 `'He said "Hi"'`
- 反斜杠 `\` 转义：`\n`（换行）、`\t`（制表符）、`\\`（反斜杠本身）

##### 2. 原始字符串（`r` 前缀）

前缀 `r` / `R`，不将反斜杠视为转义字符。

```python
print(r"C:\new\text.txt")   # C:\new\text.txt
print("C:\\new\\text.txt")  # 普通字符串需双写反斜杠
```

- 用于**文件路径**和**正则表达式**等需要保留反斜杠的场景
- 注意：不能以单个反斜杠结尾（`r"abc\"` 报错）

```python
import re
pattern = r"\d+\.\d+"   # 比 "\\d+\\.\\d+" 清晰得多
```

##### 3. 三引号多行字符串

三个单引号 `'''` 或三个双引号 `"""`，支持换行和任意引号。

```python
s = '''一二三
四五六'''
print(s)
# 一二三
# 四五六
```

**用途：** 多行文本、文档字符串（docstring）

```python
def greet(name):
    """向指定的人打招呼。"""
    return f"Hello, {name}"
```

##### 4. Unicode 字符串（`u` 前缀）

前缀 `u` 表示 Unicode 字符串。

```python
s = u"你好"
```

- Python 3 中所有字符串**默认就是 Unicode**，`u` 前缀可省略（兼容 Python 2 保留）

##### 5. 格式化字符串（`f` 前缀，f-string）

前缀 `f` / `F`，花括号 `{}` 中直接嵌入变量或表达式。详见下文"格式化方式"。

```python
name = "Tom"
print(f"Hello, {name}")   # Hello, Tom
```

---

#### 二、字符串的不可变性

Python 字符串是**不可变对象**，一旦创建就不能修改。任何"修改"操作都创建新字符串。

```python
s = "hello"
s = s + " world"   # 看似修改，实际创建了新字符串
s[0] = "H"          # TypeError: 'str' object does not support item assignment
```

---

#### 三、常用字符串方法

| 方法 | 作用 | 示例 |
|------|------|------|
| `s.split(sep)` | 分割 | `"a,b,c".split(",")` → `['a','b','c']` |
| `s.join(iter)` | 拼接 | `",".join(['a','b'])` → `"a,b"` |
| `s.strip()` | 去两端空白 | `" hi ".strip()` → `"hi"` |
| `s.replace(old, new)` | 替换 | `"abc".replace("b","x")` → `"axc"` |
| `s.find(sub)` | 查找位置 | `"hello".find("l")` → `2` |
| `s.startswith(p)` | 以...开头 | `"hello".startswith("he")` → `True` |
| `s.endswith(p)` | 以...结尾 | `"hello".endswith("lo")` → `True` |
| `s.upper()` / `s.lower()` | 大小写 | `"Hi".lower()` → `"hi"` |
| `s.isdigit()` | 是否全数字 | `"123".isdigit()` → `True` |
| `len(s)` | 长度 | `len("abc")` → `3` |

---

#### 四、格式化方式

##### % 格式化（旧式，C 风格）

**语法：** `"格式化字符串" % (值1, 值2, ...)`

| 占位符 | 含义 |
|--------|------|
| `%s` | 字符串（自动调用 `str()`） |
| `%d` | 十进制整数 |
| `%f` | 浮点数 |
| `%x` | 十六进制整数 |
| `%r` | 原始表示（`repr()`） |
| `%%` | 百分号本身 |

```python
name, age, score = "张三", 25, 92.5
print("姓名：%s" % name)                       # 姓名：张三
print("姓名：%s，年龄：%d" % (name, age))       # 姓名：张三，年龄：25
print("分数：%.2f" % score)                     # 分数：92.50

data = {"name": "张三", "age": 25}
print("姓名：%(name)s，年龄：%(age)d" % data)   # 字典方式
```

**缺点：** 类型不匹配易报错、需严格对应位置、可读性差，已不推荐。

##### str.format()（新式）

Python 2.6+，更灵活。

**语法：**

```python
"{} {}".format(值1, 值2)           # 按位置
"{0} {1}".format(值1, 值2)         # 按索引（可重复）
"{key}".format(key=值)             # 按关键字
name, age = "张三", 25
print("姓名：{}，年龄：{}".format(name, age))
print("{0} 今年 {1} 岁，{0} 来自北京".format(name, age))
print("姓名：{name}，年龄：{age}".format(name="张三", age=25))

# 解包字典
data = {"name": "张三", "age": 25}
print("姓名：{name}，年龄：{age}".format(**data))
```

**格式规范（`:` 后面）：**

```python
print("{:.2f}".format(3.14159))          # 3.14（浮点精度）
print("{:>10}".format("hello"))          # '     hello'（右对齐）
print("{:*^10}".format("hello"))         # '**hello***'（填充+居中）
print("{:,}".format(1234567))            # 1,234,567（千位分隔）
print("{:.1%}".format(0.852))            # 85.2%（百分比）
print("{:b}".format(10))                 # 1010（二进制）

from datetime import datetime
print("{:%Y-%m-%d %H:%M:%S}".format(datetime.now()))
```

##### f-string

Python 3.6+，六种类型之一，最简洁高效。

```python
name, age = "张三", 25
print(f"姓名：{name}，年龄：{age}")          # 直接嵌入变量
print(f"明年 {name} {age + 1} 岁")          # 嵌入表达式
print(f"姓名大写：{name.upper()}")           # 调用函数

# 格式规范（同 format()）
pi = 3.14159
print(f"π ≈ {pi:.2f}")                      # π ≈ 3.14
print(f"|{'hello':>10}|")                    # |     hello|
print(f"{1234567:,}")                        # 1,234,567

# 等号调试（Python 3.8+）
x, y = 10, 20
print(f"{x + y = }")                         # x + y = 30

# 多行 f-string
s = f"""姓名：{name}
年龄：{age}"""
```

---

##### 三种格式化方式对比

| 特性 | `%s` | `format()` | `f-string` |
|------|------|-----------|------------|
| Python 版本 | 所有 | 2.6+ | 3.6+ |
| 可读性 | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 性能 | 慢 | 中等 | 最快 |
| 表达式支持 | ❌ | ❌ | ✅ |
| 推荐程度 | 不推荐 | 兼容旧版 | ⭐ 首选 |

**选择建议：**

- **新项目**：优先 `f-string`
- **兼容 Python 3.5-**：用 `format()`
- **运行时动态模板**：用 `format()` 或 `Template`
- **日志模块**：用 `%s`（`logging` 推荐惰性求值）

#### 五、Python、Java 与 JavaScript 字符串对比

| 对比项 | Python | Java | JavaScript |
|--------|--------|------|------------|
| 字符串写法 | 单引号、双引号；三引号可表示多行字符串 | `String` 使用双引号，单引号表示 `char` | 单引号、双引号；反引号模板字符串支持插值和多行 |
| 不可变性 | `str` 不可变，修改会创建新字符串 | `String` 不可变；需要可变字符序列时可用 `StringBuilder` | 字符串不可变；给变量重新赋值不等于修改原字符串 |
| 格式化 | f-string，如 `f"你好，{name}"` | `String.format()` | 模板字符串，如 `` `你好，${name}` `` |
| 多行字符串 | 三引号 | JDK 15+ 支持文本块（text block）；较早版本可用 `\n` 或拼接 | 使用反引号模板字符串 |

`split` 等方法的名称可能相似，但参数和行为不一定相同。例如 Java 的 `String.split()` 参数是正则表达式；跨语言迁移时要留意分隔符和转义规则。

### 字节串（bytes）

`bytes` 是不可变的**字节序列**，每个元素是 0-255 的整数，本质是二进制数据。与 `str` 是平级的内置类型，不是父子关系。

| 类型 | 本质 | 示例 |
|------|------|------|
| `str` | Unicode 文本序列 | `"你好"` |
| `bytes` | 0-255 的字节序列 | `b"hello"` 或 `b'\xe4\xbd\xa0'` |

```python
data = b"hello"
print(type(data))    # <class 'bytes'>
print(data[0])        # 104（ASCII 码值，不是字符）

# 字节串的每个元素是整数
data = b"\xff\xd8\xff"
print(data[0])        # 255
```

**编解码：**

```python
data = b"hello"
decoded = data.decode("utf-8")   # bytes → str
encoded = decoded.encode("utf-8") # str → bytes
```

**注意 f-string 中的 bytes：** `b64encode` 返回 `bytes`，直接拼进 f-string 会带上 `b'...'` 前缀和引号，导致字符串被污染。必须先 `.decode()` 转为 `str`：

```python
import base64
raw = base64.b64encode(b"hello")  # b'aGVsbG8='
# f"data:{raw}"  →  data:b'aGVsbG8='  ❌
f"data:{raw.decode()}"  →  data:aGVsbG8=  ✅
```

常用于**网络传输**、**文件二进制操作**、**序列化**。编码原理详见「标准库与数据交换 → base64」。

### 列表

#### 列表的存储结构

Python 的列表（`list`）本质上是一个**动态数组**，内部维护：

- 一个指向连续内存块的指针数组；
- 已使用长度 `ob_size`；
- 已分配容量 `allocated`。

```c
typedef struct {
    PyObject_VAR_HEAD
    PyObject **ob_item;   // 指向元素指针数组
    Py_ssize_t allocated; // 已分配容量
} PyListObject;
```

特点：

- 元素按顺序连续存储（存储的是指针，不是对象本身）；
- 支持 O(1) 随机访问；
- 扩容时按约 1.125 倍增长，避免频繁 realloc；
- 插入/删除中间元素需要移动后续指针，复杂度 O(n)。

```python
lst = [1, "hello", [2, 3]]
# lst 中存储的是三个指针，分别指向 int、str、list 对象
```

### 字典

#### 字典的存储结构

Python 3.6+ 的字典采用 **紧凑哈希表 + 索引数组** 的结构（结合有序性）：

```c
typedef struct {
    Py_ssize_t me_hash;
    PyObject *me_key;
    PyObject *me_value;
} PyDictKeyEntry;
```

实际结构分为两部分：

- **indices 数组**：存储索引，用于快速定位；
- **entries 数组**：按插入顺序存储键值对。

特点：

- 基于哈希表实现，平均查找复杂度 O(1)；
- 键必须可哈希；
- 通过开放寻址法解决哈希冲突；
- Python 3.7 起保证插入顺序。

```python
d = {"a": 1, "b": 2}
# d 中存储的是 key 和 value 的指针
```

#### 内存视角对比

| 结构 | 存储方式 | 访问方式 | 是否有序 |
|------|----------|----------|----------|
| list | 连续指针数组 | 下标索引 | 是 |
| dict | 哈希表 + entries | 键哈希 | 是（Python 3.7+） |

列表和字典都保存对象引用，而不是对象本身。

### 集合（set）

集合用于保存**不重复的元素**，不保证迭代顺序；元素必须可哈希。普通集合可用 `{元素, ...}` 创建，空集合要用 `set()`，因为单独的 `{}` 表示空字典。

#### 集合推导式

集合推导式按“表达式 + `for`”生成集合，重复结果会自动合并：

```python
values = ["pdf", "api", "pdf"]
unique_values = {value for value in values}
# {'pdf', 'api'}，集合显示顺序不保证
```

PDF Search 中也用集合推导式提取并去重文档来源，再用 `sorted()` 排序：

```python
# 假设 result 是检索问答链的返回值，context 是检索到的 Document 列表。
sources = sorted(
    {
        str(document.metadata.get("source") or "未知来源")
        for document in result["context"]
    }
)
```

- `{表达式 for 变量 in 可迭代对象}`：这是集合推导式；这里按来源字符串去重。
- `{键表达式: 值表达式 for 变量 in 可迭代对象}`：有冒号才是字典推导式。
- `sorted(集合)`：返回新的排序列表；它不会改变集合本身。

## 标准库与数据交换

### json

 `json.dumps()` 将 Python 字典转为 JSON 字符串，`ensure_ascii=False` 用于保留中文，不将中文转换成 `\u4f60\u597d`。这个结果随后交给 SSE 响应组件发送给前端。

### Pydantic

#### Pydantic 的作用与校验流程

Pydantic 用类型注解描述数据结构。继承 `BaseModel` 定义模型后，创建实例时 Pydantic 会解析输入、校验字段类型和约束，并运行自定义校验器。输入有效时得到模型实例；不符合规则时抛出 `ValidationError`。

常见流程是：**定义模型 → 创建实例并校验 → 读取或序列化字段**。它常用于检查 API 请求、配置和模型结构化输出等数据。

#### 定义模型与字段

继承 `BaseModel`，用类型注解声明字段。字段类型说明期望的数据；Pydantic 会尝试把兼容输入转换成对应类型，例如把 ISO 日期字符串转换成 `date`。

```python
from datetime import date
from pydantic import BaseModel


class Article(BaseModel):
    title: str
    published_on: date


article = Article(title="Agent 入门", published_on="2026-06-10")
print(article.title)        # Agent 入门
print(article.published_on) # datetime.date(2026, 6, 10)
```

#### Field：默认值、约束和字段说明

`Field(...)` 为字段添加类型之外的配置，例如取值范围、字符串长度、默认值和说明。简单规则优先写在字段声明中，不需要为每个字段都编写自定义校验器。

```python
from pydantic import BaseModel, Field


class Task(BaseModel):
    score: int = Field(ge=0, le=100, description="0 到 100 的评分")
    status: str = Field(default="draft", description="任务状态")


task = Task(score=85)
print(task.status)  # draft
```

`ge` 和 `le` 分别表示大于等于和小于等于；`description` 会进入 JSON Schema，可供文档或结构化输出功能使用。

#### 自定义校验器

当类型和 `Field` 不能表达业务规则时，可以添加校验器。校验器应返回通过校验、要保存的值；发现无效输入时抛出 `ValueError`，Pydantic 会把它整理成 `ValidationError`。

##### `mode`：校验器的运行时机

`mode` 决定自定义校验代码相对于 Pydantic 内部解析和校验的运行位置。这里的“类型解析”是把输入转换成字段声明的类型，例如把日期字符串解析为 `date` 对象。

| `mode` | `field_validator` 的行为 | `model_validator` 的行为 |
| --- | --- | --- |
| `"before"` | 接收该字段的原始输入，在类型解析前运行。 | 接收整个模型的原始输入，在字段解析前运行；输入不一定是字典。 |
| `"after"` | 接收已经完成类型解析和基础校验的字段值；这是字段校验器的默认模式。 | 所有字段解析和校验后运行，方法接收模型实例 `self`，成功时返回 `self`。 |
| `"plain"` | 自己接管该字段的校验，Pydantic 不再继续按字段类型校验；使用较少。 | 不支持。 |
| `"wrap"` | 接收一个 `handler`，可以调用它继续 Pydantic 校验，也可以在前后处理或提前返回。 | 通过 `handler` 包裹整个模型校验过程，可控制是否继续及如何处理结果。 |

常见情况优先用 `"after"`：它收到的值已按类型解析，适合做有类型提示的检查；要先清理原始输入时用 `"before"`。`"plain"` 和 `"wrap"` 能控制校验流程，通常留给需要特殊处理的情况。

##### `field_validator`：校验单个字段

`@field_validator("name")` 用于清理或校验指定字段。下面省略 `mode`，使用默认的 `"after"`：校验函数收到的是已经解析为字符串的值。

```python
from pydantic import BaseModel, field_validator


class User(BaseModel):
    name: str

    @field_validator("name")
    @classmethod
    def name_must_not_be_blank(cls, value: str) -> str:
        value = value.strip()
        if not value:
            raise ValueError("姓名不能为空")
        return value


user = User(name="  林女士  ")
print(user.name)  # 林女士
```

##### `model_validator`：校验多个字段

`@model_validator(...)` 用于字段之间的规则，例如开始时间必须早于结束时间。常见的 `mode="after"` 在模型字段都解析并校验后运行，方法通过 `self` 读取字段；校验成功时返回 `self`。

```python
from datetime import date

from pydantic import BaseModel, model_validator


class DateRange(BaseModel):
    start: date
    end: date

    @model_validator(mode="after")
    def end_must_follow_start(self) -> "DateRange":
        if self.end <= self.start:
            raise ValueError("结束日期必须晚于开始日期")
        return self


period = DateRange(start="2026-06-10", end="2026-06-12")
```

若日期顺序不合法，创建 `DateRange` 时会失败。`mode="before"` 可在整个模型解析前检查或整理原始输入；它接收的可能不只是字典，因此处理时要先检查输入类型。

#### 处理校验错误

模型创建或数据解析失败时，Pydantic 抛出 `ValidationError`。应用可以捕获它并向调用方返回合适的提示；不要把包含敏感输入的完整错误信息不加处理地展示给最终用户。

```python
from pydantic import ValidationError

try:
    DateRange(start="2026-06-12", end="2026-06-10")
except ValidationError as error:
    print(error.errors())  # 结构化错误列表，包含位置、原因等信息
```

#### 序列化模型数据

`model_dump()` 返回普通 Python 字典；需要 JSON 兼容的数据时传入 `mode="json"`，例如日期会转换为 ISO 格式字符串；`model_dump_json()` 则返回 JSON 字符串。

```python
print(period.model_dump())             # 日期值仍是 date 对象
print(period.model_dump(mode="json"))  # 日期值是 ISO 格式字符串
print(period.model_dump_json())        # JSON 文本
```

字段校验器和模型校验器适合补充类型与字段约束无法表达的规则。参考：[Pydantic Validators](https://pydantic.dev/docs/validation/latest/concepts/validators/)（Pydantic 2；项目环境核对版本为 2.13.4）。

### base64

Base64 用 ASCII 字符表示二进制数据（`bytes`），常用于在 JSON 或 Data URL 中传递图片等数据。它是编码方式，不是加密方式；编码后的数据通常会比原始数据大约三分之一。

**转换流程：**

```mermaid
flowchart TD
A["原始数据<br/>bytes"] -->|"b64encode()"| B["Base64 结果<br/>bytes"]
B -->|"decode('ascii')"| C["Base64 文本<br/>str"]
C -->|"b64decode()"| D["还原数据<br/>bytes"]
```

**编码原理：** 每 3 个字节（24 bits）分成 4 组 6 bits，再把每组映射为一个 Base64 字符；原始数据总长度不是 3 的倍数时，编码结果末尾会用 `=` 补位。

```text
JPEG 文件头 FF D8 FF：
二进制：11111111 11011000 11111111
分组：  111111 111101 100011 111111
数值：    63     61     35     63
字符：     /      9      j      /
```

因此，JPEG 文件头编码后以 `/9j/` 开头。

**Python 编解码：**

```python
import base64

original_bytes = b"hello"  # 示例原始二进制数据
encoded_bytes = base64.b64encode(original_bytes)  # 编码结果仍是 bytes
encoded_text = encoded_bytes.decode("ascii")  # 转成可拼接、传输的 str
decoded_bytes = base64.b64decode(encoded_text)  # 解码还原为原始 bytes

print(encoded_bytes)  # b'aGVsbG8='
print(encoded_text)  # aGVsbG8=
print(decoded_bytes)  # b'hello'
assert decoded_bytes == original_bytes
```

- `b64encode()` 接收 `bytes`，返回 Base64 编码后的 `bytes`；需要拼入文本时，再用 ASCII 解码为 `str`。
- `b64decode()` 接收 Base64 的 `str` 或 `bytes`，返回原始 `bytes`。
- 图片 Data URL 的形式是 `data:image/jpeg;base64,<Base64文本>`；前缀说明媒体类型和编码方式，后面才是图片的 Base64 文本。

### httpx

`httpx` 是 Python 的 HTTP 客户端，用于发送请求和获取响应。

**常用属性和方法：**

```python
import httpx

resp = httpx.get("https://example.com/image.jpg")
```

| 属性/方法 | 说明 |
|-----------|------|
| `resp.status_code` | HTTP 状态码（200、404 等） |
| `resp.content` | 响应体的原始字节（`bytes`） |
| `resp.text` | 响应体解码后的字符串（`str`） |
| `resp.raise_for_status()` | 状态码非 2xx 时抛出 `HTTPStatusError` |
| `resp.headers` | 响应头字典 |

**`raise_for_status()`：** `httpx.get()` 即使返回 4xx/5xx 也不会自动抛异常。调用此方法会检查状态码，失败时抛异常——避免把 403 错误页面当作正常数据处理。

```python
resp = httpx.get(url)
resp.raise_for_status()  # 确保下载成功，否则立刻报错
data = resp.content      # 安全读取响应体
```

**加 User-Agent 头：** 部分服务器会拒绝无 User-Agent 的请求（返回 403），需要模拟浏览器：

```python
resp = httpx.get(url, headers={"User-Agent": "Mozilla/5.0"})
```

## 异常处理

![image-20260802140015021](img/python/image-20260802140015021.png)

## 模块与包

### 1. 模块：一个 `.py` 文件

模块就是一个 Python 文件。可以把它想成一个工具箱：把相关功能放在里面，其他文件就能导入使用。

例如，`math_utils.py` 中有一个加法函数：

```python
def add(left, right):
    return left + right
```

在 `main.py` 中导入它：

```python
from math_utils import add

print(add(2, 3))
```

导入时写文件名 `math_utils`，不用写 `.py`。

### 2. 包：装模块的文件夹

包就是用来整理多个模块的文件夹。可以把包想成工具箱里的分隔盒：`app` 下面再放 `services`，里面放具体功能模块。

```text
project/
├── main.py
└── app/
    ├── __init__.py
    └── services/
        ├── __init__.py
        └── chat_service.py
```

从项目根目录导入 `chat_service.py` 中的 `build_reply`：

```python
from app.services.chat_service import build_reply
```

### 3. 导入搜索路径：`sys.path` 与 `PYTHONPATH`

#### `sys.path`：Python 会去哪些目录找

可以把 `sys.path` 想成 Python 的“查找目录清单”。执行 `import app` 时，Python 会按清单逐个找 `app` 文件夹。

所以，如果目录是 `project/app/`，清单里要有 `project/`，而不是只写 `project/app/`。当前清单可以这样查看：

```python
import sys

print(*sys.path, sep="\n")
```

#### `PYTHONPATH`：给查找清单加目录

如果 Python 找不到某个包，可以在启动程序前把包所在项目的**上一级目录**加到 `PYTHONPATH`。

PowerShell：

```powershell
$env:PYTHONPATH = 'D:\path\to\project'
```

Bash（包括 Git Bash）：

```bash
export PYTHONPATH='D:/path/to/project'
```

设置后要在同一个终端启动程序；关闭终端后需要重新设置。`PYTHONPATH` 只帮助 Python 找代码，不会安装依赖，也不会读取 `.env`。

### 4. 绝对导入与相对导入

绝对导入从最外层的包名开始写，路径完整，初学时优先用这种写法：

```python
from app.services.chat_service import build_reply
```

相对导入从当前包开始写，通常用于同一个包里的模块：

```python
from .chat_service import build_reply
```

`.` 表示当前包，`..` 表示上一级包。如果还不熟悉包之间的关系，先使用绝对导入。

### 5. `__init__.py` 与 `__all__`

在包目录中放置 `__init__.py`，可以清楚地表示这是一个包。它可以是空文件，也可以集中提供常用的导入名称。

例如，在 `app/services/__init__.py` 中：

```python
from .chat_service import build_reply

__all__ = ["build_reply"]
```

这样可以从包入口导入：

```python
from app.services import build_reply
```

`__all__` 列出使用 `from app.services import *` 时要导出的名称。它只是导出清单，不是权限控制。

### 6. 程序入口与运行方式

下面的判断表示：直接运行这个文件时执行 `main()`；被其他文件导入时不执行入口代码。

```python
def main():
    print("程序启动")


if __name__ == "__main__":
    main()
```

包内模块建议从项目根目录用 `-m` 启动：

```bash
python -m app.main
```

### 7. 常见导入错误

| 现象 | 先检查什么 |
| --- | --- |
| `ModuleNotFoundError` | 是否从正确的目录启动，包的上一级目录是否在 `sys.path` 或 `PYTHONPATH` 中 |
| 相对导入报错 | 是否直接运行了包内文件；试试从项目根目录运行 `python -m 包.模块` |
| 导入了意料之外的代码 | 是否有同名文件或包挡住了预期的模块 |

## 函数与装饰器

### 函数参数传递

#### 1. 概念

**形参**是函数定义中的参数，**实参**是调用时传入的值。实参与形参可以按位置或按名称匹配：位置参数看顺序，关键字参数看名字。

```python
def introduce(name, age):
    return f"{name}，{age} 岁"
```

这里的 `name`、`age` 是形参；调用 `introduce("小明", 18)` 时，`"小明"`、`18` 是实参。

函数可以用 `return` 把结果交还给调用方；`print()` 只负责显示内容，不会把显示的内容作为函数结果返回。函数没有执行 `return` 时，默认返回 `None`。

```python
def add(left, right):
    return left + right

result = add(2, 3)
print(result)
```

输出：

```text
5
```

#### 2. 使用场景

- 参数少、顺序明确时，可以使用位置参数。
- 参数较多或需要强调含义时，可以使用关键字参数，并调整这些关键字参数的书写顺序。
- 设计函数接口时，可以用 `/` 和 `*` 限制传参方式，避免调用含义不明确。

#### 3. API 说明

| 写法 | 规则 |
| --- | --- |
| `introduce("小明", 18)` | 按位置匹配，交换实参会改变对应关系 |
| `introduce(age=18, name="小明")` | 按名称匹配，关键字参数的顺序可以调整 |
| `introduce("小明", age=18)` | 可以混合使用，普通位置实参必须放在关键字实参之前 |
| `introduce(name="小明", 18)` | 语法错误：普通位置实参出现在关键字实参之后 |
| `introduce("小明", name="小红")` | 调用错误：同一个形参被重复赋值 |

`tools=tools` 左边是函数的形参名，右边是调用方的变量名，二者不必相同，例如 `tools=search_tools`。

函数定义中的 `/` 和 `*` 是传参方式的分隔符，不是需要传入的参数：

```python
def configure(model, /, tools=None, *, debug=False):
    return model, tools, debug
```

- `/` 前面的 `model`：只能按位置传入。
- `/` 与 `*` 之间的 `tools`：可以按位置，也可以按名称传入。
- `*` 后面的 `debug`：只能按名称传入。
- 没有 `/`、`*` 等限制的普通形参，通常既支持位置传参，也支持关键字传参。

##### 默认参数与可变参数

默认参数让调用方可以省略某个实参；`*args` 收集额外的位置实参，`**kwargs` 收集额外的关键字实参：

```python
def describe(name, greeting="你好", *skills, **details):
    return name, greeting, skills, details

result = describe("小明", "欢迎", "Python", "Agent", city="杭州")
print(result)
```

这里 `skills` 是元组，`details` 是字典。函数定义中，`*skills` 放在普通位置形参之后；已有的 `/` 和 `*` 规则仍可用于限制参数的传递方式。

默认参数的值在函数定义时确定。不要把列表、字典等可变对象直接用作默认值，否则多次调用可能共享同一个对象。可以用 `None` 表示“未提供”，再在函数内部创建新对象：

```python
def add_tag(tag, tags=None):
    if tags is None:
        tags = []
    tags.append(tag)
    return tags
```

#### 4. 示例

下面两次调用效果相同，关键字参数可以调换顺序：

```python
introduce(name="小明", age=18)
introduce(age=18, name="小明")
```

结合前面的 `configure()` 定义，以下调用也等价：

```python
configure("chat-model", ["search"], debug=True)
configure("chat-model", tools=["search"], debug=True)
configure("chat-model", debug=True, tools=["search"])
```

但 `configure(model="chat-model")` 不合法，因为 `model` 被 `/` 限制为仅限位置参数；`configure("chat-model", ["search"], True)` 也不合法，因为 `debug` 位于 `*` 后，必须写成 `debug=True`。

### 函数作用域与闭包

Python 按 **LEGB** 顺序查找名称：局部作用域（Local）、外层函数作用域（Enclosing）、全局作用域（Global）、内置作用域（Built-in）。在函数中赋值的名称默认属于局部作用域；需要在内层函数中重新赋值时，可用 `nonlocal` 修改外层函数变量，用 `global` 修改模块级变量。

**闭包**是内层函数及其记住的外层函数变量。即使外层函数已经返回，内层函数仍可以使用这些变量：

```python
def make_counter():
    count = 0

    def next_value():
        nonlocal count
        count += 1
        return count

    return next_value

counter = make_counter()
print(counter())
print(counter())
```

输出为 `1`、`2`。`next_value()` 记住了 `make_counter()` 中的 `count`，并通过 `nonlocal` 更新它。闭包常用于保存装饰器配置或少量状态；需要复杂状态管理时，优先考虑类或明确的状态对象。

### 装饰器

装饰器接收一个函数，并返回一个包装后的函数，因此可以在不改动原函数主体的情况下，增加调用前后的逻辑。`@装饰器` 是语法简写：

```python
from functools import wraps

def announce(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"开始执行：{func.__name__}")
        result = func(*args, **kwargs)
        print("执行完成")
        return result

    return wrapper

@announce
def add(left, right):
    return left + right

print(add(2, 3))
```

`@announce` 等价于 `add = announce(add)`：定义 `add` 时，装饰器就会接收原函数并返回 `wrapper`。调用 `add(2, 3)` 实际上是在调用包装函数。

- `*args` 和 `**kwargs` 让包装函数可以接收并转发原函数的位置参数与关键字参数。
- `return result` 保留原函数的返回值；省略它时，包装函数默认返回 `None`。
- `@wraps(func)` 将原函数的名称、文档字符串等元数据复制到包装函数，避免调试或查看 `__name__` 时只看到 `wrapper`。
- LangChain 的 `@tool` 也采用装饰器语法，但会生成工具对象，而不是普通的包装函数；工具的定义与调用见后文“工具”章节。

输出：

```text
开始执行：add
执行完成
5
```

### 应用场景

- **日志记录**：自动记录函数的调用日志、参数和返回值。
- **权限验证**：在 Web 框架中检查用户是否登录。
- **性能测试**：统计函数执行的耗时。
- **缓存数据**：保存函数的返回结果，避免重复计算（如 `functools.lru_cache`）。

## 内存管理与垃圾回收机制

在 Python 中，变量的赋值、容器的存储以及对象的销毁，背后都离不开自动化的内存管理机制。CPython 主要通过**引用计数 + 循环垃圾回收**管理对象生命周期；后者包含标记清除和分代回收两部分。

### 1. 引用与引用计数

#### 1.1 直接引用

**直接引用**是变量名直接指向内存中的对象。赋值操作通常只是让另一个变量指向同一个对象，并不会复制对象。

```python
a = 10
b = a
print(id(a), id(b))  # 两者 id 相同，说明指向同一对象
```

#### 1.2 间接引用

**间接引用**是通过容器访问其中保存的对象引用。列表、字典、元组等容器保存的是元素对象的引用，而不是元素对象本身。

```python
items = [1, 2, 3]
alias = items       # alias 直接引用列表对象
first = items[0]    # first 通过列表间接取得整数对象 1 的引用
```

#### 1.3 引用计数

每个对象维护引用计数：新增引用时计数加一，引用被删除或离开作用域时计数减一；计数降为 0 时，对象通常会立即释放。

```python
import sys

items = []
print(sys.getrefcount(items))
```

> 注意：`sys.getrefcount()` 为传参会临时增加一次引用，因此结果通常比预期多 1。

### 2. 循环引用与内存泄漏处理

#### 2.1 什么是循环引用

两个或多个对象互相持有强引用，形成闭环时，就构成了**循环引用**。

```mermaid
flowchart LR
    subgraph Stack["当前栈帧"]
        A["变量名 a"]
        B["变量名 b"]
    end

    subgraph Heap["堆中的对象"]
        L1["列表对象 L1<br/>[1, 2, L2]"]
        L2["列表对象 L2<br/>[3, 4, L1]"]
        I1["整数对象 1"]
        I2["整数对象 2"]
        I3["整数对象 3"]
        I4["整数对象 4"]
    end

    A --> L1
    B --> L2
    L1 --> I1
    L1 --> I2
    L1 --> L2
    L2 --> I3
    L2 --> I4
    L2 --> L1
```

当外部变量不再引用这些对象时，环内对象仍会彼此保持引用，因此单靠引用计数无法判断它们已经不可访问。

#### 2.2 `del` 的作用

`del` 删除的是变量名或容器中的引用，不是“强制销毁对象”。只有对象的强引用计数变为 0，或循环垃圾回收器发现该对象不可达时，对象才会被回收。

```python
a = [1, 2]
b = [3, 4]
a.append(b)
b.append(a)

del a
del b
```

上例中变量名已经删除，但两个列表仍然互相引用。

#### 2.3 内存泄漏的后果

- 内存持续增长，长时间运行的程序可能 OOM；
- 对于持有文件句柄、socket 等资源的对象，还可能造成资源泄漏；
- 在 Web 服务、爬虫和常驻任务中尤其需要关注。

#### 2.4 如何避免：弱引用（`weakref`）

弱引用是一种**不拥有对象的引用**：目标对象存活时，可以通过弱引用访问它；目标对象被回收后，调用弱引用会得到 `None`。与普通引用不同，弱引用不会延长目标对象的生命周期。

先看弱引用最直接的效果：弱引用可以访问函数对象，但不会让函数对象一直存活。

```python
import weakref

def callback():
    return "任务完成"

callback_ref = weakref.ref(callback)
print(callback_ref() is callback)  # True：目标还存活，可以访问

del callback
print(callback_ref())       # CPython 中输出 None：弱引用没有保住目标
```

`callback_ref` 是弱引用，不会增加 `callback` 的强引用计数。删除唯一的强引用 `callback` 后，在 CPython 中函数对象随即被回收，调用 `callback_ref()` 得到 `None`。这个例子只展示弱引用的生命周期特点；实际使用时，目标必须支持弱引用。

常见用途：

- **缓存**：使用 `weakref.WeakValueDictionary` 保存对象，但不让缓存本身阻止对象回收；
- **反向关联**：子对象可以访问父对象，但不拥有父对象；
- **打破特定强引用环**：当一侧关联不代表所有权时，可将该引用改为弱引用。

弱引用不是手动清理内存的命令，也不是解决所有循环引用的必需手段。Python 的循环垃圾回收器可以回收不可达的引用环；只有当某条关联不应延长目标对象的生命周期时，才适合使用弱引用。部分对象类型不支持弱引用。

#### 2.5 标记清除：回收不可达的引用环

##### 基本思想

**标记清除（Mark and Sweep）** 用于处理循环引用：它从仍然可访问的根对象出发，判断哪些对象可达，而不是只看单个对象的引用计数。

```text
a ──> b
↑     │
└─────┘
```

##### 执行过程

1. 从全局变量、栈中的局部变量等根对象出发，标记所有可达对象；
2. 找出无法从根对象访问到的 GC 跟踪对象；
3. 清除这些不可达对象。

```text
根对象 → 可达对象集合（标记）
        ↓
   未标记对象 → 回收
```

##### 与引用计数的配合

- 引用计数负责实时回收普通对象；
- 标记清除负责周期性发现不可达的循环引用对象；
- 主要是容器对象（如 `list`、`dict`、`set` 和自定义对象）会被 GC 跟踪，因为它们可能形成循环引用。

完整扫描存在开销，因此 Python 使用分代回收减少扫描频率和范围。

#### 2.6 分代回收：降低垃圾回收成本

##### 设计思想

**分代回收（Generational GC）** 基于一个经验：大多数对象生命周期很短，存活越久的对象通常越可能继续存活。因此，年轻对象检查得更频繁，老对象检查得更少。

##### 三代结构与晋升

| 代 | 名称 | 扫描频率 |
|----|------|----------|
| 0 | 年轻代 | 最高 |
| 1 | 中年代 | 中等 |
| 2 | 老年代 | 最低 |

新对象先进入第 0 代；对象在一次回收后仍存活，就会逐步晋升到更老的一代。

```text
新对象 → 第 0 代 → GC → 存活 → 第 1 代 → GC → 存活 → 第 2 代
```

可以查看和调整阈值：

```python
import gc

print(gc.get_threshold())
gc.set_threshold(700, 10, 10)
```

#### 2.7 `gc.collect()`

`gc.collect()` 可手动触发一次垃圾回收，返回本次回收的对象数量。它通常用于调试或受控的内存管理场景，不应替代正常的对象生命周期设计。

```python
import gc

count = gc.collect()
print(count)
```

其他常用操作：

```python
gc.disable()      # 关闭自动 GC
gc.enable()       # 开启自动 GC
gc.get_count()    # 查看各代当前计数
gc.get_objects()  # 查看被 GC 跟踪的对象
```

### 小结

| 主题 | 核心要点 |
|------|----------|
| 引用与引用计数 | 变量和容器保存对象引用；计数归零时普通对象通常立即回收 |
| 循环引用与 `del` | `del` 只删除引用绑定；循环可能让计数无法归零 |
| 弱引用 | 不增加强引用计数，可用于打破特定的所有权循环 |
| 标记清除 | 从根对象判断可达性，回收不可达的循环引用对象 |
| 分代回收 | 按对象存活时间分代，减少不必要的扫描 |

Python 的内存管理由引用计数和循环垃圾回收协同完成：引用计数负责及时释放普通对象，标记清除处理循环引用，分代回收提高循环检测效率。



## 异步与事件循环

### 1. 为什么需要异步

同步程序通常等一个操作完成后才继续；异步程序可以在等待网络等 I/O 结果时，先运行其他已安排的工作。

| 场景 | 第一个请求等待时 | 第二个已安排的请求 |
|---|---|---|
| 同步顺序执行 | 当前流程停在第一个请求 | 等第一个完成后才开始 |
| 异步并发执行 | 当前任务可以暂停 | 有机会先运行 |

这里的“并发”表示多个任务在一段时间内交替推进，不等于它们同时使用多个 CPU 核心。常见 asyncio 程序由一个事件循环线程协调任务，适合同时等待多个 I/O 操作；它不会自动加快纯 Python 的 CPU 密集计算。

### 2. 协程与 `await`

用 `async def` 定义的是协程函数。调用协程函数会得到一个协程对象，但函数体此时还没有执行。

在协程中写 `await coro()`，表示当前 Task 开始运行并等待这个协程，直到取得它的结果：

- 如果结果还没准备好，当前 Task 会暂时挂起；事件循环可以运行其他已安排的 Task。
- `await` 不会创建独立 Task；协程仍在当前 Task 中运行。

```python
import asyncio


async def get_answer():
    await asyncio.sleep(0.1)  # 模拟异步等待，不阻塞事件循环
    return "天空通常呈蓝色"


async def main():
    answer = await get_answer()
    print(answer)


asyncio.run(main())
```

- `await get_answer()`：等待协程完成，并取得它返回的字符串。
- `asyncio.sleep(0.1)`：异步等待约 0.1 秒；当前任务暂停时，其他已安排的任务可以运行。
- `asyncio.run(main())`：在普通脚本入口运行最外层协程，并管理事件循环。已有运行中事件循环的环境（例如 FastAPI 请求处理函数）不应再次调用它。

顺序写 `await work("A")` 再写 `await work("B")`，表示 B 要等 A 完成后才开始。不过 A 等待期间，事件循环仍可以运行其他已经安排的任务。

### 3. 事件循环与任务交替

**只有被安排成独立 Task，协程才会作为单独任务进入事件循环的可运行队列。**常见方式有：

- `asyncio.create_task(coro)`：创建一个独立的 `Task`，并安排协程运行。调用后会立即返回 `Task`；需要结果时，再 `await` 这个 `Task`。
- `await asyncio.gather(coro_a(), coro_b())`：安排多个协程并发运行，等它们全部完成后返回结果。传入协程时，`gather` 会为它们创建 `Task`；传入 `Task` 时，则等待已有任务。
- `group.create_task(coro)`：在 `async with asyncio.TaskGroup() as group:` 中创建并安排一个 `Task`。离开 `async with` 代码块时，`TaskGroup` 会等待组内任务完成。`TaskGroup` 从 Python 3.11 起提供。

直接 `await coro()` 不会创建独立 Task；协程在当前 Task 中运行和等待。

独立 Task 进入事件循环后的流程是：

1. Task 可运行时，事件循环从可运行队列中取出它并运行。
2. Task 遇到尚未完成的 `await` 时暂停；事件循环可以转去运行其他已安排的 Task。
3. 等待的操作就绪后，暂停的 Task 重新变为可运行，等待事件循环再次调度。

![Python asyncio 事件循环架构图](img/python/asyncio-event-loop.svg)

下面只定义一次 A、B，后面三种写法都复用它们：

```python
import asyncio


async def task_a():
    print("A：开始等待")
    await asyncio.sleep(0.2)  # A 暂停时，事件循环可以运行其他已安排的 Task
    print("A：等待结束")
    return "A 完成"


async def task_b():
    print("B：运行")
    return "B 完成"
```

#### 三种安排与等待方式

下面每段代码都写在 `async def main()` 中，每次选一种运行。

1. **先安排 A、B，再用 `gather()` 一起等待**

   ```python
   task_a_handle = asyncio.create_task(task_a())
   task_b_handle = asyncio.create_task(task_b())
   results = await asyncio.gather(task_a_handle, task_b_handle)
   ```

   A、B 都先安排好。A 等待时，事件循环可以运行 B；`gather()` 等两者完成后返回结果列表。

2. **先安排 A、B，再分别等待**

   ```python
   task_a_handle = asyncio.create_task(task_a())
   task_b_handle = asyncio.create_task(task_b())
   result_a = await task_a_handle
   result_b = await task_b_handle
   ```

   A、B 的交替方式与第 1 种相同。区别是 `main()` 先取得 A 的结果，再取得 B 的结果；不需要 `gather()`。本例的输出顺序是 `A：开始等待`、`B：运行`、`A：等待结束`。

3. **直接依次等待协程**

   ```python
   result_a = await task_a()
   result_b = await task_b()
   ```

   这两行本身没有提前安排独立的 A、B Task。A 完成后才会调用 B，因此输出顺序是 `A：开始等待`、`A：等待结束`、`B：运行`。

| 写法 | B 能否在 A 等待时运行 | 结果怎么取 |
|---|---|---|
| 先 `create_task()` 两个任务，再 `gather()` | 能 | 一次取得结果列表 |
| 先 `create_task()` 两个任务，再分别 `await` | 能 | 分别取得两个结果 |
| 直接依次 `await task_a()`、`await task_b()` | 不能；B 在 A 完成后才开始 | 分别取得两个结果 |

关键是 B 何时被安排：前两种写法都在等待 A 前安排了 B；第三种要到 A 完成后才调用 B。`gather()` 不是交替执行的必要条件。

**判断是否会交替：**先看是否有多个 Task 已安排，再看当前 Task 是否遇到尚未完成的 `await`。两者都满足时，事件循环才有机会运行其他 Task。

### 4. 阻塞操作

在协程里直接调用同步网络请求、`time.sleep()` 或其他耗时同步函数，会占住事件循环线程；这段时间里，其他异步任务也无法及时运行。

**避免阻塞事件循环，可以按这个顺序处理：**

1. **等待一段时间时**，用 `await asyncio.sleep(...)`，不要用 `time.sleep(...)`。前者挂起当前 Task，让事件循环继续运行其他任务；后者会停住整个事件循环线程。
2. **等待网络或文件操作时**，优先使用库提供的异步 I/O 接口。操作未完成时，当前 Task 可以暂停，事件循环可继续调度其他任务。
3. **只能使用同步阻塞接口时**，用 `asyncio.to_thread()` 把函数交给线程执行，避免它占住事件循环线程；调用方式与限制见[进程和线程](#进程和线程)中的“asyncio 与线程协作”。

### 5. 异步迭代

有些数据是逐段到达的，例如模型回复或网络数据流。异步迭代允许程序每次取一项；如果下一项还没准备好，当前任务可以等待。

```python
import asyncio


async def produce():
    for text in ("天空", "是蓝色的"):
        await asyncio.sleep(0.2)  # 模拟等待下一段数据
        yield text


async def main():
    async for chunk in produce():
        print(chunk, end="", flush=True)
    print()


asyncio.run(main())
```

带有 `yield` 的 `async def` 会创建异步生成器。`async for` 每次请求下一项，并在需要时异步等待；它按顺序处理数据，不会自动为每一项创建独立任务。

异步迭代器协议的 `__aiter__()` 和 `__anext__()` 是 `async for` 背后的接口。日常使用通常直接写 `async for`；理解或实现异步迭代器时，再查看这两个方法。

#### 原理示例：手动取出异步迭代器的每一项

下面用手动调用 `__aiter__()` 和 `__anext__()` 的方式，展示 `async for` 背后的基本流程。它和上面的 `async for` 示例作用相同，日常代码仍建议使用 `async for`。

```python
import asyncio


async def produce():
    for text in ("天空", "是蓝色的"):
        await asyncio.sleep(0.2)  # 模拟等待下一段数据
        yield text


async def main():
    iterator = produce().__aiter__()
    while True:
        try:
            chunk = await iterator.__anext__()  # 等待并取出下一项
        except StopAsyncIteration:
            break  # 没有下一项时，异步迭代结束
        print(chunk, end="", flush=True)
    print()


asyncio.run(main())
```

- `produce().__aiter__()`：取得异步迭代器；这里返回由 `produce()` 创建的异步生成器对象。
- `iterator.__anext__()`：请求下一项，返回可等待对象；`await` 后得到该项。
- `StopAsyncIteration`：表示没有更多数据，`async for` 会自动处理这个结束信号。

### 6. SSE 应用示例

SSE（Server-Sent Events，服务器发送事件）规定服务器怎样通过 HTTP 持续发送事件。异步生成器可以逐个产出事件，`EventSourceResponse` 负责把它们编码成 SSE 响应。

```python
import asyncio

from fastapi import FastAPI
from sse_starlette.sse import EventSourceResponse

app = FastAPI()


async def event_generator():
    for text in ("天空", "是蓝色的"):
        await asyncio.sleep(0.5)  # 模拟模型逐段生成
        yield {"data": text}  # 每次产出一个 SSE 事件


@app.get("/events")
async def events():
    return EventSourceResponse(event_generator())
```

浏览器可以用 `EventSource` 接收默认 `message` 事件：

```javascript
const source = new EventSource('/events');
source.onmessage = (event) => console.log(event.data);
// 不再接收时调用 source.close()；否则浏览器可能自动重连。
```

### 7. 不同环境中的运行方式

- **普通脚本**：在入口处调用一次 `asyncio.run(main())`。
- **Jupyter 等交互环境**：若环境支持顶层 `await`，可以直接 `await main()`；不要在已有事件循环时再调用 `asyncio.run()`。
- **FastAPI 等异步 Web 应用**：由 Uvicorn 等 ASGI 服务器管理事件循环；请求处理函数中直接 `await`，不再启动一个事件循环。

### 参考资料

SSE 示例使用 FastAPI 和 `sse-starlette`。

- [Python 3.11：协程和任务](https://docs.python.org/3.11/library/asyncio-task.html)
- [Python 3.11：开发 asyncio 应用](https://docs.python.org/3.11/library/asyncio-dev.html)
- [Python 3.11：运行 asyncio 程序](https://docs.python.org/3.11/library/asyncio-runner.html)
- [Python 3.11：异步迭代器协议](https://docs.python.org/3.11/reference/datamodel.html#asynchronous-iterators)
- [MDN：使用服务器发送事件](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [sse-starlette 项目文档](https://github.com/sysid/sse-starlette)

## 进程和线程

程序常要等待网络、文件等外部操作，也可能同时处理多个请求。先分清并发、进程、线程和协程，再选择合适的执行方式；如果多个线程共享并修改数据，还要用同步工具保护它。

### 并发基础

先看下面的执行方式对比图，了解单线程、线程、进程和多机器怎样推进任务；后文再分别解释任务类型、进程与线程的关系，以及 GIL 对线程的影响。

![单线程、线程、进程与多机器并行方式对比](img/python/concurrency-execution-modes.svg)

图中的线程方式表示一个线程等待 I/O 时，另一个线程可以运行；在 CPython 中，多个纯 Python CPU 任务不会因此获得多核并行，相关原因见后文 GIL 说明。

#### CPU 工作与 I/O 等待

CPU 密集型和 I/O 密集型描述的是任务主要把时间花在哪里：前者花在计算，后者花在等待输入或输出完成。

| 类型 | 判断依据 | 常见例子 |
|---|---|---|
| **CPU 密集型** | 主要耗时在计算和数据处理上，运行时通常持续使用 CPU。 | 压缩与解压缩、加密与解密、大量正则表达式匹配 |
| **I/O 密集型** | 主要耗时在等待网络、文件或数据库等输入输出操作；等待期间通常较少需要 CPU 计算。 | 等待网络响应、读写文件、查询数据库 |

一个任务可能同时包含计算和 I/O，应根据主要耗时环节判断类型。线程、进程和协程处理这些工作的方式不同，先分清任务主要在计算还是等待，有助于选择合适的并发方法。

#### 并发与并行：多个任务怎样推进

- **并发**：多个任务在同一时间段内推进，执行过程可以交错。例如，一个请求等待数据库时，程序先处理另一个请求。
- **并行**：多个任务在同一时刻执行。例如，两个进程分别在不同 CPU 核心上计算。

并发描述任务在一段时间内的进展，并行强调同一时刻；并发可以通过交错执行实现，也可以包含并行，不一定要使用多个 CPU 核心。

#### 进程、线程与协程：任务在哪里运行

| 概念 | 是什么 | 与内存、调度的关系 | 常见场景 |
|---|---|---|---|
| **进程** | 程序的一次运行实例 | 通常有独立的内存空间；不同进程不能直接共享普通变量 | 运行独立服务、隔离工作，或用多进程执行 CPU 密集计算 |
| **线程** | 进程中的一条执行路径 | 由操作系统调度；同一进程的线程共享内存 | 并发等待同步网络请求或文件操作 |
| **协程** | 可以在等待时暂停、之后继续的程序单元 | `asyncio` 中由事件循环通过 Task 调度；多个 Task 通常运行在同一线程 | 使用异步客户端同时等待多个 I/O 操作 |

它们的关系可以这样理解：一个进程可以包含多个线程；一个线程中可以运行事件循环；事件循环可以调度多个协程任务。

```text
进程
├── 线程 A：事件循环
│   ├── Task 1：等待数据库
│   └── Task 2：处理另一个请求
└── 线程 B：执行同步阻塞调用
```

调用 `async def` 函数会创建协程对象；等待或安排它执行时，遇到尚未完成的 `await`，当前任务可以暂停，事件循环就有机会运行其他已安排的任务。这不会自动创建操作系统线程。线程则可以共享可变对象，因此多个线程读写同一份数据时需要考虑同步。

#### GIL 对线程有什么影响

GIL（全局解释器锁）是 CPython 解释器内部的一把锁。在常规 CPython 中，任一时刻只有一个线程执行 Python 字节码。这样简化了解释器对对象的管理，但也限制了多个线程并行执行纯 Python 计算的能力。

这不代表线程对所有工作都没用：线程等待网络或文件 I/O 时，解释器会释放 GIL，其他线程可以继续运行；所以线程池常用于并发处理同步 I/O。若希望纯 Python CPU 密集任务利用多个核心并行执行，通常考虑多进程；后文的选择表会总结这种区别。

GIL **不能代替应用层的同步**。它不保证像 `counter += 1` 这样的多步操作不会与其他线程交错；多个线程共享可变数据时，仍要用 `threading.Lock` 等机制保护读写。详见 [Python 3.11 Glossary：GIL](https://docs.python.org/3.11/glossary.html)。

### 多线程：`threading`

#### 创建、启动与等待线程

`threading.Thread` 适合明确需要管理一个工作线程的场景。下面用等待模拟同步网络调用；`time.sleep()` 会阻塞工作线程，但不会阻止主线程在 `join()` 前继续执行。

```python
import time
from threading import Thread


def sync_lookup(item_name: str) -> None:
    print(f"开始查询：{item_name}")
    time.sleep(0.2)  # 模拟同步 I/O 等待
    print(f"查询完成：{item_name}")


worker = Thread(
    target=sync_lookup,
    args=("订单",),
    name="order-lookup",
)
worker.start()
print("主线程可以先处理其他工作")
worker.join()
print("工作线程已结束")
```

- **`Thread(target=..., args=..., kwargs=..., name=..., daemon=...)`**
  - **创建实例参数**
    - `target`：工作线程要调用的同步函数。
    - `args`：传给 `target` 的位置参数元组；只有一个参数时仍写成 `(value,)`。
    - `kwargs`：传给 `target` 的关键字参数字典。
    - `name`：可选线程名称，便于日志和调试。
    - `daemon`：是否为守护线程。默认值继承当前线程；重要清理或必须完成的工作不要设为守护线程，因为进程退出时守护线程可能被直接结束。
  - **实例调用方法**
    - `worker.start()`：启动新线程；每个 `Thread` 对象只能启动一次。直接调用 `worker.run()` 不会创建新线程。
    - `worker.join(timeout=None)`：等待线程结束；指定 `timeout` 后最多等待这么久。它始终返回 `None`；要判断是否仍在运行，调用 `worker.is_alive()`。
    - 线程目标函数的返回值不会由 `join()` 返回；目标函数中未处理的异常通常由 `threading.excepthook` 输出，不会通过 `join()` 传给等待者。需要收集结果和异常时，通常用下一节的 `Future`。

#### `ThreadPoolExecutor` 与 `Future`

一次要执行很多相似工作时，用 `ThreadPoolExecutor` 管理一组可复用的工作线程，比手动创建大量 `Thread` 更容易限制并发数量。以下示例同时发起三个模拟查询：

```python
from concurrent.futures import ThreadPoolExecutor
import time


def sync_lookup(item_id: int) -> str:
    time.sleep(0.2)  # 模拟每次查询都会等待外部服务
    return f"项目 {item_id} 已查询"


with ThreadPoolExecutor(max_workers=3, thread_name_prefix="lookup") as executor:
    futures = [executor.submit(sync_lookup, item_id) for item_id in (1, 2, 3)]
    results = [future.result() for future in futures]

print(results)
```

- **`ThreadPoolExecutor(max_workers=..., thread_name_prefix=...)`**
  - **创建实例参数**
    - `max_workers`：线程池中最多同时工作的线程数；需要根据下游服务容量和等待时间选择，不要不加限制地放大。
    - `thread_name_prefix`：可选线程名前缀，方便查看日志。
  - **实例调用方法**
    - `executor.submit(fn, *args, **kwargs)`：安排 `fn(*args, **kwargs)` 在线程池运行，立即返回一个 `Future`，不等待该函数完成。
    - `executor.map(fn, iterable)`：对输入中的每一项安排一次 `fn` 调用，返回按输入顺序取结果的迭代器；取到某个结果时，如果任务抛出异常，该异常会在迭代处抛出。输入会被立即收集，输入非常大时应控制提交量。
    - `with ThreadPoolExecutor(...) as executor:`：离开代码块时关闭线程池并等待已提交的工作结束。
- **`Future`**（由 `submit()` 返回）
  - **实例调用方法**
    - `future.result(timeout=None)`：等待并取得函数返回值；函数抛出的异常会在这里重新抛出。`timeout` 到期时抛出 `TimeoutError`，但不会强行停止正在运行的线程。
    - `future.cancel()`：尝试取消尚未开始的任务，成功返回 `True`；已运行的任务无法通过它强制停止。

例如，将示例中的提交和等待替换为 `results = list(executor.map(sync_lookup, (1, 2, 3)))`，就能按输入顺序收集结果。`Future` 表示一次已提交或正在执行的工作。调用 `result()` 是同步等待；不要在异步事件循环线程里直接等待慢任务，可以改用原生异步接口或 `asyncio.to_thread()`。

如果某个外部请求卡住，线程池中的工作线程可能长期被占用。给 HTTP、数据库等客户端配置合理的请求超时，并限制同时提交的工作量。

### 多进程：`multiprocessing`

线程共享同一进程中的内存；进程有各自的内存空间。多个进程可以在多个 CPU 核心上并行执行纯 Python 计算，但进程之间传递数据需要专门的通信方式。

#### 创建、启动与等待进程

`multiprocessing.Process` 用于启动并管理一个独立进程，接口与 `threading.Thread` 相似。下面的计算函数在子进程中运行；`join()` 等待它结束。

```python
from multiprocessing import Process


def calculate(value: int) -> None:
    print(value * value)


def main() -> None:
    worker = Process(target=calculate, args=(5,), name="square-worker")
    worker.start()
    worker.join()
    print(f"子进程退出码：{worker.exitcode}")


if __name__ == "__main__":
    main()
```

- **`Process(target=..., args=..., kwargs=..., name=...)`**
  - **创建实例参数**
    - `target`：子进程启动后调用的函数。
    - `args`：传给 `target` 的位置参数元组；只有一个参数时仍写成 `(value,)`。
    - `kwargs`：传给 `target` 的关键字参数字典。
    - `name`：可选进程名称，便于日志和调试。
  - **实例调用方法**
    - `worker.start()`：启动子进程；每个 `Process` 对象只能启动一次。
    - `worker.join(timeout=None)`：等待子进程结束；指定 `timeout` 后最多等待这么久。它返回 `None`，可结合 `is_alive()` 判断是否仍在运行。
  - **实例属性**
    - `worker.exitcode`：退出码；运行中为 `None`，正常结束为 `0`，异常退出时通常为非零值。

`join()` 不会取得目标函数的返回值；需要返回结果时，可以使用进程队列，或用下一节的 `ProcessPoolExecutor`。为兼容 Windows 等使用 `spawn` 启动方式的平台，把入口代码放进 `if __name__ == "__main__":`，并将子进程要调用的函数定义在模块顶层。

#### `ProcessPoolExecutor` 与 `Future`

要把许多相似的 CPU 密集任务分给一组可复用进程，可以用 `ProcessPoolExecutor`。它与线程池的接口相似，但工作由独立进程执行。

```python
from concurrent.futures import ProcessPoolExecutor


def square(value: int) -> int:
    return value * value


def main() -> None:
    with ProcessPoolExecutor(max_workers=2) as executor:
        results = list(executor.map(square, (1, 2, 3)))
    print(results)


if __name__ == "__main__":
    main()
```

- **`ProcessPoolExecutor(max_workers=...)`**
  - **创建实例参数**
    - `max_workers`：进程池中最多同时工作的进程数；按 CPU 资源和任务规模设置。
  - **实例调用方法**
    - `executor.map(fn, iterable)`：为输入中的每一项安排 `fn` 调用，并按输入顺序产出结果；函数抛出的异常会在读取对应结果时抛出。
    - `executor.submit(fn, *args, **kwargs)`：安排一次函数调用并立即返回 `Future`。
    - `with ProcessPoolExecutor(...) as executor:`：离开代码块时关闭进程池并等待已提交的工作结束。
- **`Future`**（由 `submit()` 返回）
  - **实例调用方法**
    - `future.result(timeout=None)`：等待并取得子进程函数的返回值；函数抛出的异常会在这里重新抛出。超时不会强制停止已经运行的进程任务。

进程池需要在进程间传递函数、参数和结果，因此这些对象必须能被 pickle 序列化；函数应定义在可导入模块的顶层。使用 `spawn` 的平台还需要主入口保护。若任务主要等待网络或文件 I/O，线程池或原生异步接口通常更合适，避免承担进程启动和数据传递开销。

### 线程和进程的同步与通信

#### `Lock`：保护共享资源

同一进程的线程能访问同一份可变对象。假设多个线程都执行 `counter += 1`，这实际包含读取、计算和写回；线程可能在这些步骤之间交错，形成**竞态条件**。看到一次运行结果正确，或认为 GIL 会替业务操作自动加锁，都不能证明代码安全。

用同一把 `Lock` 包住所有读写共享计数器的代码：

```python
from threading import Lock, Thread

counter = 0
counter_lock = Lock()


def increment_many() -> None:
    global counter
    for _ in range(1000):
        with counter_lock:
            counter += 1  # 读取和写回作为一个临界区


workers = [Thread(target=increment_many) for _ in range(4)]
for worker in workers:
    worker.start()
for worker in workers:
    worker.join()

print(counter)  # 4000
```

- **`Lock()`**
  - **创建实例参数**：不需要参数；新锁初始为未锁定状态。
  - **实例调用方法**
    - `with counter_lock:`：进入代码块时获取锁，离开时自动释放；即使代码块抛出异常也会释放。这是最常用、最不容易漏掉释放操作的写法。
    - `counter_lock.acquire(blocking=True, timeout=-1)`：显式获取锁。默认等待到获取成功；仅在需要非阻塞或限时等待时才传入参数。
    - `counter_lock.release()`：释放锁。通常不要手动配对调用，除非使用 `try/finally` 保证释放。
    - `counter_lock.locked()`：查看锁当前是否锁定，适合观察或调试；不能用“先检查未锁定，再修改数据”代替加锁，因为检查与修改之间仍可能被其他线程插入。
- 一把锁只保护遵守同一加锁规则的代码。只给部分读写加锁，其他代码仍能造成竞态。
- 临界区尽量短；不要拿着锁等待网络、文件或模型响应，否则其他线程也会一直等。

这里的 `threading.Lock` 保护同一进程中线程共享的数据。不同进程的普通变量彼此独立；只有通过共享内存等方式共享状态时，才需要考虑 `multiprocessing.Lock`。若只是传递任务或结果，优先使用队列，通常更容易理解和维护。

#### `RLock`、死锁与锁的边界

`RLock` 是可重入锁：同一线程已经持有它时，可以再次获取；普通 `Lock` 不允许同一线程在未释放前再次获取。只有嵌套调用确实会重复获取同一把锁时，才需要 `RLock`。

```python
from threading import RLock

history_lock = RLock()


def update_one_message() -> None:
    with history_lock:
        print("更新一条消息")


def update_conversation() -> None:
    with history_lock:
        # 这里调用的函数也会获取 history_lock；RLock 允许同一线程重入。
        update_one_message()


update_conversation()
```

- **`RLock()`**
  - **创建实例参数**：不需要参数。
  - **实例调用方法**：支持 `with history_lock:`、`acquire()` 和 `release()`。同一线程每获取一次，都必须对应释放一次；优先用 `with` 管理。

**死锁**是线程彼此等待对方持有的锁，导致谁都无法继续。例如线程 A 持有锁 1 等锁 2，而线程 B 持有锁 2 等锁 1。可以这样降低风险：

- 让临界区短小，不在持锁时做慢速 I/O 或等待 `Future.result()`。
- 需要多把锁时，所有代码按同一顺序获取。
- `RLock` 只解决同一线程重复获取同一把锁的问题，不能解决线程之间互相等待。
- 锁只在当前进程中协调线程；多个 Web Worker 进程各自有独立的锁和内存。

#### `Queue`：生产者与消费者

队列让生产者放入任务、让消费者取出任务，避免双方直接操作同一份可变列表。`queue.Queue` 用于同一进程中的线程；`multiprocessing.Queue` 用于进程间传递数据。

```python
from queue import Queue
from threading import Thread

jobs: Queue[str | None] = Queue()


def worker() -> None:
    while True:
        job = jobs.get()
        try:
            if job is None:  # 用特殊值通知消费者退出
                return
            print(f"处理任务：{job}")
        finally:
            jobs.task_done()


worker_thread = Thread(target=worker, name="job-worker")
worker_thread.start()
for job in ("生成缩略图", "发送通知"):
    jobs.put(job)
jobs.join()       # 等待已入队的任务都调用 task_done()
jobs.put(None)    # 送入退出信号
worker_thread.join()
```

- **`queue.Queue(maxsize=0)`**
  - **创建实例参数**：`maxsize` 是队列容量上限；`0` 表示不设上限。设置正数后，队列满时 `put()` 默认会等待消费者取出任务。
  - **实例调用方法**
    - `jobs.put(item, block=True, timeout=None)`：放入一项；队列已满时默认等待。
    - `jobs.get(block=True, timeout=None)`：取出一项；队列为空时默认等待。
    - `jobs.task_done()`：标记最近一次 `get()` 取出的任务已处理；每次 `get()` 都应对应一次调用，包括示例中的退出信号。
    - `jobs.join()`：等待所有已入队任务都被标记完成；若消费者忘记调用 `task_done()`，这里会一直等待。

线程队列和进程队列的作用相似，但适用范围不同：

| 队列 | 适用范围 | 完成通知 |
|---|---|---|
| `queue.Queue` | 同一进程中的线程 | 支持 `task_done()` 和 `join()` 跟踪任务完成 |
| `multiprocessing.Queue` | 不同进程之间 | 可用 `put()` 和 `get()` 传递可序列化的数据；没有 `task_done()` 和 `join()` |

下面让子进程通过 `multiprocessing.Queue` 把结果送回主进程：

```python
from multiprocessing import Process, Queue


def calculate(result_queue) -> None:
    result_queue.put(5 * 5)


def main() -> None:
    results = Queue()
    worker = Process(target=calculate, args=(results,))
    worker.start()
    result = results.get()  # 等待子进程发送结果
    worker.join()
    print(result)


if __name__ == "__main__":
    main()
```

#### `Event`：状态通知

`threading.Event` 适合在线程间广播一个简单状态，例如“准备好了”或“请停止”。它是一个可等待的布尔标记，不记录发生了多少次通知。`multiprocessing.Event` 提供相似的用法，可用于进程间通知。下面的示例使用 `threading.Event`：

```python
from threading import Event, Thread

ready = Event()


def wait_until_ready() -> None:
    print("工作线程等待通知")
    ready.wait()
    print("收到通知，开始工作")


worker_thread = Thread(target=wait_until_ready)
worker_thread.start()
ready.set()
worker_thread.join()
```

- **`threading.Event()`**
  - **创建实例参数**：不需要参数；初始状态为未设置。
  - **实例调用方法**
    - `ready.set()`：设置标记；之后调用 `wait()` 的线程会继续运行。
    - `ready.wait(timeout=None)`：等待标记被设置；可选 `timeout`。标记已设置或等待期间收到设置通知时返回 `True`，超时则返回 `False`。
    - `ready.is_set()`：读取当前标记状态。
    - `ready.clear()`：清除标记，让后续等待重新阻塞。

### asyncio 与线程协作

异步任务通常由事件循环调度；线程由操作系统调度。两者协作时要明确边界：`asyncio.to_thread()` 从协程中把同步函数交给线程池，`asyncio.Lock` 则保护同一事件循环中的协程任务，不用于协调操作系统线程。

#### 用 `asyncio.to_thread()` 调用同步函数

异步路由如果直接调用同步网络客户端、同步 RAG 链或其他阻塞函数，会卡住事件循环线程。能用原生异步接口时优先用它；只有同步接口无法替换时，再考虑 `asyncio.to_thread()`。

```python
import asyncio
import time


def legacy_lookup(query: str) -> str:
    time.sleep(0.2)  # 模拟同步客户端等待网络响应
    return f"查询完成：{query}"


async def handle_request(query: str) -> str:
    return await asyncio.to_thread(legacy_lookup, query)


async def main() -> None:
    result = await handle_request("订单状态")
    print(result)


asyncio.run(main())
```

- **`asyncio.to_thread(func, /, *args, **kwargs)`**
  - **调用方式**：在协程中写 `await asyncio.to_thread(同步函数, 参数...)`；同步函数及其参数会提交到默认线程池。
  - **返回值**：返回一个可等待对象；`await` 后得到同步函数的返回值。函数抛出的异常会在等待处重新抛出。
  - **适用限制**：主要用于 I/O 密集的同步工作；在常规 CPython 中，它不会自动加速纯 Python 的 CPU 密集计算。若库已经提供异步 API，应优先直接 `await` 那个 API。

取消等待 `to_thread()` 的异步任务或等待超时，不会强制终止已经运行的线程函数；函数仍可能继续执行。应在同步客户端上配置自身的超时；需要提前停止时，让工作函数通过共享的 `threading.Event` 等机制配合退出。多个 `to_thread()` 调用可能共用默认线程池，其容量有限，也要控制并发。

#### `threading.Lock` 与 `asyncio.Lock` 的区别

两种锁保护的执行者不同，不能互换：`threading.Lock` 在获取不到时阻塞当前操作系统线程；`asyncio.Lock` 在获取不到时挂起当前 Task，让事件循环继续运行其他任务。

| 锁 | 谁在等待 | 等待时的影响 | 典型用法 |
|---|---|---|---|
| `threading.Lock` | 操作系统线程 | 获取不到时阻塞当前线程 | 多个线程共享可变对象 |
| `asyncio.Lock` | 同一事件循环中的协程任务 | 获取不到时挂起当前 Task，事件循环还能运行其他任务 | 多个协程共享同一资源 |

```python
import asyncio


async def main() -> None:
    lock = asyncio.Lock()
    shared_values: list[str] = []

    async def add_value(value: str) -> None:
        async with lock:
            shared_values.append(value)

    await asyncio.gather(add_value("A"), add_value("B"))
    print(shared_values)


asyncio.run(main())
```

- **`asyncio.Lock()`**
  - **创建实例参数**：不需要参数。
  - **实例调用方法**
    - `async with lock:`：等待获取异步锁，离开代码块时释放；适合保护同一事件循环中的共享状态。
    - `await lock.acquire()` 和 `lock.release()`：手动管理获取和释放时使用；通常优先用 `async with`。
    - `asyncio.Lock` 不是线程安全的；不要用它协调不同操作系统线程。它没有 `timeout` 参数，需要超时控制时可用 `asyncio.wait_for()` 包住等待操作。

### 启动外部程序：`subprocess`

当 Python 需要运行另一个程序，并读取它的输出或向它提供输入时，可以用 `subprocess`。命令执行完就返回时，优先用 `subprocess.run()`；需要长期运行或分阶段交互时，再用 `Popen`。

```python
import subprocess
import sys

child_code = "value = input()\nprint(f'received: {value}')"
result = subprocess.run(
    [sys.executable, "-c", child_code],  # 参数分开放入列表，不经过 shell
    input="order-status\n",
    capture_output=True,
    text=True,
    check=True,
    timeout=5,
)
print(result.stdout.strip())
```

- `subprocess.run(args, input=..., capture_output=..., text=..., check=..., timeout=...)`：启动外部程序并等待结束，返回 `CompletedProcess`。
  - `args`：程序及其参数；传入列表可避免自己拼接命令行。默认 `shell=False`。
  - `input`：传给子进程标准输入的数据；`text=True` 时可以传字符串。
  - `capture_output=True`：收集标准输出和标准错误；与它同时使用时，不要再传 `stdout` 或 `stderr`。
  - `text=True`：让输入和输出按文本处理；否则通常是字节数据。
  - `check=True`：子进程以非零状态退出时抛出 `CalledProcessError`。
  - `timeout`：等待上限，单位为秒；超时会终止并回收子进程，然后抛出 `TimeoutExpired`。
- 返回的 `CompletedProcess` 可读取 `returncode`、`stdout` 和 `stderr`。若要持续读写长时间运行的子进程，使用 `Popen`，并正确处理标准输入输出管道。

### 选择执行方式

前面已经解释各执行方式和工具，再按任务特征选择：I/O 工作主要在等待外部结果；CPU 密集工作主要在执行计算；`subprocess` 则用于启动已有的外部程序。

| 目标或问题 | 优先考虑 | 说明 |
|---|---|---|
| 网络或数据库库提供异步方法 | 直接 `await` | 等待期间事件循环可以处理其他任务 |
| 异步函数必须调用同步 I/O 接口 | `asyncio.to_thread()` | 将同步函数交给线程池，避免堵住事件循环 |
| 同步程序要并发执行多项 I/O 工作 | `ThreadPoolExecutor` | 复用有限数量的工作线程，并收集每项结果 |
| 需要手动管理一个独立的 I/O 密集同步任务 | `threading.Thread` | 建立一个工作线程；大量相似任务通常用线程池 |
| 需要手动管理一个独立的 CPU 密集任务或隔离任务 | `multiprocessing.Process` | 建立一个子进程；大量相似任务通常用进程池 |
| 纯 Python CPU 密集工作需要利用多核 | `ProcessPoolExecutor` | 多个子进程可在不同 CPU 核心并行计算 |
| 需要启动外部程序并等它结束 | `subprocess.run()` | 可提供标准输入、收集输出并检查退出状态 |
| 多台机器要分担大规模数据计算 | Hadoop、Hive 或 Spark 等分布式框架 | 由集群调度任务并汇总机器间的计算结果 |
| 多个线程共享并修改同一份数据 | `threading.Lock` | 保护进程内共享数据的读写 |
| 在线程间传递任务或结果 | `queue.Queue` | 线程安全的生产者—消费者队列 |
| 在进程间传递任务或结果 | `multiprocessing.Queue` | 将数据放入进程安全队列传递 |
| 在线程或进程间通知简单状态 | `threading.Event` 或 `multiprocessing.Event` | 用已设置/未设置状态通知其他执行者 |
| 多个服务器进程或实例要共享业务状态 | 数据库、Redis 等进程外存储 | 进程内的锁不能协调不同服务器进程 |

### Web 服务中的并发问题与排查

#### 常见问题

| 问题 | 可能表现 | 处理方式 |
|---|---|---|
| 在 `async def` 路由里直接调用同步模型链 | 一个慢调用期间，其他请求也变慢 | 优先用模型库的异步方法；没有时把同步调用交给 `asyncio.to_thread()` |
| 多个首请求同时初始化昂贵服务 | PDF 索引或客户端被重复创建 | 用 `threading.Lock` 保护进程内首次初始化；多进程之间仍各自初始化 |
| 只给部分共享数据加锁 | 偶尔丢数据或结果不一致 | 确认每条读写路径都遵守同一同步规则；复杂共享状态可改用数据库或队列 |
| 请求等待外部服务时一直持有锁 | 其他线程排队，吞吐量下降 | 缩短临界区；把慢速调用移到锁外 |
| 把请求中的数据库 Session 传入工作线程 | 事务边界和对象使用时机难以控制 | 让异步数据库读写留在请求协程中，只把普通数据传给同步工作函数 |
| 线程池工作长期不结束 | 新任务排队，服务响应越来越慢 | 配置下游请求超时，限制并发，记录运行时间和错误 |

典型异步请求流程可以是：**异步读取数据库 → 用 `asyncio.to_thread()` 调用同步模型链 → 异步保存结果**。这样数据库 Session 留在请求的异步流程中，线程只接收已准备好的普通数据。SQLAlchemy 的 `Session` 不应由多个线程并发共享；`AsyncSession` 也不应由多个并发任务共享，各自使用独立的 Session 和事务。

#### 避免多线程重复初始化服务

多个线程同时发现服务尚未创建时，可能各自创建一次。用同一把锁保护检查和创建，进入锁后再次检查：

```python
from threading import Lock

_service = None
_service_lock = Lock()


def create_service():
    return object()  # 示例中用轻量对象代替昂贵的服务构建


def get_service():
    global _service
    if _service is None:
        with _service_lock:
            if _service is None:  # 等锁期间其他线程可能已创建
                _service = create_service()
    return _service
```

外层检查让已初始化的调用直接返回；内层检查防止等待锁的线程重复创建。初始化代码可能耗时，其他首次调用会等待；该模式只保证当前进程内的创建过程，不保证创建出的服务本身支持并发调用。若异步路由直接执行同步初始化，初始化仍会阻塞事件循环；可在应用启动时初始化，或在线程中执行整个同步初始化调用。

进程内锁只协调一个进程里的线程。若部署多个 Uvicorn Worker 或多个服务器实例，涉及跨进程唯一性、配额或任务抢占时，应使用数据库约束、Redis 等共享机制，不能依赖 `threading.Lock`。

#### 并发问题排查

排查并发问题时，可以依次问：

1. 当前代码是在事件循环、操作系统线程还是进程中运行？
2. 被等待的函数是原生异步函数，还是会阻塞的同步函数？
3. 是否有多个执行者读写同一份可变数据？如果有，每条读写路径是否都受保护？
4. 是否在持锁时等待网络、数据库、队列或另一个 Future？
5. 锁和数据是否只在一个进程内有效？部署多个 Worker 后是否仍满足业务要求？
6. 外部调用、线程池任务和应用关闭是否都有超时与错误处理？

### 参考资料

线程、进程、子进程、线程池、进程池和队列的行为以对应官方文档为准。

- [Python 3.11：threading](https://docs.python.org/3.11/library/threading.html)
- [Python 3.11：multiprocessing](https://docs.python.org/release/3.11.11/library/multiprocessing.html)
- [Python 3.11：concurrent.futures](https://docs.python.org/3.11/library/concurrent.futures.html)
- [Python 3.11：queue](https://docs.python.org/3.11/library/queue.html)
- [Python 3.11：subprocess](https://docs.python.org/3.11/library/subprocess.html)
- [Python 3.11：asyncio 在工作线程中运行同步代码](https://docs.python.org/3.11/library/asyncio-task.html#running-in-threads)
- [Python 3.11：asyncio 同步原语](https://docs.python.org/3.11/library/asyncio-sync.html)
- [SQLAlchemy 2.0：AsyncSession 与并发任务](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html#using-asyncsession-with-concurrent-tasks)

## 使用 uv 搭建和运行 Python 项目

以下示例适用于直接运行脚本的小型应用。先进入准备作为项目根目录的空文件夹，并确保已安装 uv。

### 1. 初始化项目并选择 Python 版本

在项目文件夹中执行：

```bash
uv init --no-package --python 3.11
```

这会创建一个适合直接运行脚本的简单项目：`main.py` 是示例程序，`pyproject.toml` 保存项目配置，`.python-version` 记录 uv 默认使用的 Python 版本，`README.md` 用来写项目说明。

命令中的两个选项可以这样理解：

- `--no-package`：先不配置项目打包和安装，适合从 `main.py` 开始学习。
- `--python 3.11`：按 Python 3.11 初始化，并在 `pyproject.toml` 中设置最低版本要求（通常为 `>=3.11`，即 3.11 或更高版本）。uv 默认会生成 `.python-version`，因此通常不必马上再运行 `uv python pin 3.11`。以后要更改默认版本时，再运行 `uv python pin <版本号>`，例如 `uv python pin 3.12`。

电脑上没有 Python 3.11 也不用担心：uv 默认会在需要时自动下载。若想提前安装，可以运行 `uv python install 3.11`。

刚入门时先用上面的命令即可。以后要创建带有打包配置的标准应用，可使用 `uv init`；要制作供其他项目安装和复用的 Python 库，再使用 `uv init --lib`。

### 2. 添加依赖

```bash
uv add langchain-chroma
```

`uv add` 会将依赖写入 `pyproject.toml`，更新锁文件 `uv.lock`，并同步项目虚拟环境。后续添加其他依赖时，继续使用 `uv add <包名>`。

### 3. 同步环境

```bash
uv sync
```

`uv sync` 根据项目配置和锁文件创建或更新虚拟环境。添加依赖时 uv 通常会自动完成同步；克隆项目后运行此命令，可安装项目所需依赖并准备开发环境。

### 4. 运行代码

```bash
uv run main.py
```

`uv run` 会在项目环境中运行代码，并在运行前检查并同步环境；通常无需手动激活虚拟环境。

协作开发时，将 `pyproject.toml` 和 `uv.lock` 提交到版本控制中，以便团队使用一致的依赖版本；不要提交虚拟环境目录 `.venv`。

### 5. 父项目包含子项目

一个目录里可以包含多个 Python 项目。通常，每个项目根目录有自己的 `pyproject.toml`；但文件夹嵌套不等于它们自动共用依赖环境、锁文件或 Python 导入路径。

当前仓库可简化为：

```text
lm-ai-future/                         父项目根目录
├── .env
├── pyproject.toml                     父项目使用 uv
├── core/
│   ├── __init__.py
│   └── config.py
└── study/day5-langchain-chat-model/
    └── 02-langserve/                  子项目目录
        ├── pyproject.toml
        └── app/
            ├── __init__.py
            └── server.py
```

#### 父项目启动

父项目是学习脚本集合，没有统一的服务入口。先进入父项目目录并同步依赖，再运行需要的脚本。例如运行 `study/test.py`：

Git Bash：

```bash
cd /d/LM/lm-ai-future
uv sync
uv run python study/test.py
```

PowerShell：

```powershell
Set-Location 'D:\LM\lm-ai-future'
uv sync
uv run python study/test.py
```

#### 子项目启动

从子项目目录启动时：

1. **工作目录**：进入子项目目录，以便找到 `app.server`。
2. **Python 导入和配置**：将父项目根目录加入 `PYTHONPATH`，使 `import core.config` 能找到父项目的 `core`。`PYTHONPATH` 只负责导入路径；父项目的 `core/config.py` 调用 `load_dotenv()`，导入时会加载父目录中的 `.env`。
3. **uv 运行环境**：设置 `UV_PROJECT`，使用父项目的 uv 环境和锁文件，无需每次指定 `--project`。父项目已将 `langchain-cli` 添加为开发依赖，默认 `uv sync` 会安装它；`langchain serve` 通过 Uvicorn 启动服务。
4. **环境变量范围**：`PYTHONPATH` 和 `UV_PROJECT` 只对当前终端会话及其子进程生效。`UV_PROJECT` 会影响当前终端后续的 uv 命令；切换到其他项目时，可在 Git Bash 中运行 `unset UV_PROJECT`，或在 PowerShell 中运行 `Remove-Item Env:UV_PROJECT`。
5. **版本差异**：使用父项目环境不会按子项目配置安装或检查依赖，需确认子项目代码兼容父项目的依赖版本。当前父项目要求 `langchain>=1.3.18`、`langchain-openai>=1.6.0`，子项目则限制为 `langchain 0.3.x`、`langchain-openai 0.2.x`。
6. **Workspace 与独立运行**：uv workspace 成员共享锁文件并一起解析依赖，现有版本约束冲突，不能直接放在同一个 workspace 中。子项目仍是 Poetry 格式；若希望它独立使用 `uv sync`，应先迁移项目配置，再运行 `uv lock` 和 `uv sync`。

Git Bash：

```bash
cd /d/LM/lm-ai-future/study/day5-langchain-chat-model/02-langserve
export PYTHONPATH='D:/LM/lm-ai-future'
export UV_PROJECT='D:/LM/lm-ai-future'
uv run langchain serve --port=8000
```

PowerShell：

```powershell
Set-Location 'D:\LM\lm-ai-future\study\day5-langchain-chat-model\02-langserve'
$env:PYTHONPATH = 'D:\LM\lm-ai-future'
$env:UV_PROJECT = 'D:\LM\lm-ai-future'
uv run langchain serve --port=8000
```

### 6. 环境变量

#### 1. 环境变量是什么

环境变量是程序运行时可以读取的配置，由名称和值组成。例如：

```text
LEARNING_APP_ENV=development
```

这里 `LEARNING_APP_ENV` 是名称，`development` 是值。程序可以根据名称取到这个值，而不必把所有配置写死在代码中。比如，同一份代码可以在开发和生产环境使用不同的服务地址或密钥。

环境变量属于进程。程序启动时通常会继承父进程的环境变量，因此可以先在终端设置，再从同一个终端启动 Python 程序。Python 读取到的环境变量值是字符串。

#### 2. 读取环境变量

Python 中的 `os.getenv()` 和 `os.environ` 都可以读取当前进程的环境变量，读取相同名称时，获取的是同一个值。

| 对比 | `os.getenv()` | `os.environ` |
| --- | --- | --- |
| 作用 | 读取环境变量 | 读取和设置环境变量 |
| 变量不存在时 | 返回 `None`，也可以指定默认值 | 使用 `os.environ["名称"]` 会抛出 `KeyError`；使用 `.get()` 可以指定默认值 |

例如，先设置变量，再分别读取：

```python
import os

os.environ["LEARNING_APP_ENV"] = "development"
print(os.getenv("LEARNING_APP_ENV"))
print(os.environ["LEARNING_APP_ENV"])
```

两次都会输出 `development`。如果只读取并提供默认值，`os.getenv("名称", "默认值")` 和 `os.environ.get("名称", "默认值")` 的效果相同。

#### 3. 环境变量设置方式

##### 3.1 在终端临时设置

适合临时运行或调试。以下命令在项目目录中执行，使用 `os.getenv()` 读取刚设置的变量。

Git Bash：

```bash
export LEARNING_APP_ENV='development'
uv run python -c "import os; print(os.getenv('LEARNING_APP_ENV', 'not-set'))"
```

PowerShell：

```powershell
$env:LEARNING_APP_ENV = 'development'
uv run python -c "import os; print(os.getenv('LEARNING_APP_ENV', 'not-set'))"
```

运行后输出：

```text
development
```

`python -c` 用于直接运行后面的 Python 代码。`os.getenv("名称", 默认值)` 根据名称读取环境变量：不存在时返回默认值；不提供默认值时返回 `None`。如果变量存在但值为空字符串，不会使用默认值。

这种设置只影响当前终端和之后从它启动的进程，不会永久修改系统配置，也不会改变已经运行的其他程序。用完后可在 Git Bash 中执行 `unset LEARNING_APP_ENV`，或在 PowerShell 中执行 `Remove-Item Env:LEARNING_APP_ENV`。

##### 3.2 在 Python 代码中设置

`os.environ` 是当前 Python 进程的环境变量映射，可以像字典一样设置和读取：

```python
import os

os.environ["LEARNING_APP_ENV"] = "test"
print(os.environ["LEARNING_APP_ENV"])
```

输出：

```text
test
```

通过 `os.environ["名称"]` 读取不存在的变量会抛出 `KeyError`；不确定变量是否存在时，可以使用 `os.environ.get("名称")` 或前面的 `os.getenv()`。

代码中设置的值只影响当前 Python 进程及之后继承它的子进程，不会反向修改启动程序的终端，也不会写入 `.env` 文件。

##### 3.3 通过 `.env` 文件设置

适合保存项目本地需要的多项配置。`.env` 是普通文本文件；仅创建文件并不会让 Python 自动读取，需要由程序或启动工具加载。

在项目根目录的 `.env` 中添加：

```dotenv
LEARNING_APP_ENV=development
```

如果项目尚未安装 `python-dotenv`，在项目目录执行：

```bash
uv add python-dotenv
```

假设 `main.py` 和 `.env` 在同一目录，使用 `load_dotenv()` 加载后，再用 `os.getenv()` 读取：

```python
import os

from dotenv import load_dotenv

load_dotenv()
print(os.getenv("LEARNING_APP_ENV", "not-set"))
```

在项目目录运行 `uv run main.py`。如果终端没有设置同名变量，输出为 `development`。

- `load_dotenv()` 会自动查找并加载 `.env` 中的变量。
- 已存在同名环境变量时，默认不覆盖。
- 包含真实密钥的 `.env` 不要提交到 Git。

#### 4. 测试与生产环境配置

测试环境和生产环境通常运行相同的代码，但分别使用自己的配置，例如测试数据库和生产数据库、各自的 API 密钥。

**本地指定配置文件**

例如，在本地准备 `.env.test`，下面的值只是占位示例：

```dotenv
APP_ENV=test
DEEPSEEK_BASE_URL=填写模型服务地址
DEEPSEEK_API_KEY=填写测试使用的密钥
DB_PASSWORD=填写测试数据库密码
```

**可以指定文件**，再读取其中的变量：

```python
import os

from dotenv import load_dotenv

load_dotenv(".env.test")
api_key = os.getenv("DEEPSEEK_API_KEY")
db_password = os.getenv("DB_PASSWORD")
```

读取后，分别将密钥和密码传给模型、数据库客户端。

- `APP_ENV=test` 只是标识，不会自动选择文件或切换数据库；`.env.test` 等非默认文件需显式指定，相对路径以工作目录为准。
- 当前项目导入 `core/config.py` 时可能加载默认 `.env` 补充缺失变量；`load_dotenv()` 默认不覆盖已有同名变量，注意避免配置混用。

**生产环境与安全**

- 生产密钥通常由部署平台管理，**再注入服务进程**，程序通过 `os.getenv()` 读取；流水线变量需通过部署配置提供给服务。也可以使用受控文件或密钥服务，但需要按对应方式读取。
- 测试和生产使用各自的账号、数据库和密钥；不要将真实密钥提交到 Git 或写入日志。
- 当前父项目未忽略 `.env.test`；已跟踪的文件不会因新增忽略规则自动移除，泄露的密钥应撤销并更换。

# 入门

https://www.modb.pro/db/1881156671699955712

## 机器学习

- 是人工智能的一个分支，指通过算法和统计模型从数据中自动**学习规律**，并利用这些规律进行预测或决策。
- 核心思想：从数据中提取特征并建立模型。

### 深度学习

- 是机器学习的一个子领域，基于人工神经网络（ANN）的结构和算法。
- 核心思想：通过多层神经网络（通常称为"深度"网络）自动学习数据的高层次特征。

### 总结

| 特性           | 机器学习                         | 深度学习                           |
| :------------- | :------------------------------- | :--------------------------------- |
| **特征工程**   | 需要手动设计和提取特征           | 自动从数据中学习特征               |
| **模型复杂度** | 模型较简单（如线性回归、SVM 等） | 模型复杂（多层神经网络）           |
| **数据需求**   | 数据量较小也能有效工作           | 需要大量数据才能发挥优势           |
| **计算资源**   | 对计算资源要求较低               | 对计算资源要求较高（GPU 加速）     |
| **应用场景**   | 结构化数据（如表格数据）         | 非结构化数据（如图像、语音、文本） |

## 自然语言处理（NLP）

‌自然语言处理（NLP）是人工智能领域的重要分支‌，旨在使计算机能够理解、解释和生成人类语言，实现人机之间的自然交互。其核心任务包括语言翻译、情感分析、文本生成等，广泛应用于机器翻译、问答系统、聊天机器人等领域





## Token

> **通常情况下，中文比英文更节省token。**

Token是指在自然语言处理（NLP）模型中，输入文本被分割成的最小单位（通常是单词、子词或字符），这些单位被称为 **Token**。

1个英文字符≈0.3个token。1个中文字符≈0.6个token。

1 个 token 对应字符数

| **英文** | 约 **3.3 个字符** |
| -------- | ----------------- |
| **中文** | 约 **1.7 个字符** |

### 原理

![image-20260319151537544](img/AI/image-20260319151537544.png)

- 在大语言模型（如 GPT 系列、BERT 等）中，输入文本会被分词器（Tokenizer）拆分为 Token 序列。
- 分词器会根据预定义的词汇表（Vocabulary）将文本映射为对应的 Token ID，这些 ID 是模型可以理解的数字表示。

假设我们有以下文本：

```
Hello, how are you doing today?
```

**分词过程**

1. 使用分词器将文本拆分为 Token：

   ```
   ["Hello", ",", "how", "are", "you", "doing", "today", "?"]
   ```

2. 将每个 Token 映射为 Vocabulary 中的唯一 ID：

   ```
   [123, 456, 789, 1011, 1213, 1415, 1617, 1819]
   ```

**输入到模型**

- 模型接收到的是 Token ID 序列 `[123, 456, 789, 1011, 1213, 1415, 1617, 1819]`。
- 模型通过分析这些 Token 的关系和上下文生成输出。

### 作用

- **表示输入信息**：上下文 Token 是模型接收输入的主要形式。模型通过分析这些 Token 的序列来理解输入内容。
- **控制上下文长度**：模型对上下文 Token 的数量有限制（例如 GPT-3 的最大上下文长度为 2048 Token，GPT-4 支持更长的上下文，如 32K Token）。
- **生成输出**：模型基于输入的上下文 Token 生成新的 Token 序列作为输出。

### context

**大模型每次处理任务时所接收到的信息总和**

![image-20260319151839874](img/AI/image-20260319151839874.png)

> 虽然现代模型支持 128K 甚至 192K 的上下文长度，但在编码场景下，这些上下文往往仍然不足。像Claude Code这类的工具，在上下文做了很多优化（后续会分享一些），但是上下文越长，**AI 生成代码出现幻觉的概率就越高**，后续修正过程会消耗更多资源。

- **影响模型性能**：**上下文 Token 的数量决定了模型能够"记住"多少信息。**更多的 Token 意味着模型可以利用更丰富的上下文进行推理。
- **成本因素**：上下文 Token 越多，计算资源需求越高，使用成本也越高。
- **应用场景**：对于需要处理长文档的任务（如法律文件分析、科学论文总结），支持更多上下文 Token 的模型更具优势。

### context window

大模型的Context最多能够存储的Token量

## 技术栈和流程架构

### 全景图

```
┌─────────────────────────────────────────────────────┐
│                     前端层                           │
│  Next.js 14+  │  Vercel AI SDK  │  TypeScript       │
│  流式渲染 UI  │  Agent 可视化   │  管理后台          │
├─────────────────────────────────────────────────────┤
│                     API 层                           │
│  FastAPI（Python）  │  Next.js API Routes（JS）     │
├─────────────────────────────────────────────────────┤
│                    Agent 框架层                       │
│  LangChain  │  LangGraph  │  CrewAI  │  AutoGen     │
├─────────────────────────────────────────────────────┤
│                   基础设施层                          │
│  LLM API（OpenAI/DeepSeek/Claude）                  │
│  向量数据库（Pinecone/Milvus/Chroma）                │
│  工具 API（搜索/天气/Git/网页爬取）                   │
└─────────────────────────────────────────────────────┘
```

## 问题

- 回滚怎么实现
- loop怎么实现


#  LLM

## LLM 概述

### 定义

LLM（大语言模型）是一类基于深度学习的人工智能模型，旨在处理和生成自然语言文本。通过在大规模文本数据上进行训练，大语言模型能够理解并生成与人类语言相似的文本，执行各类自然语言处理任务。

### 应用场景

大语言模型具有强大的泛化能力，能够处理多种任务。典型的应用场景包括：

- 文本生成
- 机器翻译
- 摘要生成
- 对话系统
- 情感分析

## LLM 的训练与使用

### 训练阶段

#### 预训练阶段

模型在大规模未标注文本数据上进行自监督学习，学习通用的语言表示。

#### 微调阶段

模型在特定任务的标注数据上进行有监督学习，调整模型参数以适应具体任务需求。

### 基于 LLM 的 Agent 框架

#### 核心组件

- **LLM**：对标人类大脑，思考如何解决问题、给出怎样的回答。
- **记忆**：包含长期记忆与短期记忆。即智能体使用的历史记录、系统数据，以及智能体执行过程中产生的各种中间信息。
- **规划技能**：涵盖提示词编排、意图理解、任务分解、自我反思。
- **工具使用**：智能体在执行任务中可能会使用到的各种工具接口。

## 整体架构概览

### 架构流程

LLM 的整体架构流程为：Tokenizer（分词器）→ Embedding（嵌入层）→ Transformer（核心处理层）→ Output（输出层）。

#### Tokenizer（分词器）

将输入文本切分成 Token，并为每个 Token 分配唯一整数 ID。不同模型使用不同的 Tokenizer 规则。

#### Embedding（嵌入层）

将 Token ID 转换为高维向量，赋予语义含义。维度越多，表示越复杂细致。同时编码位置信息。

#### Transformer（核心处理层）

作为 LLM 的大脑，通过 Self-Attention 机制让 Token 之间相互"交流"，计算注意力权重。输入 Embedding 被转化为 Q（Query）、K（Key）、V（Value）三种形态，通过矩阵运算理解上下文语境。

#### Output（输出层）

将 Transformer 处理后的结果转化为概率分布，预测下一个最可能出现的 Token。

## 训练阶段的底层计算（Training）

### 什么是训练

#### 训练过程

训练时，模型一次性看到完整的上下文序列，并行计算所有位置的预测。训练过程会把不同 token 同时出现的概率存入"神经网络"文件。保存的数据就是"参数"，也叫"权重"。大模型阅读了人类说过的所有的话，这就是"机器学习"。

### Causal Mask 的作用

#### 实现机制

在训练时，使用因果掩码（Causal Mask）确保模型只能看到当前位置及之前的 Token，不能看到未来的 Token。

- **实现方式**：在注意力得分矩阵上，将上三角部分（未来位置）设置为负无穷，经过 softmax 后对应位置概率为 0。
- **目的**：这样训练出来的模型才能正确地进行自回归生成。

## 推理阶段的底层计算（Inference）

### 什么是推理

#### 推理过程

给推理程序若干 token，程序会加载大模型权重，算出概率最高的下一个 token 是什么。用生成的 token 再加上上文，就能继续生成下一个 token。以此类推，生成更多文字。

### 推理 ≠ 训练

#### 核心区别

- 训练时是并行计算所有位置，推理时是逐个 Token 生成。
- 训练需要完整序列和标签，推理只需要前面的上下文。

## 自回归与注意力机制（Autoregressive & Attention）

### 自回归的本质

#### 串行生成特性

自回归（Autoregressive）模型的本质是：生成第 n+1 个 Token 时，模型需要把前面所有内容（提示词 M 个 + 已输出 n 个）都当作输入重新计算一遍，才能预测下一个词。因为下一步必须依赖上一步的结果，所以无法并行，只能串行。

#### 具体过程

- 生成第 1 个 Token 时：输入 = M 个提示词 Token
- 生成第 2 个 Token 时：输入 = M + 1 个 Token
- 生成第 3 个 Token 时：输入 = M + 2 个 Token
- ...
- 生成第 n+1 个 Token 时：输入 = M + n 个 Token

### 注意力机制：Q/K/V 的含义

#### 核心概念

- **Q（Query）**：当前 Token 的"查询"，表示"我想找什么"。
- **K（Key）**：每个 Token 的"索引键"，表示"我有什么线索"。
- **V（Value）**：每个 Token 的"实际内容"，表示"我的内容是什么"。

#### 计算逻辑

通过计算 Q 和所有 K 的相似度，得到"该关注谁"的权重（softmax 归一化），再对 V 做加权求和，得到"结合上下文后的新表示"。Multi-head 就是并行做多组注意力，让模型能同时学到多种关系（语法、指代、主题等）。

### Causal Mask 原理

#### 保证因果性

在自回归推理时，Causal Mask 确保每个位置只能关注到自身及之前的位置。

- **实现**：在注意力计算时，对当前行之后的位置（未来位置）的得分设为负无穷，使 softmax 后概率为 0。
- **作用**：这保证了推理时的因果性——生成第 t 个 Token 时，不会"偷看"到第 t+1 个及之后的 Token。

## 推理的两个阶段：预填充 vs 解码

预填充阶段：
┌─────────────────────────────────────────┐
│  输入: [你, 好, ，, 今, 天]              │
│       ↓ 一次性并行                      │
│  Q: [q1, q2, q3, q4, q5]               │
│  K: [k1, k2, k3, k4, k5]  ← 全部算出    │
│  V: [v1, v2, v3, v4, v5]  ← 全部算出    │
│       ↓                                 │
│  Attention: 5×5 矩阵一次性算              │
│       ↓                                 │
│  输出: 5 个位置的预测 + KV Cache 存入显存 │
└─────────────────────────────────────────┘

解码阶段（生成第 6 个 Token）：
┌─────────────────────────────────────────┐
│  输入: [怎]  ← 只输入一个新 Token         │
│       ↓                                 │
│  Q: [q6]         ← 只算 1 个             │
│  K: [k1..k5] + [k6]  ← 前5个读缓存，新算1个│
│  V: [v1..v5] + [v6]  ← 前5个读缓存，新算1个│
│       ↓                                 │
│  Attention: 1×6 向量计算                  │
│       ↓                                 │
│  输出: 预测下一个 Token                   │
└─────────────────────────────────────────┘

### 预填充（Prefill）

#### 阶段概述

预填充等于首次把提示词完整过一遍模型（并行、高效），同时建立 KV Cache，为后续逐 Token 的解码铺路。

#### 在 Transformer 中的操作

把整段提示词一次性输入 Transformer，做一次完整的前向传播。所有 Token 同时算，矩阵乘法一次完成。提示词的所有 Token 并行输入，每层 Transformer 中先做注意力计算，再做前馈网络计算，同时把所有 Token 的 K、V 向量存入 KV Cache。

#### 流程示意

- 输入: [你, 好, ，, 今, 天]
- 一次性并行 → Q/K/V 全部算出 → Attention 5×5 矩阵一次性算 → 输出 5 个位置的预测 + KV Cache 存入显存

### 解码（Decode）

#### 阶段概述

每生成一个新 Token，就把它的信息喂进同一个 Transformer，再算一次前向传播，得到下一个 Token 的概率分布。如此循环，直到输出结束。

#### 在 Transformer 中的操作

每生成一个新 Token，就把这个 Token 输入 Transformer，做一次前向传播。只算新 Token 的注意力，复用之前缓存的 K/V。解码的瓶颈在显存数据传输，而非计算。

#### 流程示意（生成第 6 个 Token）

- 输入: [怎] ← 只输入一个新 Token
- Q: [q6] ← 只算 1 个
- K: [k1..k5] + [k6] ← 前5个读缓存，新算1个
- V: [v1..v5] + [v6] ← 前5个读缓存，新算1个
- Attention: 1×6 向量计算 → 输出: 预测下一个 Token

### 预填充 vs 解码 对比表

| 对比项     | 输入（Prefill） | 输出（Decode）         |
| :--------- | :-------------- | :--------------------- |
| 计算方式   | 一次性并行      | 逐个串行               |
| 计算量     | O(M)            | O(N×M + N²)            |
| GPU 利用率 | 高              | 低（显存带宽瓶颈）     |
| 计费策略   | 通常较便宜      | 通常较贵（尤其长输出） |
| 优化空间   | 可用缓存加速    | 可用投机解码等加速     |

- 输出越长，每次计算都要带上更长的上文，成本越滚越大
- 所以很多模型对超长输出**加价计费**——这不是玄学，是物理上算力成本决定的
- 这也解释了为什么 **Prompt 尽量短、输出别太长**，能明显省成本

一句话总结：**预填充可以并行、便宜；解码必须串行且成本随输出长度平方增长**，所以模型对长输出收更贵。

## KV Cache 与前缀缓存（Prompt Caching）

### 工作原理

#### 核心原理

Token 缓存（Prompt Caching / 前缀缓存）的核心原理是复用自注意力机制中计算好的 Key (K) 和 Value (V) 矩阵，也就是 KV Cache。

#### 避免重复计算（Prefill 阶段优化）

大模型在处理输入的 Prompt 时，需要进行大规模的矩阵运算来计算每个 Token 的 Q、K、V。如果多次请求拥有相同的公共前缀（如固定的 System Prompt、长代码库、长文档等），系统会将第一次计算好的各层 K 和 V 向量保存在 GPU 显存或持久化存储中。

#### 前缀匹配（Prefix Matching）

当新的请求到达时，推理引擎（如 vLLM、SGLang 或云厂商 API 后端）会检查新请求的 Token 序列是否与缓存的前缀完全一致。如果一致，则直接加载显存中现成的 KV 缓存，跳过这部分长文本的 Transformer 前向计算（Prefill 阶段），从而大幅降低首字延迟（TTFT）并显著节省算力和费用。

#### 显存占用计算

KV Cache 的显存占用计算公式：`cache_size = l × 4 × h × seq_len × bytes_per_element`（其中 l 为模型层数，h 为隐藏维度）。以 FP16 为例，Llama 2 70B 在 4096 token 序列长度下，单请求 KV Cache 约为 10.7 GB。

### 前缀匹配规则

#### 必须"完全一致"的原因

![img](https://leovan.me/images/cn/2026-04-25-how-to-save-token-for-llm/prompt-caching.avif)

Transformer 的计算具有强上下文依赖性。任何一个字符、空格、时间戳或 JSON 字段顺序的变化，都会导致 Token 化（Tokenizer）后的数值发生改变，进而引发"蝴蝶效应"，让后续所有位置的 K 和 V 矩阵计算结果全部失效（Cache Miss）。缓存是前缀匹配的，哪怕修改了一个字，后面的部分也都需要重新计算。此外，缓存通常具有一定的有效期，一般几分钟到几小时就会失效。

### 缓存命中

#### 命中机制

模型的输入除了用户的提示词以外，往往还会包含系统提示词等内容，这部分在每次模型运行的过程中都是相同的。通过提示词缓存技术可以将这段前缀提示词计算的结果保存在高速缓存中，在下次预填充的时候，如果前缀一样则直接可以把这部分结果从高速缓存中读取出来，而不需要重复计算。此时的成本仅包含缓存的存储和加载开销，对 GPU 算力几乎没有占用，因此这部分价格会很低。

### 最佳实践

#### 优化策略

- **静态前置，动态后置**：将长期不变的内容（如系统设定、角色人设、长背景文档、工具定义）放在 Prompt 的最前面；将每次都变的内容（如用户当前提问、实时时间戳、RAG 检索结果）放在最后面。
- **保持序列化稳定**：在 Function Calling 中，保持 tools 列表和 JSON 字段的顺序完全一致。
- **提示词长度要求**：提示词要够长（通常 ≥ 1024 tokens 才会开始命中）。
- **多轮对话/Agent 注意事项**：消息数组要"只追加，不改历史"；工具定义必须完全一致，顺序也要一致。

### 常见踩坑清单

#### 避坑指南

- 把时间戳/随机 ID 放在 system 开头：每次都变，等于主动让缓存失效。
- JSON 序列化不稳定：同一份 tool schema 如果字段顺序、空格、换行变化，token 序列可能变 → miss。
- 指令在每次请求里微调一两个字：看似小改动，可能让前 1024 tokens 出现差异，直接从"高命中"变成"全 miss"。

### 缓存有效期

#### 各平台策略

- **Azure OpenAI**：缓存通常在空闲 5–10 分钟清理，最晚 1 小时内移除。
- **OpenAI**：提供 prompt_cache_retention（默认 in_memory，也可选 24h 做更长保留）。
- **Anthropic Claude**：通过在特定内容块上标注 cache_control 来启用/控制缓存。

### PagedAttention

#### 内存分页思想

vLLM 提出的 PagedAttention 借鉴操作系统的虚拟内存分页思想，将 KV Cache 切分为固定大小的 Block（通常每块容纳 16 个 token 的 KV 数据）。

#### 优势与性能

- **效果**：按需分配无内部碎片；Block 大小统一消除外部碎片；相同前缀的多个请求可直接映射到同一组物理 Block，实现零成本共享。
- **写时复制（Copy-on-Write）**：多个请求初始共享只读的物理 Block，当某请求在共享前缀后发生分叉时才复制对应 Block。
- **性能提升**：vLLM vs HuggingFace Transformers 吞吐提升 14×–24×；PagedAttention 将可用显存利用率提升至 90% 以上。

### RadixAttention

#### 压缩前缀树

SGLang 和较新版本的 vLLM 将请求前缀组织为 Radix 树（压缩前缀树），节点存储对应的 KV Block。新请求到达时沿树匹配最长公共前缀，自动复用缓存块。吞吐量最多提升 6.4 倍。

### 实际应用场景

#### 典型用例

- **多轮对话（Chatbot）**：前 20 轮的历史记录就是"Cached Token"。
- **文档问答（RAG）**：上传 PDF 后，只要文件没变，第二个问题开始就不需要重新处理。
- **代码助手（Coding Agent）**：将整个项目的代码库结构作为 Prompt，适合缓存。
- **角色扮演/Agent**：复杂的 System Prompt 通常很长且固定，缓存后每次调用都极快。

## 成本对比与优化建议

### 为什么输出比输入贵

#### 计算量分析

因为历史上下文常常会被反复带上重新计算。

- 算第 n+1 个 Token 的计算量 = (M + n) × P（P 为模型参数规模，M 为提示词长度，n 为已输出长度）
- 输出全部 N 个 Token 的总计算量 = Σ(i=1 to N) (M + i) × P = P × [N×M + N(N+1)/2] ≈ P × (N×M + N²/2)
- 总计算量中有一个 N² 的项——输出长度越长，成本呈二次方（平方级）增长，而非线性。

### 成本对比表

| 对比项     | 输入（Prefill） | 输出（Decode）         |
| :--------- | :-------------- | :--------------------- |
| 计算方式   | 一次性并行      | 逐个串行               |
| 计算量     | O(M)            | O(N×M + N²)            |
| GPU 利用率 | 高              | 低（显存带宽瓶颈）     |
| 计费策略   | 通常较便宜      | 通常较贵（尤其长输出） |
| 优化空间   | 可用缓存加速    | 可用投机解码等加速     |

### 实用建议

#### 降本策略

- Prompt 尽量短、输出别太长，能明显省成本。
- 将静态内容（System Prompt、Tools）置顶，动态内容（User Query、Time）置底，利用缓存降低输入成本。
- 缓存的输入 token 在成本上比常规输入 token 便宜 10 倍（OpenAI 和 Anthropic 数据）。
- 监控缓存命中率（Cache Hit Rate）指标，确保不是在做负优化。

### 一句话总结

预填充可以并行、便宜；解码必须串行且成本随输出长度平方增长，所以模型对长输出收更贵。

# langchain

## 依赖库

<font style="color:rgb(28, 30, 33);">LangChain 简化了LLM应用程序生命周期的每个阶段：</font>

+ **开发：使用LangChain的开源**构建模块和组件**构建您的应用程序。利用第三方集成和模板快速启动。
+ **<font style="color:rgb(28, 30, 33);">生产部署</font>**<font style="color:rgb(28, 30, 33);">：使用</font>[<font style="color:rgb(28, 30, 33);">LangSmith</font>](https://docs.smith.langchain.com/)<font style="color:rgb(28, 30, 33);">检查、监控和评估您的链，以便您可以持续优化并自信地部署。</font>
+ **部署使用**：LangServe将任何链转换为API。

<img src="https://cdn.nlark.com/yuque/0/2024/svg/2424104/1722307914551-22224519-abb1-4c70-9a19-dca2f95c805d.svg" style="zoom: 33%;" />

具体而言，该框架包括以下开源库：

| 库                      | 一句话作用             | 类比                   | 依赖谁           |
| ----------------------- | ---------------------- | ---------------------- | ---------------- |
| **langchain-core**      | 基础零件 + 拼接语法    | 乐高标准积木           | 无（地基）       |
| **langchain-community** | 第三方接口统一封装     | 转接头超市             | langchain-core   |
| **langchain-openai 等** | 最常用集成的轻量小包   | 常用转接头单独打包     | langchain-core   |
| **langchain**           | 现成的链/代理/检索骨架 | 拼好的半成品流水线     | core + community |
| **langgraph**           | 画流程图式状态机       | 带分支循环的全流程调度 | langchain-core   |
| **langserve**           | 将 Runnable 暴露为 REST API（已弃用，供旧项目参考） | 端上外卖平台 | langchain |
| **LangSmith**           | 调试/评估/监控平台     | 行车记录仪 + 仪表盘    | 独立平台         |

## Prompt Templates

### 1. 概念

Prompt Template（提示模板）用于**定义如何将固定说明、动态变量和上下文信息组合成模型输入**。它将一次性的提示词字符串转变为可复用、可维护的结构。

Prompt Templates 主要由以下核心组件构成：

- 字符串模板：将变量填充到单段文本中
- 聊天模板：将变量填充到带角色信息的消息列表中
- 消息占位符：在指定位置插入历史消息或动态消息
- Few-shot 模板：在当前输入前插入参考示例
- 示例选择器：从候选示例中动态选择相关内容
- 输出解析器：将模型输出转换为下游可使用的结构

Prompt Template 的处理过程包括：

1. 定义固定文本、消息角色和动态变量。
2. 接收变量、历史消息或参考示例。
3. 渲染为字符串提示词或消息列表。
4. 调用模型并处理模型响应。

其中，模板负责组织模型输入，聊天模型负责生成响应，输出解析器负责处理响应。Few-shot Selector 属于 Few-shot 模板的动态示例选择能力。

### 2. 支持场景

Prompt Templates 适用于需要重复使用提示结构、动态替换输入或控制模型上下文的场景：
- 文本生成：根据主题、语气或格式生成内容
- 聊天问答：区分系统指令、用户问题和对话上下文
- 历史对话：将历史消息插入当前对话的指定位置
- 少样本学习：通过参考示例约束模型的任务理解和输出格式
- 动态选例：从大量示例中选择与当前输入最相关的少量示例
- 结构化输出：将模型结果转换为字符串、列表或对象
- 多任务复用：通过变量和模板组合支持不同业务输入

当提示结构简单且只使用一次时，直接使用字符串即可；当提示需要复用、维护、组合或校验时，应优先使用模板。

### 消息对象（Message）

LangChain 使用消息对象表示对话中的不同角色和内容。常见消息类型包括：

| 消息类型            | 含义                |
| --------------- | ----------------- |
| `SystemMessage` | 系统指令，用于设定模型的行为和规则 |
| `HumanMessage`  | 用户输入              |
| `AIMessage`     | 模型生成的回复           |
| `ToolMessage`   | 工具调用返回的结果         |

`AIMessage` 不是 API 接口，而是一个用于封装模型回复的消息对象。模型调用通常返回 `AIMessage`，可以通过 `.content` 获取回复正文：

```python
from langchain_core.messages import AIMessage

message = AIMessage(content="这是模型生成的回答")
print(message)
# content='这是模型生成的回答'

print(message.content)
# 这是模型生成的回答
```

`AIMessage(...)` 返回的是一个完整的消息对象，不是普通字符串。`message.content` 是消息正文；纯文本时通常是 `str`，多模态时也可以是内容块列表。消息对象还可以包含角色、响应元数据等信息。

#### `content` 的常见形式

`content` 可以是纯文本，也可以是按顺序排列的文本和多模态内容块。常见形式如下：

| 形式 | 示例 | 用途 |
| --- | --- | --- |
| 纯文本字符串 | `HumanMessage(content="你好")` | 普通文本对话，最常用 |
| 内容块列表 | `[{"type": "text", "text": "描述图片"}, ...]` | 混合文本、图片、音频、视频或文件等内容 |

例如，下面将文字和图片放在同一条用户消息中：

```python
from langchain_core.messages import HumanMessage

message = HumanMessage(content=[
    {"type": "text", "text": "用中文描述这张图片中的天气"},
    {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,<Base64 图片数据>"}},
])
```

`image_url` 是 OpenAI 风格的图片内容块；LangChain 也提供标准化的 `image`、`audio`、`video`、`file` 等内容块。具体字段格式和支持的媒体类型取决于模型集成及模型本身，不能只凭消息构造成功就判断模型支持该输入。图片 Data URL 中的 MIME 类型应与实际图片格式一致。

模型响应的 `content` 也可能是内容块列表，而不只是字符串；需要统一处理多模态响应时，可以读取 `message.content_blocks` 获取标准化内容块。只有需要纯文本时，才应按实际响应结构提取文本。

### 提示模板 API

#### PromptTemplate

`PromptTemplate` 用于把固定说明和变量组合成一段文本。它只负责准备提示词，不会调用模型。

- `{topic}` 这类花括号内容是模板变量；调用时要提供对应的值。
- `PromptTemplate.from_template()` 适合简单模板，会根据占位符识别变量。
- 需要预先固定部分内容时，可使用：
  - `input_variables`：调用时需要提供的变量名。
  - `partial_variables`：创建模板时就提供的固定值，调用时无需重复传入。

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate(
    template="请用{style}的方式介绍{topic}。",
    input_variables=["topic"],
    partial_variables={"style": "简洁、适合新手"},
)

prompt_value = prompt.invoke({"topic": "向量数据库"})  # 只传入尚未固定的变量
print(prompt_value.to_string())  # 查看填充变量后的完整提示词
```

`invoke()` 返回 `PromptValue`。需要模型生成回答时，再把提示词交给模型；需要特定数据结构时，再接输出解析器。整体流程是：模板填充 → 模型生成 →（可选）结果解析。

#### ChatPromptTemplate

用于格式化消息列表。**每条消息包含角色和消息内容，适合聊天模型输入。**

```python
from langchain_core.prompts import ChatPromptTemplate

prompt_template = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant"),
    ("user", "Tell me a joke about {topic}"),
])

messages = prompt_template.invoke({"topic": "cats"})
```

调用后会生成系统消息和用户消息，其中用户消息中的 `{topic}` 会被输入参数替换。

#### MessagesPlaceholder

用于在消息模板的指定位置插入一组消息，适合**注入历史对话**、外部上下文或运行时消息。

```python
from langchain_core.prompts import (
    ChatPromptTemplate,
    MessagesPlaceholder,
)

prompt_template = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant"),
    MessagesPlaceholder("msgs"),
])
```

也可以使用占位符语法：

```python
prompt_template = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant"),
    ("placeholder", "{msgs}"),
])
```

传入的消息列表会按照原有顺序插入占位位置。

`msgs` 需要传入消息列表，参数名必须与 `MessagesPlaceholder("msgs")` 中的占位符名称一致：

```python
from langchain_core.messages import HumanMessage, AIMessage

messages = prompt_template.invoke({
    "msgs": [
        HumanMessage(content="我叫小明"),
        AIMessage(content="你好，小明！"),
        HumanMessage(content="我叫什么？"),
    ]
})
```

也可以使用元组简写：

```python
messages = prompt_template.invoke({
    "msgs": [
        ("human", "我叫小明"),
        ("ai", "你好，小明！"),
        ("human", "我叫什么？"),
    ]
})
```

最终消息会按照以下顺序插入：系统消息、用户消息、助手消息、用户消息。`msgs` 必须是消息列表，不能直接传入单条字符串。

#### 从 LangSmith Hub 拉取提示模板

```python
from langsmith import Client

client = Client()

# 公开提示模板应先确认来源可信，再允许拉取。
prompt = client.pull_prompt(
    "hwchase17/openai-functions-agent",
    dangerously_pull_public_prompt=True,
)
print(prompt.messages)
```

- **创建实例参数**
    - `Client()`：创建 LangSmith 客户端；本例使用默认连接配置。访问私有提示模板时还需要相应的身份凭据和权限。
- **实例调用方法**
    - `client.pull_prompt(prompt_identifier, dangerously_pull_public_prompt=True)`：从 Prompt Hub 拉取提示模板并返回 LangChain 提示模板对象。
        - 输入参数
            - `prompt_identifier`：提示模板标识；本例使用公开模板 `hwchase17/openai-functions-agent`。
            - `dangerously_pull_public_prompt`：允许通过所有者和名称拉取公开模板的开关；默认为 `False`，本例显式设为 `True`。
        - 返回值
            - 提示模板对象。本例拉取的是聊天提示模板，因此可以通过 `prompt.messages` 查看消息模板列表；其他类型的模板应使用相应的接口查看或调用。

拉取的提示应视为可执行配置，而不是普通文本。只拉取并审核可信来源的公开模板；生产环境应固定到已审核的具体版本，避免上游模板更新后行为意外改变。API 按本地锁定的 `langsmith 0.11.2` 核对。参考：[Client.pull_prompt API](https://reference.langchain.com/python/langsmith/client/Client/pull_prompt)。

#### Few-shot 模板与示例选择

##### FewShotPromptTemplate

先想一个场景：你希望模型把中文翻译成英文，而且只回答英文单词。除了直接告诉它规则，还可以先给它看两道已经答好的题，再让它回答一道新题：

```text
请把中文翻译成英文，只回答英文单词。

问题：苹果
答案：apple

问题：香蕉
答案：banana

问题：橙子
答案：
```

这里，“苹果 → apple”和“香蕉 → banana”是你提前准备的**参考示例**；“橙子”才是本次要问的问题。最后的答案留空，等待模型回答。

**Few-shot 就是“先给几个示范，再让模型做新题”。`FewShotPromptTemplate` 负责把这些文字拼好，不负责回答问题，也不会训练模型。**

它会按顺序组合开头说明、参考示例和本次的新问题：

```text
开头说明（prefix）
    + 已经答好的参考题（examples，按照 example_prompt 排版）
    + 本次的新问题（suffix，调用时填入 input）
    = 最终提示词
```

先从固定示例开始：把准备好的题全部放入 `examples`。示例较多时，可以改用 `example_selector` 自动挑选相关示例。

```python
from langchain_core.prompts import FewShotPromptTemplate, PromptTemplate

examples = [
    {"question": "苹果", "answer": "apple"},
    {"question": "香蕉", "answer": "banana"},
]

example_prompt = PromptTemplate.from_template(
    "问题：{question}\n答案：{answer}"
)

prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
    prefix="请把中文翻译成英文，只回答英文单词。",
    suffix="问题：{input}\n答案：",
    input_variables=["input"],
)

prompt_value = prompt.invoke({"input": "橙子"})
print(prompt_value.to_string())
```

- **创建实例参数**
    - `PromptTemplate.from_template(template)`：根据模板字符串创建单道参考题的格式；示例中的 `{question}` 和 `{answer}` 会从每条参考示例中取值。
    - `FewShotPromptTemplate(...)`：创建 Few-shot 提示模板。
        - `examples`：预先准备的参考示例列表，每个字典包含 `question` 和 `answer`。
        - `example_prompt`：指定每条参考示例的排版方式。
        - `prefix`：放在参考示例之前的说明文字。
        - `suffix`：放在末尾的新问题格式；示例使用 `{input}` 作为占位符。
        - `input_variables`：调用时要提供的变量名；此处对应 `suffix` 中的 `input`。
        - `example_selector`：可选的示例选择器，用于从候选示例中动态挑选；使用它时不再传入 `examples`。
- **实例调用方法**
    - `prompt.invoke(input)`：将新问题填入模板并返回 `PromptValue`。
        - 输入参数
            - `input`：字典；本例为 `{"input": "橙子"}`，其中的键要与 `input_variables` 和 `suffix` 占位符对应。
        - 返回值
            - `PromptValue`：保存拼接后的提示词；调用 `.to_string()` 可将它转换为普通字符串。

运行示例后打印的就是本节开头展示的提示词。`examples` 中的 `question`、`answer` 来自参考示例，`{"input": "橙子"}` 则是本次的新问题；各字段与对应模板占位符匹配即可，不要求示例和新问题使用相同字段名。

输出末尾仍是空的“答案：”，不会自动生成 `orange`；要得到回答，还需把提示词交给聊天模型。上述代码只拼接并打印提示词，不需要 API Key，也不会调用模型。

对照你的自动选例代码：`from_examples(examples, ...)` 接收的是**全部候选参考题**，`k=1` 表示每次最多选一道；`FewShotPromptTemplate(example_selector=example_selector, ...)` 再把选中的题和新问题拼起来。因此，`k=1` 不是“生成一个答案”，而是“挑一条参考示例”。

##### SemanticSimilarityExampleSelector

`SemanticSimilarityExampleSelector` 是**语义相似度示例选择器**：根据当前问题，从事先准备的候选示例中挑选最相关的最多 `k` 条，交给 Few-shot 模板作为参考。它不生成回答，也不负责保存聊天历史。

先区分三个对象的作用：

| 对象 | 作用 | 输入与输出 |
| --- | --- | --- |
| `SemanticSimilarityExampleSelector` | 组织示例入库和相似度检索，返回选中的示例 | 当前问题字典 → 示例字典列表 |
| `OpenAIEmbeddings` | 调用 OpenAI Embedding 接口，将文本转换为向量 | 文本 → 浮点数列表 |
| `Chroma` | 存储文本、向量和元数据，并按相似度查找 | 查询文本或向量 → 相关文档 |

###### SemanticSimilarityExampleSelector 的使用

`from_examples()` 用候选示例、Embedding 对象和向量存储类创建选择器；`select_examples()` 返回选中的示例，不会调用聊天模型生成答案。

```python
selector = SemanticSimilarityExampleSelector.from_examples(
    examples=examples,
    embeddings=embeddings,
    vectorstore_cls=Chroma,
    k=2,
    input_keys=["question"],
)

selected_examples = selector.select_examples({"question": "苹果的英文是什么？"})
```

| 参数 | 作用 |
| --- | --- |
| `examples` | 候选示例列表，每条可以包含 `question`、`answer` 等字段 |
| `embeddings` | 已创建的 Embedding 对象，例如 `OpenAIEmbeddings(...)` |
| `vectorstore_cls` | 向量存储类，例如 `Chroma`，这里传类而不是 `Chroma()` 实例 |
| `k` | 希望取出的示例数量；候选不足时不保证能取满 |
| `input_keys` | 哪些字段参与向量化和检索；这里仅比较 `question` |
| `example_keys` | 可选，限定选中后返回哪些示例字段；与控制检索字段的 `input_keys` 不同 |

不设置 `input_keys` 时，选择器默认会将示例的各字段值组合成检索文本，可能把答案也纳入相似度比较。设置为 `["question"]` 后，仅问题参与比较，但返回的示例仍可保留 `answer` 用于模板展示。

###### OpenAIEmbeddings 的作用与使用

Few-shot 示例选择器会使用 Embedding 将候选示例和当前问题转换为向量，再按相似度挑选示例。`OpenAIEmbeddings` 的通用作用、调用方式和向量返回值见 [RAG：文本向量化中的 OpenAIEmbeddings](#openaiembeddings)。这里关注它在示例选择中的用途；向量化本身不会生成回答、保存数据或执行检索。

###### Chroma 的作用与使用

在 Few-shot 示例选择中，`SemanticSimilarityExampleSelector.from_examples(..., vectorstore_cls=Chroma)` 会用 Chroma 保存候选示例并按相似度选择示例，因此不需要在这个流程里手动调用 `add_texts()`。

Chroma 作为向量存储的通用作用和完整写入、查询示例，见 [RAG：向量检索中的 Chroma](#chroma)。这里关注的是它如何配合 Few-shot 选择器；向量检索返回的是已有示例，不会生成答案或训练模型。

###### 三者协作流程

```text
创建选择器：
候选示例 → 提取 question → OpenAIEmbeddings 向量化
    → Chroma 保存向量、检索文本和完整示例元数据

使用选择器：
当前 question → OpenAIEmbeddings 向量化 → Chroma 相似度检索
    → Selector 返回示例字典列表 → FewShotPromptTemplate 格式化
    → 生成完整提示词 → 按需交给聊天模型回答
```

向量检索只负责挑选参考示例，不负责验证示例中的事实，也不会训练或修改模型参数。

##### 动态示例选择与调用示例

先安装依赖，并在运行前配置 `OPENAI_API_KEY`；若密钥放在 `.env`，必须先由程序加载它：

```bash
uv add langchain-core langchain-openai langchain-chroma python-dotenv
```

下面的示例串联选例、向量化、向量存储和提示模板。它只打印提示词，不调用聊天模型；但示例入库与选例需要调用嵌入服务。

```python
from dotenv import load_dotenv
from langchain_chroma import Chroma
from langchain_core.example_selectors import SemanticSimilarityExampleSelector
from langchain_core.prompts import FewShotPromptTemplate, PromptTemplate
from langchain_openai import OpenAIEmbeddings

load_dotenv()

examples = [
    {"question": "苹果的英文是什么？", "answer": "apple"},
    {"question": "香蕉的英文是什么？", "answer": "banana"},
    {"question": "一加一等于几？", "answer": "2"},
]

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
selector = SemanticSimilarityExampleSelector.from_examples(
    examples=examples,
    embeddings=embeddings,
    vectorstore_cls=Chroma,
    k=1,
    input_keys=["question"],
    collection_name="few_shot_learning_demo",
)

example_prompt = PromptTemplate.from_template(
    "问题：{question}\n答案：{answer}"
)

prompt = FewShotPromptTemplate(
    example_selector=selector,
    example_prompt=example_prompt,
    prefix="请参考示例，简短回答问题。",
    suffix="问题：{question}\n答案：",
    input_variables=["question"],
)

question = "苹果用英语怎么说？"
print(selector.select_examples({"question": question}))
prompt_value = prompt.invoke({"question": question})
print(prompt_value.to_string())
```

如果选中了苹果示例，生成的提示词如下；实际选例由嵌入模型和向量检索结果决定：

```text
请参考示例，简短回答问题。

问题：苹果的英文是什么？
答案：apple

问题：苹果用英语怎么说？
答案：
```

`prompt.invoke()` 会自动调用选择器，所以无需手动把 `selected_examples` 再传给模板。上面单独调用 `select_examples()` 是为了观察选例结果，会额外执行一次查询；正式使用时可省略。

候选示例是任务演示，不是当前用户的聊天记忆。要回答“我叫什么”之类的会话问题，应传入真实历史消息，而不是依赖相似示例推断用户身份。

##### 错误码与注意事项

该组件通常直接抛出运行时异常，没有统一的业务错误码。业务层可以根据实际需要封装以下错误类型：

| 错误类型 | 说明 |
| --- | --- |
| `INVALID_INPUT` | 当前输入为空，或缺少模板所需字段 |
| `INVALID_K` | `k` 不是正整数 |
| `EMBEDDING_ERROR` | Embedding 模型调用失败 |
| `VECTORSTORE_ERROR` | 向量存储初始化或检索失败 |
| `NO_MATCHED_EXAMPLES` | 没有检索到可用示例 |

相似度只表示文本在向量空间中的相关程度，不代表示例内容一定正确。示例质量、字段一致性和数据分布会影响最终结果。

### Output Parser API

OutputParser 用于接收模型输出并转换为目标格式。简单文本可以使用 `StrOutputParser`，结构化结果则应根据目标数据类型选择解析器。

| 类型 | 解析结果 | 常见解析器 |
| --- | --- | --- |
| 普通文本 | `str` | `StrOutputParser` |
| JSON 对象/数组 | `dict` / `list` | `JsonOutputParser` |
| Pydantic 模型 | 强类型对象 | `PydanticOutputParser` |
| 结构化字段 | 字段化字典 | `StructuredOutputParser` |
| 逗号分隔列表 | `list[str]` | `CommaSeparatedListOutputParser` |
| XML 文本 | 嵌套 Python 结构（`dict` / `list`） | `XMLOutputParser` |
| 自定义格式 | 任意类型 | 自定义 Runnable 或解析函数 |

#### StrOutputParser

`StrOutputParser` 用于将模型的输出转换为普通字符串。聊天模型通常返回一个 `AIMessage` 对象，解析器会提取其中的 `content` 内容，方便后续代码直接使用文本。

##### 创建实例

`StrOutputParser()` 没有需要配置的专属构造参数，直接创建实例即可。

##### 实例 API

**`invoke(input, config=None)`** 用于解析一次模型输出：

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `input` | 是 | 模型输出，通常是 `AIMessage`、`AIMessageChunk` 或普通文本；传入消息对象时解析器会提取其内容，返回 `str`。 |
| `config` | 否 | 可选的 `RunnableConfig` 运行配置，可用于传入标签、元数据或回调等跟踪信息，不改变文本解析规则。 |

```python
from langchain_core.messages import AIMessage
from langchain_core.output_parsers import StrOutputParser

parser = StrOutputParser()

model_response = AIMessage(content="这是模型生成的回答。")
result = parser.invoke(model_response)

print(result)
# 这是模型生成的回答。
```

#### JsonOutputParser

`JsonOutputParser` 用于将模型输出的 JSON 文本解析为 Python 字典或列表，适合处理结构化结果。

##### 创建实例

创建时可设置以下参数：

| 参数 | 位置 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `pydantic_object` | 构造函数 | `None` | 可选的 Pydantic 模型类。传入后，`get_format_instructions()` 会根据模型字段生成 JSON 格式说明；`JsonOutputParser` 仍返回普通 Python 数据，不创建 Pydantic 实例，也不执行字段校验。 |
| `diff` | 构造函数 | `False` | 控制流式解析结果：默认逐步产出当前 JSON 结果；设为 `True` 时产出相邻结果之间的 JSON Patch 操作。 |

##### 实例 API

**`invoke(input, config=None)`** 用于解析一次模型输出：

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `input` | 是 | 包含 JSON 内容的字符串或模型消息；解析后得到 Python 数据，常见为 `dict` 或 `list`。 |
| `config` | 否 | 可选的 `RunnableConfig` 运行配置，可用于传入标签、元数据或回调等跟踪信息。 |

**`get_format_instructions()`** 不接收参数，返回供模型参考的 JSON 格式说明；

```python
from langchain_core.messages import AIMessage
from langchain_core.output_parsers import JsonOutputParser

parser = JsonOutputParser()
print(parser.get_format_instructions())
# 输出示例：Return a JSON object.

model_response = AIMessage(
    content='{"title": "LangChain 入门", "level": "beginner"}'
)
result = parser.invoke(model_response)  # 结果是普通 Python 对象，不是消息对象

print(result)
# {'title': 'LangChain 入门', 'level': 'beginner'}
```

##### 使用 Pydantic 模型定制 JSON 输出

将 Pydantic 模型传入 `JsonOutputParser`，可生成 JSON 格式说明并放入提示模板；再用 `prompt | model | parser` 串联模型调用和解析。

解析结果是普通 Python 数据，不会自动创建 Pydantic 实例或校验字段。格式说明也不能保证模型遵守要求；需要时应另行校验。

下面用 `Joke` 定义笑话的问题和答案。

```python
import os

from langchain_core.output_parsers import JsonOutputParser
from langchain_core.prompts import PromptTemplate
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field


class Joke(BaseModel):
    setup: str = Field(description="笑话的问题")
    punchline: str = Field(description="笑话的答案")


model = ChatOpenAI(
    model="deepseek-chat",
    base_url=os.environ["DEEPSEEK_BASE_URL"],
    api_key=os.environ["DEEPSEEK_API_KEY"],
)
parser = JsonOutputParser(pydantic_object=Joke)
prompt = PromptTemplate(
    template="回答用户的查询。\n{format_instructions}\n{query}\n",
    input_variables=["query"],
    partial_variables={"format_instructions": parser.get_format_instructions()},
)

chain = prompt | model | parser  # 格式化提示、调用模型、解析 JSON
result = chain.invoke({"query": "告诉我一个笑话。"})
print(result)
```

模型返回有效 JSON 时，结果通常是包含 `setup` 和 `punchline` 的字典，具体内容由模型生成；若输出无法解析，解析器会报错。格式说明中的 JSON Schema 使用 `properties` 描述字段、使用 `required` 列出必填字段，但这些要求仍需在解析后校验。参考：[LangChain DeepSeek 集成文档](https://docs.langchain.com/oss/python/integrations/chat/deepseek)；本示例中 `ChatOpenAI` 的 DeepSeek 兼容配置及依赖版本尚待核实。

#### XMLOutputParser

`XMLOutputParser` 用于将 XML 文本解析为嵌套的 Python 字典；重复标签可能对应列表。它也可以放在 LCEL 链尾部，将模型输出转换为程序可处理的数据。

##### 创建实例

创建时可以设置以下参数：

- `tags`：可选的预期标签列表，解析器会将它们写入格式说明。
- `parser`：XML 解析器。`langchain-core` 1.6.1 默认使用 `defusedxml`；设为 `"xml"` 会改用标准库解析器，只有确认运行环境安全时才应这样做。

```python
from langchain_core.output_parsers import XMLOutputParser

# tags 只提示模型使用这些标签，不会校验输出。
parser = XMLOutputParser(tags=["movies", "movie", "title", "year"])
```

XML 内容应按不可信输入处理。使用 `langchain-core` 1.6.1 时，如果没有安装 `defusedxml`，默认解析会抛出 `ImportError`；其他版本应核对对应的 API 和安全说明。

##### 实例 API

- `get_format_instructions()`：无参数，返回 XML 格式说明，可放入提示模板。
- `parse(text)`：接收 XML 字符串，返回嵌套的 Python 数据；业务代码仍需校验必需字段和值。
- `invoke(input, config=None)`：按 Runnable 接口解析一次输入；`config` 是可选运行配置。
- 流式调用：模型支持流式输出且解析器位于 LCEL 链尾时，`chain.stream(...)` 会逐步产出部分解析结果；中间结果不一定是完整对象。

##### 使用示例

下面沿用前面创建的 `parser`，构造带格式说明的提示模板，并解析一段示例 XML；示例不调用模型：

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate(
    template="根据要求生成电影列表。\n{format_instructions}\n{query}",
    input_variables=["query"],
    partial_variables={"format_instructions": parser.get_format_instructions()},
)

prompt_value = prompt.invoke({"query": "列出一部电影及其上映年份。"})
print(prompt_value.to_string())

xml_text = """<movies>
  <movie><title>功夫</title><year>2004</year></movie>
</movies>"""
result = parser.parse(xml_text)
print(result)
```

如果要让模型生成 XML，可将提示模板、模型和解析器连接为 `prompt | model | parser`。参见 [`langchain-core` 1.6.1 官方源码](https://github.com/langchain-ai/langchain/blob/langchain-core%3D%3D1.6.1/libs/core/langchain_core/output_parsers/xml.py)（2026-11-15 查阅）。

#### PydanticOutputParser

如果希望解析结果是经过 Pydantic 校验的模型实例，使用 `PydanticOutputParser`：

```python
from langchain_core.messages import AIMessage
from langchain_core.output_parsers import PydanticOutputParser

parser = PydanticOutputParser(pydantic_object=ArticleSummary)
result = parser.invoke(
    AIMessage(content='{"title": "Agent 入门", "summary": "介绍 Agent 的基本组成。"}')
)  # 返回经过校验的 ArticleSummary 实例

print(result.title)
print(result.model_dump())
```

在实际链路中，通常将提示模板、模型和输出解析器连接起来：

```python
chain = prompt_template | model | StrOutputParser()

answer = chain.invoke({"topic": "cats"})
print(answer)
```

执行顺序如下：

1. 提示模板根据输入生成模型提示。
2. 模型生成 `AIMessage`。
3. `StrOutputParser` 提取消息内容，返回字符串。

如果需要结构化 JSON 结果，可以将链末尾的 `StrOutputParser` 替换为 `JsonOutputParser`。

如果模型原生支持函数调用或工具调用，结构化数据通常优先使用模型提供的结构化能力，而不是完全依赖文本解析。

### 6. 组件协作与数据流

各组件之间的职责边界如下：

| 组件                      | 职责           |
| ----------------------- | ------------ |
| `PromptTemplate`        | 格式化字符串提示词    |
| `ChatPromptTemplate`    | 格式化角色消息列表    |
| `MessagesPlaceholder`   | 插入动态消息列表     |
| `FewShotPromptTemplate` | 组合参考示例与当前输入  |
| `Example Selector`      | 选择与当前输入相关的示例 |
| `Embedding`             | 将文本转换为向量     |
| `Vector Store`          | 保存向量并执行相似度检索 |
| `Chat Model`            | 根据最终上下文生成响应  |
| `Output Parser`         | 将响应转换为目标格式   |

完整数据流如下：

```text
业务输入
    -> Prompt Template 读取变量
    -> Selector 选择相关示例
    -> MessagesPlaceholder 注入历史消息
    -> 生成字符串或消息列表
    -> Chat Model 生成响应
    -> Output Parser 转换结果
    -> 下游业务使用
```

组件之间应通过明确的数据结构协作，避免在模板中混入业务查询、向量检索或结果持久化等无关职责。

## Runnable 与 LCEL

本节以项目环境中的 `langchain-core 1.7.7`、Pydantic 2 为例。除模型示例外，代码只需安装 `langchain-core` 和 `pydantic`；模型示例还需安装对应集成包、配置 API Key，并选择可用的模型。

### 1. 认识 Runnable 与 LCEL

#### 1.1 Runnable 是什么

`Runnable` 是 LangChain 的统一执行接口。提示模板、聊天模型、输出解析器等组件实现该接口后，可以使用 `invoke()`、`batch()` 等一致的方法调用。调用形式一致，不表示所有组件都接受相同输入或返回相同结果：提示模板通常接收字典，聊天模型则可以接收消息。

#### 1.2 LCEL 和链是什么

LCEL（LangChain Expression Language）是组合 Runnable 的方式。多个处理步骤连接起来形成一条链（Chain），组合后的链本身也是 Runnable，可以像单个组件一样调用。

例如，翻译链可以将提示模板、模型和解析器按顺序连接：

```text
输入字典 → 提示模板 → 聊天模型 → 输出解析器 → 翻译文本
```

每一步接收前一步的结果。第 4 节会用完整示例说明如何组合和调用；先了解数据和调用方式，有助于理解整条链。

### 2. Runnable 的输入与输出

#### 2.1 常见组件的输入输出

| 组件 | 常见输入 | 常见输出 |
| --- | --- | --- |
| 提示模板 | 包含模板变量的字典 | `PromptValue`，包含格式化后的提示 |
| 聊天模型 | 字符串、消息列表或 `PromptValue` | `AIMessage`，包含模型回复 |
| LLM | 字符串、消息列表或 `PromptValue` | 字符串 |
| 输出解析器 | 模型输出 | 字符串、字典等，取决于解析器 |
| 检索器 | 查询字符串 | `Document` 列表 |
| 工具 | 字符串或符合工具参数结构的字典 | 取决于工具 |

表中是常见情况，具体以组件的输入要求为准。组合时要确认上一步的输出能作为下一步的输入；例如不能直接把文档列表当作只接受字符串的函数参数。

#### 2.2 用 Pydantic 定义输入输出类型

当输入或输出包含明确的字段时，可以用 Pydantic 的 `BaseModel` 定义数据结构：模型类描述字段及类型，创建模型实例时 Pydantic 会根据字段定义处理和验证数据。

下面定义输入模型 `TextInput` 和输出模型 `NormalizedText`，再用它们标注函数的参数和返回值：

```python
from langchain_core.runnables import RunnableLambda
from pydantic import BaseModel


class TextInput(BaseModel):
    text: str  # 输入包含必填的字符串字段 text


class NormalizedText(BaseModel):
    value: str  # 输出包含必填的字符串字段 value


def normalize_text(data: TextInput) -> NormalizedText:
    return NormalizedText(value=data.text.strip().lower())


runnable = RunnableLambda(normalize_text, name="normalize_text")
input_data = TextInput(text=" HELLO ")  # 构造输入模型时进行字段验证
result = runnable.invoke(input_data)
print(result)        # value='hello'
print(result.value)  # hello
```

- **`TextInput` 和 `NormalizedText`**
  - **创建实例参数**：`TextInput(text=...)` 接收输入字段；`NormalizedText(value=...)` 接收输出字段。两者的字段都是必填字符串；数据不符合要求时，构造模型会产生验证错误。
  - **实例属性**：`input_data.text` 读取输入文本，`result.value` 读取处理后的文本。
- **`RunnableLambda`**
  - **创建实例参数**：`normalize_text` 是处理函数；它的参数注解为 `TextInput`，返回值注解为 `NormalizedText`。`name` 是可选的步骤名称。
  - **实例调用方法**：`runnable.invoke(input_data)` 将 `TextInput` 实例传给函数，返回函数创建的 `NormalizedText` 实例。

数据流是：构造并验证输入模型 → 调用 Runnable → 函数构造输出模型。**类型注解本身不会让 `invoke()` 自动把字典转换为 `TextInput`，也不会自动验证函数返回值**；这里的校验发生在 `TextInput(...)` 和 `NormalizedText(...)` 构造时。已有字典可先通过 `TextInput.model_validate(data)` 验证并转换为模型实例。

#### 2.3 查看输入输出结构

`input_schema` 和 `output_schema` 是 Runnable 提供的 Pydantic 模型类，分别描述输入和输出结构。它们有助于查看组件预期的数据；读取 Schema 不会执行 Runnable，也不会保证后续每次 `invoke()` 自动验证输入。类型注解不明确时，推断出的 Schema 可能较宽泛。

接着上一节的代码，查看 `runnable` 根据 `normalize_text` 的类型注解推断出的结构：

```python
print(runnable.input_schema.model_json_schema())
print(runnable.output_schema.model_json_schema())
```

示例输出（为便于阅读，字典按行展开）：

```text
{'properties': {'text': {'title': 'Text', 'type': 'string'}},
 'required': ['text'], 'title': 'TextInput', 'type': 'object'}
{'properties': {'value': {'title': 'Value', 'type': 'string'}},
 'required': ['value'], 'title': 'NormalizedText', 'type': 'object'}
```

两项输出分别描述输入和输出结构。`properties` 列出字段及其类型，`required` 列出必填字段；本例的 `text` 和 `value` 都是必填字符串。不同版本的 Schema 格式可能略有差异。

- **`RunnableLambda`**
  - **创建实例参数**
    - `normalize_text`：处理输入并返回结果的函数；本例的注解声明输入、输出类型。
    - `name`：可选的名称，用于识别运行步骤。
  - **实例调用方法**
    - `runnable.invoke(input)`：传入 `TextInput` 实例，返回函数产生的 `NormalizedText` 实例。
  - **实例属性**
    - `runnable.input_schema`：输入模型类，本例为 `TextInput`。
    - `runnable.output_schema`：输出模型类，本例为 `NormalizedText`。

示例中的 `model_json_schema()` 是 Pydantic v2 模型类的方法，返回描述字段及类型的 JSON Schema 字典。示例通过构造 `TextInput` 进行 Pydantic 校验，而不是依赖 `invoke()` 自动校验。

### 3. Runnable 的调用方式

#### 3.1 调用方法概览

| 目标 | 同步方法 | 异步方法 | 返回方式 |
| --- | --- | --- | --- |
| 处理一个输入 | `invoke()` | `ainvoke()` | 一个完整结果 |
| 分别处理多个输入 | `batch()` | `abatch()` | 与输入顺序对应的结果列表 |
| 逐块接收输出 | `stream()` | `astream()` | 同步迭代器或异步迭代器 |

同步调用会等待结果；异步方法在协程中使用 `await` 或 `async for`。异步有利于协调 I/O 等待，但不保证单次调用更快，也不保证所有组件都有原生异步实现。

#### 3.2 单次调用：`invoke` 与 `ainvoke`

一个输入需要得到一个完整结果时使用单次调用。下面的同步和异步调用处理同一个字符串，无需模型服务：

```python
import asyncio
from langchain_core.runnables import RunnableLambda


def normalize_text(text: str) -> str:
    return text.strip().lower()


normalizer = RunnableLambda(normalize_text)
print(normalizer.invoke(" HELLO "))  # hello


async def main() -> None:
    result = await normalizer.ainvoke(" WORLD ")
    print(result)  # world


asyncio.run(main())
```

- **`RunnableLambda`**
  - **创建实例参数**：`normalize_text` 是接收字符串并返回字符串的函数。
  - **实例调用方法**
    - `normalizer.invoke(input, config=None)`：同步处理一个输入，返回函数结果；本例的 `input` 是字符串，返回值也是字符串。
    - `await normalizer.ainvoke(input, config=None)`：异步调用并返回完整结果；需要在协程中等待。

`config` 用于传入运行配置，见第 6 节。对于只实现了同步逻辑的 Runnable，默认异步实现可能把同步调用交给线程执行；是否原生异步取决于具体组件。

#### 3.3 批量调用：`batch` 与 `abatch`

要分别处理多份输入时，可以批量调用同一个 Runnable。返回列表的顺序与输入一致，不代表各任务一定按该顺序完成。

```python
import asyncio
from langchain_core.runnables import RunnableLambda


def normalize_text(text: str) -> str:
    return text.strip().lower()


normalizer = RunnableLambda(normalize_text)
inputs = [" HELLO ", " WORLD "]
print(normalizer.batch(inputs, config={"max_concurrency": 2}))
# ['hello', 'world']


async def main() -> None:
    results = await normalizer.abatch(inputs, config={"max_concurrency": 2})
    print(results)  # ['hello', 'world']


asyncio.run(main())
```

- **`RunnableLambda`**
  - **创建实例参数**：`normalize_text` 定义每一项输入的处理逻辑。
  - **实例调用方法**
    - `normalizer.batch(inputs, config=None, return_exceptions=False)`：接收输入列表，同步返回结果列表。
    - `await normalizer.abatch(inputs, config=None, return_exceptions=False)`：异步处理输入列表，返回结构与 `batch()` 对应。
    - `config={"max_concurrency": 2}`：限制该调用的并发量；值应根据服务容量选择。它不是跨请求、跨进程的全局限流器。
    - `return_exceptions=False` 时异常会抛出；设为 `True` 时，失败项的异常对象会放在对应位置，调用方需要检查结果。

`Runnable` 的默认 `batch()` 使用线程池运行 `invoke()`，默认 `abatch()` 并发等待 `ainvoke()`；子类可以覆盖这些实现，例如使用服务方提供的批量接口。批量处理多份输入与第 4 节对同一输入运行多个分支的 `RunnableParallel` 不同。

#### 3.4 流式调用：`stream` 与 `astream`

需要边生成边展示时，可以使用流式调用。流式结果由多个**数据块**组成：同步方法返回可用 `for` 遍历的迭代器，异步方法返回可用 `async for` 遍历的异步迭代器。各块的类型和内容取决于组件。

以下示例需要 `langchain-openai`、`OPENAI_API_KEY` 和账号可用的模型；调用模型服务可能产生费用：

```python
import asyncio
from langchain_openai import ChatOpenAI

model = ChatOpenAI(model="gpt-4o-mini", temperature=0)

for chunk in model.stream("用一句话介绍 Python。"):
    print(chunk.text, end="", flush=True)
print()


async def main() -> None:
    async for chunk in model.astream("用一句话介绍 LangChain。"):
        print(chunk.text, end="", flush=True)
    print()


asyncio.run(main())
```

- **`ChatOpenAI`**
  - **创建实例参数**：`model` 是使用的模型名；`temperature` 控制生成随机性，示例使用 `0`。
  - **实例调用方法**
    - `model.stream(input)`：接收模型输入，返回同步迭代器；逐次读取聊天消息块 `AIMessageChunk`。
    - `model.astream(input)`：接收模型输入，返回异步迭代器；使用 `async for` 读取消息块。

本例的 `chunk.text` 是消息块中的文本。`invoke()` / `ainvoke()` 等待完整结果，流式方法允许逐块消费；但不是所有组件或链都能逐块输出。基类默认 `stream()` 可以退化为一次 `invoke()`，只有底层组件及整条链支持流式传递时，才可能持续收到中间块。

#### 3.5 观察执行过程

前面的 `stream()` 和 `astream()` 用来读取处理结果。调试时，有时还需要知道**哪个步骤开始了、产生了输出或结束了**，例如一条链运行缓慢时，想查看它执行到了哪里。这时可以使用 `astream_events()` 读取执行事件。

**事件**可以理解为一次执行过程中发生的事情，每个事件都包含事件类型、步骤名称等信息。例如：

| 事件类型 | 含义 |
| --- | --- |
| `on_chain_start` | 步骤开始执行 |
| `on_chain_stream` | 步骤产生了一块输出 |
| `on_chain_end` | 步骤执行结束 |

##### 使用 `astream_events()` 查看事件

下面创建一个去除字符串首尾空格的 Runnable，执行时逐个打印事件类型和步骤名称。不需要模型服务：

```python
import asyncio
from langchain_core.runnables import RunnableLambda


async def main() -> None:
    normalizer = RunnableLambda(str.strip, name="trim_text")

    # 每执行到一个事件，就读取并打印该事件。
    async for event in normalizer.astream_events(" hello ", version="v2"):
        print(event["event"], event["name"])


asyncio.run(main())
```

示例输出：

```text
on_chain_start trim_text
on_chain_stream trim_text
on_chain_end trim_text
```

这三行表示 `trim_text` 先开始运行，再产生输出，最后结束。这里打印的是**执行过程**，所以没有直接显示处理结果 `hello`；如果要查看事件携带的数据，可以读取 `event["data"]`。不同组件和执行方式产生的事件可能不同。

- **`RunnableLambda`**
  - **创建实例参数**
    - `str.strip`：去除字符串首尾空格的函数。
    - `name="trim_text"`：设置步骤名称，方便在事件中识别。
  - **实例调用方法**
    - `normalizer.astream_events(input, version="v2")`：执行 Runnable 并返回异步事件流；`input` 是本次输入，使用 `async for` 逐条读取。
    - 每条事件是字典：`event` 表示事件类型，`name` 表示步骤名称，`data` 包含该事件关联的数据。

如果只想得到去除空格后的结果，可以调用 `await normalizer.ainvoke(" hello ")`；它返回 `"hello"`，不会像上例一样逐条返回执行事件。分别调用 `ainvoke()` 和 `astream_events()` 会分别执行一次 Runnable。

##### 阅读旧代码中的 `astream_log()`

`astream_log()` 也用于观察执行过程，但它默认返回的是**状态变化记录**，例如某个结果字段被新增或替换，而不是直接返回普通文本。每次迭代得到一个日志补丁对象，其 `ops` 属性包含变化操作。

`langchain-core 1.7.7` 已弃用 `astream_log()`；新代码可根据需要使用 `astream()` 读取输出，或使用 `astream_events()` 查看事件。事件和日志可能包含业务输入与输出，记录时应注意敏感信息。

### 4. 使用 LCEL 组合 Runnable

#### 4.1 顺序组合：`RunnableSequence` 与 `|`

顺序组合让前一步的输出成为下一步的输入，通常用 `|` 创建 `RunnableSequence`。例如将翻译提示交给模型，再从模型消息中提取文本：

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI

prompt = ChatPromptTemplate.from_template("请将以下内容翻译成中文：{text}")
model = ChatOpenAI(model="gpt-4o-mini", temperature=0)
parser = StrOutputParser()
chain = prompt | model | parser

result = chain.invoke({"text": "Apple"})
print(result)  # 例如：苹果；实际回复可能不同
```

- **`ChatPromptTemplate`**
  - **实例调用方法**：`ChatPromptTemplate.from_template(template)` 根据包含变量 `{text}` 的模板创建提示模板；链调用时接收包含 `text` 的字典。
- **`ChatOpenAI`**
  - **创建实例参数**：`model` 选择模型，`temperature` 设置生成随机性；模型接收格式化提示并生成聊天消息。
- **`StrOutputParser`**
  - **创建实例参数**：本例不需要参数；解析器从模型输出中提取字符串。
- **`RunnableSequence`（`chain`）**
  - **实例调用方法**：`chain.invoke({"text": "Apple"})` 依次运行三个组件，返回最终字符串；可像其他 Runnable 一样使用适用的异步、批量或流式方法。

上述示例需要模型服务。单独调用组件与调用链会分别发起模型请求，生成结果不一定相同。Chain 是组织步骤的概念，不是所有 Chain 都必须由 LCEL 创建。

#### 4.2 并行组合：`RunnableParallel`

`RunnableParallel` 将同一份输入交给多个分支，**完成后按分支名返回字典**。`batch()` 是多份输入交给同一个 Runnable；两者解决的问题不同。

```python
from langchain_core.runnables import RunnableLambda, RunnableParallel

parallel = RunnableParallel(
    normalized=RunnableLambda(lambda text: text.strip()),
    length=RunnableLambda(lambda text: len(text)),
)
print(parallel.invoke(" hello "))
# {'normalized': 'hello', 'length': 7}
```

- **`RunnableParallel`**
  - **创建实例参数**：`normalized`、`length` 是分支名，对应的 Runnable 都接收原始输入。
  - **实例调用方法**：`parallel.invoke(" hello ")` 返回以分支名为键的结果字典；原始字符串包含首尾空格，因此长度为 7。

在 LCEL 链中，字典形式的分支映射也会转换为并行组合；裸字典本身不能直接调用 `.invoke()`：

```python
from langchain_core.runnables import RunnableLambda

chain = RunnableLambda(str.strip) | {
    "upper": RunnableLambda(str.upper),
    "length": RunnableLambda(len),
}
print(chain.invoke(" hello "))  # {'upper': 'HELLO', 'length': 5}
```

先去除空格，再将 `hello` 分给两个分支，因此长度是 5。并发不保证纯 Python CPU 密集计算更快；相关基础见[进程和线程](#进程和线程)。

#### 4.3 保留和扩展数据：`RunnablePassthrough`

`RunnablePassthrough()` 原样传递输入，适合并行分支中保留原始值；`RunnablePassthrough.assign()` 接收字典输入，在保留原字段的同时增加或覆盖字段。

```python
from langchain_core.runnables import RunnableLambda, RunnableParallel, RunnablePassthrough

chain = RunnableParallel(
    original=RunnablePassthrough(),
    normalized=RunnableLambda(str.strip),
) | RunnablePassthrough.assign(
    length=lambda data: len(data["normalized"]),
)

print(chain.invoke(" hello "))
# {'original': ' hello ', 'normalized': 'hello', 'length': 5}
```

- **`RunnablePassthrough`**
  - **创建实例参数**：本例的 `RunnablePassthrough()` 不需要参数，作为 `original` 分支保留输入。
  - **实例调用方法**：`RunnablePassthrough.assign(length=...)` 创建字段扩展步骤；函数接收进入该步骤的字典，返回的新值写入 `length`，整个步骤输出合并后的字典。
- **`RunnableParallel`**
  - **实例调用方法**：经 `chain.invoke(" hello ")` 调用时，两个分支分别生成 `original` 和 `normalized`，再由 `assign` 添加 `length`。

同一次 `assign()` 内的计算读取进入该步骤的字典，不应依赖同一次新增的其他字段；存在先后依赖时应串联多个 `assign()`。同名字段会被新值覆盖。

#### 4.4 条件路由：`RunnableBranch`

输入需要按不同规则处理时，`RunnableBranch` 按声明顺序检查条件，只执行第一个满足条件的分支；全部不满足时使用默认分支。

```python
from langchain_core.runnables import RunnableBranch, RunnableLambda

router = RunnableBranch(
    (lambda data: data["kind"] == "upper", RunnableLambda(lambda data: data["text"].upper())),
    RunnableLambda(lambda data: data["text"]),
)
print(router.invoke({"kind": "upper", "text": "hello"}))  # HELLO
print(router.invoke({"kind": "other", "text": "hello"}))  # hello
```

- **`RunnableBranch`**
  - **创建实例参数**：前面的二元组是“条件、处理分支”；最后一个参数是没有条件匹配时的默认分支。
  - **实例调用方法**：`router.invoke(input)` 接收包含 `kind`、`text` 的字典，返回被选中分支的字符串结果。

这里通过明确的字段规则路由，并没有自动识别用户意图；若需要模型分类，应先生成分类结果再路由。复杂的有状态流程可参考后面的 LangGraph 章节。

### 5. 自定义 Runnable

#### 5.1 用 `RunnableLambda` 包装函数

当自定义逻辑是字段提取、格式转换等函数时，`RunnableLambda` 可将它接入链，不必专门创建类。如果同步调用和异步调用需要各自的实现，可以分别提供两个函数。

```python
import asyncio
from langchain_core.runnables import RunnableLambda


def normalize_text(text: str) -> str:
    print("执行同步函数")
    return text.strip().lower()


async def anormalize_text(text: str) -> str:
    print("执行异步函数")
    return text.strip().lower()


# 分别提供同步函数和异步函数；这里只传入函数，不立即执行。
normalizer = RunnableLambda(normalize_text, afunc=anormalize_text, name="normalize_text")
print(normalizer.invoke(" HELLO "))


async def main() -> None:
    print(await normalizer.ainvoke(" WORLD "))


asyncio.run(main())
```

输出：

```text
执行同步函数
hello
执行异步函数
world
```

- **`RunnableLambda`**
  - **创建实例参数**
    - `normalize_text`：传给 `func` 的同步函数，用于同步调用；也可以使用其他可调用对象，例如 `lambda`。
    - `afunc=anormalize_text`：可选的异步函数，用于异步调用。`afunc` 是参数名，`anormalize_text` 是示例中定义的函数名。
    - `name`：可选的运行名称，便于识别步骤。
  - **实例调用方法**
    - `normalizer.invoke(input)`：把字符串交给同步函数 `normalize_text`，返回处理后的字符串。
    - `await normalizer.ainvoke(input)`：把字符串交给异步函数 `anormalize_text`，等待并返回处理后的字符串；在协程中使用 `await`。

`afunc=anormalize_text` 传入的是函数本身；没有括号，因此创建 Runnable 时不会立即执行它。上例的异步函数仅用于展示调用方式；实际工作中，它可以 `await` 异步客户端等操作。

如果只提供同步函数，默认异步调用会将同步实现交给线程执行；提供 `afunc` 后，异步调用使用该异步实现。`RunnableLambda` 适合不需要逐块转换数据的逻辑，可能等待上游数据收集后再运行；需要逐块处理时可了解 `RunnableGenerator`。如果函数返回另一个 Runnable，框架会继续调用返回的 Runnable。

#### 5.2 继承 `Runnable` 创建类

需要保存实例配置或定制调用行为时，可以继承 `Runnable[输入类型, 输出类型]` 并实现 `invoke()`。下面保存一个前缀，再将它添加到每次输入之前：

```python
from typing import Any
from langchain_core.runnables import Runnable, RunnableConfig


class PrefixRunnable(Runnable[str, str]):
    def __init__(self, prefix: str) -> None:
        self.prefix = prefix

    def invoke(
        self,
        input: str,
        config: RunnableConfig | None = None,
        **kwargs: Any,
    ) -> str:
        return f"{self.prefix}{input}"


prefixer = PrefixRunnable("请翻译为英文：")
print(prefixer.invoke("苹果"))  # 请翻译为英文：苹果
```

- **`PrefixRunnable`**
  - **创建实例参数**：`prefix` 是每次调用都使用的字符串前缀。
  - **实例调用方法**：`prefixer.invoke(input, config=None)` 接收字符串并返回拼接后的字符串；`config` 用于接收运行配置，本例没有使用它。
  - **实例属性**：`prefixer.prefix` 保存前缀。

实例也可接入第 4 节介绍的 LCEL 链，例如 `prefixer | model | parser`。只实现 `invoke()` 时，可继承框架的默认批量和异步行为；默认 `stream()` 将完整结果作为一块返回。需要原生异步、服务端批量或逐块输出时，应按具体接口实现对应方法。

### 6. 运行配置与错误处理

#### 6.1 运行配置：`config` 与 `with_config`

运行配置用于标记、追踪和控制一次 Runnable 执行，例如设置名称、标签、元数据和并发量；它不同于创建模型时的 `temperature` 等模型参数。

```python
from langchain_core.runnables import RunnableLambda

normalizer = RunnableLambda(str.strip).with_config({
    "run_name": "normalize_text",
    "tags": ["learning"],
    "metadata": {"source": "demo"},
})
print(normalizer.invoke(" hello ", config={"max_concurrency": 2}))  # hello
```

- **`RunnableLambda`**
  - **创建实例参数**：`str.strip` 去除输入文本的首尾空格。
  - **实例调用方法**
    - `runnable.with_config(config)`：返回绑定了运行配置的新 Runnable；`run_name`、`tags` 和 `metadata` 供识别和追踪使用。
    - `normalizer.invoke(input, config=...)`：为本次调用传入配置；`max_concurrency` 用于支持并发的操作，本例单次调用只有一项工作，因此不会体现限流效果。

#### 6.2 失败重试：`with_retry`

外部服务偶发超时等暂时性故障，可以考虑针对可能失败的最小步骤重试。下面用数字转换错误演示控制流程；真实业务中的非法输入通常应直接校验，而不是重试。

```python
from langchain_core.runnables import RunnableLambda


def parse_number(text: str) -> int:
    return int(text)


parser = RunnableLambda(parse_number).with_retry(
    retry_if_exception_type=(ValueError,),
    stop_after_attempt=2,
    wait_exponential_jitter=False,
)
print(parser.invoke("42"))  # 42
```

- **`RunnableLambda`**
  - **创建实例参数**：`parse_number` 将字符串转换为整数。
  - **实例调用方法**：`with_retry(...)` 返回带重试行为的新 Runnable；`retry_if_exception_type` 指定触发重试的异常类型，`stop_after_attempt=2` 包含第一次尝试，`wait_exponential_jitter=False` 关闭指数退避抖动；`parser.invoke("42")` 返回整数 `42`。

只对可恢复故障重试，并根据实际服务设置等待策略。发送消息、写入数据库等有副作用的操作需要考虑幂等性，避免重试造成重复执行。

#### 6.3 备用方案：`with_fallbacks`

主 Runnable 多次尝试后仍失败时，可以按顺序尝试备用 Runnable。备用方案应接受相同输入，输出也必须能被后续步骤处理。

```python
from langchain_core.runnables import RunnableLambda


def parse_number(text: str) -> int:
    return int(text)


primary = RunnableLambda(parse_number).with_retry(
    retry_if_exception_type=(ValueError,),
    stop_after_attempt=2,
    wait_exponential_jitter=False,
)
safe_parser = primary.with_fallbacks(
    [RunnableLambda(lambda text: None)],
    exceptions_to_handle=(ValueError,),
)
print(safe_parser.invoke("42"))       # 42
print(safe_parser.invoke("invalid"))  # None
```

- **`RunnableLambda`**
  - **创建实例参数**：主函数转换整数；备用函数接收相同输入并返回 `None`。
  - **实例调用方法**：`primary.with_fallbacks(fallbacks, exceptions_to_handle=...)` 返回带备用方案的新 Runnable；只有主方案抛出指定异常时才尝试列表中的备用方案。`safe_parser.invoke(input)` 返回主方案或备用方案的结果。

这个例子中，主方案先按第 6.2 节的设置重试，仍失败时才执行备用方案；调用方必须能处理整数和 `None`。实际业务通常应明确区分可降级的服务故障与无效输入，不要用备用值掩盖所有错误。

### 参考资料

- [Runnable API](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable)：调用、配置与默认行为。
- [RunnableLambda API](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableLambda)：函数包装与异步实现。
- [RunnableGenerator API](https://reference.langchain.com/python/langchain-core/runnables/base/RunnableGenerator)：逐块处理输入输出。

本节 API 行为结合项目安装的 `langchain-core 1.7.7` 实现核对；不同版本或具体组件可能覆盖默认行为。

## 对话历史 API

### 1. 概念

聊天模型不会自动保存上一次请求中的对话。多轮对话需要应用保存历史消息，并在后续调用时再次传入模型。

本节介绍两个职责不同的对象：

- `ChatMessageHistory`：保存和读取一份聊天消息。
- `RunnableWithMessageHistory`：包装已有的 Runnable，在调用时读取历史，并在调用结束后更新历史。

应用还需提供 `get_session_history()` 函数，根据会话标识找到对应的历史对象。提示模板可以通过 `MessagesPlaceholder` 指定历史消息的插入位置。

> 本节介绍的 `RunnableWithMessageHistory` 用于理解和维护已有链式示例。项目当前安装的 `langchain-core 1.6.1` 在创建它时提示弃用，并建议使用 LangGraph 持久化；新应用可参考[短期记忆文档](https://docs.langchain.com/oss/python/langchain/short-term-memory)。

### 2. 使用场景

- **多轮问答**：在当前问题中带入同一会话的前文。
- **会话隔离**：为不同会话获取各自的历史记录。
- **本地学习**：用内存保存历史；进程结束后记录通常无法恢复。

单次独立问答如果不需要前文，可以直接调用原始链。

### 3. API 说明

#### `ChatMessageHistory`

`ChatMessageHistory` 在内存中保存一份消息。后面的实战示例从 `langchain_community.chat_message_histories` 导入它；在项目当前版本中，它是 `InMemoryChatMessageHistory` 的别名。

| 操作 | 作用 |
| --- | --- |
| `ChatMessageHistory()` | 创建一份空的历史记录 |
| `history.add_messages(messages)` | 按顺序添加消息对象 |
| `history.messages` | 读取消息列表 |
| `history.clear()` | 清空这份历史记录 |

历史对象只负责自己的消息，不会自动区分用户或会话。应用可以用字典保存“会话标识 → 历史对象”的对应关系。例如，多字段会话中的一条空记录可以表示为：

```text
{('123', '1'): InMemoryChatMessageHistory(messages=[])}
```

这里的字典键可以分别表示用户 ID 和会话 ID；`InMemoryChatMessageHistory(...)` 是历史对象，`messages=[]` 是其中尚未添加消息的列表。字典保存该对象的引用，因此向对象添加消息后，再通过同一个键读取时就能看到更新。创建对象本身不会生成对话。

根据 [LangChain 官方 API 参考](https://reference.langchain.com/python/langchain-core/chat_history/InMemoryChatMessageHistory)，`InMemoryChatMessageHistory` 自 `langchain-core 1.6.4` 起弃用；项目当前安装的是 1.6.1，具体提示以实际版本为准。

#### `RunnableWithMessageHistory`

`RunnableWithMessageHistory` 包装已有 Runnable：调用前从历史对象读取消息，调用结束后将本轮输入和输出写回历史对象。它不负责生成模型回答，也不是存储本身。

**常用参数：**

| 参数 | 作用 |
| --- | --- |
| `runnable` | 需要包装的原始 Runnable，例如提示模板和模型组成的链 |
| `get_session_history` | 根据会话标识获取历史对象的函数 |
| `input_messages_key` | 输入为字典时，指定本轮用户消息所在的字段 |
| `history_messages_key` | 历史和当前输入分开时，指定历史字段；应与提示模板中的占位符名称一致 |
| `output_messages_key` | 输出为字典时，指定包含输出消息的字段 |
| `history_factory_config` | 自定义历史获取函数所需的配置字段，例如用户 ID 和会话 ID |

默认通过 `config={"configurable": {"session_id": "会话标识"}}` 选择会话。该标识用于查找历史，不会自动成为聊天消息。

**一次调用的过程：**

1. 包装器读取会话配置，通过历史获取函数取得对应的历史对象。
2. 包装器把历史和本轮输入传给原始 Runnable；提示模板再将消息交给模型。
3. 原始 Runnable 完成后，包装器处理本轮输入和输出，并尝试写入历史对象。
4. 调用方取得原始 Runnable 的输出；保存的历史供后续调用使用。

因此，使用包装器时通常不需要在业务代码中手动调用 `add_messages()`。普通字符串输入和输出分别按用户消息和 AI 消息处理；具体输入、输出结构应与参数配置匹配。

**注意事项：**

- 会话 ID 用于查找历史，不是身份认证；应用仍需检查用户是否有权访问记录。
- 内存历史随进程结束而丢失；需要跨重启保留时，应使用合适的持久化存储。
- 原始 Runnable 失败或历史写入异常时，本轮记录可能无法保存。
- 历史消息会增加模型输入长度，需要时应裁剪或摘要。

### 4. 示例

完整代码见[多轮对话：对话历史与会话隔离](#多轮对话对话历史与会话隔离)，其中分别演示手动传入历史、内存保存、多字段会话和 Redis 存储。

参考：[InMemoryChatMessageHistory](https://reference.langchain.com/python/langchain-core/chat_history/InMemoryChatMessageHistory)、[RunnableWithMessageHistory](https://reference.langchain.com/python/langchain-core/runnables/history/RunnableWithMessageHistory)、[短期记忆](https://docs.langchain.com/oss/python/langchain/short-term-memory)。

## 工具

### 1. 工具概述

#### 1.1 什么是工具

工具是应用提供的可执行能力，例如计算、查询天气或搜索信息。可以把它理解为“带有使用说明的函数”：说明告诉模型工具能做什么、需要什么参数，函数负责执行。

基础示例需要安装：

```powershell
python -m pip install langchain-core pydantic
```

基础示例不需要模型或 API 密钥；使用模型和第三方服务时，按对应小节配置。

#### 1.2 一次工具调用的完整流程

```mermaid
flowchart TD
    A[用户问题] --> B[绑定工具定义的聊天模型]
    B --> C{模型是否请求工具?}
    C -- 否 --> D[直接返回回答]
    C -- 是 --> E[AIMessage.tool_calls]
    E --> F[应用执行工具]
    F --> G[ToolMessage 返回工具结果]
    G --> B
```

`tool_calls` 是模型提出的工具请求，`ToolMessage` 是应用返回的工具结果。第 4 节展示手动调用，后续 [agent](#agent) 章节介绍自动循环。

### 2. 创建与配置自定义工具

#### 2.1 创建方式概览与选择

| 方式 | 适合的场景 |
| --- | --- |
| `@tool` | 在函数上直接声明工具，也支持自定义名称和参数结构 |
| `StructuredTool.from_function()` | 包装已有函数，或为同一个工具分别提供同步函数和异步函数 |

两种方式都支持配置参数、直接调用或提供给模型。

#### 2.2 使用 `@tool` 创建工具

先定义一个计算乘法的函数，再用 `@tool` 把它包装成 LangChain 工具。包装后除了计算功能，还可以查看名称、描述和输入参数：

- 默认使用函数名作为工具名称；
- 默认使用文档字符串作为工具描述；
- 根据参数类型注解推导输入结构，函数返回值作为执行结果。

```python
from langchain_core.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """计算两个整数的乘积。"""
    return a * b

print(multiply.name)         # multiply
print(multiply.description)  # 计算两个整数的乘积。
print(multiply.args)         # 输入字段的 JSON Schema，具体格式可能因版本而异
print(multiply.invoke({"a": 2, "b": 3}))  # 6
```

`multiply` 已经是工具对象。`invoke()` 将字典中的参数传给函数，返回 `6`；这里由代码直接调用，没有调用模型。`args` 的输出格式可能因版本而异。

#### 2.3 使用 `StructuredTool` 包装已有函数

`StructuredTool.from_function()` 将已有函数包装为工具对象，适合将已有函数接入工具调用。常用参数包括：

- `func`：要包装的函数。
- `name`：工具名称。
- `description`：工具功能说明，可帮助模型理解何时使用该工具。

调用工具的 `invoke()` 时，传入以函数参数名为键的字典；工具执行函数并返回结果。下面的示例直接调用工具，没有调用模型：

```python
from langchain_core.tools import StructuredTool

def multiply(a: int, b: int) -> int:
    """计算两个整数的乘积。"""
    return a * b

calculator = StructuredTool.from_function(
    func=multiply,
    name="calculator",
    description="计算两个整数的乘积。",
)
print(calculator.invoke({"a": 2, "b": 3}))  # 6
```

示例传入 `a=2`、`b=3`，返回 `6`。

API 参考：[LangChain 官方 `StructuredTool` 文档](https://reference.langchain.com/python/langchain-core/tools/structured/StructuredTool)。具体版本及参数兼容性待核实。

#### 2.4 定义工具名称与描述

同一组工具的名称应保持唯一，描述应说明用途。`@tool("名称", ...)` 可以覆盖默认名称；`StructuredTool.from_function()` 可以传入 `name` 和 `description`。

#### 2.5 定义和校验输入参数

需要补充参数说明或限制取值时，可以使用 `args_schema` 指定 Pydantic 模型作为工具的输入结构。模型中的 `Field` 用于设置字段说明和约束，例如 `ge=0` 要求数值不小于 0；字段名应与函数参数匹配。`StructuredTool.from_function()` 同样支持 `args_schema`。

```python
from langchain_core.tools import tool
from pydantic import BaseModel, Field

class CalculatorInput(BaseModel):
    a: int = Field(ge=0, description="第一个非负整数")
    b: int = Field(ge=0, description="第二个非负整数")

@tool("multiplication-tool", args_schema=CalculatorInput)
def multiply(a: int, b: int) -> int:
    """计算两个整数的乘积。"""
    return a * b

print(multiply.args)  # 查看包含字段描述的输入结构
print(multiply.invoke({"a": 2, "b": 3}))  # 6
```

`Field(description="...")` 是对字段用途的说明，有助于模型填写参数；它本身不会执行文字中描述的业务规则。上一例中的 `ge=0` 才是真正的校验规则。接在上一段代码后尝试：

```python
from pydantic import ValidationError

try:
    multiply.invoke({"a": -1, "b": 3})
except ValidationError as error:
    print("输入校验失败：", error.errors()[0]["type"])
```

输出包含 `greater_than_equal`：`a=-1` 不满足 `ge=0`，工具在执行函数前报告校验错误。

#### 2.6 控制工具结果返回

设置 `return_direct=True` 后，支持此选项的 Agent 会在工具执行后结束循环并直接返回结果；默认情况下，结果通常会交回模型继续处理。直接使用 `tool.invoke()` 时，调用者本来就直接得到工具结果。

### 3. 同步与异步工具

#### 3.1 同步与异步调用

`invoke()` 是同步调用；`ainvoke()` 是异步调用，需要在异步函数中 `await`。异步适合网络请求等 I/O 等待，不会自动加速同步计算。下一例用延时模拟等待。

#### 3.2 使用 `@tool` 定义异步工具

```python
import asyncio
from langchain_core.tools import tool

@tool
async def amultiply(a: int, b: int) -> int:
    """计算两个整数的乘积。"""
    await asyncio.sleep(0.1)  # 仅用于模拟 I/O 等待
    return a * b

async def main():
    print(await amultiply.ainvoke({"a": 2, "b": 3}))  # 6

asyncio.run(main())
```

输出为 `6`。普通脚本使用 `asyncio.run()` 启动；已有事件循环中应直接 `await`，不要再次调用 `asyncio.run()`。

#### 3.3 为 `StructuredTool` 提供同步和异步实现

`StructuredTool.from_function()` 的 `func` 指定同步函数，`coroutine` 指定异步函数，适合为同一个工具提供两种调用方式。两种实现应具有一致的业务语义：

```python
import asyncio
from langchain_core.tools import StructuredTool

def multiply(a: int, b: int) -> int:
    """计算两个整数的乘积。"""
    return a * b

async def amultiply(a: int, b: int) -> int:
    """计算两个整数的乘积。"""
    await asyncio.sleep(0.1)  # 模拟 I/O 等待
    return a * b

calculator = StructuredTool.from_function(func=multiply, coroutine=amultiply)

async def main():
    print(calculator.invoke({"a": 2, "b": 3}))         # 6
    print(await calculator.ainvoke({"a": 2, "b": 5}))  # 10

asyncio.run(main())
```

输出依次为 `6` 和 `10`。

### 4. 将工具提供给模型

#### 4.1 使用 `bind_tools()` 绑定工具

`model.bind_tools([...])` 将工具的名称、描述和参数结构提供给聊天模型。模型可以据此提出调用请求，但绑定本身不会执行工具。

#### 4.2 读取模型返回的 `tool_calls`

模型响应的 `tool_calls` 包含工具名、参数和调用 ID；列表为空时，模型没有在本次响应中请求工具。请求不等于工具执行结果，模型也不一定每次都会选择调用工具。

一次可能的请求如下，其中 ID 用来让后续结果对应这次调用；实际 ID 和参数内容由模型服务生成：

```text
{'name': 'get_weather', 'args': {'city': '北京'}, 'id': 'call_123', 'type': 'tool_call'}
```

这表示请求查询北京天气，尚未得到天气结果。

#### 4.3 按工具名称执行并回传 `ToolMessage`

下面使用固定天气数据演示一轮手动调用；天气来自函数里的示例文本，不是真实天气。

准备：安装 `langchain-openai`，配置 `OPENAI_API_KEY`，并选择账号可用、支持工具调用的模型。ChatGPT 或 Codex 订阅与 API 计费独立；实际调用可能产生费用。环境变量的设置方法参见[环境变量](#6-环境变量)。

```python
from langchain_core.messages import HumanMessage, ToolMessage
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI

# 选择当前账号可用、支持工具调用的模型。
model = ChatOpenAI(model="gpt-4o-mini", temperature=0)

@tool
def get_weather(city: str) -> str:
    """返回指定城市的示例天气。"""
    return f"{city}：晴，25°C"

tools = [get_weather]
tools_by_name = {item.name: item for item in tools}
model_with_tools = model.bind_tools(tools)  # 让模型了解工具
question = HumanMessage(content="北京的天气怎么样？")
response = model_with_tools.invoke([question])
print("模型的工具请求：", response.tool_calls)

if response.tool_calls:
    tool_messages = []
    for call in response.tool_calls:
        selected_tool = tools_by_name.get(call["name"])
        if selected_tool is None:
            raise ValueError(f"未知工具：{call['name']}")
        result = selected_tool.invoke(call["args"])  # 在应用中执行工具
        print("工具结果：", result)
        tool_messages.append(
            ToolMessage(content=str(result), tool_call_id=call["id"])
        )

    # 把原始问题、工具请求和结果一起传回模型。
    final_response = model_with_tools.invoke([question, response, *tool_messages])
    print(final_response.content)
else:
    print(response.content)
```

如果模型选择调用工具，输出会依次包含工具请求、`工具结果： 北京：晴，25°C` 和模型组织的回答；具体格式、调用 ID 和回答措辞不是固定值。模型也可能不请求工具，这时只输出它的直接回答。

应用通过 `tools_by_name` 按名称找到工具，使用 `call["args"]` 执行，再通过 `ToolMessage` 返回结果。`tool_call_id` 将结果与原请求关联；原问题、请求和结果一起交回模型生成回答。

#### 4.4 手动调用与 Agent 自动循环的区别

上例只处理一轮工具请求；第二次响应仍可能请求工具，但示例不会继续执行。多轮调度可以自行实现，也可以交给后文的 Agent。

### 5. 处理工具错误

#### 5.1 工具业务错误

`ToolException` 用于表示工具执行时可预期的业务错误，例如查询不到城市。创建工具时，可通过 `handle_tool_error` 指定如何处理这类异常：

| `handle_tool_error` | 处理方式 |
| --- | --- |
| 未设置或 `False` | 继续抛出 `ToolException` |
| `True` | 将异常消息作为工具输出 |
| 字符串 | 将指定文本作为工具输出 |
| 函数 | 接收 `ToolException`，返回自定义工具输出 |

下面使用同一个模拟查询函数，比较三种处理方式；示例不调用天气服务：

```python
from langchain_core.tools import StructuredTool, ToolException


def get_weather(city: str) -> str:
    """查询指定城市的示例天气。"""
    raise ToolException(f"错误：没有名为{city}的城市。")


def handle_error(error: ToolException) -> str:
    return f"工具执行期间发生以下错误：{error}"


# 分别返回异常消息、固定文本和处理函数生成的文本。
for handler in (True, "没找到这个城市", handle_error):
    weather_tool = StructuredTool.from_function(
        func=get_weather,
        handle_tool_error=handler,
    )
    print(weather_tool.invoke({"city": "foobar"}))
```

输出：

```text
错误：没有名为foobar的城市。
没找到这个城市
工具执行期间发生以下错误：错误：没有名为foobar的城市。
```

示例为了展示错误处理而始终抛出异常；实际工具应只在对应业务错误发生时抛出。错误输出应避免泄露密钥、堆栈或内部服务细节。

#### 5.2 输入校验错误

`handle_validation_error` 用于处理工具输入的 Pydantic 校验错误，与处理 `ToolException` 的 `handle_tool_error` 分别配置。未启用时，校验异常会继续抛出；可设置为 `True` 使用默认提示、设置字符串返回固定提示，或传入接收校验异常并返回提示的函数。

#### 5.3 其他运行异常

`handle_tool_error` 不会自动处理任意异常。网络异常、超时等需要在工具或上层调用逻辑中按具体情况处理；不要把所有异常都当作成功结果。

参考：[handle_tool_error](https://reference.langchain.com/python/langchain-core/tools/base/BaseTool/handle_tool_error)、[handle_validation_error](https://reference.langchain.com/python/langchain-core/tools/base/BaseTool/handle_validation_error)。示例行为按 `langchain-core 1.6.1` 的实现核对，其他版本请查阅对应 API 文档。

### 6. 使用第三方工具与工具包

#### 6.1 集成工具与工具包

集成工具和工具包的区别，可以理解为**一个工具**和**一组工具**：

| 类型 | 作用 | 示例 |
| --- | --- | --- |
| 集成工具 | 提供一项具体能力 | `TavilySearch` 用于搜索网页 |
| 工具包 | 提供完成一类任务所需的多个工具 | `SQLDatabaseToolkit` 提供一组数据库工具 |

例如，回答“LangChain 是什么”时，可以调用 `TavilySearch` 搜索网页；回答“销售额最高的商品是什么”时，Agent 可能需要先查看有哪些数据库表、再了解表结构，最后执行查询。SQL 工具包可以提供分别完成这些操作的工具，Agent 按需选择调用。

工具包用于组织和提供工具；例如 `get_tools()` 返回工具列表，创建工具包本身不会自动查询数据库。工具和工具包中的工具都可以由代码直接调用，或提供给模型及 Agent 使用。

#### 6.2 搜索与检索工具

搜索与检索工具都能帮 Agent 找资料，区别在于资料从哪里来、是否要事先整理：

- `WikipediaQueryRun`：直接向 Wikipedia 查询百科内容。
- `TavilySearch`：搜索当前可访问的在线网页。
- Retriever：从事先整理好的文档中找相关内容。

这里的 Agent 是能根据问题选择工具的程序。下面先分别看三种工具，再比较它们的适用场景。

##### 6.2.1 Wikipedia 查询工具：`WikipediaQueryRun`

`WikipediaQueryRun` 适合直接查询百科条目。它使用 `WikipediaAPIWrapper` 配置查询；可以把 Wrapper（封装查询细节的对象）理解为查询工具使用的设置。

注意：查询词最多使用 300 个字符；中文查询需要在 Wrapper 中设置 `lang="zh"`。

**运行前准备**：安装 `langchain-community` 和 `wikipedia`，并确认网络能够访问 Wikipedia。此示例不需要模型 API 密钥。

```python
from langchain_community.tools import WikipediaQueryRun
from langchain_community.utilities import WikipediaAPIWrapper

wiki_tool = WikipediaQueryRun(
    api_wrapper=WikipediaAPIWrapper(
        top_k_results=1,
        doc_content_chars_max=1000,
        lang="zh",
    )
)
# 使用配置好的中文 Wrapper 查询百科条目。
result = wiki_tool.invoke({"query": "猫的特征"})
print(result)
```

- **创建实例参数**
    - `WikipediaAPIWrapper(top_k_results=1, doc_content_chars_max=1000, lang="zh")` 配置查询：最多查 1 个条目、摘要最多 1000 个字符，并使用中文 Wikipedia。
    - `WikipediaQueryRun(api_wrapper=...)` 将 Wrapper 配置包装为可调用工具。
- **实例调用方法**
    - `wiki_tool.invoke({"query": "猫的特征"})`：调用 Wikipedia 查询工具。
        - 输入参数：
            - `query`：必填字符串，表示要查询的主题。
        - 响应属性：
            - 返回查询摘要文本；无匹配结果时返回提示文本。该调用返回字符串，没有需要单独说明的响应字段。

**维护状态**：该工具属于 `langchain-community` 集成；项目已宣布 sunset（停止积极维护），仓库已归档。参考：[sunset 公告](https://github.com/langchain-ai/langchain-community/issues/674)。

##### 6.2.2 网页搜索工具：`TavilySearch`

`TavilySearch` 调用 Tavily 搜索服务，从在线网页中找信息，适合查询新闻、天气等可能变化的内容。

搜索类别和返回内容可在创建工具时配置；单次调用也可按需调整搜索时间范围或限定网站。

**运行前准备**：安装 `langchain-tavily`，配置 `TAVILY_API_KEY`，并确保网络能访问 Tavily。服务套餐和计费以 Tavily 当前说明为准。

```python
from langchain_tavily import TavilySearch

tavily_tool = TavilySearch(max_results=1, topic="general")
# 搜索在线网页获取实时信息。
result = tavily_tool.invoke({"query": "今天上海天气怎么样"})
print(result)
```

- **创建实例参数**
    - `TavilySearch(max_results=1, topic="general")` 创建网页搜索工具。
    - `max_results`：限制返回网页数；`topic`：选择搜索类别，本例使用通用搜索。
    - `include_answer` 和 `include_raw_content` 等影响响应内容的选项应在创建工具时配置。
- **实例调用方法**
    - `tavily_tool.invoke({"query": "今天上海天气怎么样"})`：执行网页搜索。
        - 输入参数
            - `query`：必填字符串，表示搜索问题；也可按需传入 `time_range` 或 `include_domains` 限定时间范围或网站。
        - 响应属性
            - 返回搜索结果字典，通常包含 `results`；其中每项提供网页标题、URL 和摘要。是否附带答案或网页正文取决于创建时的配置。
- **实例属性**
    - `tavily_tool.max_results` 和 `tavily_tool.topic`：分别表示实例配置的最多返回网页数和搜索类别。

如果 `results` 为空，表示没有找到可用网页。旧版 `TavilySearchResults` 已弃用。参考：[Tavily Search 集成指南](https://docs.langchain.com/oss/python/integrations/tools/tavily_search) 和 [TavilySearch API](https://reference.langchain.com/python/langchain-tavily/tavily_search/TavilySearch)。

##### 6.2.3 将 Retriever 包装为 Agent 工具

Retriever 根据查询取回相关文档；`create_retriever_tool()` 将已有的 Retriever 包装为 Agent 可调用的工具。它不会创建向量库或自动准备文档。Retriever 的概念及创建过程见后文[检索器：Retriever](#检索器retriever)和[案例：从文档到检索问答](#案例从文档到检索问答)。

具体的工具创建、参数及 Agent 调用示例见后文[方式二：Agent 调用检索工具](#三方式二agent-调用检索工具)。其中创建的 `retriever_tool` 也可用于下文的多工具示例。工具可配置 `response_format`：默认 `"content"` 使用文档文本，`"content_and_artifact"` 还保留原始文档作为 artifact；artifact 的呈现取决于调用上下文。

参考：[create_retriever_tool API](https://reference.langchain.com/python/langchain-core/tools/create_retriever_tool)；本次调整时官方页面不可访问，具体行为请以使用版本的文档为准。

##### 6.2.4 三种工具的区别与联系

| 工具 | 信息来源 | 是否需要预先准备资料 | 适合的问题 |
| --- | --- | --- | --- |
| `WikipediaQueryRun` | Wikipedia | 否，调用时直接查询 | 百科定义、人物或历史背景 |
| `TavilySearch` | 在线网页 | 否，调用时搜索 | 最新消息、天气或广泛网页信息 |
| Retriever 工具 | 应用预先建立的知识库 | 是，需要整理、切分并索引文档 | 内部资料、指定文档或稳定的专题知识 |

可以把 Wikipedia 页面下载后放入自己的知识库，再由 Retriever 查询；此时 Wikipedia 是资料来源，Retriever 是从已保存资料中查找内容的工具。两者可能使用相同资料，但查询方式不同。Tavily 则搜索在线网页，结果受网页和搜索服务影响。

##### 6.2.5 将搜索与检索工具交给 Agent

下面假设前面已经创建好 `wiki_tool`、`tavily_tool`、`retriever_tool`，并准备好支持工具调用的聊天模型 `model`。聊天模型是能理解问题并生成回答的程序；支持工具调用的模型还能提出调用哪个工具。

```python
from langchain.agents import create_agent

tools = [wiki_tool, tavily_tool, retriever_tool]
agent = create_agent(
    model=model,
    tools=tools,
    system_prompt="结合百科、在线搜索和知识库检索结果回答问题。",
)

result = agent.invoke({
    "messages": [{
        "role": "user",
        "content": "介绍猫的感官特点，并查询今天上海天气。",
    }]
})
print(result["messages"][-1].content)
```

- **创建实例参数**
    - `create_agent(model=model, tools=tools, system_prompt=...)` 创建 Agent。
    - `model`：支持工具调用的聊天模型；`tools`：Agent 可使用的工具列表；`system_prompt`：提供回答规则。
- **实例调用方法**
    - `agent.invoke({"messages": [...]})`：根据对话调用模型和可用工具，并返回包含执行消息的结果字典。
        - 输入参数
            - `messages`：对话消息列表；本例包含一条用户消息。
        - 响应属性
            - `result["messages"]`：执行过程中的消息列表；示例读取最后一条消息的 `content` 作为最终回答。

这个问题可能需要 Retriever 或 Wikipedia 查询猫的特点，并由 Tavily 搜索当天的天气。Agent 根据问题和工具说明选择要调用的工具，再用结果组织回答；模型可能只调用其中一部分工具，实际选择受模型和搜索结果影响。

`create_agent()` 的参数和返回值参考 [LangChain API](https://reference.langchain.com/python/langchain/agents/factory/create_agent)（2026-11-24 查阅）。Tavily 参数和返回结构参考 [集成指南](https://docs.langchain.com/oss/python/integrations/tools/tavily_search) 与 [TavilySearch API](https://reference.langchain.com/python/langchain-tavily/tavily_search/TavilySearch)（2026-11-24 查阅）。Retriever 相关 API 参考本节链接（2026-11-24 查阅）。Wikipedia 示例的 API 按项目使用的 `langchain-community 0.4.2` 源码核对；该包的维护状态参见 sunset 公告。

#### 6.3 使用工具包

##### SQL 数据库工具包

`SQLDatabaseToolkit` 适合围绕数据库任务获取一组工具，例如列出表、查看表结构、查询和检查 SQL。构造时传入数据库对象 `db` 和模型 `llm`；`get_tools()` 返回工具列表，不会自动让模型查询数据库。具体工具列表以安装版本返回值为准：

准备：安装 `langchain-community` 和 `langchain-openai`，配置模型 API 密钥，并将数据库路径替换为实际路径。

```python
from langchain_community.agent_toolkits.sql.toolkit import SQLDatabaseToolkit
from langchain_community.utilities import SQLDatabase
from langchain_openai import ChatOpenAI

# 把路径替换为实际存在的数据库；选择账号可用的模型。
model = ChatOpenAI(model="gpt-4o-mini", temperature=0)
db = SQLDatabase.from_uri("sqlite:///langchain.db")
toolkit = SQLDatabaseToolkit(db=db, llm=model)
sql_tools = toolkit.get_tools()
for item in sql_tools:
    print(item.name, item.description)
```

SQLite 相对路径以运行时的工作目录为准；路径错误时可能创建空数据库。数据库应使用受限权限，按需配置只读访问。Wikipedia 和 SQL 工具包示例的适用版本及兼容性待核实。

### 7. 工具设计与安全

#### 7.1 编写清晰的名称、描述和参数

工具职责尽量明确；用名称和描述说明它做什么、何时使用，并为参数补充有意义的字段描述。需要强制满足的规则应写成实际校验，而不只写在描述里。

#### 7.2 校验工具调用与控制操作权限

模型生成的工具名和参数应视为待校验输入。执行前检查工具是否允许使用、参数是否合法、当前用户是否有权限以及操作范围是否正确。模型提出调用不代表用户已授权；写入、删除等有副作用的操作应根据风险执行权限检查或人工确认。

#### 7.3 处理第三方内容和有副作用的操作

第三方搜索结果和数据库内容属于外部数据，不应默认视为可信事实或可直接执行的指令。工具输出和日志也应避免暴露敏感数据；错误处理需要保留足够的排查信息，但不要把内部细节直接返回给模型或用户。

参考：[LangChain 工具指南](https://docs.langchain.com/oss/python/langchain/tools)、[`StructuredTool.from_function()` API](https://reference.langchain.com/python/langchain-core/tools/structured/StructuredTool/from_function)、[`BaseTool.handle_tool_error`](https://reference.langchain.com/python/langchain-core/tools/base/BaseTool/handle_tool_error)、[`ChatOpenAI.bind_tools()` API](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/bind_tools)、[Tavily 搜索集成指南](https://docs.langchain.com/oss/python/integrations/tools/tavily_search)。本文基础示例按本项目 `langchain-core 1.6.1`、Pydantic 2 的环境核对；第三方服务结果及兼容性以实际安装版本为准。

## Agent

### Agent 的作用

Agent 是一种能够根据用户目标自主决策并执行任务的程序。它通常由模型、工具和执行流程组成：模型负责理解问题与规划下一步动作，工具负责访问外部信息或执行具体操作，Agent 则负责在模型与工具之间循环调度，直到得到最终结果。

在 LangChain 中，Agent 主要用于：

- **理解用户意图**：将自然语言需求转换为可执行任务。
- **选择和调用工具**：根据任务需要调用搜索、数据库、计算器或自定义函数。
- **维护执行过程**：保存消息、工具结果和中间状态。
- **循环处理结果**：根据工具返回内容决定继续调用工具，还是直接生成最终答案。
- **扩展复杂能力**：通过中间件、结构化输出、持久化和人工审批等机制构建复杂应用。

因此，创建 Agent 的 API 不只是创建一个模型实例，而是负责组装模型、工具、状态和执行逻辑。

### `create_agent`（新版）

#### 底层原理：StateGraph 驱动的执行循环

`create_agent` 内部基于 LangGraph 的 `StateGraph` 构建了一个图（Graph），将模型调用、工具执行和路由逻辑组织为自动化的执行循环，无需额外的 `AgentExecutor`。图中只有两个节点和一条条件路由——这也正是 `create_agent` 内部 LangGraph 代码的直接映射：

```mermaid
graph TD
    START --> model["model 节点"]
    model -->|有 tool_calls| tools["tools 节点"]
    tools --> model
    model -->|无 tool_calls| END
```

图中三个核心角色：

| 角色 | 职责 | 对应 StateGraph 概念 |
|------|------|----------------------|
| **model 节点** | 调用聊天模型，根据当前消息和工具列表决定是输出回答还是请求调用工具 | `Node`（业务节点） |
| **tools 节点** | 接收模型发出的工具调用请求，执行对应工具并返回结果消息 | `Node`（执行节点，等价于 LangGraph 原生的 `ToolNode`） |
| **条件路由** | 根据 model 节点的输出，有 `tool_calls` 时流向 tools → 回到 model，无 `tool_calls` 时结束 | `ConditionalEdge`（条件边） |

用 LangGraph 手写上述流程图对应的代码（`create_agent` 内部等价逻辑）：

```python
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.prebuilt import ToolNode

# 条件路由：模型输出有 tool_calls → tools，否则 → END。
def should_continue(state):
    last_msg = state["messages"][-1]
    return "tools" if last_msg.tool_calls else END

builder = StateGraph(MessagesState)

# 注册两个核心节点。
builder.add_node("model", call_model)        # model 节点
builder.add_node("tools", ToolNode(tools))   # tools 节点

# 连接边：START → model，然后按条件分支。
builder.add_edge(START, "model")
builder.add_conditional_edges("model", should_continue)
builder.add_edge("tools", "model")           # tools 完成后回到 model

graph = builder.compile()                    # 生成可执行图
```

代码与流程图的对应关系：

| 流程图 | 对应代码 |
|--------|----------|
| START → model 节点 | `builder.add_edge(START, "model")` |
| model → 有 tool_calls → tools | `builder.add_conditional_edges("model", should_continue)` 返回 `"tools"` |
| model → 无 tool_calls → END | `should_continue` 返回 `END` |
| tools → 回到 model | `builder.add_edge("tools", "model")` |

`create_agent` 把上面这段代码封装在内部，用户一行调用即完成。`create_agent` 还支持通过 `middleware` 参数在节点执行前后插入中间件（`before_agent`、`after_agent` 等 7 种钩子），这些钩子是在上述核心图结构之外的可选包装层。想深入了解图机制，可参考 [LangGraph 章节](#langgraph)。

#### 核心能力

`create_agent` 的每一项能力都对应图（Graph）的底层机制：

| 能力 | 说明 | 对应的 StateGraph 机制 |
|------|------|------------------------|
| **执行循环** | 模型调用 → 工具执行 → 结果返回，自动循环 | `Node` + `ConditionalEdge` 构成的条件路由循环 |
| **中间件** | 7 种钩子：`before_agent`、`after_agent`、`before_model`、`after_model`、`wrap_model_call`、`wrap_tool_call`、`awrap_tool_call` | 在节点执行前后插入回调 |
| **结构化输出** | 原生 `response_format`，支持 `ToolStrategy`、`ProviderStrategy`、Pydantic 模型 | model 节点配置输出 Schema |
| **流式处理** | 逐步返回各节点的状态更新或模型消息 | `graph.stream()`，支持 `updates`、`values`、`messages` 等模式 |
| **状态持久化** | `checkpointer`（单会话）+ `store`（跨会话） | 图的检查点机制（checkpointer），每次 superstep 后保存快照 |
| **中断/恢复** | `interrupt_before` / `interrupt_after` 在指定步骤暂停，等待人工审批后继续 | 图的 `interrupt` 机制，配合 `Command(resume=...)` 恢复 |
| **子图嵌套** | 可作为子图嵌入多 Agent 系统 | `StateGraph` 的图组合能力 |

#### 基本示例

下面创建 Agent，并分别演示一次完整调用和流式读取执行更新。示例中的 `search_tool`、`calculator_tool`、`MySchema` 和 `...` 是占位写法；运行前需替换为真实工具、Schema 和检查点保存器，不需要的可选参数可以删除。

```python
from langchain.agents import create_agent

# 创建 Agent：内部生成 StateGraph，注册 model 和 tools 节点并配置条件路由。
graph = create_agent(
    model="deepseek:deepseek-chat",
    tools=[search_tool, calculator_tool],
    system_prompt="你是一位得力的助手。",
    middleware=[...],          # 可选：中间件
    response_format=MySchema,  # 可选：结构化输出
    checkpointer=...,          # 可选：持久化
)

inputs = {"messages": [{"role": "user", "content": "你好"}]}
config = {"configurable": {"thread_id": "conversation-1"}}

# 等待 Agent 执行结束后取得完整状态。
result = graph.invoke(inputs, config=config)

# 逐步读取节点状态更新。
for chunk in graph.stream(inputs, config=config, stream_mode="updates"):
    print(chunk)
```

- **创建实例参数**
    - `model`（必填）：指定 Agent 使用的聊天模型，可传模型标识字符串或聊天模型实例；模型标识取决于所用的模型集成。
    - `tools`（可选）：Agent 可调用的工具列表，元素可以是工具对象、可调用函数或工具定义字典；省略或传空列表时，Agent 不会执行工具调用循环。
    - `system_prompt`（可选）：规定模型角色和回答要求，可传字符串或 `SystemMessage`。
    - `middleware`（可选）：中间件实例，可在 Agent 执行阶段拦截或调整行为。
    - `response_format`（可选）：指定结构化响应格式，例如 Pydantic 模型或结构化输出策略；示例中的 `MySchema` 需替换为实际定义的 Schema。
    - `checkpointer`（可选）：保存单个线程（通常对应一段会话）的 Agent 状态；后续调用需使用相同的线程 ID 才能恢复状态。
- **实例调用方法**
    - `graph.invoke(inputs, config=config)`：同步执行 Agent，完成后返回最终状态字典；常用字段 `messages` 包含对话及工具调用过程中的消息。
        - 输入参数
            - `inputs`：包含 `messages` 的状态字典；示例中传入一条用户消息。
            - `config`：运行配置；启用 `checkpointer` 时通过 `configurable.thread_id` 指定要保存或恢复的会话。
    - `graph.stream(inputs, config=config, stream_mode="updates")`：流式返回各执行节点产生的状态更新，适合观察 Agent 的执行过程。
        - 输入参数
            - `inputs`：Agent 初始状态；本例与同步调用使用相同输入。
            - `stream_mode="updates"`：按节点返回状态更新；每个 `chunk` 通常是以节点名为键的字典。
        - 返回值
            - 返回可迭代对象，循环逐项得到节点更新；最终完整结果仍可通过 `invoke()` 获取。

API 参考：[create_agent](https://reference.langchain.com/python/langchain/agents/factory/create_agent)。

#### 输入输出数据结构

`create_agent` 默认使用 `MessagesState`，内部则基于继承自它的 `AgentState`。详尽的 State 定义和输出结构见 [LangGraph 预定义 State](#messagesstate预定义消息状态)——下面是仅与 `create_agent` 调用相关的输入输出要点。

**输入格式**

```python
# 输入字典，messages 为消息列表。
inputs = {
    "messages": [
        {"role": "user", "content": "今天上海天气怎么样？"}
    ]
}

# 如果启用了 checkpointer，可通过 config 指定会话 ID：
config = {"configurable": {"thread_id": "conversation-1"}}
```

`messages` 中的每条消息可以是一个字典（含 `role` 和 `content`），也可以是 LangChain 的消息对象（如 `HumanMessage`、`AIMessage`）。

**输出格式**

`invoke()` 返回的状态字典中，`messages` 包含完整的执行历史，消息类型和顺序见 [MessagesState 输出结构](#messagesstate预定义消息状态)。一次工具调用的典型消息链路：

```
HumanMessage → AIMessage(tool_calls) → ToolMessage → AIMessage(最终回答)
```

**获取最终回答**

```python
# 取最后一条消息的 content 作为最终回答。
final_answer = result["messages"][-1].content
```

启用 `checkpointer` 后，同一 `thread_id` 再次调用时，新的 `messages` 会合并到已有历史，实现多轮对话。

---

### `create_tool_calling_agent`（旧版）

#### 作用

`create_tool_calling_agent` 是 LangChain **旧版** API，只创建一条 prompt + model + output parser 的 `Runnable` 链，**不包含**执行循环。必须配合 `AgentExecutor` 使用才能完成工具调用和循环。

#### 核心能力

| 特性 | 说明 |
|------|------|
| **执行循环** | ❌ 无内置循环，需 `AgentExecutor` 外挂 |
| **中间件** | ❌ 不支持 |
| **结构化输出** | ❌ 不支持原生 `response_format` |
| **流式处理** | 通过 `agent_executor.stream()` |
| **状态持久化** | 需自行实现 |
| **中断/恢复** | 不支持 |

#### 基本用法

```python
from langchain_classic.agents import create_tool_calling_agent, AgentExecutor
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一位得力的助手。"),
    ("placeholder", "{chat_history}"),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}"),
])

# 只创建 Agent 链（Runnable），不含执行循环
agent = create_tool_calling_agent(model, tools, prompt)

# 必须用 AgentExecutor 包装才能执行
agent_executor = AgentExecutor(agent=agent, tools=tools)
response = agent_executor.invoke({"input": "谁执导了《奥本海默》？"})
```

#### 执行流程

```mermaid
graph TD
    Start["invoke({input})"] --> AgentExecutor
    AgentExecutor --> Agent["Agent 链 (prompt → model → parser)"]
    Agent -->|有 tool_calls| AgentExecutor
    AgentExecutor --> Tools["执行工具"]
    Tools --> AgentExecutor
    Agent -->|无 tool_calls| End["返回结果"]
```

---

### 3. 对比总结

| 维度 | `create_agent`（新） | `create_tool_calling_agent`（旧） |
|------|---------------------|----------------------------------|
| **所属包** | `langchain.agents` | `langchain_classic.agents` |
| **执行循环** | ✅ 内置 StateGraph | ❌ 需 AgentExecutor |
| **中间件** | ✅ 7 种钩子 | ❌ 不支持 |
| **结构化输出** | ✅ response_format | ❌ 不支持 |
| **流式处理** | `graph.stream()` | `agent_executor.stream()` |
| **状态持久化** | checkpointer + store | 需自行实现 |
| **多 Agent** | 可作为子图 | 不支持 |
| **复杂度** | 较高（概念多） | 较低（上手快） |
| **推荐度** | ⭐⭐⭐⭐⭐ | ⭐⭐（维护模式） |

---

### 4. 迁移建议

如果你正在使用旧版 `create_tool_calling_agent`，建议迁移到 `create_agent`：

```python
# 旧版写法
agent = create_tool_calling_agent(model, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools)
result = agent_executor.invoke({"input": "..."})

# 新版写法
graph = create_agent(
    model=model,
    tools=tools,
    system_prompt="你是一位得力的助手。",
)
result = graph.invoke({"messages": [{"role": "user", "content": "..."}]})
```

关键变化：
- 输入格式从 `{"input": "..."}` 变为 `{"messages": [{"role": "user", "content": "..."}]}`
- 不再需要 `ChatPromptTemplate` 和 `AgentExecutor`
- 系统提示词直接通过 `system_prompt` 参数传入

## 事件

<font style="color:rgb(28, 30, 33);">下面是一个参考表，显示各种可运行对象可能发出的一些事件。</font>

当流式传输正确实现时，对于可运行项的输入直到输入流完全消耗后才会知道。这意味着`inputs`通常仅包括`end`事件，而不包括`start`事件。

| 事件                | 名称         | 块                             | 输入                                          | 输出                                            |
| ------------------- | ------------ | ------------------------------ | --------------------------------------------- | ----------------------------------------------- |
| on_chat_model_start | [模型名称]   |                                | {"messages": [[SystemMessage, HumanMessage]]} |                                                 |
| on_chat_model_end   | [模型名称]   |                                | {"messages": [[SystemMessage, HumanMessage]]} | AIMessageChunk(content="hello world")           |
| on_llm_start        | [模型名称]   |                                | {'input': 'hello'}                            |                                                 |
| on_llm_stream       | [模型名称]   | 'Hello'                        |                                               |                                                 |
| on_llm_end          | [模型名称]   |                                | 'Hello human!'                                |                                                 |
| on_chain_start      | format_docs  |                                |                                               |                                                 |
| on_chain_stream     | format_docs  | "hello world!, goodbye world!" |                                               |                                                 |
| on_chain_end        | format_docs  |                                | [Document(...)]                               | "hello world!, goodbye world!"                  |
| on_tool_start       | some_tool    |                                | {"x": 1, "y": "2"}                            |                                                 |
| on_tool_end         | some_tool    |                                |                                               | {"x": 1, "y": "2"}                              |
| on_retriever_start  | [检索器名称] |                                | {"query": "hello"}                            |                                                 |
| on_retriever_end    | [检索器名称] |                                | {"query": "hello"}                            | [Document(...), ..]                             |
| on_prompt_start     | [模板名称]   |                                | {"question": "hello"}                         |                                                 |
| on_prompt_end       | [模板名称]   |                                | {"question": "hello"}                         | ChatPromptValue(messages: [SystemMessage, ...]) |

### Callback 处理

#### 回调概念

LangChain 提供了一个回调系统，允许在 LLM 应用的各个阶段插入自定义逻辑，适用于日志记录、监控、流式处理等场景。通过 API 中的 `callbacks` 参数订阅事件，这个参数接收实现了回调方法的处理程序对象列表。

#### 回调事件

回调系统覆盖了 LangChain 执行链路中的主要节点：

| 事件 | 触发时机 | 对应方法 |
| --- | --- | --- |
| Chat model start | 聊天模型开始运行 | `on_chat_model_start` |
| LLM start | LLM 开始运行 | `on_llm_start` |
| LLM new token | LLM/聊天模型产出一个新 token | `on_llm_new_token` |
| LLM ends | LLM/聊天模型运行结束 | `on_llm_end` |
| LLM errors | LLM/聊天模型出错 | `on_llm_error` |
| Chain start | 链开始运行 | `on_chain_start` |
| Chain end | 链运行结束 | `on_chain_end` |
| Chain error | 链运行出错 | `on_chain_error` |
| Tool start | 工具开始运行 | `on_tool_start` |
| Tool end | 工具运行结束 | `on_tool_end` |
| Tool error | 工具运行出错 | `on_tool_error` |
| Agent action | Agent 执行某个动作 | `on_agent_action` |
| Agent finish | Agent 运行结束 | `on_agent_finish` |
| Retriever start | 检索器开始运行 | `on_retriever_start` |
| Retriever end | 检索器运行结束 | `on_retriever_end` |
| Retriever error | 检索器运行出错 | `on_retriever_error` |
| Text | 任意文本被运行 | `on_text` |
| Retry | 重试事件发生 | `on_retry` |

#### 回调处理程序

上面的事件表说明了执行过程中可能发生什么；要在事件发生时记录日志或执行其他逻辑，需要先编写**回调处理程序**（Callback Handler）。它是一个对象，其中的方法负责处理相应的事件。例如，需要在聊天模型开始和结束时记录日志，就可以继承 LangChain 提供的 `BaseCallbackHandler`，分别重写 `on_chat_model_start` 和 `on_llm_end`，不必实现所有事件方法。

组件运行时，`CallbackManager`（回调管理器）将事件分发给已注册的处理程序，并调用其中对应的方法。

聊天模型开始时使用 `on_chat_model_start`；非聊天的文本 LLM 开始时使用 `on_llm_start`。两类模型结束时都可通过 `on_llm_end` 接收结果。具体会触发哪些事件取决于组件和运行方式。

#### 注册回调处理程序

定义处理程序后，还需要通过 `callbacks` 注册它，LangChain 才能在运行时调用它。常见的传递位置有两种：

- **构造时注册**：例如 `ChatOpenAI(callbacks=[handler])`。该处理程序随这个模型实例使用，用于该实例的调用；它通常只作用于该组件自身。
- **调用时注册**：例如 `chain.invoke(input, config={"callbacks": [handler]})`。处理程序用于这次调用，并可向参与本次执行的子组件传播，例如链中的提示模板和模型；后续调用不会仅因这一次注册而自动使用该处理程序。

因此，一次链调用可能产生多个同类事件：`prompt | model` 中，链本身和提示模板都可能触发 `on_chain_start`。这不表示模型一定调用了两次；可结合事件类型和运行标识判断。下面的示例展示如何定义处理程序并在调用时注册。

以上说明依据本地安装的 `langchain-core 1.6.1` 核对；完整方法及版本差异可参考 [BaseCallbackHandler API](https://reference.langchain.com/python/langchain-core/callbacks/base/BaseCallbackHandler)。本次官方页面未能访问，具体行为以所用版本为准。

#### 运行时传递回调示例

在 `invoke()` 时通过 `config` 传入回调，可以避免手动将处理程序附加到每个嵌套对象上——所有涉及的对象都会共用这些回调：

```python
from langchain_core.callbacks import BaseCallbackHandler
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI


class LoggingHandler(BaseCallbackHandler):
    def on_chat_model_start(self, serialized, messages, **kwargs) -> None:
        print("Chat model started")

    def on_llm_end(self, response, **kwargs) -> None:
        print(f"Chat model ended, response: {response}")

    def on_chain_start(self, serialized, inputs, **kwargs) -> None:
        print(f"Chain {serialized.get('name')} started")

    def on_chain_end(self, outputs, **kwargs) -> None:
        print(f"Chain ended, outputs: {outputs}")


callbacks = [LoggingHandler()]
llm = ChatOpenAI(model="gpt-4")
prompt = ChatPromptTemplate.from_template("What is 1 + {number}?")
chain = prompt | llm
chain.invoke({"number": "2"}, config={"callbacks": callbacks})
```

输出中可以看到链和模型的事件依次触发：

```text
Chain RunnableSequence started
Chain ChatPromptTemplate started
Chain ended, outputs: messages=[HumanMessage(content='What is 1 + 2?')]
Chat model started
Chat model ended, response: ...
Chain ended, outputs: content='3' ...
```

#### 自定义回调：流式输出

除了日志，回调还可以实现流式输出。通过重写 `on_llm_new_token`，可以在模型逐 token 生成时立即获取每个 token：

```python
from langchain_openai import ChatOpenAI
from langchain_core.callbacks import BaseCallbackHandler
from langchain_core.prompts import ChatPromptTemplate

class MyCustomHandler(BaseCallbackHandler):
    def on_llm_new_token(self, token: str, **kwargs) -> None:
        print(f"My custom handler, token: {token}")


prompt = ChatPromptTemplate.from_messages(["给我讲个关于{animal}的笑话，限制20个字"])
# streaming=True 启用流式生成；callbacks 将自定义处理程序传入构造函数
model = ChatOpenAI(
    model="gpt-4", streaming=True, callbacks=[MyCustomHandler()]
)
chain = prompt | model
response = chain.invoke({"animal": "猫"})
print(response.content)
```

输出中每个 token 都会触发 `on_llm_new_token`：

```text
My custom handler, token: 猫
My custom handler, token: 对
My custom handler, token: 主
My custom handler, token: 人
...
猫对主人说："你知道我为什么不笑吗？" 主人摇头，猫说："因为我是'喵'星人，不是笑星人。"
```

> 完整的事件列表和 `BaseCallbackHandler` 接口参考 [LangChain API 文档](https://api.python.langchain.com/en/latest/callbacks/langchain_core.callbacks.base.BaseCallbackHandler.html)。

## 调试

### 1. 概念

**调试，就是在程序运行时查看它做了什么，找出问题发生在哪里。**

例如，你让 Agent 搜索电影信息，最后却得到了错误答案。只看答案还不够，你还想知道：

- 有没有调用搜索工具？
- 搜索的关键词对不对？
- 工具有没有返回结果？

开启调试日志后，可以在终端中查看这些过程。不需要一开始就读懂每个字段，先学会找到工具调用和返回结果即可。

### 2. 使用场景

| 遇到的问题 | 先检查什么 |
| --- | --- |
| 期待搜索，但 Agent 直接回答了 | 是否出现工具调用 |
| 工具执行失败 | 工具名称、传入参数和报错 |
| 最终答案不正确 | 工具实际返回了什么 |
| 程序一直没有结束 | 最后的日志停在哪一步 |

**初学时，使用新版 `create_agent(..., debug=True)` 就可以开始排查，不必同时打开所有日志开关。**

### 3. API 说明

#### 0. 输出与区别

| 方式 | 输出什么 | 主要区别 |
| --- | --- | --- |
| debug | 较详细的执行过程、输入和输出 | 在终端排查细节；`debug=True` 针对当前 Agent，`set_debug(True)` 是全局设置 |
| verbose | 较简洁的执行过程 | 看程序大致走到了哪一步，是否输出取决于组件 |
| LangSmith | 可在网页回看的运行记录、输入和输出 | 需要单独配置，适合保存记录、之后回看 |

#### 1. debug

在创建 Agent 时加上 `debug=True`，运行时就会在终端输出执行过程。

```python
agent = create_agent(model, tools=tools, debug=True)
```

它只负责当前 Agent 的调试输出。排查结束后，删除这个参数或改为 `debug=False` 即可。

**debug 控制的是“是否自动打印执行信息”，不是“是否生成工具调用数据”。** 如果本次确实发生了工具调用：

| 配置 | 是否自动输出调试日志 | 消息数据是否仍然存在 |
| --- | --- | --- |
| `debug=True` | 自动输出执行过程，可以看到含 `tool_calls` 的模型消息和工具返回的 `ToolMessage` | 存在 |
| `debug=False` | 不通过这个开关自动输出；手动 `print()` 或其他日志配置仍可能输出 | 仍然存在 |

`tool_calls` 保存模型请求调用的工具及参数，`ToolMessage` 保存工具返回的结果，它们本身不是 debug 日志。**关闭 debug 后，仍可手动打印返回的消息：**

```python
response = agent.invoke(inputs)

for message in response["messages"]:
    print(message)
```

这里的 `inputs` 是传给 Agent 的输入，例如 `{"messages": [{"role": "user", "content": "请搜索电影资料"}]}`。没有发生工具调用时，不会凭空出现工具调用请求或结果。

也可以使用全局开关 `set_debug(True)`，可能影响同一程序中的多个组件：

```python
from langchain_core.globals import set_debug

set_debug(True)
set_debug(False)
```

#### 2. verbose

`set_verbose(True)` 是全局设置，用于查看较简洁的执行过程，可能影响同一程序中的多个组件。

```python
from langchain_core.globals import set_verbose

set_verbose(True)
set_verbose(False)
```

以上代码仅展示开关写法。实际使用时，先开启，执行要检查的代码，再关闭；`set_verbose(True)` 应放在创建相关组件之前。

**注意：`set_verbose(True)` 不保证所有组件都有日志，也不能替代新版 Agent 的 `debug=True`。** 这两个函数也不是旧版专属，不需要把它们理解成“旧版开关”。

#### 3. LangSmith

LangSmith 是一个可以在网页中查看运行记录的平台。终端日志适合临时检查；想保存记录、之后回看模型和工具的输入输出时，再学习 LangSmith。

它需要单独配置账号和追踪开关，**不是加上 `debug=True` 就会自动上传**。初学阶段可以先跳过，等本地调试熟悉后再接入。

### 4. 示例

#### 给已有 Agent 打开日志

假设前面已经创建好模型 `model` 和工具列表 `tools`，只需要在创建 Agent 时加一行 `debug=True`，其他调用方式保持不变：

```python
from langchain.agents import create_agent

agent = create_agent(
    model,
    tools=tools,
    system_prompt="你是一位助手，需要查找资料时请使用搜索工具。",
    debug=True,
)

response = agent.invoke({
    "messages": [
        {"role": "user", "content": "请搜索：谁执导了电影《奥本海默》？"}
    ]
})

print(response["messages"][-1].content)
```

`invoke()` 在这里负责执行 Agent，`debug=True` 才负责开启日志。示例仍需要有效的模型与搜索工具配置，运行可能产生服务费用。

#### 运行后看哪里

先在日志中找三类内容，不用逐字阅读整段输出：

| 日志中的内容 | 可以怎么理解 |
| --- | --- |
| `tool_calls` | 模型准备调用什么工具，以及传什么参数 |
| `ToolMessage` | 工具执行后返回的结果 |
| 最后一条 AI 回复 | 模型给用户的回答 |

如果本次确实调用了搜索工具，过程可以简化理解为下面这样；这不是终端日志的固定格式：

```text
模型请求搜索 → 搜索工具返回资料 → 模型根据资料回答
```

提示词不保证模型一定调用工具，应以实际日志为准。日志也不是模型完整的内部思考过程。分享日志前，先检查有没有密钥或个人信息。

### 排查顺序

1. **先看报错**：找到异常类型和最后的错误说明。
2. **模型有问题**：检查模型名称、接口地址和 API Key。
3. **工具有问题**：检查工具参数、工具自己的密钥和网络。
4. **没有明显报错但结果不对**：开启 `debug=True`，检查是否调用工具、返回内容是否正确。
5. **排查结束**：关闭调试输出，保留正常的结果打印。

初学时记住：**新版 Agent 先用 `debug=True`；verbose 看大致过程，debug 看更多细节；需要保存运行记录时再学 LangSmith。**

### 参考资料

需要深入时再阅读，入门阶段不要求查看源码；日志的具体格式以安装版本为准。

- [LangSmith 与 LangChain 集成](https://docs.langchain.com/langsmith/trace-with-langchain)
- [Agent 工厂源码](https://github.com/langchain-ai/langchain/blob/master/libs/langchain_v1/langchain/agents/factory.py)
- [全局配置源码](https://github.com/langchain-ai/langchain/blob/master/libs/core/langchain_core/globals.py)



# LangServe

## 概述与弃用说明

> **历史方案说明：** LangServe 已于 2024 年 11 月 18 日弃用，项目仓库于 2026 年 5 月 5 日归档。官方建议新项目使用 LangGraph Platform，详情见[迁移说明](https://github.com/langchain-ai/langserve/blob/main/MIGRATION.md)。本节保留 LangServe 的基本用法，供学习相关概念及维护既有服务时参考。

LangServe 将 LangChain 的 Runnable 或 Chain 暴露为 HTTP API。服务端负责发布和执行链；客户端通过 `RemoteRunnable` 或普通 HTTP 请求调用它。下文结合本地学习项目的[服务端](../../lm-ai-future/study/day5-langchain-chat-model/02-langserve/app/server.py)、[LangChain 客户端](../../lm-ai-future/study/day5-langchain-chat-model/02-langserve/app/client.py)和 [HTTP 客户端](../../lm-ai-future/study/day5-langchain-chat-model/02-langserve/app/client_req.py)说明。

## 一、服务端

### 服务端的作用和处理流程

服务端可以理解为“提供能力的一方”：它把模型或处理流程发布成接口，等待客户端来调用。

示例中的几个组件分别负责：

- `FastAPI`：创建 Web 应用，负责接收 HTTP 请求和返回响应。
- `ChatOpenAI`：连接配置的模型服务，发送消息并获取回复。
- `ChatPromptTemplate`：按模板整理提示词，可以在调用前填入主题等变量。
- `add_routes()`：将模型或处理链挂载到指定路径，让客户端可以通过 HTTP 调用。

一次调用大致经过以下步骤：

1. 客户端向服务端的某个接口发送输入。
2. 服务端根据该接口的输入结构验证数据。
3. 如果接口包含提示词模板，先用输入变量填充模板。
4. 服务端调用模型，按接口配置处理模型返回的结果。
5. 服务端将结果转换为 HTTP 响应，返回给客户端。

```text
客户端请求 → FastAPI 路由 → Runnable / Chain → 模型或其他组件 → HTTP 响应
```

这里的 Runnable 可以先理解为“能够被调用的组件或处理链”。接口的输入、输出结构由挂载的 Runnable 决定；LangServe 使用 Pydantic 进行数据校验，基础用法见上方 [Pydantic 小节](#pydantic)。

### 依赖安装与模型配置

运行服务前，需要准备依赖、服务地址和密钥：

1. **安装依赖。**如果是独立的 uv 项目，可以在项目目录执行：

    ```bash
    uv add "langserve[server]>=0.3.0" langchain-openai uvicorn
    ```

    `uv add` 会更新项目依赖和锁文件并同步环境。当前学习仓库已有对应依赖，在 `lm-ai-future` 根目录运行 `uv sync` 即可按父项目配置准备环境。

2. **配置模型服务。**示例从环境变量读取地址和密钥。可以在仓库根目录的 `.env` 中填写，也可以在启动前设置同名环境变量：

    ```dotenv
    DEEPSEEK_BASE_URL=https://api.deepseek.com
    DEEPSEEK_API_KEY=填写自己的密钥
    ```

    - `DEEPSEEK_BASE_URL`：模型服务的地址。
    - `DEEPSEEK_API_KEY`：访问模型服务使用的密钥。
    - 示例通过 `import core.config` 加载公共配置，其中的 `load_dotenv()` 会读取 `.env`。不要提交真实密钥，也不要把密钥打印到日志中。

3. **检查模型名称。**当前服务端源码将名称写死为 `deepseek-chat`，仅修改环境变量不会改变它。
    - 如果直连 DeepSeek 官方 API，先将代码中的模型名称改为账号支持的模型，例如官方当前文档列出的 `deepseek-flash`。
    - 官方公告称 `deepseek-chat` 已于 **2026 年 7 月 24 日 15:59 UTC** 后停用。第三方兼容服务是否支持该名称，应以其文档为准。

### add_routes：发布 Runnable

下面是当前服务端的核心部分，完整示例还包含 CORS 配置和 Uvicorn 启动代码：

```python
import os

from fastapi import FastAPI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
from langserve import add_routes

import core.config

app = FastAPI(title="LangChain 服务器")
llm = ChatOpenAI(
    model="deepseek-chat",
    base_url=os.getenv("DEEPSEEK_BASE_URL"),
    api_key=os.getenv("DEEPSEEK_API_KEY"),
)

add_routes(app, llm, path="/openai")
add_routes(app, llm | StrOutputParser(), path="/openai_str_parser")

prompt = ChatPromptTemplate.from_template("告诉我一个关于 {topic} 的笑话")
add_routes(app, prompt | llm, path="/openai_ext")
```

可以按以下顺序理解这段代码：

1. `app` 是 FastAPI 应用，负责接收客户端请求。
2. `llm` 是配置好的聊天模型对象，负责调用模型服务。
3. `add_routes(app, runnable, path=...)` 把模型或处理链挂到指定路径。
    - `app`：接口属于哪个 Web 应用。
    - `runnable`：请求到达后执行哪个模型或处理链。
    - `path`：客户端通过哪个路径访问它。
4. `prompt | llm` 表示先填充提示词，再将结果传给模型；`llm | StrOutputParser()` 表示先调用模型，再提取文本。

三个路由使用同一个 `llm`，但传给它的内容和处理返回值的方式可以不同。

### 三个路由的输入和输出

1. **`/openai`：直接调用模型。**
    - 输入：字符串或提示词消息，例如客户端事先准备好的“写一个关于猫的故事”。
    - 执行：将输入交给 `llm`。
    - Python 客户端得到：`AIMessage` 消息对象。
2. **`/openai_str_parser`：调用模型后提取文本。**
    - 输入：字符串或提示词消息。
    - 执行：`llm | StrOutputParser()`，先调用模型，再提取文本。
    - Python 客户端得到：普通字符串。
3. **`/openai_ext`：先在服务端填充提示词。**
    - 输入：包含主题的字典，例如 `{"topic": "猫"}`。
    - 执行：`prompt | llm`，先把主题填入模板，再调用模型。
    - Python 客户端得到：`AIMessage` 消息对象。

数据经过的步骤如下：

```text
客户端提示词 → /openai → 模型 → AIMessage
客户端提示词 → /openai_str_parser → 模型 → StrOutputParser → 字符串
{topic}     → /openai_ext → 服务端提示词 → 模型 → AIMessage
```

- `/openai` 的提示词可以由客户端组织；`/openai_ext` 则由服务端把 `topic` 填入“告诉我一个关于 {topic} 的笑话”。
- 路径名中的 `openai` 只是示例命名，实际模型服务由 `ChatOpenAI` 的配置决定。
- 聊天模型通常返回 `AIMessage`，可用 `.content` 读取消息正文；经过 `StrOutputParser` 后得到普通字符串，不再有 `.content`。
- 直接使用 HTTP 时，消息对象在网络中表现为 JSON 对象，而不是 Python 对象。

### 常用端点与接口文档

路径前缀相当于一组接口的共同开头。以 `/openai_ext` 为例，默认注册的常用端点包括：

- `POST /openai_ext/invoke`：执行一次调用，等待完整结果。
- `POST /openai_ext/batch`：一次提交多个输入，批量处理。
- `POST /openai_ext/stream`：逐步接收最终输出。
- `POST /openai_ext/stream_log`：接收运行过程和中间步骤。
- `POST /openai_ext/stream_events`：接收运行事件。
- `GET /openai_ext/input_schema`：查看接口要求的输入结构。
- `GET /openai_ext/output_schema`：查看接口的输出结构。

实际端点以安装版本及 `add_routes()` 的配置为准。当前项目使用的 LangServe 0.3.3 路径为 `/stream_events`；旧资料中出现的 `/astream_events` 不应直接当作当前项目的接口路径。

例如，普通 HTTP 单次调用时，业务输入是 `{"topic": "猫"}`，但发送的请求体还需要在外面包一层 `input`：

```json
{"input": {"topic": "猫"}}
```

读取响应时注意：

- `output`：实际输出；`metadata`：本次运行的元信息。
- `/openai_ext` 的 `output` 是包含 `content` 等字段的消息对象；`/openai_str_parser` 的 `output` 是字符串。
- 直接发起批量 HTTP 请求时使用 `inputs` 数组，不是单次调用的 `input`。

### 服务启动与安全注意事项

按以下顺序启动：

1. 确认依赖、模型地址、密钥和模型名称已经准备好。
2. 进入 `lm-ai-future` 根目录，运行已有服务端：

    ```bash
    uv sync
    uv run python study/day5-langchain-chat-model/02-langserve/app/server.py
    ```

3. 服务默认监听 `localhost:8000`。启动后可访问 [http://localhost:8000/docs](http://localhost:8000/docs)，查看接口及实际输入结构。
4. 保持服务运行，再打开另一个终端运行客户端。首次同步依赖和调用模型可能需要网络；真实模型调用可能产生费用。

- 当前示例没有展示身份认证，CORS 配置也较宽松，只适合本机学习，不应直接暴露到公网。
- LangServe 0.2.0 及更早版本与 Pydantic 2 组合时可能无法生成 OpenAPI 文档；使用 Pydantic 2 时至少需要 LangServe 0.3.0。
- LangServe 0.0.13 至 0.0.15 的 Playground 曾存在任意文件访问问题，官方称 0.0.16 已修复；维护旧服务时应检查版本。
- 官方仓库将服务端事件的客户端回调列为限制，具体支持情况应结合安装版本和配置验证。
- 每次独立请求不会自动保留上一次对话；需要多轮对话时，应显式提供历史或实现会话管理。

## 二、客户端

### 客户端的作用和调用流程

客户端可以理解为“使用服务的一方”。一次调用通常要做三件事：

1. 准备输入，例如用户给出的主题“猫”。
2. 选择要调用的服务端接口，发送请求。
3. 接收结果，并从中取出需要展示的内容。

示例提供两种调用方式：

- `RemoteRunnable`：LangServe 提供的 Python 客户端，适合和 LangChain 组件组合。
- `requests`：直接发送 HTTP 请求，适合学习请求和响应的具体格式。

```text
RemoteRunnable → LangServe HTTP 接口 → 还原为 LangChain 对象
requests       → LangServe HTTP 接口 → 手动解析 JSON / SSE
```

二者底层都是 HTTP 调用，区别主要是哪些工作由工具封装、哪些需要自己处理。JavaScript 项目还可使用 [LangChain.js 的 LangServe 客户端](https://js.langchain.com/docs/ecosystem/langserve)。

如果 Python 客户端位于单独的 uv 项目，可以按使用方式安装依赖：

```bash
uv add "langserve[client]>=0.3.0" langchain-core requests
```

以下示例均假设服务端已在本机的 `8000` 端口启动，并使用服务商当前支持的模型配置。

### Prompt 创建位置

Prompt（提示词）是发送给模型的任务说明，例如“写一个关于猫的故事”。模板中的 `{topic}` 是占位符，调用时可以用“猫”或其他主题替换。

提示词可以由客户端或服务端准备：

1. **客户端创建提示词：**
    - 客户端定义模板，把 `{"topic": "猫"}` 填入模板。
    - 客户端将得到的提示词发送给 `/openai`，服务端再调用模型。
    - 适合不同客户端需要灵活调整提示词的场景。
2. **服务端创建提示词：**
    - 客户端向 `/openai_ext` 发送 `{"topic": "猫"}`。
    - 服务端把主题填入自己的模板，再调用模型。
    - 适合多个客户端共用固定提示词、由服务端统一管理的场景。

对照本例，两种数据流分别是：

```text
客户端创建：主题 → 客户端填充 Prompt → /openai → 模型
服务端创建：主题 → /openai_ext → 服务端填充 Prompt → 模型
```

两端也可以分别处理一部分内容，但必须先约定接口的输入结构。例如，本例的 `/openai_ext` 需要包含 `topic` 的字典，不能把客户端生成的 `ChatPromptValue` 直接作为它的输入。

### RemoteRunnable 链式调用

`RemoteRunnable` 把远程服务包装成 Runnable，因此可以使用 `invoke()` 等熟悉的方法。先看服务端负责创建提示词的情况：

```python
from langserve import RemoteRunnable

remote = RemoteRunnable("http://localhost:8000/openai_ext/", timeout=60)
result = remote.invoke({"topic": "猫"})
print(result.content)
```

这段代码依次完成：

1. 创建 `remote`，指定服务端的 `/openai_ext/` 路径。
2. 使用 `invoke()` 发送主题；这里直接传业务输入，不需要手动加 HTTP 请求体中的 `input` 外层。
3. 接收模型返回的 `AIMessage`，通过 `.content` 读取消息正文。

客户端也可以先在本地组织提示词，再把提示词交给远程模型。下面对应示例中的 `/openai` 调用：

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnableMap
from langserve import RemoteRunnable

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个喜欢写故事的助手"),
    ("user", "写一个故事，主题是：{topic}"),
])
remote = RemoteRunnable("http://localhost:8000/openai/", timeout=60)
chain = prompt | RunnableMap({"openai": remote})

result = chain.invoke({"topic": "猫"})
print(result["openai"].content)
```

这段代码的调用过程是：

1. `prompt` 定义系统消息和用户消息，并将 `topic` 留作占位符。
2. `remote` 指向服务端的 `/openai/`，它只负责远程调用。
3. `prompt | RunnableMap({"openai": remote})` 将提示词模板和远程调用组合成一条链。
4. `chain.invoke({"topic": "猫"})` 先填充提示词，再请求服务端的 `/openai/invoke`。
5. `RunnableMap` 按分支名收集结果，得到类似 `{"openai": AIMessage(...)}` 的字典；`openai` 是客户端定义的键。
6. `result["openai"].content` 读取消息正文。

如果将远程路径改为 `/openai_str_parser/`，则 `result["openai"]` 是字符串，应直接使用，不能再读取 `.content`。

### requests HTTP 调用

`requests` 不会替你创建 LangChain 链，需要自己写完整接口地址和请求体。下面调用同一个 `/openai_ext`，可以和前面的 `RemoteRunnable` 示例对照：

```python
import requests

response = requests.post(
    "http://localhost:8000/openai_ext/invoke",
    json={"input": {"topic": "猫"}},
    timeout=60,
)
response.raise_for_status()
result = response.json()
print(result["output"]["content"])
```

这段代码依次完成：

1. 向 `/openai_ext/invoke` 发送 POST 请求，并用 `json` 参数提供请求体。
2. 请求体中的 `input` 是 LangServe 的外层字段，里面的 `topic` 才是业务输入。
3. `raise_for_status()` 在 HTTP 状态表示失败时抛出异常。
4. `response.json()` 将响应体转换为 Python 数据，再用 `result["output"]["content"]` 读取消息正文。实际模型回复随请求而变化。

### 两种调用方式对比

- **使用 `RemoteRunnable`：**
    - 地址写到路径前缀，例如 `/openai_ext/`；调用方法决定请求哪个端点。
    - 直接传业务输入，例如 `{"topic": "猫"}`。
    - 工具会将可识别的消息还原为 LangChain 对象，也可以通过 `|` 与其他 Runnable 组合。
    - 适合已经使用 LangChain 的 Python 客户端。
- **使用 `requests`：**
    - 自己写完整端点，例如 `/openai_ext/invoke`。
    - 自己构造 `{"input": ...}` 等请求体。
    - 自己解析 JSON；流式场景还要处理 SSE 事件。
    - 适合学习 HTTP 请求，或参考这种方式使用其他语言调用服务。

如果一个示例调用 `/openai` 写故事、另一个调用 `/openai_ext` 讲笑话，内容不同主要是**路由和提示词不同**，不能归因于客户端工具不同。

### 同步、批量与流式调用

根据希望如何接收结果，可以选择：

1. `invoke()`：调用一次，等待完整结果。
2. `batch()`：提交多个输入，得到对应的多个结果。
3. `stream()`：调用一次，逐步接收输出片段。

下面的 `RemoteRunnable` 批量调用会产生多次模型调用：

```python
from langserve import RemoteRunnable

remote = RemoteRunnable("http://localhost:8000/openai_ext/", timeout=60)
results = remote.batch([{"topic": "猫"}, {"topic": "狗"}])
for result in results:
    print(result.content)
```

流式调用同样直接传一个业务输入；`chunk` 是输出片段，可能为空，不应假设每个片段都有文本：

```python
from langserve import RemoteRunnable

remote = RemoteRunnable("http://localhost:8000/openai_ext/", timeout=60)
for chunk in remote.stream({"topic": "猫"}):
    print(chunk.content, end="", flush=True)
```

如果直接使用 `requests` 调用 `/stream`，需要设置 `stream=True` 并解析 SSE 事件。以下示例针对本项目的文本消息，只打印 `data` 事件中的文本：

```python
import json

import requests

with requests.post(
    "http://localhost:8000/openai_ext/stream",
    json={"input": {"topic": "猫"}},
    stream=True,
    timeout=60,
) as response:
    response.raise_for_status()
    event = ""
    for line in response.iter_lines(decode_unicode=True):
        if line.startswith("event:"):
            event = line[len("event:"):].strip()
        elif line.startswith("data:") and event == "data":
            chunk = json.loads(line[len("data:"):])
            print(chunk.get("content", ""), end="", flush=True)
        elif not line:
            event = ""
```

理解这个流式示例时，可以先记住：

- SSE 使用 `event` 区分数据、元信息、结束等事件，`data` 保存事件内容。
- `stream=True` 使 `requests` 不必先下载完整响应，但不保证服务端一定及时产生数据。
- 上面的代码不是通用 SSE 客户端；实际项目还应处理错误事件、连接中断和非文本内容。

### 常见问题与排查

- **连接失败：**检查服务是否启动、端口是否为 `8000`、服务和客户端是否在同一台机器。
- **模型调用失败：**检查模型名称、服务地址、密钥、账号权限和服务商状态。
- **HTTP 422：**检查请求体的 `input` 是否符合目标路由的输入结构。
- **字符串没有 `.content`：**检查是否调用了返回字符串的 `/openai_str_parser`。
- **列表被当成单个主题：**单次调用传字典；多个输入使用 `batch()`。

特别注意：在示例的单变量 `ChatPromptTemplate` 上游使用 `chain.invoke([{"topic": "猫"}])` 时，整个列表会作为 `topic` 的值，而不是批量调用。原客户端代码使用了这一形式，学习时应改为 `chain.invoke({"topic": "猫"})`；批量调用则使用 `chain.batch([{"topic": "猫"}])`。

**参考资料：**[LangServe 官方仓库](https://github.com/langchain-ai/langserve)、[迁移说明](https://github.com/langchain-ai/langserve/blob/main/MIGRATION.md)、[DeepSeek 旧模型停用公告](https://api-docs.deepseek.com/news/news260424)、[DeepSeek API 接入说明](https://api-docs.deepseek.com/quick_start/pricing)、[Requests 高级用法](https://requests.readthedocs.io/en/latest/user/advanced/)。


# RAG

## RAG 概述

### 什么是 RAG

RAG（Retrieval-Augmented Generation，检索增强生成）是一种让大语言模型在回答时参考外部资料的方法。应用先根据问题检索可能相关的内容，再将检索结果与问题一起交给模型生成回答。

例如，回答企业报销制度的问题时，应用可以先查找最新制度中的相关条款，再让模型结合条款回答。RAG 在推理时提供参考资料，通常不改变模型参数；知识更新后，可更新索引，让后续查询使用新资料。

### 适用场景与局限

- **适用场景**：资料量超过单次上下文容量、资料经常更新，或回答需要参考企业知识库、产品文档等外部来源。
- **上下文与成本**：检索可以挑选部分资料放入上下文，避免每次都发送全部文档，但加载、索引、检索和模型调用也会产生开销。
- **回答质量**：检索结果可能缺失、过时或不相关；即使资料正确，模型仍可能理解错误或编造内容。应结合引用来源、权限控制和效果评估使用，不能把 RAG 当作消除幻觉的保证。
- **检索方式**：向量检索适合查找语义相近的内容；精确术语、编号等也可能需要关键词检索。两种方式可以结合使用。

### RAG 与微调的区别

| 对比项 | RAG | 微调（Fine-tuning） |
| --- | --- | --- |
| 主要方式 | 查询时提供外部参考资料 | 使用训练数据进一步调整模型参数 |
| 常见用途 | 利用可更新的知识，并保留资料来源 | 改善特定任务表现、输出风格或行为 |
| 知识更新 | 更新资料和索引后可用于后续检索 | 数据变化后通常需要重新训练或调整模型 |
| 局限 | 依赖检索质量与资料质量 | 不保证记住最新知识，也不保证消除幻觉 |

两者可以结合：先通过微调改善模型的任务表现，再用 RAG 提供回答时需要的资料。

## RAG 的工作流程

RAG 通常分为**知识库准备**和**问答过程**：前者将资料整理为可检索的数据，后者根据问题找出相关内容，再交给模型生成回答。下图展示一个常见流程；实际系统可根据数据和检索需求增减步骤。

![RAG 知识准备与问答流程](img/AI/image-20260319174916640.png)

### 知识库准备

#### 1. 加载资料

加载是把网页、文件等来源的内容转换为应用可处理的文档。输入是原始资料；输出通常包含正文和来源、标题等元数据，供切分、检索和来源追溯使用。网页和文件加载的示例见后文“文档加载器”。

#### 2. 切分文本

切分是将较长的文档拆成适合检索的文本块。输入是加载后的文档；输出是多个文本块及其来源等元数据。可按段落、章节或长度切分：块过大可能带入无关内容，过小可能丢失上下文；适当重叠有助于保留边界信息。

#### 3. 文档向量化

向量化使用 Embedding（嵌入）模型把文本块编码为数字向量，供后续相似度计算。输入是文本块；输出是与文本块对应的向量。具体原理和 API 见后文“向量与 Embedding”。

#### 4. 存储与建立索引

输入是文本块、向量及来源等元数据；存储后得到可以查询的记录。索引按特定结构组织向量，帮助检索时缩小候选范围；不是所有索引都采用近似搜索。建立索引时，应确保模型、索引和查询所用的向量维度与相似度度量兼容。资料变化时应同步更新相关记录和索引。

### 问答过程

#### 1. 准备查询

系统接收用户问题并准备查询。采用向量检索时，Embedding 模型将问题编码成查询向量；该向量与知识库中的文档向量需要处于兼容的向量空间并具有匹配的维度。有些模型为查询和文档提供不同的编码方式。

例如，用户输入“报销需要哪些材料？”，系统生成查询向量，供下一步查找相关制度片段。

#### 2. 检索与召回

检索是根据用户问题在知识库中查找资料的过程；**召回**指从中找出一批可能有用的候选内容。这一步的目标是尽量不要漏掉有用资料，候选中也可能混入不够相关的内容。

- **输入**：用户问题或查询向量，以及可选的过滤条件。
- **处理**：使用关键词检索、向量检索或两者结合，找出与问题可能相关的片段。
- **输出**：候选片段，通常还包含来源、分数等信息；结果可能已经按初始相关度排序。

例如，用户问“报销需要哪些材料？”，系统从制度中召回以下三个片段，顺序仅为示意：

| 初始顺序 | 召回的候选片段 | 与问题的关系 |
| --- | --- | --- |
| 1 | 报销申请应在费用发生后 30 天内提交。 | 与报销相关，但主要讲时间。 |
| 2 | 差旅报销需提交发票、行程单和报销申请单。 | 直接回答差旅报销需要的材料。 |
| 3 | 报销申请需经部门负责人审批。 | 与报销相关，但主要讲审批流程。 |

召回像从书架上先挑出几本可能有用的书：它缩小了查找范围，但不能保证每个候选都回答了问题，也可能漏掉相关资料。

#### 3. 重排（可选）

重排是对**已经召回的候选片段**进一步判断和排序。常见做法是将用户问题与每个候选片段一起交给重排模型评分，再按评分调整顺序。它不会自动去知识库查找召回阶段遗漏的资料。

以上面的候选为例，重排可能发现第 2 条更直接回答“需要哪些材料”，于是将其排在前面，其他两条排在后面：

1. 差旅报销需提交发票、行程单和报销申请单。
2. 报销申请应在费用发生后 30 天内提交。
3. 报销申请需经部门负责人审批。

应用可以根据配置将排序靠前的片段交给生成模型；例如先召回 10 条，再选重排后的前 3 条，数量只是示例。上述示例假设用户询问的是差旅报销，实际问题不明确时仍需结合制度或向用户确认。

重排相当于对已经挑出的书再仔细比较，决定先看哪几本。它是可选步骤，会增加模型调用和处理开销，也不能保证排序或最终回答一定正确；如果不重排，可以直接使用召回阶段的结果。

#### 4. 生成回答

应用将用户问题、选中的文本片段及必要指令组织为上下文，交给生成模型；输出是自然语言回答，可附带所用资料的来源。如果没有足够相关的资料，应提示资料不足，而不是将无依据的回答当作事实。引用来源有助于核查，但仍需评估生成内容是否正确。

## 文档加载器

### 文档加载器概述

文档加载器（Document Loader）从文件、网页或其他数据源读取内容，转换为 LangChain 的 `Document` 对象，供后续切分、索引或检索使用。`Document.page_content` 保存正文，`Document.metadata` 保存来源、页码等信息；具体内容取决于加载器和数据源。

加载器只负责读取和解析，不会自动建立向量库。不同数据源需要不同的加载器和构造参数；下面的示例使用同步的 `load()` 获取 `Document` 列表。大文件可能产生较多文档，实际使用时应考虑内存和处理成本。

### 加载 CSV：`CSVLoader`

CSV 是用分隔符组织表格数据的文本格式。`CSVLoader` 适合把每行记录转为一个 `Document`，例如加载商品清单或问答对。运行前安装 `langchain-community`，并在当前工作目录准备 UTF-8 编码的 `animals.csv`：

```csv
名称,种类
狮子,哺乳动物
大熊猫,哺乳动物
```

```python
from langchain_community.document_loaders import CSVLoader

# 默认按 CSV 表头读取字段，每条数据记录生成一个 Document。
loader = CSVLoader(file_path="animals.csv", encoding="utf-8")
documents = loader.load()
for document in documents:
    print(document.page_content)
    print(document.metadata)
```

- **创建实例参数**
    - `file_path`：CSV 文件路径；相对路径以运行时的当前工作目录为基准。
    - `encoding`：文件编码；本例使用 `utf-8`。
    - `csv_args`：传给 Python `csv.DictReader` 的参数字典。例如分号分隔的文件可使用 `csv_args={"delimiter": ";"}`；`quotechar` 可配置引用字符。若指定 `fieldnames`，它们会作为字段名，原文件首行也会被当作数据读取。
- **实例调用方法**
    - `loader.load()`：无需输入参数，返回 `Document` 列表；默认每条数据记录一个文档，`page_content` 按字段组织文本，`metadata` 通常包含来源 `source` 和数据行序号 `row`。空文件或格式问题可能影响输出，应根据文件实际内容检查。

### 加载本地 HTML

本地 HTML 加载器读取磁盘上的 HTML 文件并提取文本；它与通过 URL 请求网页的 `WebBaseLoader` 不同。下面两个示例都假设当前工作目录存在 `page.html`。HTML 解析结果受页面结构和解析器影响，不等同于浏览器执行脚本后的页面。

#### `UnstructuredHTMLLoader`

`UnstructuredHTMLLoader` 使用 Unstructured 解析本地 HTML，适用于希望借助其文档解析能力提取内容的场景。运行前需安装 `langchain-community` 和带 HTML 支持的 `unstructured`。

```python
from langchain_community.document_loaders import UnstructuredHTMLLoader

# single 模式将解析出的内容组织为一个文档。
loader = UnstructuredHTMLLoader("page.html", mode="single")
documents = loader.load()
for document in documents:
    print(document.page_content)
    print(document.metadata)
```

- **创建实例参数**
    - `file_path`：本地 HTML 文件路径。
    - `mode`：输出组织方式；本例使用 `"single"`，将提取内容合并为单个文档。不同模式和解析依赖应以实际安装版本为准。
- **实例调用方法**
    - `loader.load()`：无需输入参数，返回解析得到的 `Document` 列表；正文位于 `page_content`，来源等信息位于 `metadata`。

#### `BSHTMLLoader`

`BSHTMLLoader` 使用 Beautiful Soup 解析本地 HTML，适合提取 HTML 文本并读取页面标题。运行前安装 `langchain-community` 和 `beautifulsoup4`。

```python
from langchain_community.document_loaders import BSHTMLLoader

# 读取 UTF-8 HTML，正文和标题分别进入 Document 的正文和元数据。
loader = BSHTMLLoader("page.html", open_encoding="utf-8", bs_kwargs={"features": "html.parser"})
documents = loader.load()
for document in documents:
    print(document.page_content)
    print(document.metadata)
```

- **创建实例参数**
    - `file_path`：本地 HTML 文件路径。
    - `open_encoding`：读取文件时使用的编码。
    - `bs_kwargs`：传给 Beautiful Soup 的参数；本例选择 Python 自带的 `html.parser`，不依赖默认解析器 `lxml`。
    - `get_text_separator`：提取文本时各文本片段之间使用的分隔字符串，默认是空字符串。
- **实例调用方法**
    - `loader.load()`：无需输入参数，返回 `Document` 列表；`page_content` 是提取的文本，`metadata` 可包含文件来源及 HTML 标题。

### 加载 PDF：`PyPDFLoader`

`PyPDFLoader` 适合读取 PDF 中可提取的文本，并将页面信息保留在元数据中。下面还启用图片文字识别：运行前安装 `langchain-community`、`pypdf`、`rapidocr-onnxruntime`，并在当前工作目录准备 `example.pdf`。图片识别需要额外的依赖和计算资源。

```python
from langchain_community.document_loaders import PyPDFLoader

# 按页生成 Document，并尝试识别 PDF 中图片的文字。
loader = PyPDFLoader("example.pdf", mode="page", extract_images=True)
pages = loader.load()
for page in pages:
    print(page.page_content[:200])
    print(page.metadata)
```

- **创建实例参数**
    - `file_path`：PDF 文件路径；也可使用 PDF URL，远程访问受网络和服务端权限限制。
    - `password`：打开加密 PDF 的密码；未加密文件可省略。
    - `headers`：请求远程 PDF 时使用的 HTTP 请求头字典；本地文件通常不需要。
    - `extract_images`：是否尝试提取页面中的图片并交给图片解析器处理，默认 `False`。本例设为 `True`；在本地核对的版本中，未指定 `images_parser` 时会使用 `RapidOCRBlobParser` 尝试识别图片文字，需要安装 `rapidocr-onnxruntime`。
    - `mode`：输出组织方式，默认 `"page"`；`"page"` 按页输出，`"single"` 将文本合并为一个文档。
    - `images_parser`：用于处理图片内容的解析器；可按需提供兼容的图片解析器，以替代启用图片提取时的默认解析器。
    - `images_inner_format`：图片解析结果嵌入正文的形式，可选 `"text"`、`"markdown-img"`、`"html-img"`，默认 `"text"`。
    - `pages_delimiter`：`"single"` 模式下连接各页文本的分隔字符串，默认是换行、换页符；按页模式下不用于连接页面。
    - `extraction_mode`：`pypdf` 的文本提取方式，可选 `"plain"`（默认）和 `"layout"`；后者尝试保留页面布局。
    - `extraction_kwargs`：传给 `pypdf` 文本提取过程的额外参数字典；具体支持项取决于 `pypdf` 版本和提取模式。
- **实例调用方法**
    - `loader.load()`：无需输入参数，返回 `Document` 列表；按页模式下每个文档的 `page_content` 是该页提取的文本，`metadata` 通常包含 `source` 和从 0 开始的 `page`。

扫描件可能主要包含图像，普通文本提取可能为空或不完整；启用图片提取和 OCR 可以尝试识别，但并不保证所有图片或扫描件都能成功处理。识别质量也受图片格式、清晰度及解析器影响；页面布局、表格等可能影响提取顺序。加载后若需切分，可再显式使用文本切分器。

以上加载器参数按本地安装的 `langchain-community 0.4.2` 核对；该包已提示停止积极维护，使用其他版本时请查阅对应文档。参考 [CSVLoader](https://reference.langchain.com/python/langchain-community/document_loaders/csv_loader/CSVLoader)、[BSHTMLLoader](https://reference.langchain.com/python/langchain-community/document_loaders/html_bs/BSHTMLLoader)、[UnstructuredHTMLLoader](https://reference.langchain.com/python/langchain-community/document_loaders/html/UnstructuredHTMLLoader) 和 [PyPDFLoader](https://reference.langchain.com/python/langchain-community/document_loaders/pdf/PyPDFLoader)。

### 加载网页：`WebBaseLoader`

`WebBaseLoader` 是 `langchain-community` 提供的网页文档加载器。它请求网页并解析 HTML，将网页内容转换为 LangChain 的 `Document` 对象，供文本切分和后续索引使用。它只负责加载与解析网页，不会自动创建向量库或执行检索。

```python
from langchain_community.document_loaders import WebBaseLoader

# 加载网页并解析为一个或多个 Document。
loader = WebBaseLoader("https://zh.wikipedia.org/wiki/%E7%8C%AB")
docs = loader.load()

for doc in docs:
    print(doc.page_content[:200])  # 查看文档正文的开头
    print(doc.metadata)            # 查看来源网址、标题等元数据
```

- **创建实例参数**
    - `WebBaseLoader(web_path)`：`web_path` 可以是单个网页地址，也可以是多个地址。
- **实例调用方法**
    - `loader.load()`：同步加载网页并返回 `Document` 列表。
        - 输入参数
            - 无。网页地址在创建 `loader` 时通过 `web_path` 传入。
        - 响应参数
            - 返回值：`Document` 列表，每个网页对应一个文档。
            - `page_content`：网页解析出的文本内容。
            - `metadata`：网页元数据，通常包含 `source`（来源网址）；页面提供相应信息时还可能包含 `title`、`description` 和 `language`。

加载出的 `Document` 可以继续传给 `RecursiveCharacterTextSplitter.split_documents(docs)` 切分，再交给向量库和 Embedding 模型建立索引。检索时，向量库可创建 Retriever；Retriever 负责按查询取回相关文档，和这里负责获取网页的 Loader 是不同环节。

`WebBaseLoader` 通过 HTTP 获取网页并解析 HTML，适合能直接从网页响应中读取正文的页面。它不会执行网页中的 JavaScript；如果内容需要浏览器运行脚本后才出现，加载结果可能缺少这些内容。请求还可能受到网络、站点访问规则和页面结构变化影响。

本地示例按 `langchain-community 0.4.2` 的 `WebBaseLoader` 实现核对。参考：[WebBaseLoader API](https://reference.langchain.com/python/langchain-community/document_loaders/web_base/WebBaseLoader)。

### 自定义文档加载器

#### 为什么需要自定义加载器

现有加载器无法满足数据来源或解析规则时，可以自定义加载器。例如，某个文本文件的一行代表一条独立记录，希望把每一行分别变成一个 `Document`，并保留文件名和行号。

加载器负责从数据来源读取并组织内容；生成的 `Document.page_content` 保存文本，`metadata` 保存来源等附加信息。它不会自动建立向量库。

#### 标准文档加载器：BaseLoader

`BaseLoader` 为自定义加载器提供统一接口：构造实例时传入加载所需的配置，实现 `lazy_load()` 逐项生成 `Document`。

##### 加载接口：同步、异步与惰性加载

| 方法 | 使用方式 | 结果 |
| --- | --- | --- |
| `lazy_load()` | 同步，按需遍历 | 逐项产生 `Document` 的迭代器 |
| `load()` | 同步，收集全部结果 | `Document` 列表 |
| `alazy_load()` | 异步，使用 `async for` | 逐项产生 `Document` 的异步迭代器 |
| `aload()` | 异步，使用 `await` | `Document` 列表 |

惰性加载指按需产生结果；是否能降低整体内存占用还取决于加载器及调用方。当前核对的版本默认通过线程运行同步迭代来实现 `alazy_load()`，需要原生异步 I/O 时可以自行重写。

##### 示例：逐行加载文本

下面继承 `BaseLoader` 并实现 `lazy_load()`：每读取一行，就生成一个 `Document`。运行前安装 `langchain-core`；示例自行创建临时文件，无需准备数据或访问网络。

```python
import asyncio
import tempfile
from collections.abc import Iterator
from pathlib import Path

from langchain_core.document_loaders import BaseLoader
from langchain_core.documents import Document


class LineLoader(BaseLoader):
    def __init__(self, file_path: str) -> None:
        self.file_path = file_path

    def lazy_load(self) -> Iterator[Document]:
        with open(self.file_path, encoding="utf-8") as file:
            for line_number, line in enumerate(file, start=1):
                # 每一行生成一个文档，并记录来源和行号。
                yield Document(
                    page_content=line.rstrip("\n"),
                    metadata={"source": self.file_path, "line_number": line_number},
                )


async def show_async(loader: LineLoader) -> None:
    async for document in loader.alazy_load():
        print(document.page_content)


with tempfile.TemporaryDirectory() as directory:
    path = Path(directory) / "animals.txt"
    path.write_text("猫喜欢安静\n狗喜欢散步\n", encoding="utf-8")
    loader = LineLoader(str(path))

    for doc in loader.lazy_load():
        print(doc.page_content, doc.metadata)
    print("完整列表：", loader.load())
    asyncio.run(show_async(loader))
```

- **创建实例参数**
    - `file_path`：UTF-8 文本文件路径；相对路径以运行时当前工作目录为基准。本例把路径保存在实例中，加载方法不再接收路径。
- **实例调用方法**
    - `loader.lazy_load()`：无需输入参数，返回 `Document` 迭代器；遍历时逐行读取并生成文档。
    - `loader.load()`：无需输入参数，返回完整的 `Document` 列表。本地核对的版本会收集 `lazy_load()` 的结果。
    - `loader.alazy_load()`：无需输入参数，返回异步迭代器，通过 `async for` 接收文档。示例没有重写该方法；当前版本默认把同步迭代交给线程执行，并非原生异步文件读取。
    - `await loader.aload()`：在异步函数中等待加载完成，返回完整文档列表。
- **实例属性**
    - `loader.file_path`：本例自定义加载器保存的文件路径。

`asyncio.run()` 用于普通脚本；已有事件循环的环境中应直接 `await show_async(loader)`。如果数据来源提供真正的异步客户端，可以按需重写 `alazy_load()`；异步不意味着整个文档列表不会占用内存。

#### 文档解析器：BaseBlobParser

##### 为什么要分离加载与解析

数据可能来自不同位置，但使用相同的格式。把获取数据和解析数据分开后，同一解析器就可以处理来自文件或内存的同类内容。

##### Blob：表示待解析的数据

`Blob` 表示文件或内存中的原始数据，`BaseBlobParser` 定义将一个 `Blob` 转换为一个或多个 `Document` 的解析逻辑。加载器负责提供 Blob，解析器负责理解其中的内容。

##### 示例：将 Blob 解析为 Document

下面用同一个解析器处理内存文本和本地文件。解析器按 UTF-8 将字节解码为字符串，再写入 `page_content`；示例使用临时文件，无需准备数据。

```python
import tempfile
from collections.abc import Iterator
from pathlib import Path

from langchain_core.document_loaders import BaseBlobParser, Blob
from langchain_core.documents import Document


class LineParser(BaseBlobParser):
    def lazy_parse(self, blob: Blob) -> Iterator[Document]:
        # 按行读取字节并解码，Document 的正文使用字符串。
        with blob.as_bytes_io() as data:
            for line_number, line in enumerate(data, start=1):
                yield Document(
                    page_content=line.decode("utf-8").rstrip("\r\n"),
                    metadata={"source": blob.source, "line_number": line_number},
                )


parser = LineParser()
memory_blob = Blob(data="猫喜欢安静\n".encode("utf-8"))
print("内存：", parser.parse(memory_blob))

with tempfile.TemporaryDirectory() as directory:
    path = Path(directory) / "animals.txt"
    path.write_text("猫喜欢安静\n狗喜欢散步\n", encoding="utf-8")

    file_blob = Blob.from_path(str(path))
    print("单个文件：", list(parser.lazy_parse(file_blob)))
```

- **`Blob`**
    - **创建实例参数**
        - `Blob(data=...)`：接收内存中的数据；本例传入 UTF-8 编码的字节。
        - `Blob.from_path(path)`：从文件路径创建 Blob；它表示文件来源，不要求此时就读取整个文件。
    - **实例调用方法**
        - `blob.as_bytes_io()`：返回可用于 `with` 的二进制读取上下文；本例读取每行字节，再使用 UTF-8 解码。
    - **实例属性**
        - `blob.source`：来源标识；文件 Blob 通常提供路径，内存数据未提供来源时可以是 `None`。
- **`LineParser`**
    - **创建实例参数**
        - `LineParser()`：本例无自定义构造参数；继承 `BaseBlobParser` 并实现 `lazy_parse(blob)`。
    - **实例调用方法**
        - `parser.lazy_parse(blob)`：接收一个 Blob，返回逐项产生 `Document` 的迭代器。
        - `parser.parse(blob)`：接收一个 Blob，返回完整的 `Document` 列表。

#### 批量加载与通用加载器

##### FileSystemBlobLoader：批量获取 Blob

`FileSystemBlobLoader` 在文件系统中查找匹配文件，提供 Blob；它本身不负责把内容解析成 `Document`。调用 `yield_blobs()` 可以逐个取得匹配的 Blob，再由调用方交给解析器。

##### GenericLoader：组合加载器和解析器

`GenericLoader` 将 Blob 加载器和解析器组合起来，调用加载方法时先获取 Blob，再交给解析器。通过 `from_filesystem()` 可以指定目录、匹配模式和解析器；还可以在子类中重写 `get_parser()` 来指定默认解析器。

##### 示例：批量加载并解析文件

下面的独立示例创建两个 UTF-8 文本文件，用同一个解析器分别演示手动批量加载和通用加载器。需要安装 `langchain-core` 和 `langchain-community`；临时文件在程序结束时自动清理。

```python
import tempfile
from collections.abc import Iterator
from pathlib import Path

from langchain_community.document_loaders.blob_loaders import FileSystemBlobLoader
from langchain_community.document_loaders.generic import GenericLoader
from langchain_core.document_loaders import BaseBlobParser, Blob
from langchain_core.documents import Document


class LineParser(BaseBlobParser):
    def lazy_parse(self, blob: Blob) -> Iterator[Document]:
        with blob.as_bytes_io() as data:
            for line_number, line in enumerate(data, start=1):
                # 文本文件按 UTF-8 解码，保留文件来源和行号。
                yield Document(
                    page_content=line.decode("utf-8").rstrip("\r\n"),
                    metadata={"source": blob.source, "line_number": line_number},
                )


with tempfile.TemporaryDirectory() as directory:
    folder = Path(directory)
    (folder / "cat.txt").write_text("猫喜欢安静\n", encoding="utf-8")
    (folder / "dog.txt").write_text("狗喜欢散步\n", encoding="utf-8")
    parser = LineParser()

    # 方式一：逐个获取 Blob，再交给解析器。
    blobs = FileSystemBlobLoader(path=directory, glob="*.txt")
    manual_docs = [doc for blob in blobs.yield_blobs()
                   for doc in parser.lazy_parse(blob)]

    # 方式二：由通用加载器组合文件查找和解析。
    loader = GenericLoader.from_filesystem(
        path=directory, glob="*.txt", parser=parser
    )
    generic_docs = list(loader.lazy_load())

    for label, docs in (("手动组合", manual_docs), ("通用加载器", generic_docs)):
        print(label)
        # 文件系统遍历顺序不固定，展示时按来源名称排序。
        for doc in sorted(docs, key=lambda item: item.metadata["source"]):
            print(Path(doc.metadata["source"]).name, doc.page_content)
```

两种方式分别输出两条记录：`cat.txt 猫喜欢安静` 和 `dog.txt 狗喜欢散步`。这个例子使用 `list()` 收集结果，是为了比较两种方式；处理大量文件时可以直接遍历 `yield_blobs()` 或 `lazy_load()`，避免在示例层面一次保存全部结果。

- **`FileSystemBlobLoader`**
    - **创建实例参数**
        - `path`：文件或目录路径；`glob`：目录下的匹配模式，例如 `"*.txt"`。
    - **实例调用方法**
        - `blobs.yield_blobs()`：无需输入参数，返回逐项产生 Blob 的迭代器；调用者可以自行决定如何解析每个 Blob。
- **`GenericLoader.from_filesystem()`**
    - **调用参数与返回值**
        - `path`：文件或目录路径；`glob`：目录下的文件匹配模式；`parser`：负责转换 Blob 的解析器实例。
        - 返回 `GenericLoader` 实例。`loader.load()` 返回完整文档列表；`loader.lazy_load()` 返回逐项生成文档的迭代器。
#### 使用限制与注意事项

- **编码与来源**：解析前确认文件编码；文件或目录不存在、内容不是 UTF-8 时，本例会抛出相应异常。`metadata` 需要按实际数据来源设计，内存数据可能没有文件路径。
- **内存**：`load()`、`aload()` 和 `parse()` 会收集全部结果；逐项消费 `lazy_load()` 或 `lazy_parse()` 通常更适合大数据，但内存占用仍取决于具体解析器和消费方式。
- **依赖与版本**：`GenericLoader` 和 `FileSystemBlobLoader` 属于 `langchain-community`；该包的维护状态见其官方公告。`show_progress=True` 需要额外的进度条依赖；上述示例未启用它。
- **示例差异**：学习代码中的解析器用 `as_bytes_io()` 读取到的是字节；此处显式解码，确保 `Document.page_content` 是文本。行号从 1 开始，而逐行加载学习代码从 0 开始。

以上依据本地安装的 `langchain-core 1.6.1` 与 `langchain-community 0.4.2` 实现核对；官方页面本次无法访问。参考：[BaseLoader](https://reference.langchain.com/python/langchain-core/document_loaders/base/BaseLoader)、[BaseBlobParser](https://reference.langchain.com/python/langchain-core/document_loaders/base/BaseBlobParser)、[GenericLoader](https://reference.langchain.com/python/langchain-community/document_loaders/generic/GenericLoader)。

## 文本切分器

### 文本切分的作用

文本切分器将较长文本拆成较小的片段，便于后续生成向量和检索。切分过大可能包含无关信息，过小可能丢失上下文；保留适当重叠有助于保留边界附近的信息，但不能保证语义完整。加载器负责读取资料，切分器处理读取后的文本或 `Document`，两者职责不同。

### 递归字符切分：`RecursiveCharacterTextSplitter`

递归字符切分按分隔符优先级尝试拆分文本，再将较短的片段合并成文本块。适用于先按段落、换行等结构尽量保留上下文的通用文本。运行前安装 `langchain-text-splitters`。

#### 创建与调用

```python
from langchain_core.documents import Document
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
docs = [Document(page_content="猫具有灵敏的听觉和嗅觉。", metadata={"source": "猫资料"})]
chunks = splitter.split_documents(docs)  # 切分 Document 并保留元数据
texts = splitter.split_text("第一段文本。第二段文本。")  # 直接切分字符串
created = splitter.create_documents(["一段原始文本"], metadatas=[{"source": "示例"}])
print(chunks, texts, created)
```

- **创建实例参数**
    - `chunk_size`：文本块的目标最大长度；本例设为 `500`，默认 `4000`。长度由 `length_function` 衡量，并非一律等于 Token 数。
    - `chunk_overlap`：相邻文本块期望保留的重叠长度；本例设为 `50`，默认 `200`。实际重叠会受分隔和合并边界影响，不保证每两个块都恰好重叠该长度；该值不能为负，也不能大于 `chunk_size`。

        例如，原文有 300 个字符，设置 `chunk_size=100`、`chunk_overlap=20`。假设每次都按字符达到最大长度和目标重叠量，可以得到：

        | 文本块 | 原文区间 | 块长度 | 与前一块的重叠区间 |
        | --- | --- | ---: | --- |
        | 1 | `[0, 100)` | 100 | 无 |
        | 2 | `[80, 180)` | 100 | `[80, 100)`，20 个字符 |
        | 3 | `[160, 260)` | 100 | `[160, 180)`，20 个字符 |
        | 4 | `[240, 300)` | 60 | `[240, 260)`，20 个字符 |

        区间为**左闭右开**，如 `[0, 100)` 包含位置 0 到 99 的字符。这里每次向前移动 `100 - 20 = 80` 个字符；重叠部分包含在块长度内。实际切分受分隔符和合并边界影响，长度及重叠量可能不同，甚至可能没有重叠。
    - `separators`：按优先顺序尝试的分隔符列表，默认是 `["\n\n", "\n", " ", ""]`，依次尝试段落、换行、空格和逐字符切分。可根据文本语言和结构自定义。
    - `keep_separator`：是否保留分隔符；此切分器默认 `True`，将其保留在切分片段开头；也可使用 `"start"`、`"end"` 或 `False` 控制位置或不保留。
    - `is_separator_regex`：是否将分隔符解释为正则表达式，默认 `False`，即按普通字符串处理。
    - `length_function`：衡量文本长度的函数，默认 `len`，因此本例按 Python 字符串长度计算；如需按 Token 计数，可提供适用于模型的长度函数。
    - `add_start_index`：是否将文本块在原文中的起始位置写入 `metadata["start_index"]`，默认 `False`。
    - `strip_whitespace`：是否去掉文本块首尾空白，默认 `True`。
- **实例调用方法**
    - `splitter.split_documents(docs)`：切分已有文档。
        - 输入参数：`docs` 是 `Document` 可迭代对象，每项的 `page_content` 是待切分文本，`metadata` 可包含来源信息。
        - 返回值：新的 `Document` 列表；每项正文是一个文本块，并继承原文档元数据。示例文本较短，可能不会被进一步拆分。
    - `splitter.split_text(text)`：直接切分字符串；`text` 是待切分文本，返回字符串列表，不包含 `Document` 元数据。
    - `splitter.create_documents(texts, metadatas=None)`：接收字符串列表 `texts`，可传入与文本一一对应的元数据字典列表 `metadatas`，返回切分后的 `Document` 列表。

以上默认值按本地 `langchain-text-splitters 1.1.2` 核对；不同版本可能有所变化。

#### 切分长度和重叠示例

上面的参数说明通过 300 字符示例展示了最大块长度和目标重叠的关系；该表是满足所述假设时的理想区间，实际切分结果由文本和分隔符共同决定。

#### 中文文本的分隔符

中文通常不以空格分词。默认分隔符在段落和换行不足时可能将句子或词语切开；可按内容加入句号和逗号，尽量保留句子边界，但这不能保证语义始终完整。

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    separators=["\n\n", "\n", "。", "！", "？", "，", "、", "",],
    chunk_size=100,
    chunk_overlap=20,
)
chunks = splitter.split_text("猫具有灵敏的听觉。它们也有敏锐的嗅觉。")
print(chunks)
```

### 语义切分：`SemanticChunker`

#### 基本思路

语义切分先将文本划分为句子或片段，再使用 Embedding 比较相邻内容的语义差异，在差异较大的位置选择断点。它关注主题变化；与按固定长度或标点切分相比，需要额外生成向量，通常增加时间和调用成本，切分结果也会受到模型和阈值影响。

#### 创建与调用

以下示例根据参考资料和项目示例整理，需要安装与当前 LangChain 版本兼容的 `langchain-experimental` 和项目依赖，并配置 GLM 或 Hugging Face 兜底环境。语义切分可能调用嵌入服务；本机未安装 `langchain-experimental`，示例的版本兼容性及运行结果待实际环境验证。

```python
from langchain_experimental.text_splitter import SemanticChunker
from core.embedding import GLMEmbeddings

embeddings = GLMEmbeddings()
splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="percentile",
    breakpoint_threshold_amount=90,
)
text = "Cats have sensitive hearing. Cats also use their sense of smell. Apples are fruit. Bananas are fruit."
documents = splitter.create_documents([text])
for document in documents:
    print(document.page_content)
```

- **`GLMEmbeddings`**
    - **创建实例参数**
        - `GLMEmbeddings()`：创建用于计算语义差异的嵌入模型；配置与兜底说明见后文“向量与 Embedding”。
- **`SemanticChunker`**
    - **创建实例参数**
        - `embeddings`：用于生成文本向量的 Embedding 对象。
        - `breakpoint_threshold_type="percentile"`：选择基于差异分布的百分位方式确定断点。
        - `breakpoint_threshold_amount=90`：本例选取第 90 百分位作为阈值参数，具体行为以安装版本为准。
    - **实例调用方法**
        - `splitter.create_documents([text])`：输入字符串列表，返回切分后的 `Document` 列表；`page_content` 为每个片段的正文。

#### 断点阈值

百分位方式先计算相邻片段的语义差异，再根据差异分布选择阈值；大于阈值的位置可作为切分点。百分位是对当前文本差异分布的相对选择，不代表“语义相似度为 90%”。阈值不是质量保证，应结合实际文本和检索效果评估。实验性组件的参数、默认值和实现可能随版本变化；参考 [SemanticChunker 集成文档](https://python.langchain.com/docs/how_to/semantic-chunker/)（本次未能访问）。

## 向量检索

向量检索将查询和待搜索内容表示为向量，再按选定的度量方式查找接近的内容；向量接近不保证内容一定相关或正确。

### 向量与 Embedding

#### 向量与特征

向量可以用一组有序数字表示，例如 `[0.2, 0.8, -0.1]` 是一个三维向量。Embedding 模型把文本等内容编码成向量；在适合该任务的模型和度量方式下，语义相关的内容通常会在向量空间中更接近。

参考资料用狗的体型、毛发长度等特征说明向量的形成：先用一个数表示体型，再加入一个数表示毛发长度，每只狗就对应一个二维坐标。假设两只狗分别表示为 `[0.8, 0.7]` 和 `[0.75, 0.65]`，它们在这两个所选特征上比较接近。加入更多特征可以增加维度，但能否区分不同对象仍取决于所选特征和表示方式。

![按体型表示狗的特征](https://cdn.nlark.com/yuque/0/2024/png/2424104/1729392475132-5a9b671f-98a3-4891-90d8-9c51d8aa80f3.png)

![加入毛发长度后的二维特征](https://cdn.nlark.com/yuque/0/2024/jpeg/2424104/1729395865931-b2199ee4-23e2-409d-baac-7c7ef38ab125.jpeg)

上面是人工选取特征的直观示例。真实 Embedding 通常由模型学习，单个维度未必能对应某个人能直接解释的特征，也不能假设向量完整保留原文所有信息。文本、图像和音频可以使用各自适用的嵌入模型；不同模型生成的向量不一定处在可直接比较的空间中。

向量不是原始文本，也不负责生成回答。下文介绍具体模型及调用示例。

#### 文档向量与查询向量

Embedding（嵌入）是把文本编码成数字向量的过程。语义相近的文本通常会得到方向或距离相近的向量，因此后续可以用向量相似度查找相关内容。Embedding 模型只负责生成向量，不保存文本，也不负责搜索。

在 RAG 中，通常先切分文档，再用 `embed_documents()` 为各文本块生成向量；用户提问时用同一个 Embedding 模型的 `embed_query()` 生成查询向量。文档向量和查询向量随后交给 Chroma、FAISS 等向量存储进行检索。索引和查询应使用兼容的 Embedding 模型及向量维度。

#### Embedding API 使用

##### OpenAIEmbeddings

```python
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

# 文档通常先切分成多个文本块，再逐块生成向量。
document_vectors = embeddings.embed_documents([
    "苹果的英文是 apple。",
    "香蕉的英文是 banana。",
])

# 查询文本也要用同一个 Embedding 模型转换为向量。
query_vector = embeddings.embed_query("苹果用英语怎么说？")

print(len(document_vectors), len(document_vectors[0]))
print(len(query_vector))
```

- **创建实例参数**
    - `OpenAIEmbeddings(model="text-embedding-3-small")`：指定用于生成文本向量的嵌入模型。
- **实例调用方法**
    - `embeddings.embed_documents(texts)`：批量将文档文本转换为向量。
        - 输入参数
            - `texts`：字符串列表，通常是切分后的文档文本。
        - 响应参数
            - 返回值：与输入文本一一对应的浮点数向量列表；每个向量表示一个文本块。
    - `embeddings.embed_query(text)`：将单条查询文本转换为向量。
        - 输入参数
            - `text`：待检索的用户问题或查询文本。
        - 响应参数
            - 返回值：表示该查询文本的浮点数向量。

`OpenAIEmbeddings` 调用 OpenAI 的嵌入模型，将文本编码成向量供相似度计算使用。例如，“苹果的英文是什么”和“苹果用英语怎么说”文字不同但含义相近，Embedding 向量可用于检索出相关文本。它与 `ChatOpenAI` 的职责不同：后者根据输入生成回答，前者只生成向量。

运行前安装 `langchain-openai` 并配置 `OPENAI_API_KEY`；调用会请求嵌入模型服务，可能产生费用。

向量是文本的数值表示，不是原文，也不能单独生成自然语言答案。实际使用向量存储时，通常把 Embedding 对象交给存储集成，由它在写入文档和搜索问题时分别调用对应的嵌入方法。示例按本地锁定的 `langchain-openai` 版本核对。参考：[OpenAIEmbeddings API](https://reference.langchain.com/python/langchain-openai/embeddings/base/OpenAIEmbeddings)。

在 LangChain 的 Chroma 集成中，可以将 Embedding 实例交给 Chroma；写入或查询文本时，集成会调用该实例生成向量。生成向量的是 Embedding 模型，Chroma 集成负责组织调用。有些模型为文档和查询提供不同的编码方式，需确保所用向量兼容。

##### GLMEmbeddings

项目的 `GLMEmbeddings` 实现 LangChain 的 Embedding 接口，默认通过 GLM 生成向量；运行前需安装项目依赖，并能导入 `core` 模块。

```python
from core.embedding import GLMEmbeddings

embeddings = GLMEmbeddings(model="embedding-2")
document_vectors = embeddings.embed_documents(["苹果的英文是 apple。", "香蕉的英文是 banana。"])
query_vector = embeddings.embed_query("苹果用英语怎么说？")
print(len(document_vectors), len(query_vector))
```

- **创建实例参数**
    - `model`：GLM 模型名，默认 `embedding-2`；`fallback_model`：兜底 Hugging Face 模型名，默认 `all-MiniLM-L6-v2`。
- **实例调用方法**
    - `embeddings.embed_documents(texts)`：接收字符串列表，返回与输入顺序对应的向量列表。
    - `embeddings.embed_query(text)`：接收查询字符串，返回单个向量。

配置 `GLM_API_KEY` 和 `GLM_BASE_URL` 后优先使用 GLM；配置缺失或首次 API 请求失败时会尝试使用本地 Hugging Face 模型，可能需要下载依赖和模型。实例首次成功生成向量后固定后端；后续 GLM 请求失败会报错，不会自动混用模型。跨运行重新打开已有集合时，仍需自行保证使用与写入时相同的模型。

### 向量存储与索引

#### 向量数据库的作用与数据组成

向量数据库用于管理向量并支持相似性检索。在 RAG 中，它可以保存文本块的向量，以及标识、原文或原文引用和来源等元数据；查询时根据问题向量查找候选内容，并返回相关文本或标识。有些系统还支持按元数据过滤和持久化，具体能力取决于产品和配置。

| 组成 | 作用 | 示例 |
| --- | --- | --- |
| 标识 | 区分并定位记录 | 文本块 ID |
| 向量 | 参与相似度计算 | 文本块的 Embedding |
| 文本或引用 | 提供可供模型阅读的原文 | 文本块或文档位置 |
| 元数据 | 支持来源追溯或条件过滤 | 文档名、更新时间 |

向量数据库与向量检索库的定位不同：前者通常还提供数据管理能力，后者主要提供索引和相似度搜索算法。下文“向量检索”用 Chroma 和 FAISS 展示两者的具体用法。

#### 向量索引方法

| 思路 | 如何缩小搜索范围 | 需要权衡什么 |
| --- | --- | --- |
| 聚类索引，例如倒排文件（IVF） | 先将向量划分为多个簇；查询时选择若干较接近的簇，再搜索其中的候选向量 | 搜索的簇越少通常越快，但可能漏掉其他簇中的相关结果 |
| HNSW 分层图索引 | 将向量组织成多层邻近图，查询先在较稀疏的高层接近目标区域，再向下层细化搜索 | 查询速度、召回率与图结构的内存和构建成本之间需要权衡 |

##### IVF 与 K-Means

K-Means 将数据划分为 `K` 个簇。以欧氏距离为例，其基本过程是：

1. **初始化**：选择 `K` 个初始中心。
2. **分配**：将每个向量分配到最近的中心，形成多个簇。
3. **更新**：用每个簇内向量的平均值更新该簇中心。
4. **迭代**：重复分配和更新，直到满足停止条件，例如中心变化足够小或达到迭代次数上限。

![向量聚类示意](https://cdn.nlark.com/yuque/0/2024/png/2424104/1729395327042-e583bcb3-7fda-483f-8aba-586eb587d2af.png)

例如，将 `[1, 2]`、`[2, 1]`、`[4, 5]`、`[5, 4]`、`[8, 9]` 划分成四个簇时，`[4, 5]` 和 `[5, 4]` 可能被分到同一个簇，其新中心为 `[4.5, 4.5]`。实际结果会受初始中心等因素影响。

在一种常见的 IVF（倒排文件）索引中，可以先用聚类得到中心，并把向量放入对应的倒排列表；查询时先比较查询向量与中心，再搜索若干较近的列表中的候选向量，而不是只比较中心。搜索更多列表通常有助于提高召回率，但也会增加计算量。查询落在多个簇的边界附近时，只搜索一个簇可能漏掉其他簇中的近邻。

##### HNSW

HNSW（Hierarchical Navigable Small World）通过多层邻近图组织向量。可以把它与分层路网作类比：上层节点较少，帮助快速接近目标区域；下层包含更多节点，用于进一步查找近邻。这是理解思路的类比，实际连接和搜索由索引算法决定。

![向量之间的邻近图示意](https://cdn.nlark.com/yuque/0/2024/png/2424104/1729395351921-631a694f-0002-4b3e-ba31-567cd629829d.png)

图中展示邻近图的基本思路；HNSW 在此基础上使用多层结构。

1. **建立索引**：将向量加入图结构，并在各层建立邻近节点之间的连接。
2. **逐层搜索**：从高层入口出发，沿邻近连接向查询向量所在区域移动，再逐层向下搜索。
3. **返回候选**：在底层进一步搜索并返回近似最近的候选结果。

例如，搜索与 `[2, 2]` 接近的点时，索引可以先在上层接近目标区域，再在底层比较访问到的候选点；访问哪些点取决于图结构和搜索配置。HNSW 不保证每次都找到绝对最近的向量，扩大搜索范围通常有助于提高召回率，但会增加查询开销；维护图连接也需要额外内存和构建成本。

聚类只是索引的一种思路，并非所有向量索引都使用聚类。具体参数和效果取决于数据、模型与实现。

参考资料：[向量数据库学习资料](docs/learn/day7-%20Embedding%20%E4%B8%8E%E5%90%91%E9%87%8F%E6%95%B0%E6%8D%AE%E5%BA%93.md)、[Google Cloud：RAG 概述](https://cloud.google.com/use-cases/retrieval-augmented-generation)、[FAISS 索引说明](https://github.com/facebookresearch/faiss/wiki/Faiss-indexes)。索引类型和行为按上述官方资料核对；不同产品的参数、默认值及支持能力应以对应版本文档为准。

### 相似度与检索方式

向量相似性检索使用查询向量查找接近的文档向量，并取回对应文本和来源。搜索可以逐一比较候选，也可以利用预先建立的索引；有索引不一定意味着近似搜索。

| 概念 | 作用 | 示例 |
| --- | --- | --- |
| 相似度度量 | 定义如何比较两个向量 | 余弦相似度、欧氏距离 |
| 搜索方式 | 确定是否要求精确找到最近的候选 | 精确搜索、近似最近邻搜索 |
| 索引方法 | 组织向量以支持搜索 | IVF、HNSW |

例如，问题“报销需要哪些材料？”生成查询向量后，系统按选定度量查找候选，取回相关条款及来源，再交给重排或生成步骤。下面分别介绍度量和搜索方式；索引方法见上一节。

#### 相似度度量

检索前需要选择与 Embedding 模型和索引配置相匹配的度量方式。不同产品可能返回距离或相似度分数，排序方向和取值范围应以其接口为准。

##### 余弦相似度

余弦相似度衡量两个非零向量方向的接近程度，等于两个向量夹角的余弦值，范围为 -1 到 1。数值越大，方向越接近；它不受向量正向缩放的影响。零向量无法直接计算余弦相似度。

<img src="img/AI/image-20260319173752533.png" alt="两个向量的夹角" style="zoom:33%;" width="50%" />

**计算公式**

$$
\cos(A, B) = \frac{A \cdot B}{\lVert A \rVert \times \lVert B \rVert}
$$

- $A \cdot B$：两个向量的点积。
- $\lVert A \rVert$、$\lVert B \rVert$：两个向量各自的范数，即向量长度。

**为什么要除以范数的乘积？**

点积同时受向量长度和夹角 $\theta$ 影响：

$$
A \cdot B = \lVert A \rVert \times \lVert B \rVert \times \cos\theta
$$

除以两个向量的长度乘积后，就消除了长度对结果的影响，得到只反映方向夹角的余弦值。

**如何理解结果？**

| 向量方向 | 夹角 | 余弦相似度 | 示例 |
| --- | --- | --- | --- |
| 相同 | $0^\circ$ | 1 | `[1, 0]` 与 `[2, 0]` |
| 垂直 | $90^\circ$ | 0 | `[1, 0]` 与 `[0, 1]` |
| 相反 | $180^\circ$ | -1 | `[1, 0]` 与 `[-1, 0]` |

**在语义搜索中的作用**：如果所用 Embedding 模型适合余弦相似度，可以用它比较问题和文档向量的方向，找到可能相关的文本。相似度描述的是向量方向，不能直接等同于真实语义关系。

##### 欧氏距离

欧氏距离衡量两个向量端点之间的直线距离，受向量的方向和长度共同影响；距离越小，两个向量越接近。

<img src="img/AI/image-20260319173906295.png" alt="两个向量端点之间的欧氏距离" style="zoom:33%;" />

计算时，将每一维对应数值相减、平方并求和，最后开平方：`distance(A, B) = √Σ(Aᵢ − Bᵢ)²`。例如 `[1, 0]` 与 `[2, 0]` 的距离为 `√((1−2)² + (0−0)²) = 1`，虽然它们的方向相同。

当模型的向量长度也具有需要保留的意义时，可以考虑这一度量；是否适合仍应以模型设计和检索评估为准。

##### 点积

点积是两个向量对应分量乘积的和，也可以理解为一个向量在另一个向量方向上的投影长度与后者长度的乘积。点积同时受向量方向和长度影响；用于相似度排序时通常越大越相关，但应以模型和具体实现为准。

<img src="img/AI/image-20260319174033123.png" alt="点积与向量投影示意" style="zoom:33%;" />

例如 `[1, 0]` 与 `[2, 0]` 的点积为 `1 × 2 + 0 × 0 = 2`。

#### 精确与近似搜索

##### 精确搜索

按指定度量比较所有符合条件的候选向量，返回实际最接近的结果；数据量较大时，比较成本可能较高。

##### 近似最近邻搜索

近似最近邻搜索（ANN）借助索引缩小搜索范围，以一定的召回率换取更低的查询开销；它可能遗漏真正最接近的结果。

实际选型要结合数据规模、查询延迟、内存、索引构建成本和召回率评估。这里的召回率可理解为：近似结果覆盖精确搜索目标结果的比例。向量相似也不等于事实正确或一定满足用户需求。

#### 相似度检索示例

相似度检索使用选定的度量规则比较查询向量和文档向量，取回最接近的候选内容。常见度量包括余弦相似度，其公式见上面的“相似度度量”。不同度量和接口可能返回相似度或距离，排序方向应以实际配置为准。

下面的案例使用与项目示例相同的 GLM Embedding 和 NumPy，依次为查询及候选文本生成向量，逐一计算相似度，返回得分最高的文本。本例展示精确的逐项比较，不使用向量数据库、索引或生成模型。

运行前需要在项目环境中安装 NumPy、项目依赖并确保可以导入 `core`，还需在 `.env` 中配置 `GLM_API_KEY` 和 `GLM_BASE_URL`，并保证模型服务可访问；向量生成请求可能产生费用。

```python
from numpy import dot
from numpy.linalg import norm

from core.embedding import GLMEmbeddings

embeddings_model = GLMEmbeddings()


def cosine_similarity(vec1, vec2):
    # 将点积按两个向量的长度归一化，比较方向。
    return dot(vec1, vec2) / (norm(vec1) * norm(vec2))


def search_documents(query, documents):
    # 查询和文档使用同一模型的对应方法，得到可比较的向量。
    query_embedding = embeddings_model.embed_query(query)
    document_embeddings = embeddings_model.embed_documents(documents)
    scores = [cosine_similarity(query_embedding, vector) for vector in document_embeddings]
    best_index = scores.index(max(scores))
    return documents[best_index], scores[best_index]


documents = [
    "OpenAI的ChatGPT是一个强大的语言模型。",
    "天空是蓝色的,阳光灿烂。",
    "人工智能正在改变世界。",
    "Python是一种流行的编程语言。",
]
result, score = search_documents("人工智能", documents)
print(f"最相似的文档: {result}")
print(f"相似性得分: {score}")
```

- **嵌入模型：`GLMEmbeddings`**
    - **创建实例参数**
        - `GLMEmbeddings()` 使用项目适配器的默认模型；密钥和服务地址来自环境配置。
    - **实例调用方法**
        - `embeddings_model.embed_query(query)` 接收查询字符串，返回查询向量。
        - `embeddings_model.embed_documents(documents)` 接收文本列表，按输入顺序返回文档向量列表。
- **点积：`numpy.dot()`**
    - 输入两个维度相同的一维向量，返回它们的点积；本例用 `dot(vec1, vec2)` 计算相似度的分子。
- **向量长度：`numpy.linalg.norm()`**
    - 输入向量，默认返回其欧氏范数；本例将两个长度相乘作为相似度的分母。
- **文本搜索：`search_documents()`**
    - 输入查询字符串和非空文档列表，返回最高分对应的文本及得分。该函数逐一比较所有候选向量；并列最高时返回先出现的文本。

本例假设向量维度匹配且均非零；零向量无法计算余弦相似度。实际得分和排序依赖模型与输入，不保证最高分文档一定能够回答问题。示例每次调用都会重新生成所有文档向量；实际应用通常预先生成并保存文档向量。NumPy 参考：[dot](https://numpy.org/doc/stable/reference/generated/numpy.dot.html)、[norm](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html)；本次无法访问官方页面，接口行为以实际使用版本的文档为准。

#### 检索器：Retriever

Retriever（检索器）接收查询并返回相关的 `Document` 列表，供后续处理或生成回答。它提供统一的检索调用接口，既可以基于向量存储，也可以使用其他检索来源或策略。向量存储负责管理和搜索向量；Retriever 将检索方式封装为便于接入链或工具的接口。

下面从 Chroma 创建 Retriever，并直接查询文档。运行前需安装 `langchain-chroma` 和项目依赖，确保可导入项目的 `core` 模块，并配置 `GLM_API_KEY`、`GLM_BASE_URL`；嵌入模型调用需要访问服务，可能产生费用。

```python
from langchain_chroma import Chroma
from langchain_core.documents import Document

from core.embedding import GLMEmbeddings

# 准备文档和向量存储，供检索器查询。
documents = [
    Document(page_content="猫具有灵敏的听觉和嗅觉。", metadata={"source": "猫资料"}),
    Document(page_content="狗的嗅觉十分灵敏。", metadata={"source": "狗资料"}),
]
vector_store = Chroma.from_documents(documents, GLMEmbeddings())

# 使用 MMR 兼顾相关性与多样性，最多返回两个文档。
retriever = vector_store.as_retriever(
    search_type="mmr",
    search_kwargs={"k": 2, "fetch_k": 4, "lambda_mult": 0.5},
)
results = retriever.invoke("猫有哪些感官特点？")
for document in results:
    print(document.page_content, document.metadata)
```

- **`GLMEmbeddings`**
    - **创建实例参数**
        - `GLMEmbeddings()`：使用项目适配器的默认嵌入模型；密钥和服务地址从环境配置读取。
- **`Chroma.from_documents()`**
    - **创建实例参数**
        - `documents`：待写入的 `Document` 列表；第二个参数是用于文档和查询向量化的 Embedding 实例。该方法返回 Chroma 向量存储。
- **`VectorStore.as_retriever()`**
    - **实例调用方法**
        - `vector_store.as_retriever(search_type="mmr", search_kwargs={...})`：从向量存储创建 Retriever，调用其 `invoke()` 时按指定策略检索。
            - 输入参数
                - `search_type`：检索策略。`"similarity"` 按相似度检索，是默认值；`"mmr"` 使用最大边际相关性（MMR），其主要目的是在检索结果中既包含与查询高度相关的内容，又避免结果之间的高度冗余；`"similarity_score_threshold"` 使用相关性分数阈值筛选结果。
                - `search_kwargs`：传递给所选搜索方法的参数字典。本例中，`k=2` 表示最多返回两个文档，`fetch_k=4` 表示 MMR 最多先取四个候选文档，`lambda_mult=0.5` 控制相关性和多样性的权衡：越接近 1 越侧重相关性，越接近 0 越侧重多样性。
            - 返回值：`VectorStoreRetriever`，通过 `invoke(query)` 获取文档列表。可用参数和策略的实际支持取决于底层向量存储；候选文档不足时返回数量可能少于 `k`。
- **`Retriever.invoke()`**
    - **实例调用方法**
        - `retriever.invoke(query)`：执行检索。
            - 输入参数：`query` 是查询字符串，本例询问猫的感官特点。
            - 返回值：`Document` 列表；每项的 `page_content` 是正文，`metadata` 可包含来源。没有匹配结果时可能返回空列表。

检索结果依赖资料、模型和配置，不保证一定相关。后文[案例：从文档到检索问答](#案例从文档到检索问答)展示如何利用结果生成回答；将 Retriever 包装为 Agent 工具的方法见前文[6.2.3](#623-将-retriever-包装为-agent-工具)。

以上行为根据项目锁定的 `langchain-core 1.6.1` 及本地安装的实现核对。参考：[VectorStore.as_retriever API](https://reference.langchain.com/python/langchain-core/vectorstores/base/VectorStore/as_retriever)、[BaseRetriever API](https://reference.langchain.com/python/langchain-core/retrievers/BaseRetriever)。本次官方页面不可访问，接口以所用版本文档为准。

#### 自定义 Retriever

##### 为什么需要自定义 Retriever

当资料来自自有数据库、业务接口，或需要使用特定的匹配规则时，可以继承 `BaseRetriever` 实现检索逻辑。它接收查询字符串，返回 `Document` 列表；调用方仍可使用统一的 Runnable 接口，而不需要了解内部如何查找文档。

##### 实现接口

定义子类时，实现同步方法 `_get_relevant_documents(query, *, run_manager)`；需要使用原生异步 I/O 时，可选实现异步方法 `_aget_relevant_documents(query, *, run_manager)`。`run_manager` 由框架传入，用于回调和跟踪；调用方通常使用 `invoke()` 或 `ainvoke()`，不直接调用这些带下划线的实现方法。未提供原生异步实现时，当前版本默认将同步检索委托给线程执行。

##### 动物检索器示例

下面的 `AnimalRetriever` 与动物检索器示例采用相同的匹配规则：不区分大小写，查找正文中包含查询文本的文档，按原顺序最多返回 `k` 条。运行前需安装 `langchain-core`；示例只使用内存数据，不需要模型服务或网络。

```python
import asyncio

from langchain_core.callbacks import (
    AsyncCallbackManagerForRetrieverRun,
    CallbackManagerForRetrieverRun,
)
from langchain_core.documents import Document
from langchain_core.retrievers import BaseRetriever


class AnimalRetriever(BaseRetriever):
    documents: list[Document]
    k: int

    def _get_relevant_documents(
        self, query: str, *, run_manager: CallbackManagerForRetrieverRun
    ) -> list[Document]:
        matches = []
        for document in self.documents:
            if len(matches) >= self.k:
                break
            if query.lower() in document.page_content.lower():
                matches.append(document)
        return matches

    async def _aget_relevant_documents(
        self, query: str, *, run_manager: AsyncCallbackManagerForRetrieverRun
    ) -> list[Document]:
        # 此处数据在内存中；实际异步 I/O 应在这里 await 异步客户端。
        matches = []
        for document in self.documents:
            if len(matches) >= self.k:
                break
            if query.lower() in document.page_content.lower():
                matches.append(document)
        return matches


documents = [
    Document(page_content="狗是忠诚的伴侣。", metadata={"type": "狗"}),
    Document(page_content="猫是独立的宠物。", metadata={"type": "猫"}),
    Document(page_content="金鱼是适合初学者的宠物。", metadata={"type": "鱼"}),
]
retriever = AnimalRetriever(documents=documents, k=1)

print(retriever.invoke("宠物"))  # 返回猫文档，最多一条
print(retriever.batch(["猫", "狗"]))  # 分别检索，返回两个结果列表


async def main():
    print(await retriever.ainvoke("宠物"))
    print(await retriever.abatch(["猫", "狗"]))

    # 观察一次检索的事件类型；具体字段取决于版本和配置。
    async for event in retriever.astream_events("猫", version="v2"):
        print(event["event"])


asyncio.run(main())
```

- **创建实例参数**
    - `documents`：待检索的 `Document` 列表，正文用于匹配，元数据随结果保留。
    - `k`：最多返回的文档数量；本例设为 `1`，`k=0` 时返回空列表。这个示例假定 `k` 非负。
- **实例调用方法**
    - `retriever.invoke(query)`：同步接收查询字符串，返回匹配的 `Document` 列表；没有匹配时返回空列表。
    - `retriever.batch(queries)`：接收查询字符串列表，返回与输入顺序对应的文档列表的列表。
    - `await retriever.ainvoke(query)` 和 `await retriever.abatch(queries)`：异步执行单个或多个查询，返回结构分别对应同步方法；须在异步函数中使用 `await`。
    - `retriever.astream_events(query, version="v2")`：返回异步事件流，可用 `async for` 消费；示例会观察到检索开始和结束等事件，事件中的运行标识可用于跟踪一次调用。
- **实例属性**
    - `retriever.documents`、`retriever.k`：分别保存待检索的文档和最多返回数量。

##### 结果与边界

这个示例是字符串包含匹配，不计算向量或语义相似度，也不按相关性排序；查询为空字符串时会匹配正文，结果仍受 `k` 限制。

##### 事件与异步说明

`astream_events()` 可观察检索过程中的事件，例如 `on_retriever_start` 和 `on_retriever_end`。虽然示例实现了 `async def`，其循环没有异步 I/O，不会因此自动变快；对网络或数据库检索，可在异步实现中调用相应的异步客户端。`asyncio.run()` 适用于普通 Python 脚本；已有事件循环的环境中应直接 `await main()`。

接口行为依据本地安装的 `langchain-core 1.6.1` 核对，参考 [BaseRetriever API](https://reference.langchain.com/python/langchain-core/retrievers/BaseRetriever)。本次官方页面无法访问，版本差异以实际安装版本为准。

### 常见向量存储与检索方案

#### Chroma、Weaviate、Milvus 与 FAISS 的区别

Chroma、Weaviate 和 Milvus 是向量数据库；FAISS 是向量相似度搜索库。它们都可用于向量检索，但数据管理和部署方式不同。

| 对比项 | Chroma | Weaviate | Milvus | FAISS |
| --- | --- | --- | --- | --- |
| 定位 | 向量数据库 | 向量数据库 | 向量数据库 | 向量相似度搜索库 |
| 常见部署 | 可嵌入本地应用，也支持服务端部署 | 独立服务或云托管服务 | 本地及服务端部署，也可使用 Zilliz Cloud 托管服务 | 通常作为应用内的本地库 |
| 数据管理 | 管理集合、文档、元数据和向量 | 管理集合、对象、属性和向量 | 管理集合、字段及向量数据 | 侧重向量索引；文档和元数据依赖外围封装管理 |
| 检索 | 向量相似度搜索、元数据过滤等 | 向量搜索、关键词搜索、混合搜索、属性过滤等 | 向量相似度搜索、标量过滤等 | 提供多种索引类型进行向量相似度搜索 |
| LangChain 集成 | `langchain-chroma` | `langchain-weaviate` | `langchain-milvus`；下文演示项目现有集成 | `langchain-community` 中的 `FAISS` |

这些方案可接入 LangChain 的向量存储接口，但数据格式、部署和持久化方式不可直接互换。选型时应根据数据规模、查询需求和部署环境验证。

#### Chroma

Chroma 是向量数据库，`langchain_chroma.Chroma` 是 LangChain 对它的集成。持久化适用于需要在程序退出后保留文档和向量的场景：写入时指定目录和集合名，之后使用相同的目录、集合名和 Embedding 模型重新打开。

##### 现有 LangChain Chroma 示例及 API 说明

下面使用 `langchain-chroma` 和项目的 `GLMEmbeddings`；运行时需能导入项目的 `core` 模块。GLM 需要配置 `GLM_API_KEY` 和 `GLM_BASE_URL`；配置缺失或首次请求失败时，适配器会尝试使用 Hugging Face 模型，可能需要下载模型文件。调用 GLM 服务可能产生费用。后面的 FAISS 示例使用 `langchain-community`、`faiss-cpu`、`langchain-openai` 和 `OPENAI_API_KEY`。

```python
from langchain_chroma import Chroma
from langchain_core.documents import Document
from core.embedding import GLMEmbeddings

documents = [
    Document(page_content="苹果的英文是 apple。"),
    Document(page_content="香蕉的英文是 banana。"),
]
embeddings = GLMEmbeddings()

# 生成文档向量并写入本地持久化集合。
vector_store = Chroma.from_documents(
    documents=documents,
    embedding=embeddings,
    persist_directory="./chroma_db",
    collection_name="fruit_demo",
    ids=["apple", "banana"],  # 固定 ID，便于按记录操作。
)

# 重新打开相同目录和集合，使用相同模型生成查询向量。
reloaded_store = Chroma(
    persist_directory="./chroma_db",
    collection_name="fruit_demo",
    embedding_function=embeddings,
    create_collection_if_not_exists=False,
)
results = reloaded_store.similarity_search("苹果用英语怎么说？", k=1)
if results:
    print(results[0].page_content)

# 同时返回文档和距离分数；分数越小，向量越接近。
scored_results = reloaded_store.similarity_search_with_score("苹果用英语怎么说？", k=1)
for document, distance in scored_results:
    print(document.page_content, distance)

# 在 from_documents() 返回的实例上按 ID 查看、更新和删除记录。
print("更新前：", vector_store._collection.get(ids=["apple"]))
vector_store.update_document(
    document_id="apple",
    document=Document(page_content="苹果的英文是 apple。", metadata={"category": "水果"}),
)
print("更新后：", vector_store._collection.get(ids=["apple"]))

# 按 ID 删除另一条记录，并查看集合中的记录总数。
print("删除前数量：", vector_store._collection.count())
vector_store._collection.delete(ids=["banana"])
print("删除后数量：", vector_store._collection.count())
print("删除后记录：", vector_store._collection.get(ids=["banana"]))
```

- **`GLMEmbeddings`**
    - **创建实例参数**
        - `GLMEmbeddings()`：优先使用默认的 GLM `embedding-2` 模型；兜底模型默认是 `all-MiniLM-L6-v2`，可通过 `fallback_model` 指定。
- **`Chroma`**
    - **创建实例参数**
        - `Chroma.from_documents(...)`：将文档写入集合，返回 `Chroma` 实例，本例保存为 `vector_store`。
            - `documents`：待写入的 `Document` 列表。
            - `embedding`：生成文档和查询向量的 Embedding 对象。
            - `persist_directory`：持久化目录；相对路径以运行时的当前工作目录为基准。省略时，本例的本地数据不会在程序退出后保留。
            - `collection_name`：集合名称。
            - `ids`：与文档按顺序一一对应的记录 ID 列表，用于精确定位记录。
        - `Chroma(...)`：打开或创建集合，返回 `Chroma` 实例，本例保存为 `reloaded_store`。
            - `persist_directory`：持久化目录，打开已有数据时与写入时保持一致。
            - `collection_name`：集合名称，打开已有数据时与写入时保持一致。
            - `embedding_function`：查询和更新时使用的 Embedding 对象，需与写入时使用相同模型。
            - `create_collection_if_not_exists=False`：集合不存在时抛出错误；默认值 `True` 会在集合不存在时创建集合。
    - **实例调用方法**
        - 两种创建方式都返回 `Chroma` 实例。本例的 `vector_store` 和 `reloaded_store` 指向同一集合；以下方法可由配置适用的任一实例调用。
        - `reloaded_store.similarity_search(query, k=1)`：按查询文本搜索相关文档。
            - 输入参数：`query` 是查询文本；`k` 是最多返回的文档数量。
            - 返回值：`Document` 列表，可能为空；每项的 `page_content` 是正文，`metadata` 是元数据。
        - `reloaded_store.similarity_search_with_score(query, k=1)`：搜索相关文档，同时返回每条结果的距离分数。
            - 输入参数：`query` 是查询文本；`k` 是最多返回的文档数量，省略时默认为 4。
            - 返回值：`(Document, float)` 元组列表，可能为空；每个元组包含文档和距离分数。距离越小表示向量越接近，该分数不是百分比。
            - 距离类型由集合配置决定；本地核对的 `chromadb 1.5.9` 新建默认集合使用 `l2`（平方欧氏距离），已有集合可能采用其他配置，不能一概称为余弦距离。
        - `vector_store.update_document(document_id="apple", document=updated_document)`：更新指定 ID 的文档，并重新生成其向量。
            - 输入参数：`document_id` 是目标记录 ID；`document` 是包含新正文和元数据的 `Document`。
            - 返回值：`None`。目标 ID 必须与要更新的文档对应，不能假定相似度搜索结果与原始 ID 顺序一致。
        - `vector_store.get(ids=["apple"])`：公开的按 ID 读取接口；`ids` 是记录 ID 列表，也可通过 `limit` 和 `offset` 分页。返回包含记录 ID、文档和元数据等字段的字典。
        - `vector_store.delete(ids=["banana"])`：公开的按 ID 删除接口；`ids` 是记录 ID 列表，返回 `None`。
- **Chroma 内部集合**
    - 示例通过 `vector_store._collection` 访问底层集合；以下方法属于该集合对象，不是 `Chroma` 的实例方法。
    - **实例调用方法**
        - `vector_store._collection.get(ids=["apple"])`：按 ID 读取记录。
            - 输入参数：`ids` 是记录 ID 列表；`include` 可指定返回字段，例如 `embeddings`。
            - 返回值：字典，`ids`、`documents`、`metadatas` 分别包含记录 ID、正文和元数据；未找到时 `ids` 为空列表。
        - `vector_store._collection.count()`：不传参数，返回集合的记录总数，类型为整数；数量包含集合中的所有记录。
        - `vector_store._collection.delete(ids=["banana"])`：按 ID 删除记录。
            - 输入参数：`ids` 是要删除的记录 ID 列表。
            - 返回值：示例不依赖返回值，通过再次调用 `get()` 和 `count()` 检查删除结果。

`_collection` 是 LangChain 集成的内部属性，可能随版本变化；读取和删除通常优先使用上面的公开接口。本地 Chroma 不需要云端密钥。示例会修改持久化集合，并删除 ID 为 `banana` 的记录，建议在专门的练习集合中运行。未指定固定 ID 时重复写入可能产生重复记录；重新打开已有集合只需调用 `Chroma(...)`。不同模型的向量不可混用：即使 GLM 自动切换到 Hugging Face，也应使用该模型专属的集合或重新建立索引。

##### 两种本地持久化方式

本地持久化把集合数据保存到磁盘，程序退出后仍可重新打开。上节通过 LangChain 的 `Chroma` 指定目录；也可以先创建 Chroma 原生的持久化客户端，再将该客户端交给 LangChain。

| 对比 | LangChain `Chroma` | Chroma 原生 `PersistentClient` |
| --- | --- | --- |
| 客户端管理 | 根据 `persist_directory` 创建本地客户端 | 显式创建客户端，通过 `path` 指定目录 |
| 示例中的写入 | `Chroma.from_documents()` 接收 `Document`，生成向量并写入 | 先生成向量，再调用原生集合的 `add()` 写入文本和向量 |
| 使用场景 | 主要使用 LangChain 的文档和检索接口 | 需要直接操作原生客户端和集合，再与 LangChain 配合 |

下面的完整示例使用原生客户端创建集合并写入，随后通过同一客户端和集合名创建 LangChain 向量存储。运行准备与上节相同；示例使用单独目录，重复运行会新增记录。

```python
from uuid import uuid4

import chromadb
from langchain_chroma import Chroma
from core.embedding import GLMEmbeddings

# 显式创建本地持久化客户端，并创建或打开集合。
client = chromadb.PersistentClient(path="./chroma_native_db")
collection = client.get_or_create_collection(name="native_fruit_demo")
embeddings = GLMEmbeddings()

# 文本和向量按相同顺序一一对应；每次写入使用新的 ID。
texts = ["苹果的英文是 apple。", "香蕉的英文是 banana。"]
ids = [str(uuid4()) for _ in texts]
vectors = embeddings.embed_documents(texts)
collection.add(ids=ids, documents=texts, embeddings=vectors)

# 同一个客户端和集合名指向刚才写入的集合。
vector_store = Chroma(
    client=client,
    collection_name="native_fruit_demo",
    embedding_function=embeddings,
)
results = vector_store.similarity_search("苹果用英语怎么说？", k=1)
if results:
    print(results[0].page_content)
```

- **`chromadb.PersistentClient`**
    - **创建实例参数**
        - `path`：本地持久化目录；相对路径以运行时的当前工作目录为基准，省略时默认为 `./chroma`。
    - **实例调用方法**
        - `client.get_or_create_collection(name="native_fruit_demo")`：打开已有集合或创建集合。
            - 输入参数：`name` 是集合名称。
            - 返回值：原生集合对象，可用于添加、读取和删除记录。
- **`GLMEmbeddings`**
    - **创建实例参数**
        - `GLMEmbeddings()`：创建嵌入模型；配置和兜底行为见上一节。
    - **实例调用方法**
        - `embeddings.embed_documents(texts)`：将字符串列表转换为文档向量。
            - 输入参数：`texts` 是文本列表。
            - 返回值：与输入文本顺序对应的向量列表。
- **Chroma 原生集合 `Collection`**
    - **实例调用方法**
        - `collection.add(ids=ids, documents=texts, embeddings=vectors)`：向集合添加记录。
            - 输入参数：`ids` 是记录 ID 列表；`documents` 是文本列表；`embeddings` 是对应的向量列表，三者按位置一一对应。
            - 返回值：`None`。ID 在集合内用于标识记录；本例每次生成新 ID，因此重复执行会新增数据。
- **LangChain `Chroma`**
    - **创建实例参数**
        - `client`：已经创建的原生 Chroma 客户端。
        - `collection_name`：与原生集合相同的名称，使两个接口访问同一个集合。
        - `embedding_function`：供 LangChain 生成查询向量的嵌入对象，需与写入时使用同一模型。
    - **实例调用方法**
        - `vector_store.similarity_search(query, k=1)`：按查询文本搜索集合。
            - 输入参数：`query` 是查询文本；`k` 是最多返回的文档数。
            - 返回值：`Document` 列表，可能为空；`page_content` 是文档正文。

本例显式提供 `embeddings`，因此不依赖原生集合自行生成文档向量。两个接口共享同一集合，并非复制了数据。重新打开时需保持持久化目录、集合名和 Embedding 模型一致；如果模型发生切换，应为新模型使用独立集合或重新建立索引。

以上接口按本地 `chromadb 1.5.9` 和 `langchain-chroma 1.1.0` 核对；参考 [Chroma 客户端文档](https://docs.trychroma.com/docs/run-chroma/clients)和 [LangChain Chroma 集成 API](https://reference.langchain.com/python/langchain-chroma/vectorstores/Chroma)。本次未能访问官方页面。

##### 本地持久化数据的内部关系

以下关系以项目锁定的 `chromadb 1.5.9` 为例，展示片段如何按用途存储，以及查询如何从命中 ID 找回片段正文。表结构属于 Chroma 内部实现，其他版本可能不同。

```mermaid
flowchart LR
    C["collections 表<br/>确定集合"] --> S["segments 表<br/>按 collection 关联数据段"]

    S -->|scope = VECTOR| VS["VECTOR 段<br/>segments.id"]
    VS --> Dir["向量索引目录<br/>&lt;persist_directory&gt;/&lt;segments.id&gt;/"]
    Dir --> HNSW["HNSW 索引文件"]

    S -->|scope = METADATA| MS["METADATA 段"]

    D["原始文档"] --> Split["切分成片段"]
    Split --> E["embeddings 表<br/>embedding_id、内部 id、segment_id 等"]
    Split --> Embed["Embedding 模型<br/>生成片段向量"]
    Embed --> HNSW
    E -->|"embedding_id 对应索引记录"| HNSW

    E -->|"内部 id 关联"| M["embedding_metadata 表<br/>key = chroma:document 时，string_value 是片段正文"]
    MS --> M

    Q["查询文本"] --> QE["同一 Embedding 模型<br/>生成查询向量"]
    QE --> HNSW
    HNSW -->|"返回命中的 embedding_id"| E
    E -->|"通过内部 id 关联"| M
    M --> R["取回片段正文和元数据"]
```

以下列出与图中存取关系相关的字段，并非完整表结构：

- `collections`：集合信息
    - `id`：集合的内部 ID。
    - `name`：集合名称。
- `segments`：集合的数据段
    - `id`：数据段 ID；当 `scope = VECTOR` 时，对应持久化目录中的 HNSW 索引目录。
    - `type`：数据段的实现类型，例如本地 HNSW 向量段或 SQLite 元数据段。
    - `scope`：数据段用途，常见值包括：
        - `VECTOR`：向量数据段，用于管理向量索引并执行相似度搜索；本地 HNSW 索引文件位于对应的数据段目录中。
        - `METADATA`：元数据段，用于管理记录与元数据，包括文档片段正文和供过滤使用的标量元数据。
    - `collection`：所属集合的 ID，对应 `collections.id`。
- `embeddings`：记录索引
    - `id`：SQLite 内部记录 ID，用于关联元数据。
    - `segment_id`：所属元数据段的 ID。
    - `embedding_id`：记录 ID，即添加记录时提供的 ID。
    - `seq_id`：记录对应的写入操作序号。
- `embedding_metadata`：片段正文和标量元数据
    - `id`：对应 `embeddings.id`，用于关联记录。
    - `key`：元数据键；`chroma:document` 表示片段正文。
    - `string_value`：字符串值；当 `key` 为 `chroma:document` 时保存片段正文。
    - `int_value`、`float_value`、`bool_value`：分别保存整数、浮点数和布尔值元数据。

**流程说明：**

- 写入时，文档先切分成片段；每个片段作为一条记录写入集合。`embeddings` 保存记录 ID 和内部关联信息，`embedding_metadata` 保存片段正文和标量元数据，正文对应 `key = 'chroma:document'` 的 `string_value`。
- `segments` 表中的 `scope = VECTOR` 行描述向量数据段；该行的 `id` 对应持久化目录下的 HNSW 索引子目录，例如 `<persist_directory>/<segments.id>/`。向量不存放在 SQLite 的正文列中。
- 查询时，查询文本先转成向量，在对应的 HNSW 索引中搜索并获得命中的 `embedding_id`；Chroma 再通过 `embeddings` 中的内部 `id` 关联 `embedding_metadata`，取回片段正文和元数据。

以上接口根据本地 `langchain-chroma 1.1.0` 核对；参考 [Chroma 集成 API](https://reference.langchain.com/python/langchain-chroma/vectorstores/Chroma)。本次官方页面未能访问。

#### Weaviate

Weaviate 是向量数据库，可将对象、属性及其向量保存在集合中，并提供向量、关键词和混合搜索。应用可以连接本地或云端服务；下面演示使用 Weaviate Cloud 和 LangChain 写入文档、执行搜索。

运行前需要可访问的 Weaviate Cloud 实例、具有创建集合和写入权限的 API 密钥，以及 `weaviate-client`、`langchain-weaviate` 和项目依赖。将实例地址和密钥分别配置为 `WCD_DEMO_URL`、`WCD_DEMO_RO_KEY`；变量名中的 `RO` 不代表密钥具有写权限，权限以实例配置为准。Embedding 使用项目的 `GLMEmbeddings`，需要配置 GLM 服务或具备其 Hugging Face 兜底环境。外部服务可能产生费用。

```python
import os

import weaviate
from langchain_core.documents import Document
from langchain_weaviate.vectorstores import WeaviateVectorStore
from weaviate.classes.init import Auth

from core.embedding import GLMEmbeddings

embeddings = GLMEmbeddings()
documents = [
    Document(page_content="苹果的英文是 apple。"),
    Document(page_content="香蕉的英文是 banana。"),
]

# 连接云端服务；集合中的写入需要密钥具有相应权限。
client = weaviate.connect_to_weaviate_cloud(
    cluster_url=os.environ["WCD_DEMO_URL"],
    auth_credentials=Auth.api_key(os.environ["WCD_DEMO_RO_KEY"]),
)
try:
    # 使用同一嵌入模型生成文档与查询向量。
    store = WeaviateVectorStore.from_documents(documents, embeddings, client=client)
    results = store.similarity_search("苹果用英语怎么说？", k=2)
    for document in results:
        print(document.page_content, document.metadata)

    # 查看返回的文档和分数。
    scored_results = store.similarity_search_with_score("苹果用英语怎么说？", k=2)
    for document, score in scored_results:
        print(document.page_content, score)
finally:
    client.close()
```

- **`GLMEmbeddings`**
    - **创建实例参数**
        - `GLMEmbeddings()`：创建嵌入模型，配置及兜底行为见前文。
- **Weaviate 客户端**
    - **创建实例参数**
        - `weaviate.connect_to_weaviate_cloud(...)`：连接 Weaviate Cloud 并返回客户端。
            - `cluster_url`：云端实例地址。
            - `auth_credentials`：认证信息；`Auth.api_key(...)` 根据 API 密钥创建认证对象。
    - **实例调用方法**
        - `client.close()`：关闭客户端连接，无需输入参数；放在 `finally` 中，使连接在检索出错时也能关闭。
- **`WeaviateVectorStore`**
    - **创建实例参数**
        - `WeaviateVectorStore.from_documents(documents, embeddings, client=client)`：生成文档向量、写入 Weaviate，并返回向量存储实例。
            - `documents`：待写入的 `Document` 列表。
            - `embeddings`：用于文档和查询向量化的 Embedding 对象。
            - `client`：已连接的 Weaviate 客户端。
    - **实例调用方法**
        - `store.similarity_search(query, k=2)`：检索相关文档。`query` 是查询文本，`k` 是最多返回的数量；返回 `Document` 列表，可能为空。
        - `store.similarity_search_with_score(query, k=2)`：检索文档及其分数。输入参数同上；返回 `(Document, float)` 元组列表。分数取决于查询方式和服务配置，不应直接当作百分比或与 Chroma 的距离分数比较。

示例调用会写入远程集合，重复运行可能新增记录。Weaviate 支持不同部署及认证方式；本例的云端服务和 Python 客户端的版本兼容性需按实际环境核实。参考 [Weaviate Python 客户端文档](https://docs.weaviate.io/weaviate/client-libraries/python)和 [LangChain Weaviate 集成](https://docs.langchain.com/oss/python/integrations/vectorstores/weaviate)。本环境未安装相关客户端，官方页面本次无法访问，示例尚未连接服务验证。

#### Milvus

Milvus 是用于存储、索引和检索向量数据的数据库，适合需要管理向量集合并执行相似度搜索的场景。它可以自行部署，也可以通过 Zilliz Cloud 使用托管服务。下面结合项目示例，通过 LangChain 的 Zilliz 集成连接服务、写入文档并查询。

运行前需准备可访问的服务、具有集合写入权限的凭据，并配置 `MILVUS_API_URL`、`MILVUS_API_KEY`；还需安装 `pymilvus`、`langchain-community` 和项目所需依赖。`GLMEmbeddings` 的配置及兜底行为见前文。调用远程服务和嵌入模型可能产生费用。

```python
import os

from langchain_community.vectorstores import Zilliz
from langchain_core.documents import Document
from core.embedding import GLMEmbeddings

embeddings = GLMEmbeddings()
documents = [
    Document(page_content="苹果的英文是 apple。"),
    Document(page_content="香蕉的英文是 banana。"),
]

# 连接服务并写入文档；向量由 embeddings 生成。
vector_store = Zilliz.from_documents(
    documents,
    embeddings,
    collection_name="glm_collection_2",
    connection_args={"uri": os.environ["MILVUS_API_URL"], "token": os.environ["MILVUS_API_KEY"]},
    auto_id=True,
)
results = vector_store.similarity_search("苹果用英语怎么说？", k=2)
for document in results:
    print(document.page_content, document.metadata)
```

- **`GLMEmbeddings`**
    - **创建实例参数**
        - `GLMEmbeddings()`：创建用于文档和查询的嵌入模型。
- **`Zilliz`**
    - **创建实例参数**
        - `Zilliz.from_documents(documents, embeddings, ...)`：向集合写入文档并返回向量存储实例。
            - `documents`：待写入的 `Document` 列表；`embeddings`：用于生成向量的 Embedding 对象。
            - `collection_name`：集合名称；使用已有集合时，向量模型及集合配置需兼容。
            - `connection_args`：连接参数字典，示例中 `uri` 为服务地址、`token` 为认证凭据。
            - `auto_id=True`：由服务为记录生成 ID。
    - **实例调用方法**
        - `vector_store.similarity_search(query, k=2)`：按查询文本搜索相关文档。
            - 输入参数：`query` 是查询文本；`k` 是最多返回的数量。
            - 返回值：`Document` 列表，可能为空；每项的 `page_content` 和 `metadata` 分别是正文和元数据。

示例会向远程集合写入数据，重复运行可能新增记录。模型切换时不应将不同模型的向量混入同一集合，应使用独立集合或重建索引。示例沿用项目现有的 `langchain-community` 集成；该包已提示停止积极维护，具体迁移方式需参考所用版本的文档。

接口签名已按本地安装的 `langchain-community` 核对；当前环境缺少 `pymilvus`，未连接 Milvus 或 Zilliz 服务验证。官方页面本次无法访问；参考 [Milvus 文档](https://milvus.io/docs/overview.md)和 [LangChain Milvus 集成](https://docs.langchain.com/oss/python/integrations/vectorstores/milvus)。

#### FAISS

```python
from langchain_community.vectorstores import FAISS
from langchain_core.documents import Document
from langchain_openai import OpenAIEmbeddings

documents = [
    Document(page_content="苹果的英文是 apple。"),
    Document(page_content="香蕉的英文是 banana。"),
]
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

# FAISS.from_documents 会生成文档向量并建立相似度索引。
vector_store = FAISS.from_documents(documents, embeddings)
results = vector_store.similarity_search("苹果用英语怎么说？", k=1)
print(results[0].page_content)
```

- **创建实例参数**
    - `FAISS.from_documents(documents, embedding)`：根据文档列表和 Embedding 对象创建 FAISS 向量存储；Embedding 维度必须与向量索引相匹配。
- **实例调用方法**
    - `vector_store.similarity_search(query, k=1)`：将查询文本转换为向量，并返回最相似的文档。
        - 输入参数
            - `query`：用于搜索的文本。
            - `k`：最多返回的文档数量。
        - 响应参数
            - 返回值：按相似度搜索得到的 `Document` 列表，可通过 `page_content` 读取文本、通过 `metadata` 读取元数据。

FAISS 是用于向量相似度搜索的库；`langchain_community.vectorstores.FAISS` 将它接入 LangChain 的向量存储接口，并在本地索引之外管理对应的文档。使用前需安装 `faiss-cpu`。如果要把检索接入链或 Agent，可调用 `vector_store.as_retriever()` 将向量存储转换为 Retriever。

FAISS 示例按本地锁定的 `langchain-community 0.4.2` 和 `langchain-core 1.6.1` 核对。参考：[FAISS 集成 API](https://reference.langchain.com/python/langchain-community/vectorstores/faiss/FAISS)。

## 案例：从文档到检索问答

本案例使用两段固定文本，先建立临时知识库并创建 Retriever，再分别学习固定问答链和 Agent 工具两种接入方式。两种方式复用同一份知识库，区别在于如何决定调用检索。

```mermaid
flowchart TD
    A[准备并切分文档] --> B[生成向量并存入 Chroma]
    B --> C[创建 Retriever]
    C --> D[方式一：固定检索问答链]
    C --> E[方式二：包装为 Agent 工具]
    Q[用户问题] --> D
    Q --> F[Agent 判断是否调用工具]
    F -. 按需调用 .-> E
    D --> G[检索文档并生成回答]
    E --> H[Agent 根据可用信息回答]
    F --> H
```

查询时，Chroma 使用同一个 Embedding 实例生成查询向量；图中省略了索引和内部搜索细节。Agent 是否调用检索工具取决于模型，不能保证每次都执行检索。

### 运行准备

运行前需在项目环境中安装 `langchain`、`langchain-chroma`、`langchain-text-splitters`、`langchain-classic`、`langchain-openai` 和项目所需依赖；配置 `GLM_API_KEY`、`GLM_BASE_URL` 以及用于聊天模型的 `OPENAI_API_KEY`，并确保能访问对应服务。示例中的 `core` 是项目模块，需在可导入项目包的环境中运行。Embedding 和模型调用可能产生费用。

先运行下面的共同准备代码，再在同一 Python 会话中选择运行方式一或方式二；两个后续代码块都依赖这里创建的 `retriever`。

### 一、共同准备：建立知识库与检索器

先阅读完整准备代码，再按下方步骤理解每个组件。

```python
from langchain_chroma import Chroma
from langchain_core.documents import Document
from langchain_text_splitters import RecursiveCharacterTextSplitter

from core import GLMEmbeddings

# 一、知识库准备
# 1. 准备文档：将文本封装为 Document，供后续切分和检索。
docs = [
    Document(page_content="猫具有灵敏的听觉和嗅觉。"),
    Document(page_content="猫是肉食性动物，常通过气味辨认环境。"),
]

# 2. 切分文档：控制文本块长度，通过重叠保留边界处的上下文。
text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = text_splitter.split_documents(docs)

# 3. 建立向量存储：Embedding 将文档块转为向量，Chroma 保存文档及向量。
# 同一 Embedding 实例也用于查询，以保持文档和查询的向量表示兼容。
embeddings = GLMEmbeddings(model="embedding-2")
vector_store = Chroma.from_documents(documents=chunks, embedding=embeddings)

# 二、文档检索
# 4. 创建检索器：封装向量存储，设置最多返回两个文档块。
retriever = vector_store.as_retriever(search_kwargs={"k": 2})

# 5. 查询文档：输入问题，返回相关的 Document 列表。
results = retriever.invoke("猫的感官特点是什么？")
for document in results:
    print(document.page_content)  # 读取检索结果的正文
```

#### 1. 准备文档

先将资料封装成 `Document`。本例直接使用两段文本，得到的 `docs` 列表会传给下一步；实际资料也可以由文件或网页加载器提供。

- **文档：`Document`**
    - **创建实例参数**
        - `page_content`：文档正文；可选的 `metadata` 用于保存来源等附加信息。本例直接提供文本，不涉及文件加载。
#### 2. 切分文档

切分器接收上一步的 `docs`，返回供向量存储使用的 `chunks`。本例中的文本很短，主要用于展示流程。

切分参数和更多用法见前文“文本切分器”；本案例使用 `split_documents(docs)` 得到 `chunks`。

#### 3. 向量化并存储文档

将 `chunks` 和 `GLMEmbeddings` 实例交给 `Chroma.from_documents()`，得到后续检索使用的 `vector_store`。Embedding 配置及兜底行为见前文“Embedding API 使用”，Chroma 的创建参数见前文“Chroma”。

#### 4. 创建检索器并查看文档

从 `vector_store` 创建 `retriever`，设置最多返回两个文档，再直接查询以观察结果；此时尚未调用聊天模型。后续两种问答方式复用该检索器；检索策略和调用参数见前文“检索器：Retriever”。

### 二、方式一：固定检索问答链

继续使用共同准备中的 `retriever`。下面的代码每次调用问答链时都会先检索，再根据检索结果生成回答。

```python
from langchain_classic.chains import create_retrieval_chain
from langchain_classic.chains.combine_documents import create_stuff_documents_chain
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI

# 提示词分别接收检索文档和用户问题。
prompt = ChatPromptTemplate.from_template(
    "仅根据上下文回答问题；如果上下文不足，请说明不知道。\n"
    "<context>\n{context}\n</context>\n问题：{input}"
)
model = ChatOpenAI(model="gpt-4o-mini")
# 文档回答链将检索到的文档放入提示词，并生成回答。
document_chain = create_stuff_documents_chain(model, prompt)
# 检索问答链先检索文档，再调用文档回答链。
retrieval_chain = create_retrieval_chain(retriever, document_chain)
response = retrieval_chain.invoke({"input": "猫的感官特点是什么？"})
print(response["answer"])
```

这里的 `response["context"]` 是本次检索到的 `Document` 列表，`response["answer"]` 是模型生成的回答。共同准备中已经直接检索过一次，本次调用会再次检索并生成查询向量。

#### 1. 准备提示词和聊天模型

检索到的文档需要作为上下文交给模型。提示词分别预留文档内容和用户问题的位置，聊天模型负责根据它们生成回答。

- **提示词：`ChatPromptTemplate`**
    - **创建实例参数**
        - `ChatPromptTemplate.from_template(template)` 接收提示词模板；本例中的 `{context}` 和 `{input}` 分别对应检索文档和问题。
- **聊天模型：`ChatOpenAI`**
    - **创建实例参数**
        - `model="gpt-4o-mini"`：选择聊天模型；需要配置可用的 OpenAI 密钥及相应模型权限。
#### 2. 创建文档回答链

有了提示词和模型，就可以创建文档回答链。它负责将检索到的文档整理进提示词并生成回答，但不会自己检索文档。

- **文档回答链：`create_stuff_documents_chain()`**
    - **创建实例参数**
        - `model`：生成回答的聊天模型；`prompt`：包含 `{context}` 的提示词模板。默认使用文档正文，将多个文档整理为文本后填入 `context`，再调用模型；默认输出为字符串。
    - **实例调用方法**
        - `document_chain.invoke({"context": docs, "input": question})`：可直接传入 `Document` 列表和问题；本例由下一个链负责传递，不必手动调用。
#### 3. 连接检索与生成

最后，把共同准备中的检索器与上一步的文档回答链连接起来：**收到问题后由检索器查找相关文档，再交给文档回答链生成回答。**检索器负责单独检索；完整的检索问答链负责串起检索和回答。

- **检索问答链：`create_retrieval_chain()`**
    - **创建实例参数**
        - `retriever`：接收查询并返回文档的检索器；`document_chain`：接收检索文档和问题并生成回答的文档回答链。
    - **实例调用方法**
        - `retrieval_chain.invoke({"input": question})`：本例使用的 Retriever 从 `input` 取得查询，检索问答链先检索文档，再调用文档回答链。返回字典中的 `context` 是检索到的文档列表，`answer` 是模型生成的回答。

### 三、方式二：Agent 调用检索工具

继续使用共同准备中的 `retriever`；本代码块不依赖方式一。它将检索器包装为工具，让支持工具调用的模型决定是否调用。为了与方式一比较，这里只提供知识库检索工具，使用同样的聊天模型和问题。

```python
from langchain.agents import create_agent
from langchain_core.tools import create_retriever_tool
from langchain_openai import ChatOpenAI

# 将已有检索器包装为工具，并描述适合查询的资料。
retriever_tool = create_retriever_tool(
    retriever,
    name="cat_knowledge_search",
    description="从猫知识库中查找猫的特征和感官资料。",
)
model = ChatOpenAI(model="gpt-4o-mini")
# Agent 根据问题和工具描述决定是否调用检索工具。
agent = create_agent(
    model=model,
    tools=[retriever_tool],
    system_prompt="回答猫的相关问题时参考知识库；资料不足时说明不知道。",
)
result = agent.invoke({
    "messages": [{"role": "user", "content": "猫的感官特点是什么？"}]
})
print(result["messages"][-1].content)
```

#### 1. 将 Retriever 包装为工具

- **`create_retriever_tool()`**
    - **创建实例参数**
        - `retriever`：共同准备中创建的检索器；`name`：工具名称；`description`：工具用途，供模型决定是否调用。
    - **实例调用方法**
        - `retriever_tool.invoke({"query": question})`：也可以直接传入查询字符串组成的字典，返回相关文档文本；本例将工具交给 Agent 调用。

#### 2. 创建 Agent 并提供工具

- **`create_agent()`**
    - **创建实例参数**
        - `model`：支持工具调用的聊天模型；`tools`：可用工具列表；`system_prompt`：引导模型使用资料回答的指令。
    - **实例调用方法**
        - `agent.invoke({"messages": [...]})`：接收对话消息，返回包含执行消息的状态字典。示例读取最后一条消息的 `content` 作为回答；中间消息可能包含工具调用和工具结果。

#### 3. 提问并查看回答

问题进入 Agent 后，模型可选择调用 `cat_knowledge_search`；如发生调用，工具执行检索并将结果交回 Agent，再由模型组织回答。模型也可能不调用工具，提示词和工具描述不能保证检索一定发生。

### 四、两种方式的区别与选择

| 对比项 | 固定检索问答链 | Agent 调用检索工具 |
| --- | --- | --- |
| 检索时机 | 每次调用问答链都会检索 | 模型根据问题和工具描述决定是否调用 |
| 流程 | 程序固定连接检索和生成 | Agent 可根据需要调用工具，再组织回答 |
| 适用场景 | 每个问题都需要查询指定知识库 | 需要根据问题选择是否检索或选择不同工具 |

### 运行结果与注意事项

结果数量和顺序取决于数据、模型与检索配置；没有可用结果时列表可能为空。示例默认使用临时存储，若需要重启后保留资料，应配置持久化；资料更新后也需更新对应记录。检索结果仅是候选内容，模型仍可能产生错误；提示模型在资料不足时回答不知道，也不能保证它一定遵循。

本案例中的两个链函数按项目锁定的 `langchain-classic 1.0.8` 及本地安装的实现核对；旧示例中的 `langchain.chains` 路径不适用于本项目当前安装版本。参考：[文本切分 API](https://reference.langchain.com/python/langchain-text-splitters)、[Chroma.from_documents API](https://reference.langchain.com/python/langchain-chroma/vectorstores/Chroma/from_documents)、[VectorStore.as_retriever API](https://reference.langchain.com/python/langchain-core/vectorstores/base/VectorStore/as_retriever)、[create_stuff_documents_chain API](https://reference.langchain.com/python/langchain-classic/chains/combine_documents/stuff/create_stuff_documents_chain) 和 [create_retrieval_chain API](https://reference.langchain.com/python/langchain-classic/chains/retrieval/create_retrieval_chain)、[create_retriever_tool API](https://reference.langchain.com/python/langchain-core/tools/create_retriever_tool) 和 [create_agent API](https://reference.langchain.com/python/langchain/agents/factory/create_agent)。本次调整时官方页面不可访问，API 行为以实际使用版本的文档为准。

# LangGraph

## 概览与适用场景

LangGraph 用来把多个步骤、分支和循环组织成一条可控的工作流，常用于需要保存状态的 Agent。它把流程表示成图：节点执行模型、工具或 Python 逻辑；边选择下一步；状态在节点之间传递和更新。这样可以明确表达“做什么、接下来去哪、什么时候结束”。

LangGraph 可以配合 LangChain 的模型、消息和工具使用，也可以独立使用。只有一条固定步骤的简单问答通常用普通链更容易；当流程需要根据结果分支、反复调用工具、跨多轮保留状态或等待人工审批时，图结构会更合适。

### 主要功能

| 能力 | 作用 | 例子 |
| --- | --- | --- |
| 分支和循环 | 根据状态决定下一步，或重复执行一组节点 | Agent 调用工具后回到模型；模型给出最终回答时结束 |
| 状态持久化 | checkpointer（检查点保存器）在图执行后保存状态快照，以便按 ID 继续运行或查看历史 | 用户下一轮提问时载入同一段对话历史 |
| 人机交互 | 在指定步骤暂停，等待人检查、批准或修改后再继续 | 发送邮件前先展示收件人和正文 |
| 流式输出 | 在执行过程中逐步返回节点更新或模型消息 | 页面显示 Agent 正在查询工具，随后展示回答 |
| 生态集成 | 复用 LangChain 的模型、消息、工具；可用 LangSmith 查看运行追踪 | 追踪一次请求经过哪些节点及各节点耗时 |

这些能力由应用选择和配置：例如持久化要传入 checkpointer，人工审批要在图中设置暂停点。检查点能保存恢复所需的状态，但不会撤销已经发出的邮件或回滚数据库写入；外部操作仍需应用自行处理重试和幂等。

## 核心概念与 Graph API

```mermaid
flowchart LR
    S([START]) --> N[节点读取共享状态]
    N --> U[节点返回字段更新]
    U --> R[Reducer 合并状态]
    R --> E{边选择后续路径}
    E -->|继续或循环| N
    E -->|结束| F([END])
```

这张图概括一次图运行的控制过程：从 `START` 进入节点，节点读取共享状态并返回字段更新，Reducer 将更新并入状态，边再决定进入下一节点、继续循环或到 `END` 结束。它说明的是 LangGraph 的通用执行机制，不对应某一个具体 Agent 示例。

### Graph 与 State（图与状态）

#### Graph：工作流由 State、Node、Edge 组成

Graph（图）的具体作用是编排工作流：指定入口、调度节点、按边选择下一步，并在 `END` 停止。节点负责模型调用、工具执行等业务逻辑；图负责把这些节点连接起来，并让它们通过共享状态衔接。

| 组成部分 | 负责什么 | 例子 |
| --- | --- | --- |
| State（状态） | 保存流程数据，并在节点之间传递 | 对话消息、检索结果、计划 |
| Node（节点） | 根据当前状态执行一项工作 | 调用模型、执行工具、处理 Python 逻辑 |
| Edge（边） | 决定接下来运行哪个节点或结束流程 | 固定转到工具节点，或按模型输出分支 |

#### State（状态）：节点共享的数据

状态是图运行过程中保存并在节点之间传递的数据。每个节点读取当前状态，再返回需要更新的字段；后续节点会看到合并后的状态。

##### Schema（模式）

状态模式（schema）规定状态有哪些字段以及各字段的类型。比如问答图可以保存 `question`、`documents` 和 `answer`。

| 定义方式 | 适合情况 |
| --- | --- |
| `TypedDict` | 声明有哪些字段及其类型，适合大多数图状态 |
| Pydantic 模型 | 还需要默认值或运行时数据校验 |

默认情况下，图的输入、输出和所有节点都使用同一状态模式。如果用户只需要提交 `question`，图内部还要保存检索出的 `documents`，最终只返回 `answer`，可以分别设置 `input_schema` 和 `output_schema` 来定义外部输入、输出；内部节点仍可使用包含中间字段的状态模式。

##### Reducers（归约器）

Reducer 决定节点返回的字段更新如何并入已有状态：

| 规则 | 更新方式 | 常见用途 |
| --- | --- | --- |
| 默认规则 | 新值替换该字段旧值，其他未更新字段保留 | 计数、状态标志、单个结果 |
| 消息规则 | 合并消息更新到 `messages`（详见下方 [MessagesState](#messagesstate预定义消息状态)） | 保存对话历史 |
| 自定义 reducer | 按应用需要组合新旧值 | 合并多个并行节点的结果 |

例如，状态 `{"count": 1, "note": "保留"}` 收到节点更新 `{"count": 2}` 后，变为 `{"count": 2, "note": "保留"}`。多个节点若在同一 superstep（图的一轮执行）并行写入同一字段，默认规则无法合并这些更新，可能触发冲突；此时要为字段配置合适的 reducer。

##### MessagesState（预定义消息状态）

`MessagesState`（`from langgraph.graph import MessagesState`）是 LangGraph 最常用的预定义状态模式，专门用于对话和 Agent 场景。它的定义如下：

```python
from langgraph.graph import MessagesState

# MessagesState 的等价定义：
class MessagesState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
```

核心特征：

| 特征 | 说明 |
|------|------|
| **唯一字段** | `messages`，一个按时间顺序排列的消息列表 |
| **消息类型** | `HumanMessage`（用户输入）、`AIMessage`（模型回答或工具调用请求）、`ToolMessage`（工具执行结果）等 |
| **Reducer** | `add_messages`：新消息**追加**到已有历史，不替换整份列表 |
| **典型用途** | `create_agent` 默认状态、工具调用 Agent、多轮对话 |

一次工具调用场景下 `invoke()` 返回的 `MessagesState` 结构：

```python
{
    "messages": [
        HumanMessage(content="今天上海天气怎么样？"),
        AIMessage(content="", tool_calls=[{"name": "weather", "args": {"city": "上海"}, "id": "call-1"}]),
        ToolMessage(content="上海：晴天，25°C", tool_call_id="call-1"),
        AIMessage(content="上海今天晴天，气温 25°C，适合出行。"),
    ]
}
```

消息序列反映了 Agent 的执行链路：用户输入 → 模型请求工具 → 工具返回结果 → 模型给出最终回答。取 `result["messages"][-1].content` 即为最终回答。

##### AgentState（预定义 Agent 状态）

`AgentState`（`from langgraph.prebuilt import AgentState`）是 `create_agent` 内部使用的状态模式，继承自 `MessagesState` 并扩展了 Agent 执行控制字段：

```python
from langgraph.prebuilt import AgentState

# AgentState 的等价定义：
class AgentState(MessagesState):
    is_last_step: bool        # 是否已是最后一步
    remaining_steps: int      # 剩余可用步数
```

核心特征：

| 特征 | 说明 |
|------|------|
| **继承** | 完全兼容 `MessagesState`，拥有 `messages` 字段及消息合并规则 |
| **扩展字段** | `is_last_step`、`remaining_steps`，用于控制 Agent 循环的步数上限 |
| **典型用途** | `create_agent` 内部默认使用；需要自定义 Agent 循环控制时手动指定 |

如果你用 `create_agent`，不需要手动接触 `AgentState`——它在内部自动使用。如果你手写 `StateGraph` 构建 Agent，通常直接用 `MessagesState` 即可；需要步数限制时再考虑 `AgentState`。

#### StateGraph：用状态模式构建图

`StateGraph` 是构建共享状态图的主要类。创建时传入状态模式，再注册节点和连接边，最后调用 `compile()` 生成可执行图。

##### 完整最小示例

```python
from typing import TypedDict
from langgraph.graph import END, START, StateGraph


class State(TypedDict):
    count: int
    note: str


def increment(state: State):
    # 只更新 count，note 会保留在状态中。
    return {"count": state["count"] + 1}


builder = StateGraph(State)
builder.add_node("increment", increment)
builder.add_edge(START, "increment")
builder.add_edge("increment", END)

# compile() 生成可执行图；此例不启用状态持久化。
app = builder.compile()

result = app.invoke({"count": 1, "note": "保留这段状态"})
print(result)
# {'count': 2, 'note': '保留这段状态'}
```

##### API 调用流程

1. **`StateGraph(State)`**
   - **创建实例参数**
     - `State`：状态模式，规定节点共享状态中的字段和类型。
2. **`builder.add_node(name, action)`**
   - **实例调用方法**
     - `name`：图中唯一的节点名，供边和路由引用。
     - `action`：接收当前状态并返回字段更新的函数或 Runnable。
3. **`builder.add_edge(start, end)`**
   - **实例调用方法**
     - `start`：起点节点名，也可以是 `START`。
     - `end`：目标节点名，也可以是 `END`。
     - 本例两次调用分别指定入口到 `increment`，以及 `increment` 到结束。
4. **`builder.compile()`**
   - **实例调用方法**
     - 在节点和边配置完成后编译图；调用时不会运行节点。
     - 返回值：可执行图 `app`。需要保存运行状态时，可以额外传入 `checkpointer`；状态持久化会在后文说明。
5. **`app.invoke(input)`**
   - **实例调用方法**
     - `input`：本次运行的初始状态；本例传入 `count` 和 `note`。
     - 返回值：运行结束后的完整状态；本例从 `result` 读取 `count` 和 `note`。

### Nodes（节点）

节点通常是同步或异步 Python 函数，也可以是 LangChain Runnable。节点按以下方式参与图执行：

1. 接收当前状态作为第一个参数。
2. 如需运行时配置，可接收第二个 `config` 参数（`RunnableConfig`），并从 `config["configurable"]` 读取 `thread_id` 等值。
3. 执行模型、工具或 Python 逻辑，返回本次要更新的状态字段。

`builder.add_node(name, action)` 把节点加入图：

- `name`：图中的节点名，后续边和路由结果用它指向该节点。
- `action`：处理状态并返回状态更新的函数或 Runnable。
- 如果直接传入函数而不指定名称，默认使用函数名。

#### START 节点

`START` 是表示“图从这里开始”的边界标记，不是应用节点，因此不需要用 `add_node()` 注册。导入方式为 `from langgraph.graph import START`。固定入口可以用 `builder.add_edge(START, "agent")`，也可以调用 `builder.set_entry_point("agent")`；两种写法都会让每次运行从 `agent` 开始。

#### END 节点

`END` 是表示“图在这里结束”的边界标记，不是应用节点，也不需要用 `add_node()` 注册。导入方式为 `from langgraph.graph import END`。`builder.add_edge("agent", END)` 表示 `agent` 完成后结束；条件路由函数返回 `END` 也会结束本次运行。图结束时，`invoke()` 返回最终状态。

### Edges（边）

边规定节点执行顺序，以及图如何从一个节点转到下一个节点。固定流程用普通边；需要查看当前状态后再选路径时，用条件边和路由函数。

#### 普通边

`add_edge(start, end)` 总是从 `start` 转到 `end`。如果一个节点有多条普通出边，所有目标节点会在下一 superstep 并行执行。

#### 条件边与条件入口

普通边把下一步固定下来；**条件边**则先检查当前状态，再选择下一步。负责判断的函数称为**路由函数**：它接收状态，返回一个表示去向的值，本身不负责执行下一个节点。

例如，订单金额达到 100 时进入人工审核，否则直接结束。下面的代码不需要模型或外部服务：

```python
from typing import TypedDict
from langgraph.graph import END, START, StateGraph


class OrderState(TypedDict):
    amount: int
    result: str


def check_order(state: OrderState):
    return {"result": "已检查"}


def manual_review(state: OrderState):
    return {"result": "需要人工审核"}


def choose_next(state: OrderState):
    # 节点完成后，根据当前状态返回路由标签。
    return "review" if state["amount"] >= 100 else "done"


builder = StateGraph(OrderState)
builder.add_node("check_order", check_order)
builder.add_node("manual_review", manual_review)
builder.add_edge(START, "check_order")
builder.add_conditional_edges("check_order", choose_next, {
    "review": "manual_review", "done": END,
})
builder.add_edge("manual_review", END)
app = builder.compile()

print(app.invoke({"amount": 120, "result": ""})["result"])  # 需要人工审核
print(app.invoke({"amount": 50, "result": ""})["result"])   # 已检查
```

调用 `builder.add_conditional_edges(source, path, path_map)` 注册条件边：

- **`source`**：从哪个节点开始判断。本例为 `"check_order"`；该节点执行完毕、更新并入状态后，才调用路由函数。
- **`path`**：路由函数。本例为 `choose_next`，接收当前状态，返回 `"review"` 或 `"done"`；它返回的是标签，不是状态更新。
- **`path_map`**：把标签映射到目标。本例中 `"review"` 对应 `"manual_review"` 节点，`"done"` 对应 `END`。该参数可省略；省略后，路由函数必须直接返回已注册的节点名或 `END`。

金额为 120 时，执行顺序为 `START → check_order → manual_review → END`；金额为 50 时，路由选择 `END`，不会运行 `manual_review`。

条件边也可以从 `START` 开始：例如 `builder.add_conditional_edges(START, choose_next, path_map)` 根据初始状态选择第一个节点，这称为**条件入口**。路由函数还可以返回多个目标，让对应节点在下一轮并行执行；只选择一条路径时返回一个目标即可。

同样的思路适用于后面的工具调用 Agent：路由函数检查模型消息是否含有工具调用，有则转到工具节点，没有则结束。

#### 固定入口

`add_edge(START, "agent")` 和 `set_entry_point("agent")` 都表示所有输入先进入 `agent`。前者把入口表示为一条普通边；后者是专门设置固定入口的写法。

## 构建工具调用 Agent

### ToolNode：执行工具调用

工具调用 Agent 通常让模型选择工具，再由图执行工具并把结果交回模型。`ToolNode` 是处理工具调用的节点：它读取最后一条 AI 消息中的 `tool_calls`，执行对应工具并返回工具消息。

下面只演示工具节点。手工构造一条工具调用消息，不需要模型服务或凭据；天气结果是固定文本。

```python
from langchain_core.messages import AIMessage
from langchain_core.tools import tool
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.prebuilt import ToolNode


@tool
def weather(city: str) -> str:
    """查询指定城市的模拟天气。"""
    return f"{city}：晴天"


builder = StateGraph(MessagesState)
builder.add_node("tools", ToolNode([weather]))
builder.add_edge(START, "tools")
builder.add_edge("tools", END)
app = builder.compile()

# 模拟模型请求 weather(city="上海")，id 用于关联工具结果。
request = AIMessage(content="", tool_calls=[{
    "name": "weather", "args": {"city": "上海"}, "id": "call-1", "type": "tool_call"
}])
result = app.invoke({"messages": [request]})
print(result["messages"][-1].content)  # 上海：晴天
```

1. **`@tool`**：将函数声明为工具；函数名、参数类型和文档字符串描述工具的用途与输入。
2. **`ToolNode([weather])`**
   - **创建实例参数**：工具列表；节点按调用请求中的名称找到 `weather` 并传入 `city`。
3. **`app.invoke({"messages": [request]})`**
   - **实例调用方法**：输入包含工具调用请求的 AI 消息；返回更新后的消息状态，其中最后一条为工具结果。

### 路由与执行流程

实际 Agent 使用支持工具调用的聊天模型，通过 `model.bind_tools([weather])` 把工具定义交给模型。绑定不会执行工具；模型调用返回的 AI 消息可能包含 `tool_calls`。图把消息写入状态后，可使用前面的 `should_continue` 条件路由：有工具请求就进入 `tools`，没有请求就到 `END`。工具节点完成后，用普通边将流程送回模型节点，让模型读取工具结果并继续回答；这个过程可以重复。

## 运行能力

### 流式输出

`invoke()` 等图运行结束后返回最终状态；`stream()` 则在运行过程中逐步产出结果，适合需要实时展示进度的应用。选择 `stream_mode` 决定每次迭代得到什么：

| 模式 | 每次产出 | 适合用途 |
| --- | --- | --- |
| `updates` | 本轮运行过的节点及其状态更新 | 展示哪个节点刚完成了什么工作 |
| `values` | 当前完整状态 | 调试或查看每一步的整体状态 |
| `messages` | 模型消息块及对应元数据 | 逐步显示模型生成的文字；模型和集成需要支持流式输出 |

下面复用“StateGraph”最小示例编译出的计数图 `app`；先运行该示例，再执行这段代码。

```python
for update in app.stream({"count": 1, "note": "保留这段状态"}, stream_mode="updates"):
    print(update)  # {'increment': {'count': 2}}
```

- **`app.stream(input, stream_mode="updates")`**
  - **实例调用方法**：`input` 是图的初始状态；`stream_mode` 选择返回内容。方法返回可迭代对象，本例产出 `increment` 节点的更新，而不是整份状态。

### 图结构可视化

编译后的图可以导出为 Mermaid 文本或 PNG，用来查看节点和边的结构；生成图结构不会执行节点。下面沿用“StateGraph”最小示例的计数图 `app`。

```python
# 生成 Mermaid 文本，便于在支持 Mermaid 的查看器中预览。
mermaid_text = app.get_graph().draw_mermaid()
print(mermaid_text)
```

`app.get_graph()` 返回图结构，`draw_mermaid()` 返回 Mermaid 字符串；也可以使用 `draw_mermaid_png()` 获取 PNG 字节。PNG 渲染方式可能依赖网络或本地渲染环境。

### 状态持久化与对话记忆

#### 检查点与 `thread_id`

检查点（checkpoint）是图在执行过程中保存的状态快照；启用 checkpointer 后，LangGraph 会在每轮执行（superstep）后保存状态，供后续恢复或查看历史。

`thread_id` 是应用提供的状态记录 ID。LangGraph 把同一 ID 下持续积累的状态历史称为一个 `thread`，这里指逻辑记录，不是操作系统线程。同一 ID 会继续读取和更新同一份状态；换一个 ID 则使用另一份独立状态。对话图使用 `MessagesState` 等消息合并规则时，同一 ID 下的新消息可以并入旧消息历史。

#### 示例：同一 ID 延续状态

下面复用“StateGraph”最小示例中的计数图构建器 `builder`：它的 `increment` 节点每次将 `count` 加一。先运行该示例，再重新编译并调用：

```python
from langgraph.checkpoint.memory import InMemorySaver

app = builder.compile(checkpointer=InMemorySaver())
config_a = {"configurable": {"thread_id": "user-a"}}
config_b = {"configurable": {"thread_id": "user-b"}}

app.invoke({"count": 1, "note": "小林"}, config=config_a)
# 第二次只更新 note；同一 ID 会读取已保存的 count，再加一。
result_a = app.invoke({"note": "继续"}, config=config_a)
result_b = app.invoke({"count": 1, "note": "另一人"}, config=config_b)
print(result_a)  # {'count': 3, 'note': '继续'}
print(result_b)  # {'count': 2, 'note': '另一人'}
```

1. **`InMemorySaver()`**
   - **创建实例参数**：本例无需参数；创建进程内的检查点保存器。
2. **`builder.compile(checkpointer=...)`**
   - **实例调用方法**：`checkpointer` 指定保存器；返回会保存运行状态的可执行图。
3. **`app.invoke(input, config=config)`**
   - **实例调用方法**：`input` 是本次状态输入或更新；`config["configurable"]["thread_id"]` 指定状态记录，返回运行后的状态。本例中 `user-a` 保留先前计数，`user-b` 使用独立状态。

同样的机制可用于对话记忆：使用 `MessagesState` 存放消息后，同一 ID 的新消息会通过消息 reducer 合并到历史中。

`InMemorySaver` 只把状态留在当前进程，适合练习；要在重启后继续运行，需换成数据库等持久化后端。检查点保存单个 `thread_id` 的短期状态；跨 ID 共享的长期资料（例如用户偏好）应放进 LangGraph Store 或应用数据库。历史检查点可以用于查看、重跑或分支执行，但不会撤回邮件或数据库写入；应用仍需保护外部操作的重试和幂等性。`thread_id` 也不是权限凭证，应用要自行校验访问权限。

### 人机交互与中断

#### 两种暂停方式

人机交互（HITL）用于发送邮件、发布内容等需要人先检查的步骤：图暂停，调用方展示待审内容，取得决定后再恢复。两种暂停方式都需要 checkpointer，区别在于暂停点何时确定、恢复时是否要提交决定：

| 方式 | 何时暂停 | 如何恢复 | 适用情况 |
| --- | --- | --- | --- |
| 固定断点 | 编译图时用 `interrupt_before` 或 `interrupt_after` 指定节点 | 用相同配置调用 `app.invoke(None, config=config)` | 每次运行都要在同一节点前后等待检查 |
| 动态中断 | 节点运行时调用 `interrupt(value)` | 用相同配置调用 `app.invoke(Command(resume=decision), config=config)` | 暂停位置或待审内容要由当前状态决定 |

例如 `builder.compile(checkpointer=checkpointer, interrupt_before=["publish"])` 在 `publish` 节点之前暂停；`interrupt_after=["publish"]` 则在它执行之后暂停。固定断点不向节点传入人工决定；动态中断会把 `value` 交给调用方，恢复后节点从 `interrupt()` 位置收到 `decision`。下面的审批示例展示动态中断的完整过程。

#### 完整审批示例

```python
from typing import TypedDict
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class ApprovalState(TypedDict):
    action: str
    status: str


def request_approval(state: ApprovalState):
    # interrupt 的内容会返回给调用方；恢复后返回人工提交的决定。
    decision = interrupt({"action": state["action"], "question": "是否批准？"})
    if decision == "approve":
        return {"status": "approved"}
    return {"status": "rejected"}


builder = StateGraph(ApprovalState)
builder.add_node("request_approval", request_approval)
builder.add_edge(START, "request_approval")
builder.add_edge("request_approval", END)
checkpointer = InMemorySaver()
app = builder.compile(checkpointer=checkpointer)
config = {"configurable": {"thread_id": "approval-1"}}

# 第一次调用会暂停，并返回交给人工查看的内容。
paused = app.invoke(
    {"action": "发送邮件", "status": "pending"},
    config=config,
)
print(paused["__interrupt__"][0].value)

# 人工批准后，以相同 thread_id 恢复这次运行。
result = app.invoke(Command(resume="approve"), config=config)
print(result["status"])  # approved
```

上例按以下调用顺序使用 API：

1. **`interrupt(value)`**
   - **调用方式**：在图节点执行期间调用。`value` 是交给调用方展示的待审内容；首次到达这里时图会暂停，恢复后该调用位置会得到人工提交的值。
2. **`Command(resume=value)`**
   - **创建实例参数**：`resume` 是人工决定或编辑后的值，本例传入 `"approve"`；传入其他值时，示例节点会把结果记录为拒绝。
3. **`app.invoke(input, config=config)`**
   - **实例调用方法**：恢复时把 `Command(resume=value)` 作为 `input`，并传入原来的 `config`；返回恢复后的最终状态。

动态中断必须配合 checkpointer；恢复时继续使用原来的 `thread_id`，这样 LangGraph 才能找到暂停时的状态记录。节点在 `interrupt()` 之前的代码可能再次执行，所以不要在中断前执行无法安全重试的外部副作用。`interrupt` 提交的内容应保持简单、可序列化。

## 工作流设计模式

### 多 Agent 协作

多 Agent 协作是把一个任务分给职责不同的 Agent，再用图控制它们怎样交换结果、调用工具和结束。例如用户要求“查询数据并制作图表”：研究 Agent 负责获取数据，制图 Agent 负责根据数据生成图表。Agent 不必是不同模型；即使使用同一模型，也可以通过不同提示词和工具形成不同分工。

#### 创建不同职责的 Agent

实际使用时，先为每个 Agent 配置模型、职责提示词和可使用的工具。下面的 `create_agent()` 返回“提示词 → 绑定工具的聊天模型”组成的可调用对象；它负责生成回复或工具调用请求，工具本身仍由图中的 `ToolNode` 执行。示例使用模拟工具，运行前需安装 `langchain-openai`、配置 `OPENAI_API_KEY`，并确认模型支持工具调用。

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.tools import tool
from langchain_openai import ChatOpenAI


@tool
def get_data(topic: str) -> str:
    """查询指定主题的模拟年度数据。"""
    return f"{topic}：2023 年 10，2024 年 20"


@tool
def prepare_chart(data: str) -> str:
    """根据数据准备模拟图表结果。"""
    return f"已准备图表，数据：{data}"


def create_agent(llm, tools, system_message: str):
    prompt = ChatPromptTemplate.from_messages([
        ("system", "你正在与其他助手合作。{system_message} "
                   "任务全部完成时，在最终回答中使用 FINAL ANSWER。"),
        MessagesPlaceholder(variable_name="messages"),
    ])
    # 固定职责描述，把各 Agent 的消息历史交给模型。
    return prompt.partial(system_message=system_message) | llm.bind_tools(tools)


llm = ChatOpenAI(model="gpt-4o", temperature=0)
research_agent = create_agent(llm, [get_data], "负责获取准确数据，交给制图助手。")
chart_agent = create_agent(llm, [prepare_chart], "根据已有数据准备图表结果。")
```

1. **`ChatPromptTemplate.from_messages(...)`**：创建聊天提示模板；`system` 消息说明协作规则和角色职责，`MessagesPlaceholder(variable_name="messages")` 在调用时接收共享消息历史。`prompt.partial(system_message=...)` 提前填入各自职责。
2. **`llm.bind_tools(tools)`**：把工具定义绑定到模型，返回可调用的模型对象。模型可以产生工具调用请求；绑定工具不会运行 Python 函数。
3. **`prompt | llm.bind_tools(tools)`**：将提示模板和模型组合为可调用对象。比如 `research_agent.invoke({"messages": [...]})` 接收消息列表并返回 AI 消息；消息可能包含最终文本或 `tool_calls`。两个 Agent 可以共享 `llm`，但职责和绑定工具不同。

例如在图的研究节点中调用 `research_agent.invoke(state)`，将得到的 AI 消息作为 `{"messages": [response], "sender": "researcher"}` 返回；制图节点同理调用 `chart_agent`。图中的 `ToolNode` 必须注册可能被请求的工具，例如 `ToolNode([get_data, prepare_chart])`，才能执行模型提出的工具调用。模型服务需要有效凭据，调用结果和是否使用工具由模型决定。

#### 协作状态与路由机制

一次协作需要明确三件事：

- **共享什么**：把用户问题、Agent 回复和工具结果放进共享状态 `messages`，让后续节点能看到已有进展。用 `sender` 记录刚才发起工具调用的 Agent，方便工具执行后返回原处。
- **如何交接**：Agent 产生工具调用时先进入工具节点；工具完成后按 `sender` 返回发起者。没有工具请求且任务未完成时，交给另一个 Agent。
- **何时结束**：路由函数检查约定的完成信号，到达结束条件才转到 `END`；应用还应设置运行步数上限，避免循环一直进行。

#### 定义状态并构建协作图

下面接着“创建不同职责的 Agent”中的代码运行，复用已创建的 `research_agent`、`chart_agent`、`get_data` 和 `prepare_chart`。状态模式规定节点共享什么；节点调用 Agent 或工具；条件边决定接下来由谁执行。图中展示所有可能的路径，每次运行只会走其中符合条件的路径：

![多 Agent 协作图：Agent 交接、工具调用和结束路径](img/AI/multi-agent-collaboration.svg)

```python
from langchain_core.messages import HumanMessage
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.prebuilt import ToolNode


class TeamState(MessagesState):
    # messages 继承自 MessagesState，sender 记录最近调用的 Agent。
    sender: str


def researcher(state: TeamState):
    response = research_agent.invoke(state)
    return {"messages": [response], "sender": "researcher"}


def chart_generator(state: TeamState):
    response = chart_agent.invoke(state)
    return {"messages": [response], "sender": "chart_generator"}


def route(state: TeamState):
    last = state["messages"][-1]
    if last.tool_calls:
        return "call_tool"  # 先执行模型请求的工具
    if isinstance(last.content, str) and "FINAL ANSWER" in last.content:
        return "finish"     # Agent 明确给出完成标记
    return "continue"       # 交给另一个 Agent


builder = StateGraph(TeamState)
builder.add_node("researcher", researcher)
builder.add_node("chart_generator", chart_generator)
builder.add_node("call_tool", ToolNode([get_data, prepare_chart]))
builder.add_edge(START, "researcher")
builder.add_conditional_edges("researcher", route, {
    "call_tool": "call_tool", "continue": "chart_generator", "finish": END,
})
builder.add_conditional_edges("chart_generator", route, {
    "call_tool": "call_tool", "continue": "researcher", "finish": END,
})
# 工具执行后，根据 sender 返回提出工具请求的 Agent。
builder.add_conditional_edges("call_tool", lambda state: state["sender"], {
    "researcher": "researcher", "chart_generator": "chart_generator",
})
app = builder.compile()
result = app.invoke(
    {"messages": [HumanMessage(content="查询市场规模并准备图表结果。")], "sender": ""},
    config={"recursion_limit": 20},
)
print(result["messages"][-1].content)
```

本例调用真实模型，但两个工具返回的是模拟文本，不会查询真实数据或生成图表。下面以研究 Agent 先调用查询工具、再把结果交给制图 Agent 为例，按一次**可能的执行顺序**说明：

1. **输入任务，进入研究节点**：`app.invoke(input, config=...)` 接收初始状态，其中 `messages` 包含用户问题，`sender` 初始为空。图从 `START` 进入 `researcher`，调用 `research_agent.invoke(state)`。
2. **研究 Agent 请求工具**：假设模型返回的 AI 消息包含 `get_data` 的工具调用，`researcher` 返回该消息并设置 `sender="researcher"`。`MessagesState` 将新消息合并到 `messages`；`sender` 则记录当前 Agent。
3. **路由到工具节点**：`route(state)` 检查最后一条 AI 消息，发现 `tool_calls` 后返回 `"call_tool"`。`researcher` 的条件边通过 `path_map` 将此标签映射到 `call_tool` 节点。
4. **执行工具并返回发起者**：`ToolNode([get_data, prepare_chart])` 按请求中的工具名和参数执行对应函数，把结果以 `ToolMessage` 加入 `messages`。它没有更新 `sender`，因此 `sender` 仍为 `"researcher"`。接着 `lambda state: state["sender"]` 返回这个值，条件边按映射将流程送回 `researcher`。
5. **研究节点读取结果并交接**：`researcher` 再次调用模型，此时共享消息中已有工具结果。假设模型返回普通回复，既没有新的工具请求，也没有 `FINAL ANSWER`，`route` 返回 `"continue"`；`researcher` 的映射把它送到 `chart_generator`。
6. **制图节点处理并结束**：`chart_generator` 读取共享消息并调用制图 Agent。如果它请求 `prepare_chart`，流程同样先进入 `call_tool`，再根据 `sender="chart_generator"` 返回制图节点。当 Agent 回复包含 `FINAL ANSWER` 时，`route` 返回 `"finish"`，条件边将流程送到 `END`。`invoke()` 随后返回最终状态，示例读取最后一条消息。

### Plan-and-Execute 规划与执行

#### 工作原理与适用场景

Plan-and-Execute（先规划再执行）适合需要多个相互依赖步骤的任务：先把目标拆成计划，每次执行一个步骤，再根据已有结果决定是否调整剩余计划。比如根据已给出的两年销售额计算增长率并写结论，可以先计算，再根据计算结果整理回答。

![Plan-and-Execute 规划、执行和重新规划流程](img/AI/plan-and-execute.svg)

它是一种应用设计模式，LangGraph 负责按照图执行节点；计划是否合理、步骤是否执行正确以及何时结束，仍取决于节点代码和模型输出。简单的单步任务通常不需要这套循环。

#### 状态与三个执行组件

各节点通过同一份状态交换信息：

| 状态字段 | 作用 | 例子 |
| --- | --- | --- |
| `input` | 用户的原始目标 | 根据两年销售额计算增长率并写结论 |
| `plan` | 当前仍需执行的有序步骤 | `["计算增长率", "根据结果写结论"]` |
| `past_steps` | 已完成的步骤及结果 | `[("计算增长率", "增长了 25% ")]` |
| `response` | 最终回答；有值时结束 | `"销售额增长了 25%。"` |

- **规划器 `planner`**：读取 `input`，生成步骤列表并写入 `plan`。
- **执行节点 `agent`**：取 `plan` 的第一步执行，将“步骤、结果”加入 `past_steps`。实际项目可以把这里换成能够调用搜索等工具的 Agent。
- **重新规划器 `replan`**：读取目标、当前计划和已完成步骤；若仍需工作，返回更新后的 `plan`，否则返回最终 `response`。条件边根据是否已有 `response` 决定继续还是结束。

下例使用 `Plan` 和 `ReplanResult` 两种结构化输出，分别约束初始计划与重新规划结果；后者用 `response` 和 `plan` 表达“结束”或“继续”。这与用 `Response`、`Plan` 两种类型表示决策的写法作用相同，具体结果仍需要应用校验。

#### 构建并运行规划图

下面用同一个聊天模型分别充当规划器、步骤执行器和重新规划器，突出图的运行机制；它不访问搜索服务。需要安装 `langgraph`、`langchain-openai` 和 `pydantic`，配置 `OPENAI_API_KEY`，并使用支持所选结构化输出方式的模型。模型调用可能产生费用，输出也可能不同。

```python
import operator
from typing import Annotated, TypedDict

from langchain_openai import ChatOpenAI
from langgraph.graph import END, START, StateGraph
from pydantic import BaseModel, Field


class PlanExecute(TypedDict, total=False):
    input: str
    plan: list[str]
    # 每次节点只返回新完成的一项，reducer 将其追加到历史。
    past_steps: Annotated[list[tuple[str, str]], operator.add]
    response: str


class Plan(BaseModel):
    steps: list[str] = Field(description="按顺序排列、尚待执行的步骤")


class ReplanResult(BaseModel):
    plan: list[str] = Field(description="只包含尚需执行的步骤；完成时为空列表")
    response: str = Field(description="最终答案；尚未完成时为空字符串")


model = ChatOpenAI(model="gpt-4o", temperature=0)
planner = model.with_structured_output(Plan)
replanner = model.with_structured_output(ReplanResult)


def plan_step(state: PlanExecute):
    result = planner.invoke([
        ("system", "把用户目标拆成按顺序执行的简单步骤，只返回计划。"),
        ("user", state["input"]),
    ])
    if not result.steps:
        raise ValueError("规划器未返回可执行步骤")
    return {"plan": result.steps}


def execute_step(state: PlanExecute):
    task = state["plan"][0]
    result = model.invoke([
        ("system", "根据用户提供的信息和已完成步骤，只执行当前步骤。不要编造数据。"),
        ("user", f"目标：{state['input']}\n已完成：{state.get('past_steps', [])}\n当前步骤：{task}"),
    ])
    return {"past_steps": [(task, result.text)]}


def replan_step(state: PlanExecute):
    result = replanner.invoke([
        ("system", "根据目标、计划和已完成步骤判断：若可回答，填写 response 并令 plan 为空；"
                   "否则 response 留空，plan 只保留仍需执行的步骤。"),
        ("user", f"目标：{state['input']}\n当前计划：{state['plan']}\n已完成：{state['past_steps']}"),
    ])
    if result.response:
        return {"response": result.response}
    if not result.plan:
        raise ValueError("重新规划结果既没有答案也没有待执行步骤")
    return {"plan": result.plan}


def should_end(state: PlanExecute):
    return "finish" if state.get("response") else "continue"


builder = StateGraph(PlanExecute)
builder.add_node("planner", plan_step)
builder.add_node("agent", execute_step)
builder.add_node("replan", replan_step)
builder.add_edge(START, "planner")
builder.add_edge("planner", "agent")
builder.add_edge("agent", "replan")
builder.add_conditional_edges("replan", should_end, {"continue": "agent", "finish": END})
app = builder.compile()

result = app.invoke(
    {"input": "2023 年销售额为 80 万元，2024 年为 100 万元。计算增长率并用中文写结论。"},
    config={"recursion_limit": 20},
)
print(result["response"])
```

按构建顺序使用的关键 API：

1. **`model.with_structured_output(Plan)` / `model.with_structured_output(ReplanResult)`**
   - **实例调用方法**：传入 Pydantic 模式，返回可调用对象。调用其 `invoke(messages)` 时，模型按指定结构生成结果；本例分别读取 `steps`、`plan` 和 `response`。具体能力取决于模型服务，生成或校验也可能失败。
2. **`StateGraph(PlanExecute)`**
   - **创建实例参数**：`PlanExecute` 是图的状态模式。`past_steps` 的 `operator.add` 会合并旧列表和新列表，所以执行节点只返回本轮新增的 `[(task, result)]`；若同时把旧列表再返回，历史会重复。
3. **`builder.add_node(...)`、`add_edge(...)` 和 `add_conditional_edges(...)`**
   - **实例调用方法**：分别注册节点、连接固定路径和配置条件分支。`replan` 之后的 `should_end` 返回 `"continue"` 或 `"finish"`，映射到 `agent` 或 `END`。
4. **`app.invoke(input, config=...)`**
   - **实例调用方法**：`input` 是包含用户目标的初始状态；`recursion_limit` 限制执行轮数，防止一直循环。返回最终状态，本例读取 `result["response"]`；达到上限会报错，不代表任务成功。

#### 按执行顺序理解流程

1. **生成计划**：输入目标后，`planner` 生成有序步骤并写入 `plan`。
2. **执行一步**：`agent` 取 `plan[0]`，结合目标和已有结果完成该步骤，将结果追加到 `past_steps`。
3. **重新规划**：`replan` 读取目标、当前计划和已完成步骤。如果还需工作，就更新 `plan`；如果可以回答，就写入 `response`。
4. **继续或结束**：`should_end` 检查 `response`。没有最终答案时返回 `agent` 执行新的第一步；有答案时进入 `END`，调用方从最终状态读取 `response`。

重新规划器可能产生重复步骤、错误计算或过早结束；示例的空计划检查只能避免部分错误。实际应用应根据任务验证计划、执行结果和最终答案，并为外部工具处理失败与重试。

### Agent 与 Loop

Loop（循环）描述图如何重复执行节点，直到满足结束条件；route（路由）根据当前状态选择下一条边。路由负责选择方向，边把流程连回已有节点后，执行才会形成循环。

#### Agent Loop：模型与工具循环

工具调用 Agent 的典型循环是：模型检查消息并决定是否请求工具；有请求时，路由进入工具节点；工具结果写回状态后，流程回到模型。模型没有继续请求工具时，图结束并返回回答。

```text
模型判断 ──有工具请求──> 工具执行 ──> 模型再次判断
    └────────无工具请求────────> END
```

LangChain 的 `create_agent` 提供这个循环的现成封装，调用方传入模型和工具即可使用。它基于 LangGraph 的图执行能力；具体 API 和调用示例见前面的 [`create_agent` 章节](#create_agent新版)。如果需要自定义状态、路由、检查点或人工审批，可以用 LangGraph 显式构建模型节点、工具节点和条件边，相关示例见前面的[工具调用 Agent 路由说明](#路由与执行流程)。

#### 规划循环与 Agent Loop 的关系

Plan-and-Execute 是外层规划循环：规划器生成步骤，执行器完成一步，重新规划器根据结果决定继续还是结束。执行器内部可以直接调用 `create_agent`，也可以是一个 LangGraph 子图；此时它处理当前步骤时可能再运行一层模型与工具循环。

```text
外层：planner → 执行当前步骤 → replan ──还有步骤──> 执行下一步
                                      └──已完成──> END
                       │
                       └─执行器可使用 create_agent 或 LangGraph Agent Loop
```

因此，Agent Loop 和 Plan-and-Execute 都是循环，但判断目标不同：前者围绕当前步骤选择工具或回答，后者围绕整个任务安排并检查多个步骤。它们可以单独使用，也可以嵌套组合。

整章可以按一条主线回顾：先用 State 定义流程要保存的数据，再用节点实现工作、用边安排顺序和分支；`StateGraph` 把它们组装起来，`compile()` 生成可执行图，`invoke()` 或 `stream()` 执行它。需要跨调用保留状态时再添加 checkpointer 和 `thread_id`；需要人工把关时再添加中断点。

## 版本与参考资料

本章 API 按 LangGraph `1.2.11` 核对。示例使用 `MemorySaver`；在该版本中它是 `InMemorySaver` 的兼容别名。LangGraph 接口会随版本演进，升级依赖后应核对对应版本的官方文档。

参考资料：

- **Graph API**：[LangGraph 概览](https://docs.langchain.com/oss/python/langgraph/overview)、[快速开始](https://docs.langchain.com/oss/python/langgraph/quickstart)、[Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)、[定义和更新状态](https://docs.langchain.com/oss/python/langgraph/graph-api-state)、[构建分支与循环](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow)、[配置节点](https://docs.langchain.com/oss/python/langgraph/graph-api-nodes)。
- **运行能力**：[流式输出](https://docs.langchain.com/oss/python/langgraph/streaming)、[图可视化](https://docs.langchain.com/oss/python/langgraph/graph-api-visualize)、[持久化](https://docs.langchain.com/oss/python/langgraph/persistence)、[中断与恢复](https://docs.langchain.com/oss/python/langgraph/interrupts)、[时间旅行](https://docs.langchain.com/oss/python/langgraph/use-time-travel)、[错误恢复](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)。
- **模式与追踪**：[LangSmith 可观察性](https://docs.langchain.com/oss/python/langgraph/observability)、[LangChain 多 Agent 模式](https://docs.langchain.com/oss/python/langchain/multi-agent)。

# 微调

# LangChain 实战

## 概念

### 模型、工具与应用各自负责什么

- **模型**：根据用户问题和工具定义，决定是否请求调用工具，并生成工具名和参数。
- **工具**：按照输入执行具体操作并返回结果。
- **应用或 Agent**：检查请求、执行对应工具，将结果交回模型；Agent 还可以负责重复调度。

模型生成工具调用请求本身不会执行 Python 函数。应用也可以直接调用工具，无须先调用模型。

## 多模态输入与工具调用

### 实战目标

普通文本消息只包含文字；多模态消息可以由多个内容块组成，例如文字和图片。本节聚焦图像输入：先让模型分析图片，再将图片信息用于工具调用，不涉及音频和视频。

### 准备模型

本项目已包含 `langchain-openai`。在项目根目录的 `.env` 中配置 OpenAI API 密钥和本节使用的模型：

```dotenv
OPENAI_API_KEY=你的 OpenAI API 密钥
OPENAI_MULTIMODAL_MODEL=gpt-6.1-terra
```

下面的代码片段按顺序执行，共用同一个模型对象和图片 URL：

```python
import base64
在 Few-shot 示例选择中，`SemanticSimilarityExampleSelector.from_examples(..., vectorstore_cls=Chroma)` 会用 Chroma 保存候选示例并按相似度选择示例，因此不需要在这个流程里手动调用 `add_texts()`。

Chroma 作为向量存储的通用作用和完整写入、查询示例，见 [RAG：向量检索中的 Chroma](#chroma)。这里关注的是它如何配合 Few-shot 选择器；向量检索返回的是已有示例，不会生成答案或训练模型。

### 传入多张图片

在同一个 `content` 列表中加入多个图片块，模型就可以结合文字要求比较图片：

```python
image_url_2 = "https://upload.wikimedia.org/wikipedia/commons/thumb/9/92/Morning_in_China_Snow_Town.jpg/1280px-Morning_in_China_Snow_Town.jpg"

message = HumanMessage(
    content=[
        {"type": "text", "text": "比较两张图片中的天气有什么不同。"},
        {"type": "image_url", "image_url": {"url": image_url}},
        {"type": "image_url", "image_url": {"url": image_url_2}},
    ],
)
response = model.invoke([message])
print(response.text)
```

模型的描述会因图片内容和模型版本而不同。图片会计入输入用量；增加图片可能提高请求费用。

### 根据图片调用工具

工具调用（tool calling）是模型根据输入提出结构化的函数调用请求。`bind_tools()` 会把工具名称和参数模式提供给模型；普通的模型调用只返回请求，不会自动执行 Python 函数。

```python
from typing import Literal

from langchain_core.tools import tool


@tool
def weather_tool(weather: Literal["晴朗的", "多云的", "多雨的", "下雪的"]) -> str:
    """返回图片中判断出的天气类别。"""
    return weather


model_with_tools = model.bind_tools(
    [weather_tool],
    tool_choice="weather_tool",
)
message = HumanMessage(
    content=[
        {"type": "text", "text": "判断图片中的天气，并用 weather_tool 返回天气类别。"},
        {"type": "image_url", "image_url": {"url": image_url}},
    ],
)
response = model_with_tools.invoke([message])
print(response.tool_calls)
```

`response.tool_calls` 中包含工具名称、参数和调用 ID。真正的 Agent 还需要执行对应工具，并把工具结果交回模型；本例只展示模型如何根据图片提出调用请求。

### 运行与注意事项

- 本节示例使用 OpenAI 官方接口和 `gpt-6.1-terra`；截至 **2026-11-15**，该模型支持图像输入，且工具调用需使用 Responses API，因此模型配置显式设置了 `use_responses_api=True`。模型能力和名称可能变化，运行前应核对官方模型说明。
- `ChatOpenAI` 面向 OpenAI 官方 API。使用 DeepSeek 等其他服务商时，应按其当前文档选择相应的 LangChain 集成；不要只替换模型名称就假定图像和工具调用格式兼容。
- 当前 OpenAI 图像输入支持完整图片 URL 或 Base64 Data URL；可用文件格式、请求限制和费用以服务商文档为准。使用真实图片时，确认其可发送给所选服务商，并妥善处理 API 密钥，不要提交到版本库。
- 模型可能误读图片中的小字、物体数量或细节；重要判断应由其他可靠方式复核。API 调用需要网络，可能产生费用。

**配套练习：**[docs/learn/day6-LangChain Tools  & Agent.md](docs/learn/day6-LangChain%20Tools%20%20%26%20Agent.md)、[Base64 图片示例](../../lm-ai-future/study/day6-agent-tool/01-multimode/multimode_image_base64.py)、[图片 URL 示例](../../lm-ai-future/study/day6-agent-tool/01-multimode/multimode_image_url.py)、[多图示例](../../lm-ai-future/study/day6-agent-tool/01-multimode/multimode_image_list.py)、[工具调用示例](../../lm-ai-future/study/day6-agent-tool/01-multimode/tools_call.py)。这些原练习使用了不同的模型配置；运行时应以服务商当前支持情况为准。

**参考资料（核验日期：2026-11-15）：**[LangChain `ChatOpenAI` 图像输入与工具调用](https://reference.langchain.com/python/langchain-openai/chat_models/base/ChatOpenAI)、[`bind_tools()` API](https://reference.langchain.com/python/langchain-openai/chat_models/base/BaseChatOpenAI/bind_tools)、[OpenAI 图像与视觉指南](https://developers.openai.com/api/docs/guides/images-vision)、[GPT-6.1 Terra 模型说明](https://developers.openai.com/api/docs/models/gpt-6.1-terra)。

## 多轮对话：对话历史与会话隔离

### 实战目标

聊天模型不会因为上一次回答过问题，就自动在下一次调用时知道那次对话。要让它理解“它什么时候会学到？”中的“它”，应用需要把前面讨论余弦的消息再次提供给模型。

本节结合[原学习文档](docs/learn/day5-%20LangChain%20Chat%20Model.md)和本地示例，依次学习：

1. 手动将历史消息放入提示词。
2. 使用 `RunnableWithMessageHistory` 在内存中自动管理历史。
3. 使用用户 ID 和会话 ID 区分不同对话。
4. 将历史改为保存在 Redis 中。

这里的“记忆”是应用保存并重新提供消息，不是修改模型参数。自动管理历史时，一次调用大致经过：

1. 根据会话标识找到对应的历史记录。
2. 将历史消息放入提示词的 `history` 位置。
3. 加入当前用户输入，调用模型。
4. 调用成功结束后，将本次输入和模型回复加入历史，供下次使用。

> 本节使用已有示例中的 `RunnableWithMessageHistory` 学习旧版链式用法。LangChain 官方已将其列为弃用，并推荐新应用使用 LangGraph 持久化机制；具体警告取决于安装版本。使用前还应查看文末的安全和版本注意事项。

### 手动传入历史

对应代码：[01-chat_history_chain.py](../../lm-ai-future/study/day5-langchain-chat-model/03-chat-model/01-chat_history_chain.py)。

先准备一条公共链。请先按照本节末尾的“运行与注意事项”配置模型；后面的内存、多字段和 Redis 示例分别沿用这段代码中的 `runnable`。

```python
import os

import core.config
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_openai import ChatOpenAI

prompt = ChatPromptTemplate.from_messages([
    ("system", "你擅长{ability}，请简洁回答。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}"),
])

model = ChatOpenAI(
    model=os.environ["DEEPSEEK_MODEL"],
    base_url=os.environ["DEEPSEEK_BASE_URL"],
    api_key=os.environ["DEEPSEEK_API_KEY"],
)
runnable = prompt | model
```

在公共链之后加入下面的代码，即可手动传入一段历史：

```python
response = runnable.invoke({
    "ability": "数学",
    "history": [
        ("human", "余弦是什么意思？"),
        ("ai", "余弦是一种三角函数。"),
    ],
    "input": "它什么时候会学到？",
})
print(response.content)
```

- `ChatPromptTemplate` 负责组织消息；`MessagesPlaceholder("history")` 为历史消息预留位置。
- `prompt | model` 表示先生成提示消息，再调用模型。
- `ability` 填充系统提示词，`history` 是已有消息，`input` 是本次问题。
- 这里的历史由调用方提供，普通 `runnable` 不会自动保存本次对话。
- 原代码中的 `"系统：..."` 是普通字符串，默认会作为用户消息；文字写了“系统”并不会自动改变消息角色。需要系统指令时，应明确使用 `("system", "...")`。

### 内存保存历史

对应代码：[02-chat_history_memory.py](../../lm-ai-future/study/day5-langchain-chat-model/03-chat-model/02-chat_history_memory.py)。`ChatMessageHistory` 和 `RunnableWithMessageHistory` 的职责及参数见前面的[对话历史 API](#对话历史-api)。下面的片段可以单独接在公共链之后运行：

```python
from langchain_community.chat_message_histories import ChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

store = {}

def get_session_history(session_id):
    if session_id not in store:
        store[session_id] = ChatMessageHistory()
    return store[session_id]

with_history = RunnableWithMessageHistory(
    runnable,
    get_session_history,
    input_messages_key="input",
    history_messages_key="history",
)

config = {"configurable": {"session_id": "abc123"}}
first = with_history.invoke(
    {"ability": "数学", "input": "余弦是什么意思？"},
    config=config,
)
second = with_history.invoke(
    {"ability": "数学", "input": "它什么时候会学到？"},
    config=config,
)
other = with_history.invoke(
    {"ability": "数学", "input": "我刚才问了什么？"},
    config={"configurable": {"session_id": "def234"}},
)

print(first.content)
print(second.content)
print(other.content)
for message in store["abc123"].messages:
    print(message.type, message.content)
```

运行过程可以这样理解：

1. 第一次使用 `abc123` 时，`get_session_history()` 在 `store` 中创建对应的历史对象。
2. 第二次继续使用 `abc123`，会带上第一次保存的用户消息和模型回复。
3. 第三次使用新的 `def234`，会创建另一份历史，不会读取 `abc123` 的内容。
4. 最后的循环打印 `abc123` 中保存的消息，方便检查历史是否被更新。

模型的具体回复并不固定；内存字典只属于当前进程，程序退出后不能依靠它恢复历史。

### 多字段区分会话

对应代码：[02-chat_history_config.py](../../lm-ai-future/study/day5-langchain-chat-model/03-chat-model/02-chat_history_config.py)。一个用户可能同时有多段对话，这时可以用 `(user_id, conversation_id)` 共同作为键。

下面的片段可以单独接在公共链之后运行：

```python
from langchain_community.chat_message_histories import ChatMessageHistory
from langchain_core.runnables import ConfigurableFieldSpec
from langchain_core.runnables.history import RunnableWithMessageHistory

user_store = {}

def get_user_history(user_id, conversation_id):
    key = (user_id, conversation_id)
    if key not in user_store:
        user_store[key] = ChatMessageHistory()
    return user_store[key]

with_history = RunnableWithMessageHistory(
    runnable,
    get_user_history,
    input_messages_key="input",
    history_messages_key="history",
    history_factory_config=[
        ConfigurableFieldSpec(id="user_id", annotation=str, is_shared=True),
        ConfigurableFieldSpec(id="conversation_id", annotation=str, is_shared=True),
    ],
)

first_chat = {"configurable": {"user_id": "123", "conversation_id": "1"}}
second_chat = {"configurable": {"user_id": "123", "conversation_id": "2"}}

with_history.invoke({"ability": "数学", "input": "余弦是什么意思？"}, config=first_chat)
reply = with_history.invoke({"ability": "数学", "input": "我刚才问了什么？"}, config=first_chat)
other = with_history.invoke({"ability": "数学", "input": "我刚才问了什么？"}, config=second_chat)

print(reply.content)
print(other.content)
print(list(user_store.keys()))
```

1. `history_factory_config` 声明获取历史时需要的字段，字段 `id` 与 `get_user_history()` 的参数名对应。
2. `("123", "1")` 对应第一段对话，重复使用这一组合会读取同一份历史。
3. `("123", "2")` 是同一用户的另一段对话，使用不同的历史。
4. 原示例的第三次调用改变的是 `conversation_id`，不是 `user_id`。

### Redis 保存历史

对应代码：[chat_history_redis.py](../../lm-ai-future/study/day5-langchain-chat-model/03-chat-model/chat_history_redis.py)。Redis 存在应用进程之外；当应用重启后，只要 Redis 中的记录仍然存在，就可以重新读取。

先确保 Redis 服务可用并安装 Python 的 `redis` 包，再将下面的片段单独接在公共链之后运行：

```python
from langchain_community.chat_message_histories import RedisChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

def get_message_history(session_id):
    return RedisChatMessageHistory(
        session_id=session_id,
        url="redis://localhost:6379/0",
    )

with_history = RunnableWithMessageHistory(
    runnable,
    get_message_history,
    input_messages_key="input",
    history_messages_key="history",
)

config = {"configurable": {"session_id": "abc123"}}
response = with_history.invoke(
    {"ability": "数学", "input": "余弦是什么意思？"},
    config=config,
)
print(response.content)

for message in get_message_history("abc123").messages:
    print(message.type, message.content)
```

- `redis://localhost:6379/0` 连接本机 Redis，`/0` 是数据库编号。
- 同一个 `session_id` 会读取已有记录；如果该 ID 曾经使用过，结果可能包含更早的消息。
- 原 Redis 示例中的 `store = {}` 没有参与历史存储，实际使用的是 Redis。
- 当前 community 实现默认把 `abc123` 保存到 `message_store:abc123`。如果 Redis 运行在下面示例创建的 Docker 容器中，可以只读查询：

```bash
docker exec langchain-redis redis-cli -n 0 LRANGE message_store:abc123 0 -1
```

直接查看 Redis 列表时，新消息在前；通过 `history.messages` 读取时，消息按时间顺序返回。

### 案例：结合文档检索与对话历史

#### 目标与流程

多轮问答中，用户可能先问“什么是任务分解？”，再问“它有什么好处？”第二个问题里的“它”依赖前文；如果只把当前问题交给检索器，检索器可能无法判断用户指什么。

本案例将两类信息用于不同目的：**对话历史**帮助理解上下文，**检索文档**为回答提供参考资料。一次调用的流程如下：

1. 根据 `session_id` 读取当前会话的历史消息。
2. 有历史时，将历史和当前问题交给模型，尝试改写为独立的检索问题；没有历史时，直接使用当前问题检索。
3. 检索器返回相关 `Document`，交给回答链作为 `context`。
4. 回答链把资料、对话历史和当前问题组织为提示消息，调用模型生成回答。
5. 调用成功后，将本轮用户输入和回答写入该会话历史，供下一轮使用。

```mermaid
flowchart TD
    A[用户输入当前问题和 session_id] --> B[读取对应会话的历史]
    B --> C{历史是否为空？}
    C -->|为空| D[使用当前问题检索]
    C -->|不为空| E[结合历史改写为独立问题]
    E --> F[使用改写后的问题检索]
    D --> G[检索器返回相关文档]
    F --> G
    G --> H[组织回答提示词]
    B -->|对话历史| H
    A -->|当前原始问题| H
    H -->|文档、历史和问题| I[模型生成回答]
    I --> K[成功后保存本轮输入和回答]
    K --> L[更新对应会话的历史]
    K --> J[返回回答]
```

#### 示例说明

本例通过对话历史解决追问中的指代问题，并使用检索文档为回答提供依据。下面先看完整代码，再按一次调用的数据流说明历史如何进入检索和回答、检索结果如何传给模型，以及本轮对话如何保存。

#### 完整示例

下面使用内存文档、模拟检索器和固定回复的模拟模型，观察信息如何流转；不调用外部网页或模型，也不能用它评估真实检索或模型效果。运行前需安装 `langchain-core`、`langchain-classic`。本例只使用可信的固定数据；运行 `RunnableWithMessageHistory` 前请先阅读本节后面的版本和安全注意事项。

```python
from langchain_classic.chains import create_history_aware_retriever, create_retrieval_chain
from langchain_classic.chains.combine_documents import create_stuff_documents_chain
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.documents import Document
from langchain_core.messages import AIMessage
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.runnables import RunnableLambda
from langchain_core.runnables.history import RunnableWithMessageHistory


def simulate_model(prompt_value):
    messages = prompt_value.to_messages()
    system_text = messages[0].content
    print("\n模型收到的消息：")
    for message in messages:
        print(f"  {message.type}: {message.content}")
    if "改写问题" in system_text:
        return AIMessage(content="任务分解有什么好处？")
    return AIMessage(content="任务分解有助于把复杂问题拆成较小步骤。")


def search_documents(query):
    print(f"检索查询：{query}")
    return [Document(page_content="任务分解：将复杂任务拆成较小、可处理的步骤。", metadata={"source": "学习资料"})]


model = RunnableLambda(simulate_model)
retriever = RunnableLambda(search_documents)
rewrite_prompt = ChatPromptTemplate.from_messages([
    ("system", "改写问题：根据历史，将用户的问题改写为独立问题，不要回答。"),
    MessagesPlaceholder("chat_history"),
    ("human", "{input}"),
])
answer_prompt = ChatPromptTemplate.from_messages([
    ("system", "根据以下资料回答：\n{context}"),
    MessagesPlaceholder("chat_history"),
    ("human", "{input}"),
])
# 创建一个带有历史记录感知的检索器
# 有历史时先改写追问，再把查询交给检索器；无历史时直接检索。
history_retriever = create_history_aware_retriever(model, retriever, rewrite_prompt)
# 文档回答链将检索文档、历史和当前问题用于生成回答。
answer_chain = create_stuff_documents_chain(model, answer_prompt)
# 检索问答链先调用历史感知检索器，再调用文档回答链。
rag_chain = create_retrieval_chain(history_retriever, answer_chain)

store = {}
def get_history(session_id):
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

conversation = RunnableWithMessageHistory(
    rag_chain, get_history,
    input_messages_key="input",
    history_messages_key="chat_history",
    output_messages_key="answer",
)
config = {"configurable": {"session_id": "demo"}}
for question in ("什么是任务分解？", "它有什么好处？"):
    result = conversation.invoke({"input": question}, config=config)
    print("回答：", result["answer"])
    print("检索文档数：", len(result["context"]))
print("保存的消息数：", len(store["demo"].messages))
```

一次调用按以下流程运行：

1. **读取会话历史**：`conversation.invoke(...)` 从 `config` 中取得 `session_id`，通过 `get_history` 找到对应的历史对象，并将历史消息注入 `chat_history`。本例首次使用的 `demo` 会话为空。
2. **处理检索问题**：空历史时，`history_retriever` 直接把当前问题交给 `retriever`；有历史时，改写提示词将历史与当前追问一起交给模型，生成独立查询后再检索。例如：
   - 历史：什么是任务分解？
   - 当前问题：它有什么好处？
   - 改写后的检索问题：任务分解有什么好处？

   历史会影响检索问题的改写，但检索器通常只收到改写后的查询，不会直接收到整段对话历史。普通 Retriever 只负责根据查询返回文档，不负责保存历史。
3. **组织回答**：Retriever 返回 `Document` 列表，检索问答链将其作为 `context` 交给 `answer_chain`。回答提示词同时接收检索文档、对话历史和用户原始问题，模型据此生成 `answer`。
4. **保存本轮消息**：调用成功后，`RunnableWithMessageHistory` 将当前问题和回答写入对应历史。下一轮使用相同 `session_id` 时即可读取。

示例中，第一轮“什么是任务分解？”直接用于检索；第二轮会调用改写模型。示例中的模拟模型固定返回上述改写问题，真实模型的改写结果可能不同。回答阶段仍使用用户的原始追问，并同时收到历史和检索资料。

`store` 和 `InMemoryChatMessageHistory` 仅将历史保存在当前进程中，程序退出后不会保留；`session_id` 只是会话查找键，不提供身份验证。示例两轮结束后保存了四条消息：两条用户消息和两条回答。使用真实模型时，带历史的轮次通常会分别调用模型进行问题改写和回答，需考虑增加的延迟与费用。

#### 与 ConversationalRetrievalChain 的区别

`ConversationalRetrievalChain` 是旧版对话检索问答链，将追问改写、文档检索和回答生成封装在一个对象中。迁移到显式组合时，通常需要三个部分：

1. `create_history_aware_retriever()`：有历史时结合历史改写当前问题，再调用 Retriever 检索；没有历史时直接检索。输出为 `Document` 列表。
2. `create_stuff_documents_chain()`：将检索到的文档整理后填入回答提示词的 `{context}`，再调用模型生成答案。它实现的是“stuff”文档组合方式；旧链若使用其他文档组合链，不一定对应这个函数。
3. `create_retrieval_chain()`：把检索链和回答链连接起来，形成完整的检索问答链。

这三个部分负责检索和回答，**本身不负责按会话保存历史**。旧链由调用方通过 `chat_history` 传入历史；本节额外使用 `RunnableWithMessageHistory` 按 `session_id` 读取和更新历史。PDF 示例则由 Streamlit 会话状态手动读写。

下面对比 PDF 问答示例中的 `conversation_chain` 与本节的显式组合：

| 对比项 | PDF 示例：`conversation_chain` | 本节：`rag_chain` 与 `conversation` |
| --- | --- | --- |
| 创建方式 | `ConversationalRetrievalChain.from_llm()` 封装问题改写、检索和文档回答流程 | `create_history_aware_retriever()` 负责改写和检索，`create_stuff_documents_chain()` 负责回答，再由 `create_retrieval_chain()` 连接 |
| 当前问题 | 输入键为 `question` | 输入键为 `input` |
| 对话历史 | 调用方从 Streamlit 会话状态读取，按旧链要求的格式通过 `chat_history` 传入 | `RunnableWithMessageHistory` 根据 `session_id` 读取历史并注入 `chat_history` |
| 检索文档 | 设置 `return_source_documents=True` 后从 `source_documents` 获取 | 从 `context` 获取 `Document` 列表 |
| 保存历史 | PDF 示例在调用后手动更新 Streamlit 会话状态 | `RunnableWithMessageHistory` 在成功调用后更新历史对象 |

因此，显式组合中 `rag_chain` 负责改写问题、检索和回答，外层 `conversation` 负责按会话读取和保存历史。不能只把旧链改名为 `rag_chain` 来替换；还要适配输入键、历史格式、输出字段和历史存储方式。

回答阶段使用哪个问题也可能不同：本节回答提示词使用用户原始的 `{input}`；PDF 示例的旧链在默认 `rephrase_question=True` 时使用改写后的问题。应按链的配置和提示词确认实际行为。

PDF 示例位于 [pdf_search.py](../../lm-ai-future/study/day10-langchian-rag/pdf-search/pdf_search.py)。本地 `langchain-classic 1.0.8` 将 `ConversationalRetrievalChain` 标记为弃用。该旧链仍可用于理解和维护已有代码；新代码可采用上述显式组合，并根据需要单独选择历史管理方案。参考：[ConversationalRetrievalChain API](https://reference.langchain.com/python/langchain-classic/chains/conversational_retrieval/base/ConversationalRetrievalChain)。

#### 使用边界

- 本例的模拟检索器总是返回固定文档，模拟模型也返回固定文本；它们只用于观察数据流。真实系统需要验证检索质量、问题改写效果和回答是否有资料依据。
- 历史为空时不执行问题改写；改写模型和回答模型在有历史的调用中可能各执行一次，真实服务的延迟和费用应分别考虑。
- 原学习代码直接使用网页加载、向量库和旧版链式导入；本例采用本地数据和 `langchain_classic`，不是对原文件的逐行复现。`RunnableWithMessageHistory` 的弃用、安全及会话隔离限制见下方“运行与注意事项”。

接口和示例按本地 `langchain-core 1.6.1`、`langchain-classic 1.0.8` 核对；本次官方 API 页面无法访问。参考：[历史感知检索链](https://reference.langchain.com/python/langchain-classic/chains/history_aware_retriever/create_history_aware_retriever)、[检索链](https://reference.langchain.com/python/langchain-classic/chains/retrieval/create_retrieval_chain)、[RunnableWithMessageHistory](https://reference.langchain.com/python/langchain-core/runnables/history/RunnableWithMessageHistory)。


### 运行与注意事项

**运行准备：**

1. 在 `lm-ai-future` 项目根目录执行 `uv sync`，准备项目依赖。
2. 在项目根目录的 `.env` 或启动程序的终端中设置 `DEEPSEEK_BASE_URL`、`DEEPSEEK_API_KEY` 和 `DEEPSEEK_MODEL`。其中 `DEEPSEEK_MODEL` 是本节示例新增的变量，应填写所用服务商支持的模型名称；`core.config` 会加载默认 `.env`。不要提交真实密钥。
3. 将公共链代码与所需的一个实践片段放在同一个 Python 程序中运行。调用真实模型需要网络，可能产生费用。
4. Redis 示例还需要 `redis` 包和 Redis 服务。项目未直接声明 `redis`；如决定将它加入项目，可以运行 `uv add redis`，该命令会更新项目依赖和锁文件。
5. 如果没有 Redis 服务，可以在本机运行以下学习用容器；该命令只将端口绑定到本机，且没有配置持久化卷：

    ```bash
    docker run -d --name langchain-redis -p 127.0.0.1:6379:6379 redis/redis-stack:latest
    ```

**版本与安全：**

- 原代码中的手动历史和多字段示例将模型写死为 `deepseek-chat`；内存和 Redis 示例使用 `gpt-4`，且没有导入 `core.config`。不同脚本的密钥加载和模型配置不能混为一谈。
- 本地 `langchain-community` 0.4.2 导入时可能提示停止维护；这是依赖维护提示，不代表示例已经执行失败。新项目应参考官方迁移说明选择独立集成包。
- DeepSeek 官方已于 **2026 年 7 月 24 日 15:59 UTC** 停用 `deepseek-chat`；第三方兼容服务是否仍支持该名称，以其文档为准。本节用 `DEEPSEEK_MODEL` 避免将模型名称写死。
- **2026 年 11 月 7 日检查时，本地 `langchain-core` 为 1.6.1，处于官方安全公告的受影响范围。** 使用旧版 `RunnableWithMessageHistory` 前，应评估兼容性并升级到公告列出的修复版本（1.6 系列为 1.6.3 或更高），不要将不可信消息或历史数据直接交给受影响版本；本文不会自动修改项目依赖。
- `session_id` 只用于定位历史，不是身份验证；实际应用需要校验用户对会话的访问权限。
- Redis 数据能否在服务重启或容器删除后保留，取决于持久化和存储配置，不能仅因使用 Redis 就认为数据永久保存。
- 历史越长，发送给模型的上下文和费用通常越大；实际应用需要考虑裁剪或摘要。模型回复也可能不准确，不能仅以回复判断历史是否保存，应同时检查历史消息。

**参考资料：**[RunnableWithMessageHistory 参考](https://reference.langchain.com/python/langchain-core/runnables/history/RunnableWithMessageHistory)、[LangGraph 短期记忆](https://docs.langchain.com/oss/python/langchain/short-term-memory)、[LangChain 安全公告](https://github.com/langchain-ai/langchain/security/advisories/GHSA-38r9-2rjx-5w3g)、[Redis 持久化](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)。

## Token 估算、用量统计与上下文预算

### 实战目标

多轮对话会把系统提示词、历史消息和当前问题一起发送给模型，Agent 还可能多次调用模型。因此需要区分三件事：

| 方式 | 得到什么 | 适合做什么 |
| --- | --- | --- |
| 本地 Tokenizer 估算 | 给定文本的大致 Token 数 | 调用前估算、制定上下文预算 |
| 模型响应中的用量 | 服务端报告的本次输入、输出 Token 数 | 统计真实请求用量 |
| 费用计算 | 根据服务商定价和 Token 分类换算的金额 | 成本核算；必须核对服务商价格 |

本地估算不一定等于模型服务端的计数；费用也不能只凭 Token 总数推断，因为输入、输出、缓存和推理 Token 可能采用不同价格。需要精确记录时，以服务商返回的用量和当前价格说明为准。

### 使用 `tiktoken` 估算文本

`tiktoken` 是 OpenAI 模型使用的 Tokenizer。对它已识别的模型，可以通过 `encoding_for_model()` 取得对应编码，并统计一段文本：

```python
import tiktoken

encoding = tiktoken.encoding_for_model("gpt-4o")
text = "LangChain 会将提示词和消息交给聊天模型处理。"
token_ids = encoding.encode(text)

print(token_ids)
print(len(token_ids))
```

`encode()` 接收文本字符串并返回 Token ID 列表；列表长度就是该编码下这段文本的 Token 数。不同模型可能使用不同编码，不能用字符数或固定的“每个汉字约等于几个 Token”代替实际统计。

对于 `tiktoken` 不认识的第三方模型，应优先使用服务商提供的 Tokenizer 或计数接口。仓库中的 DeepSeek 示例手动选择 `cl100k_base`，只能作为本地估算练习，不能据此断言与服务端计数完全一致；DeepSeek 官方也提供自己的 Tokenizer，并明确说明估算可能与实际处理用量略有差异，应以 API 返回的用量为准。

### 查看模型返回的实际用量

若模型服务在响应中提供用量，LangChain 聊天模型通常会将其规范化到 `AIMessage.usage_metadata`。假设 `llm` 是已经配置好的聊天模型：

```python
response = llm.invoke("用一句话解释 Token。")
usage = response.usage_metadata

if usage:
    print("输入 Token：", usage["input_tokens"])
    print("输出 Token：", usage["output_tokens"])
    print("总 Token：", usage["total_tokens"])
else:
    print("当前集成未返回规范化用量：", response.response_metadata)
```

也可以检查集成保留的响应元数据，例如 `response.response_metadata.get("token_usage")`。字段结构取决于模型集成和服务商；使用 OpenAI 兼容接口时，也应确认实际响应包含用量字段且当前集成能够读取。官方 `ChatOpenAI` 文档将其支持范围限定为 OpenAI API 规范，并建议对 DeepSeek 等服务使用对应的 LangChain 集成。项目中的兼容接口示例用于学习时，应验证实际返回的用量字段。

流式调用的用量通常要等到最后的数据块才可取得。`ChatOpenAI` 可通过 `stream_usage=True` 请求流式用量；自定义 `base_url` 时该选项默认不启用，且服务商必须支持该能力。

### 汇总多次模型调用

Agent 完成一个任务时可能多次调用模型。回调（callback）可以收集一段执行过程中的用量，避免手动相加。

- `get_usage_metadata_callback()`：通用回调，汇总聊天模型响应中的 `AIMessage.usage_metadata`，按模型名称分别记录 Token 用量，不计算费用。
- `get_openai_callback()`：OpenAI 用量回调，汇总 Token，并可根据内置模型价格表估算美元费用。

#### 使用通用回调

下面假设 `llm` 是已经配置好的聊天模型，且模型服务会返回用量；调用真实模型需要网络，可能产生费用。

```python
from langchain_core.callbacks import get_usage_metadata_callback

with get_usage_metadata_callback() as cb:
    llm.invoke("用一句话解释 Token。")
    llm.invoke("用一句话解释上下文窗口。")

print(cb.usage_metadata)  # 按模型名称汇总用量
```

结果是以模型名称为键的字典。例如，两次调用的汇总结果可能是下面这样；数字仅作示意：

```text
{
    "模型名称": {"input_tokens": 20, "output_tokens": 10, "total_tokens": 30}
}
```

也可以把 `agent.invoke(...)` 放进 `with` 块，汇总 Agent 执行期间被回调追踪到的模型调用。

#### 使用 OpenAI 回调

下面假设已创建使用 OpenAI 聊天模型的 `agent`，并已安装 `langchain-community`：

```python
from langchain_community.callbacks.manager import get_openai_callback

with get_openai_callback() as cb:
    agent.invoke({"messages": [{"role": "user", "content": "什么是 Token？"}]})

print("输入 Token：", cb.prompt_tokens)
print("输出 Token：", cb.completion_tokens)
print("总 Token：", cb.total_tokens)
print("估算费用（美元）：", cb.total_cost)  # 按内置价格表估算
```

#### 统计边界

- **用量来源**：模型服务需要返回用量，集成也需要正确解析；通用回调在部分实现中还需要响应包含模型名称，否则结果可能为空。
- **统计范围**：只汇总回调追踪到的模型调用；工具内部直接发起的普通 HTTP 请求不会自动计入。
- **费用**：`total_cost` 是估算值，不等于账单；未收录的模型可能显示为 0。使用 DeepSeek 等其他服务商时，应按其价格和账单核算。

### 控制上下文预算

上下文窗口限制针对一次请求的输入和输出总量。可按以下关系预留输出空间：

```text
允许的输入预算 = 模型上下文上限 - 预留的输出 Token - 安全余量
```

估算输入时，要考虑实际发送的全部内容：系统提示词、完整历史、当前问题、工具定义和消息格式开销。不能只统计最新一条用户输入；消息内容的本地估算也可能漏掉角色标记、工具 Schema 等服务端计入的内容。

超过预算时，可先移除最早的完整对话轮次，或用摘要替代较早历史，然后重新估算；同时保留系统指令和当前问题，并为输出及计数误差留出余量。达到预算后要检查将要发送的完整消息，而不是只检查单条文本。

检查仓库示例时注意：`02-limit_token.py` 实际检查的是最新用户输入，不能代表完整会话的用量；它还在检查前就把输入加入历史，超限后该消息仍留在列表中，后续可能被发送。`03-limit_token_all.py` 虽拼接了消息内容，但没有计入角色、消息边界和工具定义，结果仍是近似值。`tiktoken.encode()` 也不能直接接收消息字典列表，应先明确需要估算的文本，并承认这种估算无法完整复现聊天请求的服务端计数。

练习代码：[Token 计数](../../lm-ai-future/study/day2-demo/04-tiktoken/01-count_token.py)、[单条输入限额示例](../../lm-ai-future/study/day2-demo/04-tiktoken/02-limit_token.py)、[会话内容限额示例](../../lm-ai-future/study/day2-demo/04-tiktoken/03-limit_token_all.py)、[响应元数据统计](../../lm-ai-future/study/day5-langchain-chat-model/04-usage/track_token_usage.py)、[回调统计](../../lm-ai-future/study/day5-langchain-chat-model/04-usage/callback_token_usage.py)、[多次调用统计](../../lm-ai-future/study/day5-langchain-chat-model/04-usage/callback_token_usage_mult.py)、[Agent 回调示例](../../lm-ai-future/study/day5-langchain-chat-model/04-usage/callback_token_usage_agent.py)。这些脚本用于对照学习；运行前要确认模型名称、服务地址和依赖版本适配当前环境。

**参考资料：**[tiktoken 官方仓库](https://github.com/openai/tiktoken)、[LangChain Token 用量回调](https://reference.langchain.com/python/langchain-core/callbacks/usage/get_usage_metadata_callback)、[ChatOpenAI Token 用量参考](https://reference.langchain.com/python/langchain-openai/chat_models/base/ChatOpenAI)、[OpenAI 回调价格统计参考](https://reference.langchain.com/python/langchain-community/callbacks/openai_info)、[DeepSeek Token 统计说明](https://api-docs.deepseek.com/quick_start/token_usage/)、[DeepSeek Chat Completions API 用量字段](https://api-docs.deepseek.com/api/create-chat-completion/)。


# 跑通最简单的 Agent

## 背景

### 一、前端背景切入 Agent 的可行性

前端背景直接切入应用层 Agent（调 API、搭工具链、做交互）完全够用，Node.js 生态足以支撑。Python 可以边做边学，哪天需要做模型微调或深入框架源码时再补，上手很快。

### 二、方向与语言选型

| 方向                                      | 需要 Python？ | 说明                                                         |
| :---------------------------------------- | :------------ | :----------------------------------------------------------- |
| **Agent 应用开发**（调 API、搭 Workflow） | 不必          | 用 TypeScript/Node.js 即可，LangChain.js、Vercel AI SDK、Mastra 等生态已成熟 |
| **Agent 框架/底层开发**                   | 建议学        | LangChain、AutoGPT、CrewAI 等主流框架以 Python 为主，社区和教程也最丰富 |
| **模型微调 / 训练**                       | 必须          | PyTorch、Transformers、数据管线几乎全是 Python 生态          |
| **提示工程 / Agent 产品设计**             | 不必          | 核心是逻辑设计和评测思维，语言不限                           |

## 核心目标

复用前端技术栈，完成带可视化交互的对话 Agent，**区别于纯命令行 Python 脚本 Demo**。

| 方向                     | 说明                                                 |
| ------------------------ | ---------------------------------------------------- |
| **思考状态可视化**       | 展示模型思考 loading 动画 + 思考文本流式输出         |
| **工具调用可视化**       | 弹窗 / 卡片展示工具调用的参数和返回结果              |
| **消息样式区分**         | 用户消息、模型思考文本、工具返回数据三种独立 UI 样式 |
| **Token 流监控**（进阶） | 实时显示 Token 消耗和响应时间                        |

## 技术栈组合

`Next.js 14+` + `Vercel AI SDK` + `OpenAI/DeepSeek API` + TypeScript

## 分步落地流程

| 步骤 | 内容                                                         | 预估时间 |
| ---- | ------------------------------------------------------------ | -------- |
| 1    | 搭建 Next.js 项目，接入 Vercel AI SDK，实现流式打字对话 UI   | 1 天     |
| 2    | 接入工具调用：天气 API / 搜索 API，完成基础 Tool Use 逻辑    | 1.5 天   |
| 3    | 前端渲染 Agent 完整链路：思考 loading → 工具调用卡片 → 最终回复 | 1.5 天   |
| 4    | 区分三种 UI 样式：用户消息 / 模型思考文本 / 工具返回数据     | 1 天     |



# 做出能用的 Agent

### 实战项目一：AI 周报小助理（推荐首选）

| 维度     | 说明                                                         |
| -------- | ------------------------------------------------------------ |
| 难度     | ★★☆☆☆                                                        |
| 技术栈   | 后端：Python + CrewAI + FastAPI；前端：Next.js + Vercel AI SDK |
| 核心技能 | 工具调用、对话记忆、多步骤规划、输出纠错、向量存储、前后端联调 |

**项目目标**：自动拉取 Git 提交记录 + 手动录入本周工作 → Agent 整理标准化周报 → 支持复制 / 发送企业微信 / 邮件

**分步落地流程**：

1. Python 端使用 CrewAI 官方模板搭建「信息收集研究员 + 周报撰写写手」双角色智能体
2. 自定义工具函数：对接 GitLab/GitHub API 拉取个人提交记录
3. 定制提示词：适配公司周报固定模板，约束输出格式
4. 封装 FastAPI 接口，把 Agent 能力暴露给前端
5. Next.js 搭建管理页面：支持选择时间范围、查看 Git 记录预览、一键生成周报、历史周报存储查看

### 实战项目二：竞品信息搜集 Agent

| 维度     | 说明                                       |
| -------- | ------------------------------------------ |
| 难度     | ★★★☆☆                                      |
| 核心能力 | 网页爬取、信息结构化、对比分析、RAG 知识库 |

自动爬取竞品官网 / 资讯，整理竞品动态、价格、功能对比文档，支持定期自动更新。

### 实战项目三：简历优化助手

| 维度     | 说明                                        |
| -------- | ------------------------------------------- |
| 难度     | ★★☆☆☆                                       |
| 核心能力 | PDF 解析、Prompt 工程、多轮对话、结构化输出 |

上传简历 PDF，Agent 结合岗位 JD 优化简历、生成面试高频问答，支持多轮迭代修改。

### 备选方向：RAG 问答助手

- **目标**：跑通"文档解析 → 向量化 → 检索 → 生成"全链路
- **技术栈**：Next.js + LangChain + ChromaDB + Vercel AI SDK
- **产出**：支持多文档上传、带引用来源的垂直领域知识库问答系统

---

# 进阶自由探索

### 1. 推理范式深挖

- **ReAct**：Reasoning + Acting 交替循环，适合需要工具调用的任务
- **Plan-and-Execute**：先规划后执行，适合复杂多步骤任务
- **Self-Reflection**：自校验纠错机制，Agent 对输出进行自我审查和改进
- 理解不同范式的适用场景与局限，能根据任务特点选择最佳推理策略

### 2. 多智能体系统

- **AutoGen**：事件驱动的多角色协作框架，适合企业级应用
- **MetaGPT**：模拟软件公司的多角色分工（产品、架构师、开发、测试 Agent）
- **CrewAI**：角色抽象简洁，适合快速原型和业务对齐
- 实现多角色分工协作，理解 Agent 间通信协议与任务编排

### 3. 工程化落地能力

| 模块               | 内容                                                         |
| ------------------ | ------------------------------------------------------------ |
| **向量数据库进阶** | Pinecone / Milvus 云端向量库选型与接入；混合检索（Hybrid Search）、重排序（Rerank） |
| **RAG 优化**       | 文本分块策略（Chunking）、查询改写、上下文压缩、引用溯源     |
| **容器化部署**     | Docker 打包 Next.js + FastAPI；云服务器部署；环境变量密钥隔离 |
| **监控与优化**     | LangSmith / Arize Phoenix 链路追踪；Token 消耗统计；上下文截断优化；输出安全过滤 |
| **前端工程化**     | 用 Zustand/Redux 管理 Agent 上下文；用 CI/CD 经验部署 Agent 服务（前端工程师优势） |

### 4. 前沿探索方向

- **本地私有大模型 + Agent**：Ollama + LangChain，数据不出本地的安全方案
- **浏览器端离线 Agent**：WebLLM / Transformers.js，完全在浏览器运行的 Agent
- **AI 工具插件开发**：Chrome Extension + Agent，Figma 插件 + Agent
- **Copilot 模式**：在 IDE 中集成 Agent，实现代码补全、测试生成、文档自动化

---

## 阶段性自检清单

### 第 1 周完成标准

- [ ] 能用自己的话解释 Agent 三要素
- [ ] 能画出 ReAct 循环的流程图
- [ ] 理解 Token、Temperature、System Prompt 的作用
- [ ] 产出：Agent 概念笔记或脑图

### 第 2 周完成标准

- [ ] 对话页面能流式输出模型回复
- [ ] 至少接入 1 个外部工具并能正确调用
- [ ] 页面能区分展示思考过程、工具调用和最终回复
- [ ] 产出：可浏览器打开的对话网页 Demo

### 第 3-4 周完成标准

- [ ] 能用 LangGraph 实现一个包含条件分支的 Agent 工作流
- [ ] 能用 CrewAI 搭建至少 2 个角色的协作 Agent
- [ ] 理解 Memory 机制并能实现带记忆的多轮对话
- [ ] 产出：2 个框架 Demo 仓库（JS + Python 各一）

### 第 5-6 周完成标准

- [ ] 项目前后端完整打通，可本地运行演示
- [ ] Agent 输出质量稳定，错误情况有兜底处理
- [ ] 有基本的日志和错误追踪
- [ ] 产出：完整可演示的 Agent 项目

### 第 7 周+ 完成标准

- [ ] 理解并能实现至少 2 种推理范式
- [ ] 能独立选型框架并解释理由
- [ ] 项目具备基本的工程化能力（部署、监控、安全）
- [ ] 产出：进阶项目或技术文章

---

## 风险与应对

| 风险                     | 影响                  | 应对措施                                                   |
| ------------------------ | --------------------- | ---------------------------------------------------------- |
| LLM API 费用过高         | 无法大量调试          | 优先使用 DeepSeek 等性价比模型；本地调试用 Ollama 跑小模型 |
| 框架版本迭代快           | Demo 代码快速过时     | 锁定版本号；优先看官方文档而非第三方教程                   |
| 前端转 Python 的学习曲线 | 阶段三进度延迟        | 第 3 周先 JS 线建立信心，第 4 周再切入 Python              |
| 实战项目需求不明确       | 项目做一半失去方向    | 选择自己日常真正需要的场景（如周报自动化）                 |
| Token 上下文限制         | 长对话/大文档处理失败 | 学习上下文窗口管理、摘要压缩、分块处理策略                 |
| RAG 召回准确率低         | Agent 回答质量差      | 学习混合检索、Rerank、查询改写等优化技术                   |

---

## 给前端转 Agent 的 3 条核心建议

### 1. 把"可视化"作为核心竞争力

后端开发者往往忽略 UI，而你可以将 Agent 的"思考黑盒"变成可视化的白盒。将 Token 流、工具调用 JSON、报错重试过程通过精致的 React 组件展示出来，**这在面试和作品展示中极具杀伤力**。

### 2. 不要害怕 Python，但也不要抛弃 JS

前期全部用 JS（Vercel AI SDK）能让你快速获得成就感。但到了复杂的 RAG 和多 Agent 阶段，Python 生态（LangGraph / CrewAI）更成熟。**将 Python 视为"提供 AI 能力的后端 BFF 层"，用 FastAPI 暴露接口给 Next.js 调用即可**。

### 3. 用前端工程化思维做 AI

利用你擅长的组件化、状态管理（Zustand / Redux）来管理复杂的 Agent 上下文与消息历史；利用 Docker 和 CI/CD 经验来部署 Agent 服务，**这是传统算法工程师相对薄弱的环节**。

---

## 推荐资源汇总

| 类型   | 资源                           | 说明                               |
| ------ | ------------------------------ | ---------------------------------- |
| 公开课 | Andrew Ng《AI Agent》          | 概念入门首选                       |
| 公开课 | 李宏毅《Agent 发展脉络》       | 中文讲解，脉络清晰                 |
| 文档   | Vercel AI SDK 官方文档         | **前端 Agent 开发必读**            |
| 文档   | LangChain / LangGraph 官方文档 | Python 框架权威参考                |
| 文档   | CrewAI 中文文档                | 多 Agent 快速上手                  |
| 文档   | OpenAI 官方 Agent 文档         | 理解 Function Calling 最佳实践     |
| 视频   | B 站"肖立新" AI Agent 系列     | 中文实战教程                       |
| 框架   | AutoGen / MetaGPT              | 进阶多智能体                       |
| 工具   | Ollama + Open WebUI            | 本地模型调试环境                   |
| 工具   | LangSmith                      | Agent 链路追踪与调试               |
| 社区   | GitHub Agent 相关开源项目      | 研读 MetaGPT、ChatDev、Dify 等源码 |

---

*文档版本：v1.0（综合版）| 基于四份前端转 Agent 学习计划文档整合而成*
*（内容由AI生成，仅供参考）*
