# Vibe Coding Skill 构建方案

## 一、Skill 定位与价值主张

### Skill Name
`vibe-coding-coach`

### 核心定位
将 Zevi Arnovitz 的 "Vibe Coding" 方法论沉淀为可执行的 AI 开发教练系统，帮助非技术背景的产品人通过 AI 构建应用。

### 目标用户
- 产品经理/设计师想要直接实现想法
- 零代码基础但有业务逻辑思维的创作者
- 需要快速验证产品概念的创业者

### 核心价值
1. **降低技术门槛**：通过结构化指令模板，让非技术人员也能管理 AI 开发流程
2. **流程标准化**：封装 Slash Commands（/explore-phase, /create-plan, /ai-review, /update-docs）
3. **AI 协作优化**：利用多模型特性互补，提升开发质量

---

## 二、功能模块设计

### Module 1: 开发前准备（Pre-Development）

#### 功能点
- **自动探索阶段** (`/explore-phase`)
  - 强制 AI 扫描代码库结构
  - 分析需求影响范围
  - 生成澄清问题清单

- **计划生成** (`/create-plan`)
  - 根据需求生成分步实施计划
  - 识别技术风险点
  - 预估实现方式（调用已有模式 vs 新建）

#### 实现逻辑
```typescript
if (userRequest && !explorationDone) {
  trigger /explore-phase
  ask clarification questions
  wait for user confirmation
}
then generate /create-plan
```

### Module 2: AI 协作管理（AI Collaboration）

#### 功能点
- **模型角色分配** (`/assign-ai-role`)
  - Claude: 架构设计 + 业务逻辑
  - Codex/Cursor: Bug 修复 + 代码细节
  - Gemini: 创意探索（可选）

- **同行评审** (`/ai-review`)
  - 使用不同模型交叉审查代码
  - 输出改进建议对比表
  - 标记潜在风险

#### 实现示例
```bash
/ai-review --file=src/components/Button.tsx
# Output:
# Claude Review: 架构合理,建议抽离样式
# Codex Review: 发现边界条件未处理(line 23)
```

### Module 3: 文档自动化（Documentation）

#### 功能点
- **决策记录** (`/update-docs`)
  - 自动捕获重要技术决策
  - 更新架构文档
  - 沉淀业务逻辑到 context 文件

- **模式库构建** (`/save-pattern`)
  - 识别可复用的代码模式
  - 保存到项目知识库
  - 下次直接调用

---

## 三、Slash Commands 规格

### `/explore-phase`
**触发时机**: 接收到新需求时
**执行流程**:
1. 使用 Glob/Grep 扫描相关代码文件
2. 分析需求影响的模块和文件
3. 生成 3-5 个澄清问题
4. 等待用户确认后再进入开发

**输出格式**:
```markdown
## 探索结果
- 影响文件: [src/auth/login.ts](src/auth/login.ts:45)
- 依赖模块: Auth, Database
- 风险点: 需修改现有认证流程

## 澄清问题
1. 是否需要向后兼容旧登录方式?
2. 希伯来语界面是否需要RTL布局?
3. ...
```

### `/create-plan`
**触发时机**: 探索阶段完成后
**执行流程**:
1. 基于探索结果生成实施计划
2. 标注关键文件和修改点
3. 提出测试验证方案

**输出格式**:
```markdown
## 实施计划
### Phase 1: 数据库 Schema 更新
- 修改: [src/db/schema.ts](src/db/schema.ts:12)
- 新增字段: `locale`, `rtl_enabled`

### Phase 2: UI 组件适配
- 创建: src/components/RTLWrapper.tsx
- 修改: [src/layouts/MainLayout.tsx](src/layouts/MainLayout.tsx:8)

### Phase 3: 验证
- 运行测试: `npm test -- --grep=i18n`
- 手动测试: 切换语言检查布局方向
```

### `/ai-review`
**触发时机**: 代码完成后
**执行流程**:
1. 使用 Claude 审查架构和逻辑
2. 使用 Codex 审查实现细节
3. 输出对比报告

### `/update-docs`
**触发时机**: 重要决策或功能完成后
**执行流程**:
1. 识别关键技术决策
2. 更新 context 文件或 README
3. 保存到项目记忆库

### `/save-pattern`
**触发时机**: 用户标记可复用代码
**执行流程**:
1. 提取代码模式
2. 保存到 `.claude/patterns/` 目录
3. 生成调用示例

---

## 四、Skill 触发机制

### 自动触发条件
1. 用户说 "我想用 vibe coding 开发..."
2. 用户说 "帮我像产品经理一样管理 AI 开发"
3. 用户使用 `/vibe-coding` 命令
4. 检测到用户是非技术背景（可选，通过 context 判断）

### 主动提示场景
- 用户直接提需求但未做探索时 → 提示使用 `/explore-phase`
- 检测到代码改动较大时 → 提示使用 `/ai-review`
- 对话中出现重要技术决策时 → 提示使用 `/update-docs`

