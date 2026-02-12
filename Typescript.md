# 背景

- JS 是**动态类型**的编程语言，动态类型特点：只能在 `代码执行` 期间，做类型的相关检查，所以往往发现问题时，已经晚了。
- JS 中绝大部分错误都是**类型错误**（Uncaught TypeError）

Typescript由微软开发，是Javascript的超集，JS 有的 TS 都有，并提供JS没有的特性。TS 是**静态类型**的编程语言，代码会先进行编译然后去执行，在 `代码编译` 期间做类型的相关检查，如果有问题编译是不通过的，也就暴露出了问题。

# TypeScript 的编译

JavaScript 的运行环境（浏览器和 Node.js）不能运行TypeScript 代码。TypeScript 项目必须先转为 JavaScript 代码才能运行

TypeScript 官方没有做运行环境，只提供编译器。编译时，会将类型声明和类型相关的代码全部删除，只留下能运行的 JavaScript 代码，并且不会改变 JavaScript 的运行结果。

在编译过程中，即使出现类型报错，依然会生成 JavaScript 代码，由开发者自由判断处理错误。

# Typescript 类型

Typescript完全兼容JS的所有基本类型：`string`、`number`、`boolean`、`null`、`undefined`、`symbol`、`bigint`，并扩展了一些新的类型：

- 元组（tuple）
- 枚举（enum）
- 任意（any）
- 未知（unknown)
  - 比 `any` 更安全的 “任意类型”，使ß用前必须先判断类型
- 空类型（void）
- 永不（never）

# 类型声明

## 类型推断

类型声明并不是必需的，在没有的情况下TypeScript 会自己推断类型

```typescript
let foo = 123;
foo = 'hello'; // 报错
```

foo被自动推断为`number`，所以再赋值其他类型会报错

正是因为TS有类型推断，函数返回值的类型通常是省略不写的

```typescript
function toString(num:number) {
  return String(num);
}
```

函数`toString()`没有声明返回值的类型，但是 TypeScript 推断返回的是字符串

TypeScript 的设计思想是，类型声明是可选的，可以加也可以不加,即使不加，依然是有效的 TypeScript 代码，只是这时不能保证 TypeScript 会正确推断出类型。由于这个原因，所有 JavaScript 代码都是合法的 TypeScript 代码。带来的优势是JavaScript 项目改为 TypeScript 项目时，可以逐步地为老代码添加类型，即使有些代码没有添加，也不会无法运行。

## 基础类型

在变量后加冒号和类型名

```typescript
let helloWorld = "Hello World";

 // 字符串类型
 let name:string = 'typescript';
 
 // 数字类型
 let age: number = 18;
 
 // 布尔类型
 let isFlag:boolean = false
 
 // Null类型
 let isNull:null = null
 
 // undefiend类型
 let isUnde:undefined = undefined
 
 // symbol类型
 let id:symbol = Symbol(1)
 
 // 对象类型
 let peolpe:object = {
    id
    name,
    age
 }
 
// 数组类型，定义一个数组，且组内成员的类型为数字
let list:number[] = [1,2,3]
let list:Array<number> = [1,2,3]
```

## 联合类型

```typescript
type MyBool = true | false;

// 流行用法
type WindowStates = "open" | "closed" | "minimized";
type LockStates = "locked" | "unlocked";
type PositiveOddNumbersUnderTen = 1 | 3 | 5 | 7 | 9;
```

## 类型别名

- 基本语法：`type 类型别名 = 任意类型` 
- 推荐使用使用**大驼峰命名**法

```typescript
// 类型别名: type 类型别名 = 具体类型
type CustomArr = (number | string)[];
let arr1: CustomArr = [1, 'a', 4];
let arr2: CustomArr = [1, 'a', 4];
```

## 函数类型

给函数的 `参数` 和 `返回值` 指定类型

```typescript
// 函数声明
function add(num1: number, num2: number): number {
  return num1 + num2;
}

// 箭头函数
const add = (num1: number, num2: number): number => {
  return num1 + num2;
};

// 使用类型名同时指定
type AddFn = (num1: number, num2: number) => number;

const add: AddFn = (num1, num2) => {
  return num1 + num2;
};
```

### Void类型

- JS中，如果没有返回值，默认返回的是 `undefined`
- TS中，如果函数没有返回值，且没有定义函数返回值类型的时候，默认是 `void`
- `void` 和 `undefined` 在 `TypeScript` 中并不是一回事，
- 如果指定返回值类型是 `undefined` 那返回值必须是 `undefined`

## 泛型

