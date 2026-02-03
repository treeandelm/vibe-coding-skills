# Vibe Coding Skills

> 将 Vibe Coding 方法论沉淀为可执行的 Claude Code Skills

## 📚 项目简介

本项目基于 Meta 产品经理 Zevi Arnovitz 的 "Vibe Coding" 理念，将其 AI 驱动的开发方法论转化为结构化的 Claude Code Skill 系统。

### 核心理念
**Vibe Coding（氛围编程）**: 无需学习代码语法，通过想法、审美和逻辑指令 AI 实现功能。

## 🎯 目标用户

- 产品经理/设计师想要直接实现想法
- 零代码基础但有业务逻辑思维的创作者
- 需要快速验证产品概念的创业者

## ✨ 核心特性

### 4 个核心 Slash Commands

1. **`/explore-phase`** - 探索阶段
   - 自动扫描代码库结构
   - 分析需求影响范围
   - 生成澄清问题清单

2. **`/create-plan`** - 计划生成
   - 生成分步实施计划
   - 标注关键文件和修改点
   - 提出测试验证方案

3. **`/ai-review`** - AI 同行评审
   - 使用多模型交叉审查代码
   - 输出改进建议对比表
   - 标记潜在风险

4. **`/update-docs`** - 文档自动化
   - 自动捕获重要技术决策
   - 更新架构文档
   - 沉淀业务逻辑到 context 文件

## 📂 项目结构

```
vibe-coding-skills/
├── README.md                          # 项目说明
├── docs/
│   ├── skill-building-guide.md        # Skill 构建完整方案
│   └── vibe-coding-case-study.md     # Zevi Arnovitz 原始案例研究
└── skills/
    └── vibe-coding-coach/
        ├── skill.md                    # Skill 主文件（待实现）
        └── templates/                  # 指令模板库（待实现）
            ├── explore-phase-template.md
            ├── create-plan-template.md
            └── ai-review-template.md
```

## 🚀 快速开始

### 安装 Skill（未来实现）
```bash
# 克隆仓库
git clone https://github.com/treeandelm/vibe-coding-skills.git

# 复制 skill 到 Claude Code 目录
cp -r skills/vibe-coding-coach ~/.claude/skills/
```

### 使用方式
```bash
# 启动 Vibe Coding 开发流程
/vibe-coding

# 或者在对话中说
"我想用 vibe coding 开发一个功能..."
```

## 📖 文档

- [Skill 构建完整方案](docs/skill-building-guide.md) - 详细的技术设计文档
- [Vibe Coding 案例研究](docs/vibe-coding-case-study.md) - Zevi Arnovitz 的实践总结

## 🛠️ 开发路线

### Phase 1: MVP（最小可行版本）
- [ ] 实现 `/explore-phase` 和 `/create-plan`
- [ ] 基础 TodoWrite 流程跟踪
- [ ] 简单的文档更新功能

### Phase 2: 增强协作
- [ ] 添加 `/ai-review` 多模型审查
- [ ] 实现模式库 `/save-pattern`
- [ ] 优化澄清问题生成逻辑

### Phase 3: 智能化
- [ ] 自动识别需求类型（新功能 vs Bug 修复）
- [ ] 根据项目历史推荐最佳实践
- [ ] 集成 Linear/Jira 等工具

## 💡 核心方法论

### 4 大核心原则

1. **拒绝盲目开工** - 必须先探索代码库和澄清需求
2. **流程标准化** - 所有标准动作封装为 Slash Command
3. **AI 协作** - 利用多模型特性互补
4. **文档驱动** - 持续沉淀决策和模式

### AI 模型角色分配

- **Claude**: CTO - 架构设计 + 业务逻辑
- **Codex/Cursor**: 最强码农 - Bug 修复 + 代码细节
- **Gemini**: 疯狂科学家 - 创意探索（需严格把控风险）

## 🎓 适用场景

### ✅ 适合场景
- 产品经理想要快速验证技术可行性
- 设计师想要将原型直接转化为可运行代码
- 创业者需要快速构建 MVP
- 非技术背景但有清晰业务逻辑的人

### ❌ 不适合场景
- 需要深度优化性能的底层系统
- 复杂的算法实现
- 需要精细控制的安全关键系统

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 License

MIT

## 🙏 致谢

- 感谢 Zevi Arnovitz 分享的 Vibe Coding 实践经验
- 感谢 Anthropic 提供的 Claude Code 工具

---

**让每个有想法的人都能成为构建者** ✨
