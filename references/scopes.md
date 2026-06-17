# 飞书 Bot 常用 Scopes 完整列表

## 消息相关（IM）
| Scope | 说明 |
|-------|------|
| `im:message` | 读取消息 |
| `im:message:send_as_bot` | 发送消息 |
| `im:message:reply` | 回复消息 |
| `im:message:update` | 更新消息 |
| `im:message.p2p_msg:readonly` | 读取单聊消息 |
| `im:message.group_at_msg:readonly` | 读取群聊中@机器人的消息 |

## 群聊相关
| Scope | 说明 |
|-------|------|
| `im:chat:readonly` | 获取群信息（只读） |
| `im:chat:update` | 更新群信息 |
| `im:chat.member:bot:add` | 添加机器人到群 |
| `im:chat.member:bot:delete` | 从群中移除机器人 |

## 多维表格（Bitable）
| Scope | 说明 |
|-------|------|
| `bitable:app` | 访问多维表格应用 |
| `bitable:app:readonly` | 只读访问多维表格应用 |
| `bitable:record:read` | 读取多维表格记录 |
| `bitable:record:write` | 写入多维表格记录 |
| `bitable:field:read` | 读取多维表格字段 |
| `bitable:field:write` | 写入多维表格字段 |
| `bitable:table:readonly` | 只读访问多维表格表格 |

## 云文档（Docs）
| Scope | 说明 |
|-------|------|
| `docx:document:readonly` | 只读文档 |
| `docx:document` | 读写文档 |
| `docx:document.element:read` | 读取文档元素 |
| `sheet:spreadsheet:readonly` | 只读电子表格 |
| `sheet:spreadsheet` | 读写电子表格 |
| `mindnote:document:readonly` | 只读思维导图 |
| `mindnote:document` | 读写思维导图 |

## 百科（Wiki）
| Scope | 说明 |
|-------|------|
| `wiki:space:readonly` | 只读知识库空间 |
| `wiki:space:write` | 读写知识库空间 |
| `wiki:node:readonly` | 只读知识库节点 |
| `wiki:node:write` | 读写知识库节点 |

## 日历
| Scope | 说明 |
|-------|------|
| `calendar:calendar:readonly` | 只读日历 |
| `calendar:calendar:write` | 读写日历 |
| `calendar:event:readonly` | 只读日历事件 |
| `calendar:event:create` | 创建日历事件 |
| `calendar:event:update` | 更新日历事件 |
| `calendar:event:delete` | 删除日历事件 |

## 通讯录
| Scope | 说明 |
|-------|------|
| `contact:user.base:readonly` | 只读用户基本信息 |
| `contact:user.employee_id:readonly` | 只读用户工号 |
| `contact:user:readonly` | 只读用户完整信息 |
| `contact:department:readonly` | 只读部门信息 |

## 审批
| Scope | 说明 |
|-------|------|
| `approval:instance:create` | 创建审批实例 |
| `approval:approval:readonly` | 只读审批定义 |
| `approval:task:readonly` | 只读审批任务 |

## 任务（Todo）
| Scope | 说明 |
|-------|------|
| `task:task:readonly` | 只读任务 |
| `task:task:create` | 创建任务 |
| `task:task:update` | 更新任务 |
| `task:task.v2:readonly` | 只读任务 v2 |
| `task:task.v2:create` | 创建任务 v2 |

## 云空间（Drive）
| Scope | 说明 |
|-------|------|
| `drive:drive:readonly` | 只读云空间 |
| `drive:drive:write` | 读写云空间 |
| `drive:file:readonly` | 只读文件 |
| `drive:file:write` | 读写文件 |
| `drive:folder:readonly` | 只读文件夹 |
| `drive:folder:write` | 读写文件夹 |

## 基础应用权限
| Scope | 说明 |
|-------|------|
| `base:app` | 基础应用权限 |
| `base:app:readonly` | 只读基础应用信息 |
