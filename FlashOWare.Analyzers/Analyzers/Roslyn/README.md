# Category `Roslyn`
A `Diagnostic` in the _Roslyn_-Category is an `Info`-Rule suggesting that the compiler applies a feature impacting the semantics of the syntax.

## Configuration

### EditorConfig

```ini
[*.cs]

# Default severity for analyzer diagnostics with category 'Roslyn'
dotnet_analyzer_diagnostic.category-Roslyn.severity = none
```

### Global AnalyzerConfig

```ini
is_global = true

# Default severity for analyzer diagnostics with category 'Roslyn'
dotnet_analyzer_diagnostic.category-Roslyn.severity = none
```

## `Roslyn` rules

| Rule | Title | Description |
| --- | --- | --- |
| [FLASHOWARE0001](./FLASHOWARE0001.md) | Intercepted method invocation | An interceptor is a method that substitutes a call to an interceptable method with a call to itself at compile time, typically created via a source generator. |
