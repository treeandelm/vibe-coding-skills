# Explore Phase Template

> 待实现：探索阶段指令模板

## 目标
强制 AI 在开始开发前：
1. 扫描相关代码文件
2. 分析需求影响范围
3. 生成澄清问题清单
4. 等待用户确认

## 预期输出格式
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

## 实现提示
使用 Glob/Grep 工具扫描代码库，结合 AskUserQuestion 生成澄清问题。
