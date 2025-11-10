#### Primitives (`string`, `number`, `boolean`) and Arrays
- Refer to the Variables with Type Annotations [example](https://github.com/jcastrov/Wiki/wiki/Inference-and-type-annotations#variables-with-type-annotations-explicit-types).

#### Type `any`
```ts
let data: any = { country: 0 };
data.process();
data();
data.name = 100;
data = "hello";
const age: number = data;
```
### Functions
#### With type annotations
```ts
function isPhraseExceedingLimit(phrase: string, limit: number): boolean {
  return phrase.length > limit;
}
```

#### Returning promises
`Promise<T>` is a built-in type.
```ts
async function getFavoriteNumber(): Promise<number> {
  return 26;
}
```

#### Anonymous functions
```ts
const names = ["Alice", "Bob", "Eve"];

names.forEach((name) => {
  console.log(name.toUpperCase());
});
```