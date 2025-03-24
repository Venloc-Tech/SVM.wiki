## Multiple workspaces
When setting up a project with multiple workspaces, it is essential to correctly configure TypeScript by adding path mappings in both the root and subdirectory (if you provide additionla path for package) tsconfig.json files.

### Example configuraton

We have the following workspaces configuration:
```json
{
  "workspaces": ["packages/*", "all/*"]
}
```

The correct work, for this template, is achieved by including the following (example) configuration. In your tsconfig.json, add the following under the "compilerOptions":
```json
{
  "compilerOptions": {
    "paths": {
      "@venloc-tech/*": [
        "packages/*/src/index.ts",
        "all/*/src/index.ts"
      ]
    }
  }
}
```
### What It Means:
* `@venloc-tech/*` – This is an alias representing all modules under the `@venloc-tech` namespace.
* `packages/*/src/index.ts` and `all/*/src/index.ts` – These are the paths where TypeScript will search for the source files for each workspace.

### P.S.
Ensure that path mapping is added to both the root tsconfig.json and any tsconfig.json files in your individual workspace folders, if used additional paths for packages. Verify that the specified paths are correct for each workspace to avoid compilation errors.

