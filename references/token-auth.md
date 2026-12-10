# 小基当前用户服务 Token 鉴权契约

本文件供业务后端改造使用，不要求接入方访问 ZeBook 源码。依据为 ZeBook 平台《20261013-通用查询CLI核心架构方案》的业务接入章节；在平台仓库中可核对 `docs/tech-design/小基/20261013-通用查询CLI核心架构方案.md` 和 `zebook-server/internal/servicetoken/verify.go`。这些路径是可选追溯信息，不是技能运行依赖；发现目标平台契约变更时先核实差异。

## 1. 凭据与边界

小基向业务请求注入 `Authorization: Bearer <token>`。Token 是绑定 `org_id + user_id + service + api_base_url` 的不透明随机访问凭据，不是原登录 JWT、刷新凭据、共享 API Key 或 Cookie。当前访问 Token 为 32 字节安全随机数的无填充 Base64URL 编码，43 个字符，字符集为 `[A-Za-z0-9_-]`。

- 只接受一个 Authorization 字段、一个 Bearer 值；scheme 不区分大小写，Token 区分大小写。
- 采用 `(?i:Bearer) ([A-Za-z0-9_-]{43})` 的整串匹配语义。拒绝空值、额外空白/字段、重复头和逗号合并凭据；仅做格式检查不代表认证成功。
- 在能观察重复头的框架/代理层检查多值，不能先取第一个值再丢弃其余。专用入口无 Token 时拒绝。
- 请求体、query、自定义身份头和 Cookie 不能替代或覆盖已验证身份。不要把业务的目标用户筛选参数误当成可信操作者。
- 旧 JWT/Cookie 通道可保留，但入口或认证策略必须预先固定；ZeBook 通道失败就终止。不要从无前缀的不透明 Token 猜测业务身份。

业务系统不解码/验签 Token，不获取 JWT secret，不调用签发和刷新接口，不让开发者把真实 Token 粘贴到文档或源码。联调通过小基自动注入或平台已有的受控凭据机制执行。

## 2. 固定配置与在线校验

服务端配置包含小基鉴权 Host、预期 `service` 和独立校验超时。小基鉴权 Host 的默认值是 `https://server.zebook.cloud/`，业务系统应把它写入自己的配置（例如 `zebook.auth_base_url` 或等价配置项）；身份校验地址为 `{auth_base_url}/identity/verify`。加载配置时去掉末尾 `/` 后再拼接路径，避免出现双斜杠。alpha、test、hongqiao 等环境如果由平台提供不同鉴权 Host，使用显式环境配置覆盖默认值，并把实际值记录在接入说明中。

鉴权 Host 只能来自受信任的服务端配置，不能来自业务请求的 Host、转发头、query、body 或校验响应。业务系统不得让调用方通过参数切换身份服务地址。各环境的鉴权 Host 均可配置为 HTTP 或 HTTPS 地址。小基鉴权 Host、预期业务 `service` 或超时缺失/非法时，应在启动或启用 ZeBook 入口时失败。

推荐的配置形状如下；业务系统可按自身配置格式映射，但默认值和语义必须保持一致：

```yaml
zebook:
  auth_base_url: https://server.zebook.cloud/
```

若支持环境变量覆盖，可使用业务系统已有命名规范（例如 `ZEBOOK_AUTH_BASE_URL`），覆盖只能发生在服务端启动配置加载阶段，不能由单次请求改变。

| 请求项 | 契约 |
| --- | --- |
| 方法 | `POST {auth_base_url}/identity/verify`；默认完整地址为 `https://server.zebook.cloud/identity/verify` |
| Header | 原样提取的 `Authorization: Bearer <token>` |
| 参数 | 无 path/query/body 参数，不提交 service、用户 ID 或客户端密码 |
| 额外凭据 | 无 API Key、服务密码或登录 JWT |
| 超时 | 明确配置，短于业务请求总预算，传播取消 |
| 网络 | 不自动跟随重定向。使用 HTTPS 时验证证书。受控内网使用平台明确提供的地址。 |
| 缓存 | 每个受保护请求校验一次；同一请求内可复用上下文，不跨请求缓存成功结论 |

只向身份服务发送校验所需 Bearer，不转发业务 Cookie、Body、SQL 或自定义身份头。身份响应设 `Cache-Control: no-store`、`Pragma: no-cache`，不能借代理或应用缓存跳过在线检查。

