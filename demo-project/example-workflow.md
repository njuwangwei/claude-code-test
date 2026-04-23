# 双技能协作示例：开发用户认证系统

## 场景
开发一个完整的用户认证系统，包含注册、登录、JWT token 管理。

## 工作流程演示

### 阶段1：架构设计（brainstorming）

**触发**: 用户说"我要开发一个用户认证系统"

**Claude 判断**: 这是复杂功能，需要架构设计 → 使用 `superpowers:brainstorming`

**执行**:
```
/skill superpowers:brainstorming
```

**输出文件**: `docs/superpowers/specs/2026-04-13-auth-system-design.md`

内容示例:
```markdown
# 用户认证系统设计

## 概述
实现基于 JWT 的用户认证系统，支持注册、登录、token 刷新。

## 架构决策
- **认证方式**: JWT + httpOnly Cookie
- **密码加密**: bcrypt (10 rounds)
- **Token 策略**: Access token (15min) + Refresh token (7days)

## 接口设计
- POST /api/auth/register - 用户注册
- POST /api/auth/login - 用户登录
- POST /api/auth/refresh - 刷新 token
- POST /api/auth/logout - 登出

## 数据模型
- User: id, email, passwordHash, createdAt
- RefreshToken: id, userId, token, expiresAt

## 安全考虑
- CSRF 保护
- Rate limiting
- 密码强度验证
```

**用户评审**: "设计看起来不错，开始实现吧"

---

### 阶段2：执行规划（planning-with-files）

**触发**: 设计评审通过后

**Claude 判断**: 可以开始执行 → 使用 `planning-with-files`

**执行**:
```
/planning-with-files:plan "实现JWT认证系统"
```

**创建文件**:

#### task_plan.md
```markdown
# Task Plan: 实现JWT认证系统

**Created:** 2026-04-13
**Status:** IN PROGRESS
**Design Doc:** docs/superpowers/specs/2026-04-13-auth-system-design.md

## 参考设计
基于设计文档: [认证系统设计](./docs/superpowers/specs/2026-04-13-auth-system-design.md)

## 成功标准
- [ ] 用户注册功能正常
- [ ] 用户登录返回 JWT
- [ ] Token 刷新机制工作
- [ ] 登出清除 token
- [ ] 密码加密安全
- [ ] 通过安全测试

## Phases

### Phase 1: 数据库设计
**Status:** IN PROGRESS

- [ ] 创建 User 表
- [ ] 创建 RefreshToken 表
- [ ] 添加数据库索引
- [ ] 测试数据库连接

### Phase 2: 核心API实现
**Status:** NOT STARTED

- [ ] 实现注册接口
- [ ] 实现登录接口
- [ ] 实现密码加密
- [ ] 实现 JWT 生成

### Phase 3: Token管理
**Status:** NOT STARTED

- [ ] 实现 token 刷新
- [ ] 实现登出功能
- [ ] 实现 token 验证中间件

### Phase 4: 前端集成
**Status:** NOT STARTED

- [ ] 创建登录页面
- [ ] 创建注册页面
- [ ] 添加 API 调用
- [ ] 处理 token 存储

### Phase 5: 测试与优化
**Status:** NOT STARTED

- [ ] 单元测试
- [ ] 集成测试
- [ ] 安全测试
- [ ] 性能优化

## Notes
- 参考设计文档中的接口定义
- 使用 bcrypt 进行密码加密
- Token 过期时间: Access 15min, Refresh 7days
```

#### findings.md
```markdown
# Findings: JWT认证系统实现

## 2026-04-13

### 发现1: Next.js 14 Route Handler 中 cookies() 是异步的
**Context**: 实现登录接口时
**Issue**: 尝试同步设置 cookie 失败
**Solution**: 
```typescript
const cookieStore = await cookies()
cookieStore.set('token', jwt, { httpOnly: true })
```
**Reference**: Next.js 14 docs

### 发现2: bcrypt 在 Edge Runtime 中不可用
**Context**: 尝试在 middleware 中验证密码
**Issue**: Edge Runtime 不支持原生模块
**Solution**: 仅在 Node.js runtime 中使用 bcrypt，middleware 只做 token 验证

### 发现3: Prisma 的 @unique 约束会自动创建索引
**Context**: 设计 User 表时
**Finding**: email 字段标记 @unique 后，不需要额外添加索引
```

#### progress.md
```markdown
# Progress Log: JWT认证系统

## 2026-04-13 14:00
**Session Start**: 开始实现认证系统
**Current Phase**: Phase 1 - 数据库设计
**Status**: 进行中

## 2026-04-13 14:30
**Completed**: 
- [x] 创建 User 表
- [x] 创建 RefreshToken 表
**Issue**: 发现 Prisma 的 @unique 自动创建索引，简化了设计
**Next**: 测试数据库连接

## 2026-04-13 15:00
**Completed**:
- [x] 数据库连接测试通过
**Phase 1 Status**: ✅ COMPLETE
**Next**: Phase 2 - 核心API实现
```

---

### 阶段3：执行与追踪

**执行过程**:
1. Claude 读取 `task_plan.md` 了解当前阶段
2. 执行具体步骤
3. 记录发现到 `findings.md`
4. 更新进度到 `progress.md`

**Hooks 自动触发**:
- **PreToolUse**: "当前在 Phase 2，执行登录接口实现"
- **PostToolUse**: "已修改 auth.ts，记得更新 progress.md"
- **Stop**: "Phase 2 完成 2/3，还有 token 刷新待实现"

---

## 文件关系图

```
demo-project/
├── docs/superpowers/specs/
│   └── 2026-04-13-auth-system-design.md  ← brainstorming 输出
│                                           (架构决策、技术选型)
│
├── task_plan.md                           ← planning-with-files
│   引用: [设计文档](./docs/...)
│   内容: 执行步骤、阶段划分
│
├── findings.md                            ← planning-with-files
│   内容: 实现中发现的问题和解决方案
│
├── progress.md                            ← planning-with-files
│   内容: 每日进度、完成情况
│
└── src/
    └── ... (实际代码)
```

---

## 对比：如果只用一种技能

### 只用 brainstorming
- ✅ 有详细设计文档
- ❌ 没有执行跟踪
- ❌ 发现的问题散落在对话中
- ❌ 下次会话忘记当前进度

### 只用 planning-with-files
- ✅ 有执行计划
- ✅ 跟踪进度
- ❌ 缺少前期架构思考
- ❌ 可能技术选型不当

### 两者结合
- ✅ 架构清晰（brainstorming）
- ✅ 执行有序（planning-with-files）
- ✅ 知识沉淀（findings.md）
- ✅ 进度可视（progress.md）

---

## 命令速查

| 阶段 | 命令 | 输出 |
|------|------|------|
| 架构设计 | `/skill superpowers:brainstorming` | `docs/superpowers/specs/*.md` |
| 执行规划 | `/planning-with-files:plan` | `task_plan.md` + `findings.md` + `progress.md` |
| 查看进度 | `/planning-with-files:status` | 进度报告 |

---

## 总结

**协作模式**:
1. **复杂功能** → 先用 brainstorming 做架构设计
2. **设计通过** → 再用 planning-with-files 做执行规划
3. **日常开发** → 直接用 planning-with-files
4. **所有项目** → 保留 findings.md 积累知识
