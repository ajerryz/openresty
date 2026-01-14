# nginx Lua
不是在nginx里跑脚本，而是:
- Lua 嵌入 Nginx 事件驱动模型
- 单线程 + 非阻塞 + 协程
- 性能接近C, 开发效率接近脚本

## Lua 在 nginx 的哪个层次运行?
核心思想:按请求生命周期阶段执行Lua
```text
请求进入
    ⬇️
rewrite 阶段
    ⬇️
access 阶段
    ⬇️
content 阶段
    ⬇️
header_filter
    ⬇️
body_filter
    ⬇️
log
```

## lua 能插入的所有阶段(重点)
| 阶段            | 指令                      | 用途           |
| ------------- | ----------------------- | ------------ |
| rewrite       | `rewrite_by_lua*`       | 改 URI / 参数   |
| access        | `access_by_lua*`        | 鉴权 / 限流      |
| content       | `content_by_lua*`       | 生成响应         |
| header_filter | `header_filter_by_lua*` | 改响应头         |
| body_filter   | `body_filter_by_lua*`   | 改响应体         |
| log           | `log_by_lua*`           | 日志 / 埋点      |
| init          | `init_by_lua*`          | Worker 启动初始化 |
| init_worker   | `init_worker_by_lua*`   | 定时任务         |

## ngx 核心API(需要熟悉)
1. 请求信息
- ngx.var.uri: 获取当前请求的URI
- ngx.var.args: 获取当前请求的参数
- ngx.req.get_method() : 获取请求方法 
- ngx.req.get_headers() : 获取请求头
- ngx.req.get_uri_args() : 获取请求参数
- ngx.req.get_post_args() : 获取POST参数
- ngx.req.get_body_data() : 获取请求体, POST必须先读(`ngx.req.read_body()`)

2. 响应控制
- ngx.status = ngx.HTTP_OK  : 设置HTTP状态码
- ngx.header["Content-Type"] = "text/plain" : 设置响应头
- ngx.say("hello world") : 输出响应体
- ngx.exit(ngx.HTTP_OK)

3. 日志
- ngx.log(ngx.ERR, "error message")
- ngx.log(ngx.INFO, "info message")

4. 子请求(内部跳转)
```text
local res = ngx.location.capature("/internal_api), {
    method = ngx.HTTP_POST,
    body = "a=1",
}
```

## 共享内存(高性能核心)
```lua
# 定义
lua_shared_dict my_cache 10m;

# 使用
local dict =ngx.shared.my_cache
dict:set("key", "value",60)
local v = dict.get("key")
```
用途:
- 限流
- token缓存
- session
- 计数器


## 协程与非阻塞(OpenResty的灵魂)
Lua中的sleep(不会阻塞Workere)


## 示例
### 1.Hello World
```nginx
location /hello {
    content_by_lua_block {
        ngx.say("hello world")
    }
}
```