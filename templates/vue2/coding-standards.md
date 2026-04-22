# Vue2 编码规范

## 基本原则

- 遵循 [Vue.js 2 官方风格指南](https://v2.cn.vuejs.org/v2/style-guide/)（优先级 A 和 B 规则为强制要求）
- 使用 Vue CLI 作为项目脚手架
- 使用 ESLint + Prettier 进行代码格式化和静态检查

## 命名规范

| 类型 | 规则 | 示例 |
|------|------|------|
| 组件文件名 | PascalCase | `UserProfile.vue`、`SearchBar.vue` |
| 注册组件名 | PascalCase | `components: { UserProfile }` |
| props / data / methods / computed | camelCase | `userName`、`fetchList()`、`totalCount` |
| 事件名 | kebab-case | `@item-click`、`@update-data` |
| 路由路径 | kebab-case | `/user-profile`、`/order-list` |
| 常量 | UPPER_SNAKE_CASE | `MAX_COUNT`、`API_BASE_URL` |

## SFC 结构顺序

每个 `.vue` 文件严格遵循以下顺序：

```vue
<template>
  <!-- 模板内容 -->
</template>

<script>
// 逻辑内容
</script>

<style scoped>
/* 样式内容 */
</style>
```

禁止出现 `<style>` 不加 `scoped` 的情况（全局样式统一放在 `src/styles/` 中）。

## 核心规则

### data 必须是函数

```js
// 正确
export default {
  data() {
    return {
      list: [],
      loading: false
    }
  }
}

// 错误 - 会导致组件实例共享状态
export default {
  data: {
    list: []
  }
}
```

### Props 定义必须有 type 和默认值

```js
// 正确
props: {
  title: {
    type: String,
    required: true
  },
  size: {
    type: Number,
    default: 10
  },
  items: {
    type: Array,
    default: () => []
  },
  config: {
    type: Object,
    default: () => ({})
  }
}

// 错误 - 缺少类型和默认值
props: ['title', 'size']
```

### 使用 computed 替代复杂模板逻辑

```js
// 正确 - 逻辑放在 computed 中
computed: {
  filteredList() {
    return this.list.filter(item => item.active)
  },
  hasResult() {
    return this.filteredList.length > 0
  }
}
```

```vue
<!-- 错误 - 模板中包含复杂逻辑 -->
<div v-for="item in list.filter(i => i.active)" :key="item.id">
```

### v-for 必须有 :key

```vue
<!-- 正确 -->
<div v-for="item in list" :key="item.id">{{ item.name }}</div>

<!-- 错误 - 缺少 :key -->
<div v-for="item in list">{{ item.name }}</div>

<!-- 错误 - 使用 index 作为 key（仅纯展示列表可用） -->
<div v-for="(item, index) in list" :key="index">{{ item.name }}</div>
```

## 状态管理

- 使用 Vuex 管理全局状态
- Store 按功能模块拆分到 `store/modules/` 目录
- 组件内部状态使用 `data()` 管理，不要将组件私有状态放入 Vuex
- 异步操作放在 `actions` 中，同步修改放在 `mutations` 中

```js
// store/modules/user.js
const state = {
  userInfo: null,
  token: ''
}

const mutations = {
  SET_USER_INFO(state, payload) {
    state.userInfo = payload
  },
  SET_TOKEN(state, payload) {
    state.token = payload
  }
}

const actions = {
  async fetchUserInfo({ commit }) {
    const res = await getUserInfo()
    commit('SET_USER_INFO', res.data)
  }
}
```

## 代码格式化

- 使用 ESLint + Prettier
- 缩进：2 个空格
- 字符串：优先使用单引号
- 末尾分号：不加分号（由 Prettier 配置决定，团队统一即可）
- 行宽：100 字符

```json
// .prettierrc 示例
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100,
  "trailingComma": "none",
  "arrowParens": "avoid"
}
```

## 注释规范

- 公共组件必须包含注释说明用途、props 和 events
- 复杂业务逻辑必须添加行内注释
- 使用 `// TODO:` 标记待办事项

```js
/**
 * SearchBar - 搜索栏组件
 * @description 支持关键词搜索和历史记录
 * @props keyword {String} - 初始搜索关键词
 * @events search - 搜索触发，参数为关键词字符串
 * @events clear - 清空搜索内容
 */
export default {
  name: 'SearchBar'
}
```
