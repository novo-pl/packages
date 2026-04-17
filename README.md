# Novo Package Registry

The central package index for the [Novo programming language](https://github.com/klhjensen/novo).

## Installing a package

```toml
# novo.toml
[dependencies]
"alice/http" = { git = "https://github.com/alice/http", tag = "v1.0.0" }
```

Or using the CLI:

```
novo pkg add alice/http
```

## Publishing a package

1. Fork this repository
2. Add your package entry to `index.toml`:

```toml
["yourname/yourpackage"]
description = "What your package does"
git         = "https://github.com/yourname/yourpackage"
latest      = "v0.1.0"
author      = "yourname"
tags        = ["tag1", "tag2"]
```

3. Open a pull request

## Package naming

Packages are scoped by author: `author/package`. In Novo source files, the slash becomes a dot:

```
use author.package.module
```

Or add a short alias in `novo.toml`:

```toml
[dependencies]
"alice/http" = { git = "...", tag = "v1.0.0", alias = "http" }
```

```
use http.client
```

## Reserved namespaces

- `std` — Novo standard library
- `novo` — Official Novo tooling
