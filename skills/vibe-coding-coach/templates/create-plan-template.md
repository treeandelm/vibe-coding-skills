# Create Plan Template

> 待实现：计划生成指令模板

## 目标
基于探索结果生成分步实施计划，包括：
1. 关键文件和修改点
2. 实施步骤
3. 测试验证方案

## 预期输出格式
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

## 实现提示
使用 TodoWrite 工具跟踪实施进度，结合 Plan 子 Agent 生成结构化计划。
