# libtokamap-cpp-datasource-template

Copier template repository for generating minimal compiled C++ datasource plugins for `libtokamap`.

## Usage

```bash
copier copy . my-new-datasource
```

The rendered project includes:

- a shared-library CMake build
- a minimal datasource skeleton with `LibTokaMapFactoryLoader`
- a smoke-test mapping example
- a GitHub Actions workflow for binary builds

Template files live under `template/`.
