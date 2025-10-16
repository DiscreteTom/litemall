# 商品对比功能设计文档

## 概述

本设计文档描述了在 litemall-vue 前端项目中实现商品对比功能的技术方案。该功能将在现有搜索结果页面基础上添加商品选择和对比能力，使用 Vue 2 + Vuex + Vant UI 技术栈实现。

## 架构设计

### 整体架构

```
搜索页面 (search/index.vue)
├── 商品卡片组件 (增强版)
│   ├── 复选框控件
│   └── 选中状态显示
├── 对比工具栏组件 (新增)
│   ├── 选中数量显示
│   ├── 清空按钮
│   └── 查看对比按钮
└── 对比表格组件 (新增)
    ├── 商品信息列
    ├── 横向滚动支持
    └── 移动端适配
```

### 状态管理架构

```
Vuex Store
├── comparison 模块 (新增)
│   ├── state: 选中商品列表
│   ├── mutations: 状态变更方法
│   ├── actions: 异步操作
│   └── getters: 计算属性
└── 本地存储同步
    └── localStorage 持久化
```

## 组件设计

### 1. 增强的商品卡片组件

**位置**: `litemall-vue/src/views/items/search/index.vue` (修改现有)

**新增功能**:
- 在现有 `van-card` 组件上添加复选框
- 支持选中状态的视觉反馈
- 集成对比状态管理

**关键属性**:
```javascript
{
  showCheckbox: Boolean, // 是否显示复选框
  isSelected: Boolean,   // 是否被选中
  product: Object,       // 商品信息
  maxSelection: Number   // 最大选择数量
}
```

### 2. 对比工具栏组件

**位置**: `litemall-vue/src/components/comparison-toolbar/index.vue` (新增)

**功能**:
- 显示当前选中商品数量
- 提供清空所有选择的按钮
- 切换对比表格显示/隐藏

**UI 设计**:
- 固定在页面底部
- 使用 Vant 的 ActionBar 样式
- 响应式设计适配移动端

### 3. 对比表格组件

**位置**: `litemall-vue/src/components/comparison-table/index.vue` (新增)

**功能**:
- 横向滚动的商品对比表格
- 支持商品图片、名称、价格显示
- 点击商品跳转到详情页

**技术实现**:
- 使用 CSS Grid 或 Flexbox 布局
- 支持触摸滑动
- 响应式列宽调整

## 数据模型

### 商品对比状态模型

```javascript
// Vuex State 结构
const comparisonState = {
  selectedProducts: [
    {
      id: Number,           // 商品ID
      name: String,         // 商品名称
      picUrl: String,       // 商品图片URL
      retailPrice: Number,  // 零售价格
      counterPrice: Number, // 原价
      brief: String,        // 商品简介
      selectedAt: Date      // 选中时间戳
    }
  ],
  maxSelectionCount: 5,     // 最大选择数量
  isTableVisible: Boolean   // 对比表格是否可见
}
```

### 本地存储模型

```javascript
// localStorage 存储结构
const localStorageKey = 'litemall_product_comparison'
const storageData = {
  selectedProductIds: [Number], // 选中的商品ID列表
  timestamp: Number             // 最后更新时间戳
}
```

## 接口设计

### Vuex Actions

```javascript
// 商品对比相关的 Actions
const actions = {
  // 切换商品选中状态
  toggleProductSelection({ commit, state }, product) {
    // 实现逻辑：检查是否已选中，处理最大数量限制
  },
  
  // 清空所有选中商品
  clearAllSelections({ commit }) {
    // 实现逻辑：清空状态并同步到本地存储
  },
  
  // 从本地存储恢复状态
  restoreFromStorage({ commit }) {
    // 实现逻辑：读取localStorage并恢复状态
  },
  
  // 切换对比表格显示状态
  toggleTableVisibility({ commit }) {
    // 实现逻辑：切换表格显示/隐藏状态
  }
}
```

### Vuex Mutations

```javascript
const mutations = {
  ADD_PRODUCT_TO_COMPARISON(state, product) {
    // 添加商品到对比列表
  },
  
  REMOVE_PRODUCT_FROM_COMPARISON(state, productId) {
    // 从对比列表移除商品
  },
  
  CLEAR_COMPARISON_LIST(state) {
    // 清空对比列表
  },
  
  SET_TABLE_VISIBILITY(state, isVisible) {
    // 设置表格可见性
  },
  
  RESTORE_COMPARISON_STATE(state, savedState) {
    // 恢复保存的状态
  }
}
```

### Vuex Getters

```javascript
const getters = {
  selectedProductCount: state => state.selectedProducts.length,
  isProductSelected: state => productId => {
    return state.selectedProducts.some(p => p.id === productId)
  },
  canSelectMore: state => {
    return state.selectedProducts.length < state.maxSelectionCount
  },
  comparisonTableData: state => {
    // 返回格式化的表格数据
  }
}
```

## 错误处理

### 用户操作错误

1. **超出最大选择数量**
   - 显示 Toast 提示："最多只能选择5个商品进行对比"
   - 阻止继续选择操作

2. **本地存储错误**
   - localStorage 不可用时降级到内存存储
   - 数据损坏时重置为空状态

### 数据一致性

1. **状态同步**
   - Vuex 状态变更时自动同步到 localStorage
   - 页面刷新时从 localStorage 恢复状态

## 技术实现细节

### CSS 样式设计

```scss
// 商品卡片选中状态样式
.product-card {
  &.selected {
    border: 2px solid #1989fa;
    background-color: #f7f8fa;
  }
  
  .checkbox-wrapper {
    position: absolute;
    top: 8px;
    right: 8px;
    z-index: 10;
  }
}

// 对比工具栏样式
.comparison-toolbar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: white;
  box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.1);
  z-index: 100;
}

// 对比表格样式
.comparison-table {
  overflow-x: auto;
  white-space: nowrap;
  
  .product-column {
    display: inline-block;
    width: 120px;
    vertical-align: top;
  }
}
```

### 基础实现要点

1. **核心功能实现**
   - 商品选择状态管理
   - 对比表格数据展示
   - 本地存储状态持久化

2. **用户交互**
   - 复选框点击响应
   - 对比表格显示切换
   - 清空选择功能