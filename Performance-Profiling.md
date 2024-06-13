Basic timing and memory use assessment can be done with [BenchmarkTools.jl](https://juliaci.github.io/BenchmarkTools.jl/dev/).


The VS Code REPL includes [profiling](https://www.julia-vscode.org/docs/dev/userguide/profiler/) functionality to assess runtime and memory allocation issues.

```julia
@profview function_to_profile()
```

To examine memory use, there is the [Profile](https://docs.julialang.org/en/v1/manual/profile/) and [PProf](https://github.com/JuliaPerf/PProf.jl) packages.

```julia
using Profile, PProf

@pprof function_to_profile()
```

There is also [AllocCheck.jl](https://github.com/JuliaLang/AllocCheck.jl) which may be more straightforward to use.
