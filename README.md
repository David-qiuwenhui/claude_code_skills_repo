# Claude Code Skills 仓库

个人收藏的 Claude Code Agent Skills 集合，用于增强 AI 编程助手的能力。

## 📦 包含的仓库

### 1. Vercel Labs Skills

**仓库地址**: `vercel-labs-skills`

**官方源**: [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)

Vercel 官方维护的 Agent Skills 生态系统的 CLI 工具和核心技能集合。

#### 包含的 Skills

| Skill           | 说明                                                   |
| --------------- | ------------------------------------------------------ |
| **find-skills** | 交互式搜索和发现可用的技能，帮助用户找到他们需要的功能 |

---

### 2. Vue.js AI Skills

**仓库地址**: `vuejs-ai-skills`

**官方源**: [vuejs-ai/skills](https://github.com/vuejs-ai/skills)

专为 Vue 3 开发设计的 Agent Skills，涵盖 Vue 3 生态系统最佳实践。

#### 包含的 Skills

| Skill                              | 适用场景                             | 说明                                         |
| ---------------------------------- | ------------------------------------ | -------------------------------------------- |
| **vue-best-practices**             | Vue 3 + Composition API + TypeScript | 最佳实践、常见陷阱、SSR 指引、性能优化       |
| **vue-options-api-best-practices** | Options API (`data()`, `methods`)    | `this` 上下文、生命周期、TypeScript 集成     |
| **vue-router-best-practices**      | Vue Router 4                         | 导航守卫、路由参数、路由与组件生命周期       |
| **vue-pinia-best-practices**       | Pinia 状态管理                       | Store 设置、响应式、状态管理模式             |
| **vue-testing-best-practices**     | 编写组件或 E2E 测试                  | Vitest、Vue Test Utils、Playwright           |
| **vue-jsx-best-practices**         | Vue 中的 JSX                         | 与 React JSX 的语法差异                      |
| **vue-debug-guides**               | 调试 Vue 3 问题                      | 运行时错误、警告、异步错误处理、SSR 水合问题 |
| **create-adaptable-composable**    | 创建可复用的 Composables             | `MaybeRef`/`MaybeRefOrGetter` 输入模式       |

## 🚀 安装使用

### 安装单个仓库的 Skills

```bash
# 安装 Vercel Labs Skills
npx skills add ./vercel-labs-skills

# 安装 Vue.js AI Skills
npx skills add ./vuejs-ai-skills
```

### 安装特定 Skill

```bash
# 安装 Vue 最佳实践技能
npx skills add ./vuejs-ai-skills --skill vue-best-practices

# 安装多个技能
npx skills add ./vuejs-ai-skills --skill vue-best-practices --skill vue-router-best-practices
```

### 全局安装

```bash
# 全局安装，使所有项目可用
npx skills add ./vuejs-ai-skills -g
```

### 列出可用技能

```bash
# 列出仓库中的所有技能（不安装）
npx skills add ./vuejs-ai-skills --list
```

## 📋 常用命令

| 命令                         | 说明                         |
| ---------------------------- | ---------------------------- |
| `npx skills list`            | 列出已安装的技能             |
| `npx skills find [query]`    | 交互式搜索或按关键词搜索技能 |
| `npx skills remove [skills]` | 卸载已安装的技能             |
| `npx skills check`           | 检查技能更新                 |
| `npx skills update`          | 更新所有已安装的技能         |

## 💡 使用建议

1. **Vue 开发**: 安装 `vuejs-ai-skills` 中的所有技能，获得完整的 Vue 3 开发支持
2. **技能发现**: 使用 `find-skills` 来探索和发现新的可用技能
3. **明确触发**: 在提示词前加上 "use vue skill" 可以更可靠地触发相应技能

```
使用 vue 技能，创建一个 todo 应用
```

## 🔗 相关资源

- [Agent Skills 规范](https://agentskills.io)
- [Claude Code Skills 文档](https://code.claude.com/docs/en/skills)
- [Skills 目录](https://skills.sh)

## 📄 许可证

各仓库遵循其原有的许可证：

- Vercel Labs Skills: MIT
- Vue.js AI Skills: MIT