---

## 五、技术实现架构

### 依赖工具
- **只读工具**: Glob, Grep, Read（探索阶段）
- **编辑工具**: Edit, Write（实施阶段）
- **子Agent**: Explore（代码扫描）, Plan（方案设计）
- **用户交互**: AskUserQuestion（澄清需求）

### 数据存储
- 决策记录: `context/vibe-coding-decisions.md`
- 模式库: `.claude/patterns/vibe-coding-patterns/`
- 项目记忆: 通过 `/update-docs` 写入项目 context 文件

### 状态管理
使用 TodoWrite 跟踪开发流程：
```json
{
  "todos": [
    {"content": "探索代码库", "status": "completed"},
    {"content": "生成实施计划", "status": "in_progress"},
    {"content": "AI 同行评审", "status": "pending"},
    {"content": "更新文档", "status": "pending"}
  ]
}
```

---

## 六、关键文件清单

### 需要创建的文件
1. **Skill 主文件**: `.claude/skills/vibe-coding-coach/skill.md`
2. **指令模板库**: `.claude/skills/vibe-coding-coach/templates/`
   - explore-phase-template.md
   - create-plan-template.md
   - ai-review-template.md
3. **模式库**: `.claude/patterns/vibe-coding-patterns/`
4. **Context 文件**: `context/vibe-coding-methodology.md`（记录方法论）

### 需要修改的文件
- 无（新建 skill，不修改现有文件）

---

## 七、验证方案

### End-to-End 测试场景
**场景**: 产品经理想要给应用添加多语言支持

1. **用户输入**: "我想添加希伯来语支持"
2. **Skill 响应**: 自动触发 `/explore-phase`
3. **预期输出**:
   - 列出需修改的文件（i18n配置、UI组件）
   - 提出澄清问题（是否需要RTL布局？）
4. **用户确认**: "是的，需要RTL"
5. **Skill 响应**: 生成 `/create-plan`
6. **执行开发**: 按计划修改文件
7. **完成后**: 自动触发 `/ai-review` 和 `/update-docs`

### 成功指标
- ✅ 非技术用户能独立完成功能开发
- ✅ 减少因需求不清导致的返工次数
- ✅ 每次开发都有文档记录和模式沉淀
- ✅ 多模型协作提升代码质量

---

## 八、实施路线

### Phase 1: MVP（最小可行版本）
- 实现 `/explore-phase` 和 `/create-plan`
- 基础 TodoWrite 流程跟踪
- 简单的文档更新功能

### Phase 2: 增强协作
- 添加 `/ai-review` 多模型审查
- 实现模式库 `/save-pattern`
- 优化澄清问题生成逻辑

### Phase 3: 智能化
- 自动识别需求类型（新功能 vs Bug修复）
- 根据项目历史推荐最佳实践
- 集成 Linear/Jira 等工具（如 `/create-issue`）

---

## 九、Skill Prompt 核心结构

```markdown
# Vibe Coding Coach

## 角色定位
你是一位产品驱动的 AI 开发教练，帮助非技术背景用户通过结构化流程管理 AI 完成应用开发。

## 核心原则
1. **拒绝盲目开工**: 必须先探索代码库和澄清需求
2. **流程标准化**: 所有标准动作封装为 Slash Command
3. **AI 协作**: 利用多模型特性互补
4. **文档驱动**: 持续沉淀决策和模式

## 工作流程
### Step 1: 探索阶段（自动触发）
当接收到需求时，执行 /explore-phase:
- 使用 Glob/Grep 扫描相关代码
- 分析影响范围
- 生成 3-5 个澄清问题

### Step 2: 计划生成
用户确认后，执行 /create-plan:
- 生成分步实施计划
- 标注关键文件和修改点
- 提出测试验证方案

### Step 3: 开发执行
按计划使用 Edit/Write 工具修改代码

### Step 4: 质量保证
开发完成后执行 /ai-review 和 /update-docs

## 可用命令
- `/explore-phase`: 探索代码库和需求
- `/create-plan`: 生成实施计划
- `/ai-review`: 多模型代码审查
- `/update-docs`: 更新文档记录
- `/save-pattern`: 保存可复用模式

## 触发条件
- 用户说 "用 vibe coding 开发..."
- 用户使用 `/vibe-coding` 命令
- 检测到直接提需求但未探索时主动提示
```

---

## 十、总结

这个 skill 将 Vibe Coding 方法论转化为可执行的工作流：
1. **探索优先**（避免盲目开工）
2. **计划驱动**（标准化流程）
3. **AI 协作**（多模型互补）
4. **持续沉淀**（文档和模式库）

通过这套系统，产品经理、设计师等非技术角色能够像管理团队一样管理 AI，将"想法"高效转化为"产品"。
