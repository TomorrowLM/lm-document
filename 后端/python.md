# FastAPI 使用说明

FastAPI 是用于构建 HTTP API 的 Python Web 框架。它根据 Python 类型标注和 Pydantic 模型解析、校验请求，并生成 OpenAPI 接口描述。

FastAPI 负责应用和路由逻辑；Uvicorn 是 ASGI 服务器，负责运行应用并接收网络请求。

以下示例使用 Python 3.10+ 和 Pydantic v2 的写法。

## 1. 应用入口与启动

`FastAPI()` 创建应用对象。路由通过装饰器绑定到应用；启动命令中的 `main:app` 表示从 `main.py` 导入名为 `app` 的对象。

```bash
python -m pip install fastapi "uvicorn[standard]"
uvicorn main:app --reload
```

- `python -m pip install fastapi "uvicorn[standard]"`：安装 FastAPI 和 Uvicorn；`[standard]` 表示同时安装 Uvicorn 的标准可选依赖。`python -m pip` 使用当前 `python` 对应的环境执行 pip。
- `uvicorn main:app --reload`：以开发模式运行 `main.py` 中的 `app` 对象。`main:app` 依次表示模块名和应用对象名；修改代码后，`--reload` 会重启服务。该选项适合开发，不建议用于生产环境。

Uvicorn 启动后会输出本地服务地址。异步路由使用 `async def` 和 `await` 执行异步 I/O；不要在请求处理函数里再次调用 `asyncio.run()`，因为 ASGI 服务器已经管理事件循环。

## 2. 路由、请求参数与数据校验

FastAPI 使用 `@app.get()`、`@app.post()` 等装饰器声明路由。路径中的变量是路径参数；普通标量参数通常作为查询参数；Pydantic 模型参数作为 JSON 请求体。FastAPI 会按类型转换输入，并在校验失败时返回请求错误。

下面的完整示例创建商品并按 ID 查询商品：

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field

app = FastAPI(title="商品服务", version="1.0.0")


# 请求模型描述客户端提交的数据，并声明字段约束。
class ItemCreate(BaseModel):
    name: str = Field(min_length=1)
    price: float = Field(gt=0)


class Item(ItemCreate):
    id: int


items: dict[int, Item] = {}


# 响应模型限定返回结构，状态码标明创建成功。
@app.post("/items", response_model=Item, status_code=status.HTTP_201_CREATED)
def create_item(payload: ItemCreate) -> Item:
    item_id = len(items) + 1
    item = Item(id=item_id, **payload.model_dump())
    items[item_id] = item
    return item


@app.get("/items/{item_id}", response_model=Item)
def read_item(item_id: int) -> Item:
    item = items.get(item_id)
    if item is None:
        raise HTTPException(status_code=404, detail="Item not found")
    return item
```

`ItemCreate` 和 `Item` 是 Pydantic 模型，分别表示创建请求和返回数据。`Field` 为字段添加约束，例如 `price` 必须大于 `0`；Pydantic v2 使用 `model_dump()` 将模型转换为字典。

按调用流程说明示例中的关键 API：

1. `FastAPI(...)`
   - **创建实例参数**
     - `title` 和 `version`：应用元信息，会写入 OpenAPI 描述。
   - **实例属性**
     - `app.title` 和 `app.version`：读取应用元信息。
2. `app.post(...)`
   - **实例调用方法**
     - `path`：路由地址，本例为 `/items`。
     - `response_model`：校验并筛选响应数据，同时描述响应结构。
     - `status_code`：指定创建成功时返回 `201`。
     - 路由函数接收经过校验的 `ItemCreate` 请求体，并返回 `Item`；FastAPI 将返回模型序列化为 JSON。
3. `app.get(...)`
   - **实例调用方法**
     - `path`：路由地址中的 `{item_id}` 是路径参数，FastAPI 将其转换为 `int`。
     - `response_model`：声明该路由的响应结构。
4. `HTTPException(...)`
   - **创建实例参数**
     - `status_code`：错误状态码，本例为 `404`。
     - `detail`：返回给客户端的错误详情。
   - 该异常需要用 `raise` 抛出；抛出后当前请求立即结束。

示例使用内存字典保存数据，仅适合演示；进程重启后数据会丢失。实际服务通常由路由调用业务服务，再由业务服务访问数据库。路由较多时，可用 `APIRouter` 按功能拆分，再通过 `app.include_router()` 注册到应用。

## 3. 依赖注入

依赖注入是由路由声明需要什么，再让 FastAPI 调用依赖函数并把返回值传入路由。`Depends()` 常用于复用分页参数、认证校验和数据库会话，避免每个路由重复实现。

```python
from typing import Annotated

