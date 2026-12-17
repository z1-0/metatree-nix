# metatree-nix

**Metadata lifted into the tree.**

Load a directory of Nix files as a tree. Each node carries its evaluated `content` and its AST-extracted `_meta`, and the evaluator never sees the metadata.

[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square)](LICENSE)
[![Nix flake](https://img.shields.io/badge/nix-flake-5277c3?style=flat-square&logo=nixos&logoColor=white)](flake.nix)

## Quick start

Add `metatree` to your `flake.nix` inputs:

```nix
{
  inputs.metatree.url = "github:z1-0/metatree-nix";

  outputs = { metatree, ... }: {
    lib = metatree.lib;
  };
}
```

### 1. Declare data

Add a top-level `_meta` attribute set to any module file:

```nix
# src/services/web.nix
{
  _meta = {
    description = "Web server service module";
    author = "team-infra";
    version = 1;
  };

  port = 8080;
  host = "0.0.0.0";
}
```

### 2. Load the metatree

```nix
let
  pkgs = import nixpkgs { system = "x86_64-linux"; };
  tree = metatree.lib.load pkgs ./src;
in
  tree
```

Each file node exposes its `content` (as evaluated) and its `meta` (as written):

```nix
{
  name = "web";
  path = "/abs/path/to/src/services/web.nix";
  type = "file";
  content = {
    port = 8080;
    host = "0.0.0.0";
  };
  meta = {
    description = "Web server service module";
    author = "team-infra";
    version = 1;
  };
}
```

### 3. Browse it as attributes

Combine `load` with `toAttrs` (exposed through `metatree.lib`) for haumea-style attribute access:

```nix
let
  attrs = metatree.lib.toAttrs (metatree.lib.load pkgs ./src);
in
  attrs.services.web.meta.version
```

> [!TIP]
> Files without `_meta` keep their content and gain no `meta` attribute. `load` returns `null` for a missing directory, so optional trees need no special handling.

## How it works

```mermaid
flowchart LR
    A[module files] --> B[parse AST]
    B --> C[extract _meta]
    B --> D[remove _meta]
    D --> E[rewrite src copy]
    E --> F[import stripped copy]
    C --> G[node content + meta]
    F --> G
```

`metatree-nix` combines two libraries:

- [nix-meta](https://github.com/z1-0/nix-meta) parses `.nix` files at the AST level, extracts the top-level `_meta` value, and strips it before evaluation.
- [srctree-nix](https://github.com/z1-0/srctree-nix) loads a directory into a filesystem tree, evaluating each file lazily.

## Behavior

Files are re-imported from a copy with `_meta` removed, so the metadata never reaches the evaluator. Imports between modules resolve against that copy too, so `_meta` can't leak through a sibling import.

`let`-wrapped modules and function modules (`{ config, ... }: { ... }`) keep their shape and stay callable. Nested `_meta` attributes stay inside `content`; only the top-level binding is touched. `_meta = null` still strips the binding and yields `meta = null` on the node.

The rewritten copy materializes symlinks (`cp -Lr`), so links that escape the tree still work. A tree with no `_meta` anywhere passes through unchanged and no derivation runs.

> [!NOTE]
> Extraction runs the parser/renderer utilities through Nix IFD (import-from-derivation). Expect a build step the first time a tree containing `_meta` is evaluated.

## API

<details>
<summary><b>load</b></summary>

```
load :: pkgs -> src -> tree | null
```

Load a directory as a `srctree`, read each file's `_meta` out of the AST, strip it, and evaluate. Returns `null` when `src` doesn't exist.

- `pkgs`: package set for running the parser/renderer utilities.
- `src`: source directory to load.

</details>

<details>
<summary><b>withMeta</b></summary>

```
withMeta :: pkgs -> tree -> tree
```

Enrich an already loaded `srctree` tree with AST-extracted `_meta` attributes. Use it when the tree was built by hand or does not go through `load`.

- `pkgs`: package set for running the parser/renderer utilities.
- `tree`: srctree tree structure to enrich.

</details>

## Limits

Not a module system: no visibility rules, no `__internal` convention, no override or config resolution. It only annotates a tree.

`_meta` is extracted only from top-level attribute-set or `let` containers. `with`-wrapped values without a container and other shapes stay as written. A loaded root must be a directory; a file path throws.

## Tests

Tests cover meta extraction, stripping, cross-module imports, module shapes, symlinks and `toAttrs`, against real fixtures.

```bash
cd tests && nix flake check
```
