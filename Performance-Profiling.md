Basic timing and memory use assessment can be done with [BenchmarkTools.jl](https://juliaci.github.io/BenchmarkTools.jl/dev/).


The VS Code REPL includes [profiling](https://www.julia-vscode.org/docs/dev/userguide/profiler/) functionality to assess runtime and memory allocation issues.

```julia
# Profile performance in terms of percentage of time spent
@profview function_to_profile()

# Profile memory allocations
@profview_allocs function_to_profile()
```

The above approaches use the [ProfileView.jl](https://github.com/timholy/ProfileView.jl) package, and is integrated into the VS Code extension, and auto-loaded into the VS Code Julia REPL.

An alternative to examining memory use is the [Profile](https://docs.julialang.org/en/v1/manual/profile/) and [PProf](https://github.com/JuliaPerf/PProf.jl) packages.

```julia
using Profile, PProf

@pprof function_to_profile()
```

There is also [AllocCheck.jl](https://github.com/JuliaLang/AllocCheck.jl) which may be more straightforward to use.
