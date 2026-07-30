# API 契约 / API Contract

## 约定总则
- 风格：REST / RPC / GraphQL
- 认证方式：
- 统一错误格式：`{ "code": "ERROR_CODE", "message": "..." }`

## 接口列表

### POST /api/v1/resource
- 用途：
- 权限：
- 请求体：
  ```json
  { "field": "string" }
  ```
- 成功响应（200）：
  ```json
  { "id": "string" }
  ```
- 错误码：
  - `400 INVALID_INPUT`：字段校验失败
  - `401 UNAUTHORIZED`：未登录
  - `409 CONFLICT`：资源冲突

### GET /api/v1/resource/{id}
（同上结构）

## 版本与兼容性策略
- 版本号规则：
- 废弃旧接口的流程：
