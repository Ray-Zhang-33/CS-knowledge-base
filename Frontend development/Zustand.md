# 简介

轻量级、高性能、基于 Hook 的 React 状态管理库。为简化全局和局部状态管理而设计。由 React 核心团队成员开发，是目前 React 生态中最受欢迎的状态管理方案之一。

- 无需 Context 的那样使用 Provider 包裹组件树。只需少量代码即可完成复杂状态管理。
- 组件仅在其依赖的状态字段变化时重新渲染，避免无关组件重渲染。
- 不依赖其他库，体积小，性能高

# 创建储存

Zustand 创建的 store 本质上是一个**包含状态和更新方法的对象**，所有状态键和更新函数都是这个对象的属性。

```javascript
import { create } from 'zustand'

const useStore = create((set) => ({
  bears: 0,
  increasePopulation: () => set((state) => ({ bears: state.bears + 1 })),
  removeAllBears: () => set({ bears: 0 }),
  updateBears: (newBears) => set({ bears: newBears }),
}))
```

- create：Zustand 提供的核心函数，用于创建 store
- `set` ：Zustand 自动注入的函数，用来更新 store 中的状态
- bears：状态键名，可以自定义任何名字
- state：代表当前 store 的完整状态，更新的状态



## 更新方式

Zustand 的 `set` 函数只有两种方式，传入对象更新（Object Update）和函数式更新（Functional Update）

- `set({ ... })` → 传入对象更新
- `set((state) => ({ ... }))` → 函数式更新

### 传入对象更新

适用于不需要访问旧state，直接覆盖指定字段的简单场景

```javascript
import { create } from 'zustand';

export const useListingsStore = create((set) => ({
  listings: [],

  // set the entire array of items
  setListings: (newListings) => set({ listings: newListings }),

  // Clear the array
  clearListings: () => set({ listings: [] })
}));

```



### 函数式更新

适用于非全量替换的的操作如增删改，以及新状态依赖于旧的state产生的情况。同时这种方式能避免并发导致的更新丢失，确保拿到的是最新状态，是更安全和推荐的方式。

```javascript
// zustand state management for a list of listing items
import { create } from 'zustand';

export const useListingsStore = create((set) => ({
  listings: [],

  // Add an item (object) to the array
  addListing: (listing) =>
    set((state) => ({
      listings: [...state.listings, listing]
    })),

  // Remove an item by id
  removeListing: (id) =>
    set((state) => ({
      listings: state.listings.filter((i) => i.id !== id)
    })),

  // Update an item by id
  updateListing: (id, updates) =>
    set((state) => ({
      listings: state.listings.map((i) =>
        i.id === id ? { ...i, ...updates } : i
      )
    })),
}));

```

