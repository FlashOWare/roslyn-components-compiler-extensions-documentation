# FLASHOWARE0001: Intercepted method invocation

|     |     |
| --- | --- |
| Rule ID | `FLASHOWARE0001` |
| Title | Intercepted method invocation |
| Message Format | Invoked method '{InvokedMethod}' is intercepted by method '{InterceptorMethod}' |
| Category | [Roslyn](./README.md) |
| Default Severity | `Info` |
| Is enabled by default | Yes |
| Custom Tags | - |
| Applicable languages | _C#_ |
| Is fixable | No |

## Rule Description

An interceptor is a method that substitutes a call to an interceptable method with a call to itself at compile time, typically created via a source generator.

## Example

An _ASP.NET Core Web API (native AOT)_ App (_C#_) contains **Interceptors**:

```CSharp
var builder = WebApplication.CreateSlimBuilder(args);

builder.Services.AddOpenApi(); //FLASHOWARE0001: Invoked method 'OpenApiServiceCollectionExtensions.AddOpenApi(IServiceCollection)' is intercepted by method 'GeneratedServiceCollectionExtensions.AddOpenApi(IServiceCollection)'

var app = builder.Build();

app.MapGet("/", () => "Hello, World!") //FLASHOWARE0001: Invoked method 'EndpointRouteBuilderExtensions.MapGet(IEndpointRouteBuilder, string, Delegate)' is intercepted by method 'GeneratedRouteBuilderExtensionsCore.MapGet0(IEndpointRouteBuilder, string, Delegate)'
   .WithName("GetRoot");

app.Run();
```

## Configuration

### EditorConfig

```ini
[*.cs]

# FLASHOWARE0001: Intercepted method invocation
dotnet_diagnostic.FLASHOWARE0001.severity = none
```

### Global AnalyzerConfig

```ini
is_global = true

# FLASHOWARE0001: Intercepted method invocation
dotnet_diagnostic.FLASHOWARE0001.severity = none
```

## See also

- Documentation
  - [Proposal: Interceptors](https://github.com/dotnet/csharplang/issues/7009)
  - [Feature: Interceptors](https://github.com/dotnet/roslyn/blob/main/docs/features/interceptors.md)
  - [C# 12.0: Interceptors](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-version-history#interceptors)
- Code
  - [dotnet/roslyn#72093](https://github.com/dotnet/roslyn/issues/72093) -> [dotnet/roslyn#72279](https://github.com/dotnet/roslyn/pull/72279)
  - [dotnet/roslyn#72133](https://github.com/dotnet/roslyn/issues/72133) -> [dotnet/roslyn#72814](https://github.com/dotnet/roslyn/pull/72814)
- Videos
  - [Languages & Runtime Community Standup - Source Generation Interceptors](https://www.youtube.com/live/X1_QeH1yAto)
  - [Experimental C# Interceptors: AOT & Performance for free | .NET Conf 2023](https://youtu.be/wadfRRrEOh4)
  - [Stefan Pölz - C# Interceptors: Native AOT & Performance for free](https://youtu.be/2hTtWrguSic)
  - [C# Interceptors: Native AOT & Performance for Free | Stefan Pölz | .NET Day 2026](https://youtu.be/vB5mnIv7vuI)
- Live
  - [2code ^ !2code [S2023E19] Experimental C# 12 Interceptors Chapter 1](https://www.youtube.com/live/4xgJoLLZL4M)
  - [2code ^ !2code [S2023E20] Experimental C# 12 Interceptors Chapter 2](https://www.youtube.com/live/au0zf2tk32Q)
  - [2code ^ !2code [S2023E22] Experimental C# 12 Interceptors Chapter 3](https://www.youtube.com/live/SCPUtk-f5Ss)
  - [2code ^ !2code [S2024E15] Roslyn Interceptors v1](https://www.youtube.com/live/27P5NVKp6Uo)

## History

- [Unreleased](https://github.com/FlashOWare/roslyn-components-compiler-extensions/pull/15)
