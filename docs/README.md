# Build the BlueskySDK documentation

From the repository root, run

```bash
julia --project=docs -e 'using Pkg; Pkg.develop(path="."); Pkg.instantiate()'
julia --project=docs docs/make.jl
```

Open `docs/build/index.html` to preview the site. Documenter checks the internal links and exported docstrings. It does not check the links to other websites.
