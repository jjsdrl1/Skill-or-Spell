# PR 报告示例

> 虚构但贴近真实，演示开发阶段每个阶段提交后该输出什么。所有项目名、文件名、hash 均为示例。

---

阶段名称：阶段 2 — 用户认证（注册 / 登录 / Token 签发）

完成内容：
- 实现注册接口 `POST /v1/auth/register`，含邮箱唯一性校验与密码加密（bcrypt）
- 实现登录接口 `POST /v1/auth/login`，校验通过后签发 JWT
- 实现 JWT 中间件，保护需鉴权的路由
- 对照 `docs/api.md` 的 API-1/API-2 与 `docs/detailed-design.md` 的"认证模块"实现，接口形状与文档一致

修改文件：
- `src/router/index.ts`（注册认证路由）
- `src/config/jwt.ts`（补充过期时间配置）

新增文件：
- `src/modules/auth/auth.controller.ts`
- `src/modules/auth/auth.service.ts`
- `src/middleware/jwt.middleware.ts`
- `tests/auth.test.ts`

删除文件：
- 无

执行命令：
- `npm install bcrypt jsonwebtoken`
- `npm run test -- tests/auth.test.ts`
- `npm run build`

测试结果：
- `tests/auth.test.ts`：11 passed / 0 failed
- 覆盖：注册成功、邮箱重复返回 409、登录成功签发 token、密码错误返回 401、无 token 访问受保护路由返回 401
- 构建通过，无 type error

commit hash：`a3f9c21`

push 分支：`feature/stage-2-auth`

PR 链接：https://github.com/example/my-project/pull/4

需要用户 review 的重点：
- JWT 过期时间暂定为 2 小时，`docs/` 未明确，按常见默认值取的，请确认是否符合预期
- 密码强度校验目前只做了"非空 + 最短 8 位"，需求文档未细化规则，是否需要加强
- 注册接口未做邮箱真实性验证（发送验证邮件），按当前范围未实现，确认是否留到后续阶段

遗留问题：
- 邮箱验证邮件流程未实现（范围外，待确认是否新增需求）
- 限流 / 防暴力破解暂未做，建议在阶段 N 统一处理

下一阶段建议：
- 进入阶段 3（核心业务模块），开始前重读 `docs/functional-design.md` 的"订单"相关功能与 `docs/high-level-design.md` 的数据流章节
