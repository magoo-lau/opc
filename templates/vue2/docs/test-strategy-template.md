# 前端测试策略文档

## 文档信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 技术栈 | Vue 2 + Jest + Vue Test Utils |
| 作者 |  |
| 创建日期 |  |

## 1. 测试目标

- 保障核心业务流程正确性
- 保障组件渲染和交互符合预期
- 保障工具函数输出正确
- 回归测试防止功能退化

## 2. 测试范围

### 2.1 单元测试

| 测试对象 | 覆盖目标 | 优先级 |
|----------|----------|--------|
| 工具函数 (utils/) | 所有导出函数 | P0 |
| API 模块 (api/) | 请求参数和响应处理 | P1 |
| Vuex Store | mutations 和 actions | P1 |
| 通用组件 (components/) | props 渲染、事件触发 | P1 |
| 过滤器 (filters/) | 输入输出映射 | P2 |

### 2.2 不做单元测试的部分

- 第三方库的功能
- 简单的页面包装组件
- 纯展示型静态页面

## 3. 测试工具

| 工具 | 用途 |
|------|------|
| Jest | 测试框架 |
| Vue Test Utils | Vue 组件测试工具 |
| axios-mock-adapter | API 请求 Mock |

## 4. 测试编写规范

### 4.1 文件命名

```
src/utils/format.js  →  tests/unit/utils/format.spec.js
src/components/common/AppButton.vue  →  tests/unit/components/common/AppButton.spec.js
```

### 4.2 测试结构

```js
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

### 4.3 组件测试示例

```js
import { shallowMount } from '@vue/test-utils'
import AppButton from '@/components/common/AppButton.vue'

describe('AppButton', () => {
  it('渲染默认插槽内容', () => {
    const wrapper = shallowMount(AppButton, {
      slots: { default: '点击' }
    })
    expect(wrapper.text()).toContain('点击')
  })

  it('点击时触发 click 事件', () => {
    const wrapper = shallowMount(AppButton)
    wrapper.trigger('click')
    expect(wrapper.emitted().click).toBeTruthy()
  })

  it('disabled 时不可点击', () => {
    const wrapper = shallowMount(AppButton, {
      propsData: { disabled: true }
    })
    expect(wrapper.classes()).toContain('is-disabled')
  })
})
```

### 4.4 工具函数测试示例

```js
import { formatAmount, formatPhone } from '@/utils/format'

describe('formatAmount', () => {
  it('将分转换为元', () => {
    expect(formatAmount(1000)).toBe('10.00')
  })

  it('处理零值', () => {
    expect(formatAmount(0)).toBe('0.00')
  })
})
```

## 5. 测试命令

```bash
# 运行所有测试
npm run test:unit

# 运行指定文件测试
npm run test:unit -- tests/unit/utils/format.spec.js

# 查看覆盖率
npm run test:unit -- --coverage

# 监听模式
npm run test:unit -- --watch
```

## 6. 覆盖率要求

| 类型 | 最低覆盖率 |
|------|------------|
| 工具函数 | 90% |
| 通用组件 | 70% |
| Vuex Store | 80% |
| 整体 | 60% |

## 7. 持续集成

- 提交 PR 时自动运行测试
- 覆盖率低于阈值时构建失败
- 测试失败时禁止合并
