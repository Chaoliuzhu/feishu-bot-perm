---
name: feishu-bot-perm
description: 飞书自建应用 Bot 权限一次性全开（永久授权）完整指南。当遇到飞书 Bot 接口权限报错（缺少 scope）、OAuth 授权链接生成、token 刷新策略、权限变更后不生效等问题时触发。适用于 im:message、im:chat、base:app、bitable:record 等 Bot 相关接口的权限配置与排错。
---

# 飞书 Bot 权限一次性全开指南

## 核心原则

飞书 Bot 权限**不存在临时授权**，所有权限均在飞书开放平台提前申请并由企业管理员审批开通。授权链接的作用仅是**激活已申请的权限**，不是绕过权限体系。

---

## 完整开通流程（一次性配置）

### 第一步：开放平台配置

1. 进入 [飞书开放平台](https://open.feishu.cn/app) → 找到目标应用
2. **启用 Bot 能力**：应用功能 → Bot → 开启
3. **申请所有所需 Scopes**：权限管理 → 批量添加以下 Scopes：

| 场景 | Scopes |
|------|--------|
| 发消息 | `im:message`, `im:message:send_as_bot`, `im:message:reply` |
| 群管理 | `im:chat:readonly`, `im:chat.member:bot:add` |
| 多维表格 | `bitable:app`, `bitable:record:read`, `bitable:record:write` |
| 云文档 | `docx:document:readonly`, `docx:document`, `sheet:spreadsheet:readonly` |
| 百科 | `wiki:space:readonly`, `wiki:node:readonly` |
| 日历 | `calendar:calendar:readonly`, `calendar:event:create` |
| 通讯录 | `contact:user.base:readonly`, `contact:user.employee_id:readonly` |
| 医疗/审批 | `approval:instance:create`, `approval:approval:readonly` |

> 完整 Scopes 列表见 [references/scopes.md](references/scopes.md)

### 第二步：发布应用版本

- **企业自建应用**：权限变更后自动生效，无需发布（但需管理员审批通过）
- **第三方应用**：需发布新版本 → 企业管理员在应用后台确认安装

### 第三步：生成授权安装链接

**自建应用管理员授权链接格式：**
```
https://open.feishu.cn/open-apis/authen/authorize?app_id=CLI_XXXXXXXX&redirect_uri=https://xxx&state=xxx
```

> 引导企业管理员打开链接并点击「确认授权」，即可永久激活应用所有已申请的 Bot 权限。

### 第四步：刷新 Token

授权完成后**必须重新获取 tenant_access_token**，旧 token 不会自动更新权限。

```bash
curl -X POST "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal" \
  -H "Content-Type: application/json" \
  -d '{"app_id": "CLI_XXXXXXXX","app_secret": "XXXXXXXX"}'
```

---

## 权限报错排错流程

```
接口报错 403 / 401
    │
    ├─ 1. 检查 scopes 是否已申请
    │    └─ 开放平台 → 权限管理 → 搜索相关 scope 确认已勾选
    │
    ├─ 2. 检查是否发布/审批
    │    └─ 企业自建应用：管理员后台 → 应用管理 → 确认应用已审批通过
    │    └─ 第三方应用：确认已发布新版本 + 企业已安装
    │
    ├─ 3. 检查授权链接是否被点击
    │    └─ 管理员是否已打开授权链接并确认？
    │
    ├─ 4. 刷新 token
    │    └─ 重新获取 tenant_access_token 再重试
    │
    └─ 5. 以上都OK再查业务代码
```

---

## AI助手执行要点

当其他 AI 助手遇到飞书 Bot 权限报错时，使用以下提示词模板：

> 当飞书 Bot 接口报错缺少权限时，按以下顺序排查：
> 1. 确认开放平台已申请所需 scopes（检查权限管理列表）
> 2. 确认应用已发布且管理员已审批通过
> 3. 生成授权链接，引导管理员点击激活（授权链接不会绕过未申请的权限）
> 4. 授权后重新获取 token，再重试接口
> 5. 以上都确认无误后才修改业务代码

---

## 注意事项

- **不要盲目修改业务代码**：绝大多数权限报错都是配置问题，不是代码问题
- **授权链接不是万能的**：它只能激活已申请的权限，无法授予后台未申请的 scopes
- **token 刷新是必须的**：权限变更后旧 token 不会自动更新
- **企业自建 vs 第三方**：自建应用权限变更可能自动生效；第三方必须发布版本
