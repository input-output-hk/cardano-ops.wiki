# Niv
Cardano-ops use [niv](https://github.com/nmattia/niv) to manage dependencies.

To update, eg. `cardano-node` to use a specific branch, run, inside `nix-shell`:

```
niv update cardano-node -b <branch>
```

Run `niv show` to list all components managed by `niv`.