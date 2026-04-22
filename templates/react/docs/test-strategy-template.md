# 测试策略文档

## 基本信息

| 项目 | 内容 |
|------|------|
| 项目名称 |  |
| 文档版本 |  |
| 作者 |  |
| 创建日期 |  |

## 1. 测试工具

| 工具 | 用途 |
|------|------|
| Vitest | 单元测试运行器 |
| React Testing Library | 组件测试 |
| MSW (Mock Service Worker) | API Mock |
| Playwright / Cypress | E2E 测试 |

## 2. 测试分层

```
        ┌──────────┐
        │  E2E 测试  │  少量，覆盖核心流程
        ├──────────┤
        │ 集成测试    │  适量，覆盖组件交互
        ├──────────┤
        │  单元测试    │  大量，覆盖工具函数和逻辑
        └──────────┘
```

### 2.1 单元测试

覆盖范围：
- 工具函数（utils/）
- 自定义 Hook（hooks/）
- 状态管理逻辑（stores/）
- 数据转换函数

### 2.2 集成测试

覆盖范围：
- 组件渲染和交互
- 表单提交和校验
- React Query 数据获取
- 路由导航

### 2.3 E2E 测试

覆盖范围：
- 核心用户流程（登录、注册、核心操作）
- 关键业务路径

## 3. 测试规范

### 3.1 文件组织

```
src/
├── utils/
│   ├── format.ts
│   └── format.test.ts          # 单元测试与源文件同目录
├── components/
│   └── Button.tsx
│   └── Button.test.tsx
└── __tests__/                   # 集成/E2E 测试
    └── integration/
```

### 3.2 命名规范

```typescript
describe('模块名', () => {
  describe('函数/组件名', () => {
    it('应该 [预期行为] 当 [条件]', () => {
      // ...
    });
  });
});
```

### 3.3 测试结构（AAA 模式）

```typescript
it('应该在点击时调用 onClick', () => {
  // Arrange（准备）
  const handleClick = vi.fn();
  render(<Button onClick={handleClick}>点击</Button>);

  // Act（执行）
  fireEvent.click(screen.getByText('点击'));

  // Assert（断言）
  expect(handleClick).toHaveBeenCalledTimes(1);
});
```

## 4. 示例

### 4.1 工具函数测试

```typescript
// utils/format.test.ts
import { describe, it, expect } from 'vitest';
import { formatDate, formatCurrency } from './format';

describe('formatDate', () => {
  it('应该格式化 ISO 日期字符串', () => {
    expect(formatDate('2024-01-15T00:00:00Z')).toBe('2024/1/15');
  });
});

describe('formatCurrency', () => {
  it('应该格式化金额', () => {
    expect(formatCurrency(100)).toBe('¥100.00');
  });
});
```

### 4.2 Hook 测试

```typescript
// hooks/useDebounce.test.ts
import { describe, it, expect, vi } from 'vitest';
import { renderHook, act } from '@testing-library/react';
import { useDebounce } from './useDebounce';

describe('useDebounce', () => {
  it('应该延迟更新值', () => {
    vi.useFakeTimers();
    const { result, rerender } = renderHook(
      ({ value }) => useDebounce(value, 500),
      { initialProps: { value: 'hello' } }
    );

    expect(result.current).toBe('hello');

    rerender({ value: 'world' });
    expect(result.current).toBe('hello');

    act(() => vi.advanceTimersByTime(500));
    expect(result.current).toBe('world');

    vi.useRealTimers();
  });
});
```

### 4.3 组件测试

```typescript
// components/ui/Button.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('应该渲染子元素', () => {
    render(<Button>点击我</Button>);
    expect(screen.getByText('点击我')).toBeInTheDocument();
  });

  it('应该在 loading 时禁用按钮', () => {
    render(<Button loading>提交</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });

  it('应该处理点击事件', () => {
    const onClick = vi.fn();
    render(<Button onClick={onClick}>点击</Button>);
    fireEvent.click(screen.getByText('点击'));
    expect(onClick).toHaveBeenCalled();
  });
});
```

## 5. 覆盖率目标

| 类型 | 目标覆盖率 |
|------|------------|
| 工具函数 | 90%+ |
| 自定义 Hook | 80%+ |
| UI 组件 | 70%+ |
| 整体 | 80%+ |

## 6. CI 集成

```yaml
# 在 CI 中运行测试
- name: 运行测试
  run: npm run test -- --coverage

- name: 检查覆盖率
  run: npm run test -- --coverage --threshold
```