from fastapi import Depends, Query


# 依赖函数集中声明分页参数的默认值和校验范围。
def get_page_limit(limit: int = Query(default=20, ge=1, le=100)) -> int:
    return limit


@app.get("/items")
def list_items(
    limit: Annotated[int, Depends(get_page_limit)],
) -> dict[str, int]:
    return {"limit": limit}
```

以下代码接在上一节示例之后，沿用同一个 `app`。请求 `/items?limit=50` 时，FastAPI 先执行 `get_page_limit()`，再把返回值传给路由函数的 `limit` 参数。

- `Query(default=20, ge=1, le=100)`：声明查询参数的默认值和范围；本例要求 `limit` 在 `1` 到 `100` 之间。
- `Depends(get_page_limit)`：把依赖函数交给 FastAPI 执行，并将它的返回值注入路由的 `limit` 参数。当前官方文档推荐在可用时使用 `Annotated` 标注依赖。

如果依赖需要管理一次请求内的资源，可以用带 `yield` 的依赖函数，在 `yield` 前准备资源、之后清理；应用级共享资源则适合交给 `lifespan` 管理。

## 4. 应用生命周期

`lifespan` 管理应用启动和关闭时的资源。`@asynccontextmanager` 函数在 `yield` 之前初始化资源，应用随后处理请求；应用关闭时，执行 `yield` 之后的清理代码。

```python
from collections.abc import AsyncGenerator
from contextlib import asynccontextmanager

from fastapi import FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncGenerator[None, None]:
    # yield 前初始化应用级资源。
    app.state.ready = True
    try:
        yield
    finally:
        # yield 后释放资源。
        app.state.ready = False
```

将 `lifespan` 定义在应用对象创建之前，再把第 2 节的创建语句改为 `app = FastAPI(title="商品服务", version="1.0.0", lifespan=lifespan)`。不要在路由注册之后重新创建应用对象，否则先前注册的路由不会属于新对象。

- `FastAPI(..., lifespan=lifespan)`：通过 `lifespan` 参数注册启动和关闭逻辑。
- `app.state`：应用级状态容器，适合保存生命周期中创建的共享资源引用，供请求处理逻辑读取。

在真实应用中，可以在 `yield` 前建立数据库连接池或共享客户端，并在 `finally` 中关闭它们。启动的后台任务也应在关闭时取消并等待结束。使用 `@asynccontextmanager` 时，返回类型应标注为 `AsyncGenerator[YieldType, SendType]`；本例不会向生成器发送值，所以写作 `AsyncGenerator[None, None]`。

## 5. 自动接口文档

FastAPI 根据路由、参数类型、Pydantic 模型、响应模型和状态码生成 OpenAPI 描述，并提供交互式接口文档。开发时可直接打开：

- `/docs`：Swagger UI，可查看接口并发送试请求。
- `/redoc`：ReDoc 格式的接口文档。
- `/openapi.json`：机器可读的 OpenAPI 描述。

这些地址默认相对于应用的服务地址。例如服务运行在 `http://127.0.0.1:8000` 时，Swagger UI 位于 `http://127.0.0.1:8000/docs`。如果应用构造时修改了 `docs_url`、`redoc_url` 或 `openapi_url`，则应使用配置后的地址。

### 官方文档

- [FastAPI 入门步骤](https://fastapi.tiangolo.com/tutorial/first-steps/)
- [请求体与 Pydantic 模型](https://fastapi.tiangolo.com/tutorial/body/)
- [依赖注入](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [拆分较大的应用与 APIRouter](https://fastapi.tiangolo.com/tutorial/bigger-applications/)
- [响应模型](https://fastapi.tiangolo.com/tutorial/response-model/)
- [错误处理](https://fastapi.tiangolo.com/tutorial/handling-errors/)
- [应用生命周期](https://fastapi.tiangolo.com/advanced/lifespan/)
- [手动运行 ASGI 服务器](https://fastapi.tiangolo.com/deployment/manually/)
- [OpenAPI 文档界面](https://fastapi.tiangolo.com/reference/openapi/docs/)
