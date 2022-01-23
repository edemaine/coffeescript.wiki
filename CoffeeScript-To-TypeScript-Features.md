This is a running list of supported and not-yet-supported features on my [`typescript` branch](https://github.com/edemaine/coffeescript/tree/typescript).  See [this wiki page](https://github.com/jashkenas/coffeescript/wiki/TypeScript-Output) for another list of TypeScript features.

# Types

* [x] Primitive types given by any identifier: `any`, `unknown`, `object`, `void`, `never`, `number`, `string`, `boolean`, `bigint`, `symbol`, `Function`
* [x] Literal types: numbers, strings, booleans, and within `typeof`, `Infinity`, `NaN`
* [x] `null`, `undefined`, and `void` types
* [x] Function types: `(arg1 ~ ArgType, arg2 ~ ArgType) -> returnType` (or ditto with `=>`)
  * [x] Optional parameters: `(arg? ~ ArgType) ~ ReturnType -> ...`
* [x] Constructor type: `new ...`
* [x] Array types: `baseType[]`
* [ ] Tuple types: `[name ~ string, age ~ number]`
* [x] Object types, including optional properties: `{key: string, value?: number}` or omitting braces as usual in CoffeeScript:
  ```coffee
  key: string
  value?: number
  ```
  * [ ] `[keyExpr]: value`
* [x] Union types: `type1 | type2`
* [x] Intersection types: `type1 & type2`
* [x] `keyof`, `unique`, `readonly` operators
* [x] Type indexing: `T["key"]`
* [x] Namespace dereferencing: `space.T`
* [ ] Mapped types: `{[Key in keyof Type]: ...}`
* [x] `typeof` operator
* [x] Template types, e.g. `ReturnType<T>`, `Partial<T>`, `Required<T>`, `Readonly<T>`, `Record<K,T>`, `Pick<T,K>`, `Omit<T,K>`, `Iterable<T>`, ...
* [ ] Conditional types: `if { legs: 4 } then Animal else never`
* [ ] Template string types: `"index.#{"en" | "fr"}.html"`
* [ ] `extends` assertion: `T extends S`
* [x] TypeScript passthrough: `` `passthrough code` ``

# Type Annotation

* [x] `~` or `:=` assigning type to a variable: `variable ~ Type`
* [x] Assigning to variable as it's typed: `variable ~ Type = value`
  * [x] After-indented-type next-line assignment:
    ```coffee
    variable ~
      key: string
      value?: number
    =
      key: 'hello'
      value: 7
    ```
* [x] Function typing `(arg1 ~ ArgType, arg2 ~ ArgType) ~ ReturnType -> ...`
  * [x] Optional parameters: `(arg? ~ ArgType) ~ ReturnType -> ...`
* [x] Generic functions: `f = <T>(a ~ T[]) ~ T -> a[0]`
* [ ] Function overloads?
* [ ] Class attributes via `x ~ T`
* [x] Generic classes: `class Box<T>`
* [ ] `class ... implements ...`
* [ ] Type guards: `(obj) ~ obj is Response ->` (conflict with CoffeeScript `is`?)
* [ ] Type assertions: `(obj) ~ asserts obj is Response`

# Type Definitions

* [ ] `type`
  * [ ] Leading `|` in multiline unions
  * [ ] Template types: `type Foo<T>`
  * [ ] `extends`
* [ ] `interface`
  * [ ] Template interfaces: `interface Foo<T>`
  * [ ] `extends`
* [ ] `import type`
* [ ] `declare`
* [ ] `module`
* [ ] `namespace`

# Type Casting

* [ ] Nonnull assertion: `!`
* [ ] `as`
* [ ] `as const`

# Nontype features

* [ ] `private`, `protected`, `public`, `readonly` variable modifiers
* [ ] `enum`
* [x] `#@tsc-ignore`
* [x] `#/ <directive />`