HTTP 200 返回**平铺 JSON 对象**：

```json
{
  "service": "example-crm",
  "api_base_url": "https://crm.example.com/api/v1",
  "org_id": "org_demo",
  "user_id": "user_demo",
  "username": "demo-user",
  "display_name": "示例用户",
  "email": "demo@example.com",
  "departments": [{"department_id": "dept_demo", "department_name": "示例部门"}]
}
```

只有 HTTP 200、合法 JSON 对象、`service/org_id/user_id` 三个字段均为非空字符串时，才进入服务名检查。不能按 `data.user_id`、`code=0` 解析，不能将缺失字段填默认管理员或匿名值。

`username/display_name/email` 为资料字符串，可为空；`departments` 是含 `department_id/department_name` 的数组，无部门时为空。未来未知资料字段可忽略；当前不返回可依赖的 `expires_at`、工号或业务角色，不要从中推测有效期或补造字段。

## 3. 服务名校验

`service` 必须和固定配置精确相等，格式 `^[a-z](?:[a-z0-9-]{0,62}[a-z0-9])?$`，即 1–64 个小写 ASCII 字母、数字和中划线，首字符为字母、末字符为字母或数字。单字母合法；不允许前缀、通配符或大小写折叠匹配。

身份服务校验成功不代表 Token 属于当前业务；其他服务的有效 Token 必须拒绝，管理员也不能跳过服务名检查。固定身份服务地址及其服务端配置规则仍按第 2 节执行。

## 4. 可信上下文与身份日志

服务名匹配后直接建立上下文，进入业务处理：

- 使用返回的 `org_id + user_id` 标识组织与成员；不是业务本地租户或用户 ID。
- 日志显示名依次使用非空 `username`、`display_name`、`user_id`。
- 不查询本地用户是否存在/启用，不同步或绑定账号，不根据邮箱认领本地用户，不推导角色或把部门当权限。
- 旧处理函数依赖本地身份对象时，明确改为消费 ZeBook 上下文或适配业务操作者字段；不伪造管理员，也不强迫用户先创建本地账号。
- 记录 request ID、认证方式、可信组织/用户、显示名、服务名、方法/path、目标资源、放行结果及执行结果；IP 按业务契约补充。未验证时不把请求自报身份记为真实操作者。
- 屏蔽访问日志、HTTP 调试、追踪及错误中的 Authorization 和其他凭据；身份日志不依赖本地数据库审计表写入成功。业务写操作另有审计要求时独立说明。

认证不依赖本地数据库，不代表业务查询可以脱离自己的数据库运行。保留接口自身已声明的资源、数据及参数规则；数仓 Boss 策略等不能复制成所有业务的通用本地权限校验。

## 5. 失败映射

身份服务错误对象为 `{"error":{"code":"invalid_token","message":"Token invalid or expired"}}`；依赖故障使用同样结构和 `service_unavailable`。根据状态和错误码判断，不解析文案、不透传内部错误。

| 结果 | 建议业务 HTTP / 语义码 | 行为 |
| --- | --- | --- |
| 缺失/格式错误 Bearer；校验 401 + invalid_token | 401 / login_required | 不执行业务 |
| 校验有效，但服务名不一致 | 403 / service_mismatch | 不执行业务 |
| 503、网络/超时/证书故障、重定向、非预期状态、响应格式或必填字段非法 | 503 / service_unavailable | 不执行业务，不误报为重新登录 |
| 已声明的独立业务资源/数据限制拒绝 | 403 / permission_denied，或业务等价码 | 按具体契约拒绝该操作 |
| 校验、响应、服务名均有效 | 原业务成功/失败契约 | 使用可信身份处理 |

保留 HTTP 200 + 业务码的系统可使用等价映射，但 Markdown 接入文档必须明确列出，不能把认证失败写成成功。若原 envelope 可承载执行状态，只有确定未进入处理时才记录 `downstream_execute=false`，同时保留 request ID；不为通用接入强制改造所有响应。

Token 到期、撤销、授权撤销、用户/账号/组织停用由身份服务检查。业务系统不本地延长有效期；原登录退出、改密或会话失效不保证已签服务 Token 同时失效，以每次在线结果为准。恢复认证与重试业务分开：已受理后超时、断连或结果未知，不因刷新 Token 自动重发操作。
