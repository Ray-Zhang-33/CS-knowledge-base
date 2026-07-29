# 背景

Typescript由微软开发，是Javascript的超集，JS 有的 TS 都有，并提供JS没有的特性。TS 是**静态类型**的编程语言，代码会先进行编译然后去执行，在 `代码编译` 期间做类型的相关检查，如果有问题编译是不通过的，也就暴露出了问题。

- JS 是**动态类型**的编程语言。动态类型语言的特点是，只能在代码执行期间，做类型的相关检查，所以往往发现问题时已经晚了。
- JS 中绝大部分错误都是**类型错误**（Uncaught TypeError）

# TypeScript 的编译

JavaScript 的运行环境（浏览器和 Node.js）不能运行TypeScript 代码。TypeScript 项目必须先转为 JavaScript 代码才能运行

TypeScript 官方没有做运行环境，只提供编译器。编译时会将类型声明和类型相关的代码全部删除，只留下能运行的 JavaScript 代码，并且不会改变 JavaScript 的运行结果。

在编译过程中，即使出现类型报错，依然会生成 JavaScript 代码，由开发者自由判断处理错误。

# Typescript 类型

Typescript完全兼容JS的所有基本类型：`string`、`number`、`boolean`、`null`、`undefined`、`symbol`、`bigint`、`object`，并扩展了一些新的类型：

- **元组（tuple）**
- **枚举（enum）**
- **任意（any）**
  - 存在类型污染问题，any类型变量赋值给指定了类型的变量不会报错

- **未知（unknown)**
  - 比 `any` 更安全的 “任意类型”，不可赋值给any和unknown类以外的变量，返回值是unknown的函数不可调用
  - 需要经过“类型缩小”才能使用
- **空类型（void）**
- **永不（never）**
  - 类似集合论中的“空集”概念
  - 无法给never赋值，但是可以将never类型的变量值赋给任意其他类型的变量

为了和JS行为保持一致，`undefined`和`null`既是值，又是类型。任何其他类型的变量都可以赋值为`undefined`或`null`。



需要注意的，JS的原始类型都具有包装对象，所以`Object`类型（大写O）除了null和undefined都可以赋值

```typescript
let obj:Object;

obj = true;
obj = 'hi';
obj = 1;
obj = { foo: 123 };
obj = [1, 2];
obj = (a:number) => a + 1;
```

小写的`object`类型代表 JavaScript 里面的狭义对象，建议总是使用小写类型`object`，不使用大写类型`Object`。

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

TypeScript 的设计思想是，类型声明是可选的，可以加也可以不加。即使不加，依然是有效的 TypeScript 代码，只是这时不能保证 TypeScript 会正确推断出类型。由于这个原因，所有 JavaScript 代码都是合法的 TypeScript 代码。带来的优势是JavaScript 项目改为 TypeScript 项目时，可以逐步地为老代码添加类型，即使有些代码没有添加，也不会无法运行。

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
// 多个类型，赋值类型只能是其中一个
let x:string|number;

// 多个赋值，变量值只能是其中一个
let gender:'male'|'female';
let rainbowColor:'赤'|'橙'|'黄'|'绿'|'青'|'蓝'|'紫';

// 给联合类型设定名称
type MyBool = true | false;
type WindowStates = "open" | "closed" | "minimized";
type LockStates = "locked" | "unlocked";
type PositiveOddNumbersUnderTen = 1 | 3 | 5 | 7 | 9;
```

具有多种类型的变量，在读取使用时需要进行“类型缩小”（type narrowing），区分该值到底属于哪一种类型，然后再进一步处理。

```typescript
let x: string | number;

x = "hello";
x.length; // string 有 length，没问题

x = 123;
x.length; // number 没有 length，会报错

// 使用 typeof 进行“类型缩小”
if (typeof x === "string") {
  x.length; // TS 知道 x 肯定是 string
}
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

## interface

interface中文称之为“接口”，是一种结构化类型系统（Structural Typing），最常描述`object`变量的类型，常用于设定React 项目中的对象 Props类型和API 的数据模型。

下例指定了一个有三个属性的对象模版。任何实现这个接口的对象，都**必须包含这三个属性**，并且**属性名称必须一致**，**值类型符合规定的类型**。

```typescript
interface Person {
  firstName: string;
  lastName: string;
  age: number;
}

// 使用interface
let p1: Person;
p1 = {
  firstName: "Tom",
  lastName: "Smith",
  age: 20
};
```

interface是一种鸭子类型（Duck Typing）：如果它走起来像鸭子，叫起来像鸭子，那它就是鸭子。也就是Typescript根据类型拥有的成员（属性和方法）判断兼容性，interface本身的名称是否相同TS并不关心。

```ts
interface Person {
  name: string;
}

interface Animal {
  name: string;
}

const a: Person = {
  name: "cat"
};

const b: Animal = a; // 赋值没有问题，两个interface兼容
```

如果希望设定某一个属性为可选，可使用`?`进行标记；设定只读使用`readonly`；

