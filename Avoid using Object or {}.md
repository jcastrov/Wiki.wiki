## 🔴 Object / `{}`
```ts
function printRowAsTable(data: Object) {
    // Returns the data as a table representation, i.e.
    // | Key  | Value  |
    // |------|--------|
    // | key1 | value1 |
    // | key2 | value2 |
    // | key3 | value3 |
    // |------|--------|
}
```
#### ✅ Example 1 - These are type-safe:
```ts
printRowAsTable({ name: "Alice", age: 30, isActive: true });
printRowAsTable({ "2010": 123, "2011": 456, "2012": 789 });
```

#### ⚠️ Example 2 - These are also type-safe but logically incorrect:
```ts
printRowAsTable(new Date());
printRowAsTable([1, 2, 3, 4, 5]);
```

## 🟢 Record
Invalid combinations like in Example 2 are now caught by the type system:
```ts
function printRowAsTable(data: Record<string, unknown>) {}
```

***
### 📚 References
- [TypeScript Docs: Record<Keys, Type>](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type)
- [Video explanation](https://www.youtube.com/shorts/_e4m4DjnBCE)