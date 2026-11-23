<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://dogmatiq.io/res/img/dynamic/repo/ferrite/banner/dark.svg">
  <img alt="Dogmatiq ferrite" src="https://dogmatiq.io/res/img/dynamic/repo/ferrite/banner/light.svg" height="44">
</picture>

A type-safe, declarative environment variable validation system for Go.

[![API reference](https://dogmatiq.io/res/img/dynamic/repo/ferrite/badge/docs.svg)](https://pkg.go.dev/github.com/dogmatiq/ferrite)
[![Latest version](https://dogmatiq.io/res/img/dynamic/repo/ferrite/badge/semver.svg)](https://github.com/dogmatiq/ferrite/releases)
[![Build status](https://dogmatiq.io/res/img/dynamic/repo/ferrite/badge/build.svg)](https://github.com/dogmatiq/ferrite/actions/workflows/ci.yml)
[![Code coverage](https://dogmatiq.io/res/img/dynamic/repo/ferrite/badge/coverage.svg)](https://codecov.io/github/dogmatiq/ferrite)

</div>

## Getting Started

> This example demonstrates how to declare an environment variable that
> produces a `time.Duration` value, but Ferrite supports many different variable
> types, as described in the
> [examples](https://pkg.go.dev/github.com/dogmatiq/ferrite#pkg-examples).

First, describe the application's environment variables using Ferrite's
"builder" interfaces. This is typically done at the package-scope of the `main`
package.

```go
var httpTimeout = ferrite.
    Duration("HTTP_TIMEOUT", "the maximum duration of each HTTP request").
    WithDefault(10 * time.Second).
    Required()
```

Next, initialize Ferrite in the application's `main()` function before any other
code is executed so that it may halt execution when the environment is invalid.

```go
func main() {
    ferrite.Init()

    // existing application logic ...
}
```

Finally, read the environment variable's value by calling the `Value()` method.

```go
timeout := httpTimeout.Value()
ctx, cancel := context.WithTimeout(context.Background(), timeout)
defer cancel()

// do HTTP request ...
```

## Modes of Operation

By default, calling `Init()` operates in "validation" mode. There are several
other modes that can be used to gain insight into the application's use of
environment variables.

Modes are selected by setting the `FERRITE_MODE` environment variable.

### `validate` mode

This is the default mode. If one or more environment variables are invalid, this
mode renders a description of all declared environment variables and their
associated values and validation failures to `STDERR`, then exits the process
with a non-zero exit code.

It also shows warnings if deprecated environment variables are used.

### `usage/markdown` mode

This mode renders Markdown documentation about the environment variables to
`STDOUT`. The output is designed to be included in the application's `README.md`
file or a similar file.

### `export/dotenv` mode

This mode renders environment variables to `STDOUT` in a format suitable for use
with tools like [`dotenv`](https://github.com/motdotla/dotenv) and the
[`env_file`](https://docs.docker.com/compose/compose-file/#env_file) directive
in Docker compose files.

## Implementations

[Austenite](https://github.com/eloquent/austenite) is a TypeScript
library with similar features to Ferrite.

## Resources

Dogmatiq contributor [@danilvpetrov](https://github.com/danilvpetrov) has shared
a video that he recorded to introduce his colleagues to Ferrite.

<div align="center">

[![Watch the video](https://img.youtube.com/vi/LWtEL9pE6ME/0.jpg)](https://www.youtube.com/watch?v=LWtEL9pE6ME)

</div>
