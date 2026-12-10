# 业务系统接入小基（ZeBook）

`zebook-business-integration` 是面向第三方业务后端开发者的 Agent Skill，用于让用户通过小基（ZeBook）调用业务 API。

- **接入当前用户鉴权**。小基在请求中携带用户的服务 Token。业务后端对每个受保护请求调用 ZeBook 的 `/identity/verify`，核对服务名，再以校验返回的用户身份执行业务逻辑，沿用接口原有的资源与数据访问限制。
- **生成连接器所需的 API 文档**。Agent 根据真实路由、参数校验和响应实现，生成一份可交给小基创建连接器的 Markdown 文档。

技能适用于不同语言和框架的业务后端。所需的鉴权契约和文档规范都随仓库提供，接入方无需检出 ZeBook 平台源码。

## 快速开始

### 1. 安装到 Codex

在 macOS 或 Linux 上，将本仓库克隆到 Codex 的用户级技能目录。

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/zebookcloud/zebook-business-integration.git ~/.agents/skills/zebook-business-integration
```

克隆后，`~/.agents/skills/zebook-business-integration/SKILL.md` 应直接可见。在 Codex 中打开**要接入的业务后端仓库**，新建会话，输入 `$zebook-business-integration` 选择技能。

### 2. 指定服务和接口范围

API 文档默认覆盖业务系统已实现的全部 API。需要限定文档范围时，在请求中明确指定。下面以库存服务为例，将服务名、环境、对外地址和接口范围换成你的业务信息，即可发送给 Agent。

```text
使用 $zebook-business-integration 将当前业务后端接入小基。
连接器的逻辑服务名是 inventory，目标环境是 test。
业务 API 对外地址是 https://inventory.example.com，接口前缀是 /api。
这次只接入库存列表查询，API 文档也只收录这条接口。请从代码确认实际路由、参数和响应。
请完成鉴权改造和本地验证，生成一份供小基创建连接器的 Markdown 文档。
```

`api_base_url` 是小基调用业务系统的基址。上例的基址为 `https://inventory.example.com`，请求路径包含 `/api` 前缀。如果基址已经包含该前缀，拼接时只加剩余的接口路径。业务后端验证身份时使用单独配置的小基鉴权地址，默认校验端点为 `https://server.zebook.cloud/identity/verify`。如果平台为目标环境提供了专用鉴权地址，请在提示中一并给出。联调时由小基注入 Token，无需在提示中填写凭据。

如果业务系统已经支持小基鉴权，可以只整理接口文档：

```text
使用 $zebook-business-integration，只为当前服务生成连接器 API 接入文档。
请依据现有路由和处理函数整理全部 API，并标明各接口的小基接入状态和尚未联调的部分。
```

同样可以只要求改造鉴权，并指定需要保护的路由。

### 3. 检查交付并联调

Agent 会列出业务仓库中修改的文件、服务名和鉴权配置项，并报告构建、鉴权测试及联调结果。接入文档优先遵循业务仓库的目录约定。无约定时，从业务仓库根目录写入 `docs/api/<service>/<service>-connector.md`，例如 `docs/api/inventory/inventory-connector.md`。其中包含接口地址、参数、请求与响应示例、错误处理，以及写操作结果未知时的处理约定。

将接入文档交给小基创建连接器。业务服务部署到目标环境、连接器安装后，先用两个测试用户分别调用同一条只读接口，核对响应和业务日志中的操作者。若当前只有本地测试条件，交付说明会列出仍需验证的联调项。

## 更新技能

如果已按上面的步骤用 Git 安装，在终端运行以下命令，从远程仓库拉取更新。

```sh
git -C ~/.agents/skills/zebook-business-integration pull --ff-only
```

如果安装在其他目录，将 `-C` 后的路径替换为实际安装目录。更新成功后，在业务后端仓库中新建 Codex 会话，输入 `$zebook-business-integration` 使用更新后的技能。

## 仓库文件

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | Agent 执行接入任务的入口，定义实施步骤与验收要求 |
| [references/token-auth.md](references/token-auth.md) | Bearer Token 在线校验、身份上下文、错误映射与日志要求 |
| [references/api-handoff.md](references/api-handoff.md) | 连接器 API 接入文档的内容、示例与验证规则 |
| [agents/openai.yaml](agents/openai.yaml) | 技能在 Codex 中显示的名称、简介和默认提示词 |
