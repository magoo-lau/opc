# 前端测试策略文档

## 文档信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 技术栈 | Vue 3 + TypeScript + Vitest + Vue Test Utils |
| 作者 |  |
| 创建日期 |  |

## 1. 测试目标

- 保障核心业务流程正确性
- 保障组件渲染和交互符合预期
- 保障 composable 函数逻辑正确
- 保障工具函数输出正确
- TypeScript 类型安全（编译时保障）
- 回归测试防止功能退化

## 2. 测试范围

### 2.1 单元测试

| 测试对象 | 覆盖目标 | 优先级 |
|----------|----------|--------|
| 工具函数 (utils/) | 所有导出函数 | P0 |
| composables | 核心逻辑和返回值 | P0 |
| Pinia Stores | actions 和 getters | P1 |
| API 模块 (api/) | 请求参数和响应处理 | P1 |
| 通用组件 (components/) | props 渲染、事件触发 | P1 |

### 2.2 不做单元测试的部分

- 第三方库的功能
- 简单的页面包装组件
- 纯展示型静态页面
- 类型定义文件（由 TypeScript 编译保障）

## 3. 测试工具

| 工具 | 用途 |
|------|------|
| Vitest | 测试框架（Vite 原生，快速） |
| Vue Test Utils | Vue 组件测试工具 |
| @vue/test-utils | 组件挂载和交互 |
| msw / axios-mock-adapter | API 请求 Mock |

## 4. 测试编写规范

### 4.1 文件命名

```
src/utils/format.ts  →  tests/unit/utils/format.spec.ts
src/composables/useAuth.ts  →  tests/unit/composables/useAuth.spec.ts
src/components/common/AppButton.vue  →  tests/unit/components/common/AppButton.spec.ts
```

### 4.2 测试结构

```ts
describe('模块名称', () => {
  describe('函数/组件名称', () => {
    it('应该 [预期行为]', () => {
      // 准备（Arrange）
      const input = { ... }

      // 执行（Act）
      const result = functionToTest(input)

      // 断言（Assert）
      expect(result).toBe(expected)
    })
  })
})
```

### 4.3 composable 测试示例

```ts
import { describe, it, expect, beforeEach } from 'vitest'
import { useCounter } from '@/composables/useCounter'

describe('useCounter', () => {
  it('初始值为 0', () => {
    const { count } = useCounter()
    expect(count.value).toBe(0)
  })

  it('increment 增加计数', () => {
    const { count, increment } = useCounter()
    increment()
    expect(count.value).toBe(1)
  })

  it('支持自定义初始值', () => {
    const { count } = useCounter(10)
    expect(count.value).toBe(10)
  })
})
```

### 4.4 组件测试示例

```ts
import { describe, it, expect } from 'vitest'
import { shallowMount } from '@vue/test-utils'
import AppButton from '@/components/common/AppButton.vue'

describe('AppButton', () => {
  it('渲染默认插槽内容', () => {
    const wrapper = shallowMount(AppButton, {
      slots: { default: '点击' }
    })
    expect(wrapper.text()).toContain('点击')
  })

  it('点击时触发 click 事件', async () => {
    const wrapper = shallowMount(AppButton)
    await wrapper.trigger('click')
    expect(wrapper.emitted().click).toBeTruthy()
  })

  it('disabled 时不可点击', () => {
    const wrapper = shallowMount(AppButton, {
      props: { disabled: true }
    })
    expect(wrapper.classes()).toContain('is-disabled')
  })
})
```

### 4.5 工具函数测试示例

```ts
import { describe, it, expect } from 'vitest'
import { formatAmount, formatPhone } from '@/utils/format'

describe('formatAmount', () => {
  it('将分转换为元', () => {
    expect(formatAmount(1000)).toBe('10.00')
  })

  it('处理零值', () => {
    expect(formatAmount(0)).toBe('0.00')
  })

  it('处理负数', () => {
    expect(formatAmount(-500)).toBe('-5.00')
  })
})
```

## 5. 测试命令

```bash
# 运行所有测试
npm run test:unit

# 运行指定文件测试
npm run test:unit -- tests/unit/utils/format.spec.ts

# 查看覆盖率
npm run test:unit -- --coverage

# 监听模式
npm run test:unit -- --watch
```

## 6. 覆盖率要求

| 类型 | 最低覆盖率 |
|------|------------|
| 工具函数 | 90% |
| composables | 80% |
| Pinia Stores | 80% |
| 通用组件 | 70% |
| 整体 | 60% |

## 7. 持续集成

- 提交 PR 时自动运行测试
- 类型检查（type-check）通过
- 覆盖率低于阈值时构建失败
- 测试失败时禁止合并
