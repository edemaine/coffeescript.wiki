This is a running list of supported and not-yet-supported features on my [`typescript` branch](https://github.com/edemaine/coffeescript/tree/typescript).

# Types

* [x] Primitive types given by any identifier: `number`, `string`, `any`, etc.
* [x] Function types: `(arg ~ argType, arg ~ argType) -> returnType`
* [x] Array types: `baseType[]`
* [x] Object types: `{key: valueType, key?: valueType}` or omitting braces as usual in CoffeeScript:

  ```coffee
  key: valueType
  key?: valueType
  ```

# Type Annotation

* [x] `~` or `:=` assigning type to a variable: `var ~ varType`
* [x] Assigning to variable as it's typed: `var ~ varType = value`
* [x] Function typing `(arg ~ argType, arg ~ argType) ~ returnType -> ...`
