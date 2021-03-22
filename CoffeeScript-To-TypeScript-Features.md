This is a running list of supported and not-yet-supported features on my [`typescript` branch](https://github.com/edemaine/coffeescript/tree/typescript).  See [this wiki page](https://github.com/jashkenas/coffeescript/wiki/TypeScript-Output) for a more complete list of TypeScript features.

# Types

* [x] Primitive types given by any identifier: `any`, `unknown`, `object`, `void`, `never`, `number`, `string`, `boolean`, `bigint`, `symbol`, `Function`
* [ ] Literal types: numbers, strings, booleans
* [ ] `null` and `undefined` types
* [x] Function types: `(arg ~ argType, arg ~ argType) -> returnType` (or ditto with `=>`)
* [x] Array types: `baseType[]`
* [x] Object types, including optional properties: `{key: valueType, key?: valueType}` or omitting braces as usual in CoffeeScript:
  ```coffee
  key: valueType
  key?: valueType
  ```
* [ ] Union types: `type1 | type2`
* [ ] Intersection types: `type1 & type2`

# Type Annotation

* [x] `~` or `:=` assigning type to a variable: `var ~ varType`
* [x] Assigning to variable as it's typed: `var ~ varType = value`
* [x] Function typing `(arg ~ argType, arg ~ argType) ~ returnType -> ...`
* [ ] Generic functions? `f<t> = (a: t[]) : t -> a[0]`
* [ ] Function overloads?

# Type Definitions

* [ ] `type`
* [ ] `interface`

# Type Casting

* [ ] `as`
* [ ] `as const`

# Nontype features

* [ ] `enum`