# elysia-memoirist-issue

A minimal reproducible example for [elysiajs/elysia#1260](https://github.com/elysiajs/elysia/issues/1260).

```
$ node main.js
node:internal/modules/package_json_reader:266
  throw new ERR_MODULE_NOT_FOUND(packageName, fileURLToPath(base), null);
        ^

Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'memoirist' imported from /path/to/elysia-memoirist-issue/node_modules/.pnpm/elysia@1.4.12_@sinclair+typebox@0.34.41_exact-mirror@0.2.2_@sinclair+typebox@0.34.41__f_bf7dc61f972650a5aad2fd9dc487f073/node_modules/elysia/dist/index.mjs
    at Object.getPackageJSONURL (node:internal/modules/package_json_reader:266:9)
    at packageResolve (node:internal/modules/esm/resolve:767:81)
    at moduleResolve (node:internal/modules/esm/resolve:853:18)
    at defaultResolve (node:internal/modules/esm/resolve:983:11)
    at #cachedDefaultResolve (node:internal/modules/esm/loader:731:20)
    at ModuleLoader.resolve (node:internal/modules/esm/loader:708:38)
    at ModuleLoader.getModuleJobForImport (node:internal/modules/esm/loader:310:38)
    at ModuleJob._link (node:internal/modules/esm/module_job:183:49) {
  code: 'ERR_MODULE_NOT_FOUND'
}

Node.js v22.20.0
```

## Update (November 3, 2025)

In [elysiajs/elysia (commit 834e71b642f6a8b1ea3ee3118bc68576f0e9f23f)](https://github.com/elysiajs/elysia/commit/834e71b642f6a8b1ea3ee3118bc68576f0e9f23f), the dependency on `memoirist`, which had previously been listed under `devDependencies`, was moved to `dependencies`. This change appears to have fixed the issue. (The commit seems to merge several PRs into the main branch in preparation for a release, but I couldn’t locate a specific PR corresponding to this particular fix.)

This fix has been applied since version 1.4.13. In this repository as well, the issue no longer occurs after running `pnpm update elysia@1.4.13`.
