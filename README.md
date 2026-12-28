# BlueskySDK.jl

[![CI](https://github.com/varnerlab/BlueskySDK.jl/actions/workflows/CI.yml/badge.svg?branch=main)](https://github.com/varnerlab/BlueskySDK.jl/actions/workflows/CI.yml?query=branch%3Amain) [![Docs](https://img.shields.io/badge/docs-dev-blue.svg)](https://varnerlab.org/BlueskySDK.jl/dev/)

Use Julia to read public profiles, search posts and record Bluesky's live feed. The SDK returns tables for most requests and saves files for downloads. It has read-only access.

## Install

To use the package in a Julia 1.10 or later project, run

```julia
using Pkg
Pkg.add(url = "https://github.com/varnerlab/BlueskySDK.jl.git")
```

For the recorder, scripts and examples that use repository files, clone this repository first. With Julia 1.10 or later, install the packages from the repository folder, the folder that holds `Project.toml`.

```bash
julia --project=. --startup-file=no -e 'using Pkg; Pkg.instantiate()'
```

## Read a public profile

You can try the profile endpoint without an account. The model describes the request, `url` shows where it will go, and `api` returns a one-row table.

```julia
using BlueskySDK

client = BlueskyClient()
model = build(MyBlueskyActorGetProfileEndpointModel, (actor = "bsky.app",))
url(client, model)
profile = api(client, model)
```

## Search posts

Search requires a signed-in account. In a clone of this repository, copy [the credentials template](config/credentials-template.toml) to `config/credentials.toml` and enter your handle and a Bluesky app password. Keep the file private. The client signs in on demand and renews its session.

```julia
signed_in = load_client("config/credentials.toml")
search = build(MyBlueskyFeedSearchPostsEndpointModel, (q = "inflation", limit = 25))
posts = api(signed_in, search; max_pages = 4)
```

## Documentation

- [Getting started](docs/src/getting_started.md) walks through a saved search response and a live request.
- [Endpoint guide](docs/src/index.md#choose-an-endpoint) groups requests by topic. The [method list](docs/src/endpoints/overview.md) identifies which requests require sign-in and what the SDK leaves out.
- [Recorder guide](docs/src/recorder.md) explains how to filter the live feed and recover missed posts.
- [MCP server](bluesky-mcp/README.md) lets an assistant query 70 of the 91 endpoints.

See [the build instructions](docs/README.md) to preview the site locally. Run the offline tests from a clone with `julia --project=. --startup-file=no -e 'using Pkg; Pkg.test()'`.

## Using multiple SDKs

The Varnerlab SDKs deliberately use the same names for common operations. Each module defines its own `url` and `api` functions. When you use several SDKs together, `import` the modules and qualify each call so Julia knows which function to use.

For example, build the two requests and inspect their URLs without sending them.

```julia
import BlueskySDK, GdeltSDK

profile = BlueskySDK.build(BlueskySDK.MyBlueskyActorGetProfileEndpointModel, (actor = "bsky.app",))
BlueskySDK.url(BlueskySDK.BlueskyClient(), profile)

files = GdeltSDK.build(GdeltSDK.MyGdeltLatestFilesEndpointModel)
GdeltSDK.url(GdeltSDK.GdeltClient(), files)
```

## Project

This is part of DSAI-1, **Prediction Markets and the Social Media Signal**, a Cornell MEng project (October 2026 to May 2027) advised by Prof. Jeffrey D. Varner. The project asks:

1. After an event, which responds first: the prediction market, or posts and news?
2. Do posts and news improve a forecast of the next price change beyond what the order book shows?

This repository covers the Bluesky data. Topic areas are economic data and Federal Reserve decisions, and sports (NFL, NBA and college basketball).

| Member | Area |
|---|---|
| Alexandra Chase | Market data |
| Samaa Zaman | Social media and news |
| Prince Annor | Modeling and statistics |
| Vivian Yin | Software infrastructure |

## Citation

Please cite the version of BlueskySDK.jl you used. GitHub's **Cite this repository** menu provides a citation based on [CITATION.cff](CITATION.cff).

## Development

We used Claude to help implement the API client, write tests and draft documentation. A human maintainer reviewed the generated code. We used OpenAI Codex to help prepare the package for Julia's General registry and check the installation and tests.