```typescript
interface Person {
  firstName: string;
  lastName: string;
  age?: number;  // 可选属性
  readonly ID: string; // 只读属性
}
```

interface除了描述单个属性值以外还可以描述函数、数组、动态的属性如map类型（key和value不固定，但是类型固定）。

### 继承

```typescript
interface Style {
  color: string;
}

interface Shape {
  name: string;
}

interface Circle extends Style, Shape {
  radius: number;
}
```

`Circle`同时继承了`Style`和`Shape`，所以拥有三个属性`color`、`name`和`radius`。

如果子接口与父接口存在同名属性，子接口与父接口的同名属性必须是类型兼容的，否则会报错。在兼容时子接口的属性会覆盖父接口的属性。如果同名的是对象属性，TS不会直接覆盖而是递归合并。

interface还可以继承对象类型的type

```typescript
type Country = {
  name: string;
  capital: string;
}

interface CountryWithPop extends Country {
  population: number;
}
```

### 合并

同名的接口会合并成一个接口。同继承一样，合并时同一个属性如果有多个类型声明，彼此不能有类型冲突。

```typescript
interface Box {
  height: number;
  width: number;
}

interface Box {
  length: number;
}
```

如果在同一个全局作用域（如同一个文件夹下，且没有使用 `import/export` 将文件变成模块）定义了多个同名的 `interface`，TypeScript 不会报错覆盖，而是会将它们合并成一个大的接口，有时会造成跨文件报错的情况。

```typescript
// 文件A
interface Person {
  firstName: string;
  lastName: string;
  age: number;
}

// 文件 B
interface Person {
  name: string;
  age: number;
}

// 会被合并，TypeScript 内部视角的 Person 如下
interface Person {
  firstName: string; // 来自 A.ts
  lastName: string;  // 来自 A.ts
  age: number;       // 来自 A.ts 和 B.ts (类型必须兼容)
  name: string;      // 来自 B.ts
}
```

此时如果在A文件中根据`Person`定义赋值3个属性就会报错。



## 泛型

泛型允许我们在定义函数、类、接口时，不提前确定具体类型，而是在使用时再传入类型。解决既想保持代码复用，又想保持类型安全的问题。

```typescript
// 泛型函数
function identity<T>(value: T): T {
  return value;
}

// 使用方式
identity<string>("hello");  // 显式指定类型
identity(42);               // 隐式推断 T 为 number
```

```typescript
// 泛型接口
interface Box<T> {
  value: T;
  getValue: () => T;
}

// 使用方式
const stringBox: Box<string> = {
  value: "hello",
  getValue: () => "hello"
};
const numberBox: Box<number> = {
  value: 42,
  getValue: () => 42
};
```

```typescript
// 多个泛型类型
interface KeyValuePair<K, V> {
  key: K;
  value: V;
}
```

泛型做的是“类型参数化”，把类型变成变量，让函数、接口、类可以复用，同时保持完整的类型推断。

在实际 TypeScript/React 开发中，最常见的场景有`useState<T>()`、API 请求返回类型封装、通用组件、工具函数、数据结构（Array、Promise、Map） 等。

# 函数类型

明确规定一个函数应该接收什么参数，以及应该返回什么类型的结果，相比 JavaScript 的动态类型，TypeScript 会在编译阶段检查函数调用是否符合约定。

```typescript
// 函数声明
function add(num1: number, num2: number): number {
  return num1 + num2;
}

// 箭头函数
const add = (num1: number, num2: number): number => {
  return num1 + num2;
};
```

实际开发中，参数类型通常必须写而返回值的类型通常可以不写，因为 TypeScript 自己会推断出来。

在JS中允许提供多于定义数量的参数个数，这点在TS中不被允许。TS中传入的参数可以省略，但不能多于定义的个数。

如果一个函数类型会重复使用，可以使用 type 定义函数类型

```typescript
// 定义
type AddFn = (num1: number, num2: number) => number;

// 使用
const add: AddFn = (num1, num2) => {
  return num1 + num2;
};
```

### Void类型

JS中如果没有返回值，默认返回的是 `undefined`。而TS中，如果函数没有返回值，且没有定义函数返回值类型的时候，默认是 `void`。

`void` 和 `undefined` 在 `TypeScript` 中并不是一回事，如果指定返回值类型是 `undefined` 则返回值必须是 `undefined`。

`void`表示不关心返回值，例如

```typescript
const arr = [1,2,3];

arr.forEach((item): void => {
  return item * 2;
});
```

`forEach`用于执行打印日志、发送网络请求、修改外部变量等副作用，不关心回调函数的返回值，在JS中返回`undefined`。这里显式标注`void`，是在在类型层面告诉编译器：我不打算用这个返回值”，尽管 JS 引擎层面它依然会计算并丢弃。

# tsconfig.json

`tsconfig.json`是 TypeScript 项目的配置文件，放在项目的根目录，主要供`tsc`编译器使用。文件的格式，是一个 JSON 对象



Last updated: 29/07/2026
