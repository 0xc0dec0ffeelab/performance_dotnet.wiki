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

`ArrayPool`
```cs
// .Shared.Rent(int length)
// .Return()
```

`System.IO.PipeLines`
```cs
// ReadOnlySequence<T>
```