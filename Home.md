### Memory Allocations
`Span<T>` / `ReadOnlySpan<T>`

```cs
// .AsSpan()
// .Slice()
```

`Memory<T>`

```cs

// .Span.Slice()
```

`ArrayPool`/`MemoryPool`
```cs
// .Shared.Rent(int length)
// .Return()
```

`System.IO.Pipelines`
```cs
// ReadOnlySequence<T>
```


`ref return` / `ref local` / `ref readonly return` / `ref struct`